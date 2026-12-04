# PyTorch 后端异步 D2H 项目面试准备文档（NVIDIA SDET 二面版）

> **更新日期**：`2026-12-04`（依据 [async-d2h-project.md](../../自我准备/projects/async-d2h-project.md) `2026-11-02` 完整验证记录整理）
> **配套文档**：[NVIDIA-SDET二面准备手册.md](../NVIDIA-SDET二面准备手册.md) ｜ [自我介绍-NVIDIA-SDET.md](../自我介绍-NVIDIA-SDET.md) ｜ [vLLM V1 异步 H2D 精度修复项目面试准备文档.md](<vLLM V1 异步 H2D 精度修复项目面试准备文档.md>)
> **定位说明**：这是一个**“契约测试 + 生命周期压测 + 同构建 A/B/C 对照 + 诚实保留正负结果”**的标杆案例，非常适合回答二面里的后端实现、内存生命周期、`pytest`/微基准测试设计以及“遇到负收益怎么分析”。
> **对外口径与脱敏原则**：
> - 对外统一称**“自研 AI 加速芯片”**、**“自研 PyTorch 后端”**、**“自研 vLLM 插件”**，**不写内部代号、仓库名、设备节点、环境变量全名或 commit SHA**（内部追溯请查[原项目档案](../../自我准备/projects/async-d2h-project.md)）。
> - **与异步 H2D 严格分开**：本项目是 PyTorch 侧**异步 D2H 新能力实现与验证**；[异步 H2D](<vLLM V1 异步 H2D 精度修复项目面试准备文档.md>) 是历史精度 Bug 修复，绝不混为一谈。
> - **正负结果一起保留**：原档案旧口述草稿里一句“并发 1–64 约 +3%”已作废；权威验证数据仅包含 **TP4 下并发 1（`-8.2%`）和并发 8（`+3.0%`）**（机器有 8 卡，**本轮测试用 TP4，绝不说成 TP8**）。
> - **披露提醒**：原档案要求对外优先讲框架机制、验证方法与个人职责；具体内部性能数值请按自身对外披露尺度使用。

---

## 核心事实速览（30 秒抓重点）

| 维度 | 已确认事实 | 必须守住的边界 |
| --- | --- | --- |
| **项目性质** | PyTorch 2.5.0 自研后端异步 D2H 新能力实现 + vLLM 异步调度验证（`2026-10-20` 至 `11-02`） | 生产接入与长期性能验收归其他团队 |
| **核心痛点** | 旧 `.to("cpu", non_blocking=True)` **名义异步、实际同步**：非 pinned 或未 `512 B` 对齐时，runtime 强制 `isAsync=false` 并走 CPU staging + unpack | 不是所有 D2H 都能异步（预分配 slice、structured output、部分 logits processor 仍有同步点） |
| **个人实现** | `512 B` padded pinned 输出、准入条件与同步回退、衔接算子团队的 compact/layout kernel、异步 DMA 提交、`recordStream` + host event 生命周期保护、异步等级收紧到 `O3` | **compact 与转 CPU 布局 kernel 由算子团队实现**，非本人手写 |
| **契约与生命周期** | 同构建 A/B/C 回归无失败；A/B 设备与 Host 生命周期压测各 **32 轮**通过（pinned 指针复用 32 次，无越界/提前释放） | 同步路径（A/C）显式跳过不适用的 deferred-event 断言 |
| **控制积压（16M int32）** | Host submit：`5.97 ms → 0.053 ms`；wait：`0.085 ms → 4.74 ms`；**两组返回时 `pending` 均为 `true`** | 这是 Host 提交耗时转移，**不是 DMA 或端到端加速比** |
| **端到端 A/B（Qwen3-32B）** | BF16、**单机 TP4**、no-graph（非 eager）、async scheduling 开启、`512/128`、3 轮 × 8 prompts = 24 req/组/并发，0 失败：**C8 吞吐 `+3.0%`（`196.69 → 202.60 tok/s`），C1 `-8.2%`（`26.71 → 24.53 tok/s`）** | 小样本 3 轮；**请求成功 ≠ A/B 生成文本一致**（本轮未记录内容 diff）；保留单并发回退，未下定论 |

---

# 一、完整项目口述稿（2.5～3 分钟标准版）

## 1. 背景与痛点（约 30 秒）

在 `vLLM V1` 里，异步调度（`AsyncScheduler`）的本来意图是让 worker 在上一批 sampled token 还没传回 CPU 时，就先准备和提交下一批推理任务。

但在我们的自研芯片后端上，我排查发现 `tensor.to("cpu", non_blocking=True)` **虽然写了 `non_blocking=True`，实际上一直在同步阻塞 worker 主线程**。原因有两层：一是 PyTorch 旧路径走 CPU staging——先把芯片 padded storage 拷到 pinned 临时区，再在 CPU 上 `unpack`、再 `copy_` 给用户输出；二是底层 runtime 有一条硬规则：**只要 Host 不是 pinned/DMA-mapped，或者 D2H 的 `dmaSize != logicalSize`（未按 `512 B` 对齐），runtime 就强制 `isAsync=false`**。对采样 token 这种只有几百字节的小拷贝来说，固定同步开销直接把异步调度吃掉了。

## 2. 方案实现与生命周期设计（约 55 秒）

我负责了 PyTorch C++ 侧异步 D2H fast path 的完整实现、回退策略和回归验证，做了四件事：

1. **逻辑 Shape 与物理 Storage 分离（`512 B` padded pinned 输出）**：在 `O3` 异步等级下分配向上取整到 `512 B` 的 pinned Host 内存，再用 `set_` 把逻辑 shape/stride 设回原状（如 `[N, 1]`）。这样 DMA 按 `512 B` 对齐写入满足 runtime 异步条件，不越界，调用方 `.tolist()` 也只看到逻辑元素。
2. **严格准入与同步回退**：只对连续、`storage_offset==0` 的设备输入，以及唯一持有、由 Host 缓存分配器分配、大小严格匹配对齐字节数的 CPU 输出走 fast path；slice/view、共享大 buffer（防止对齐 DMA 写脏逻辑尾部之外的数据）或不支持的 dtype 全部安全回退到旧同步路径。
3. **把 CPU unpack 挪到设备侧**：在 PyTorch 侧编排调用算子团队提供的 compact 和 CPU 字节序转换算子（32-bit 已同序只需 compact；8/16/64-bit compact 后再转序；超过 `16,384` 元素分块 compact 防输入窗口越界）。这里还修过一个很隐蔽的 Bug：`input_format` 必须传原始 `src` 而不是 `reshape(-1)` 后的 `flat_view`，因为 `reshape` 只是 metadata view，消不掉物理行 padding。
4. **异步提交 + 双端生命周期保护**：提交异步 DMA 后立刻返回，不做 stream sync；为防止局部 tensor 退出作用域后内存被提前复用，**设备侧用 `recordStream()`，Host 侧把 pinned buffer 绑定到同一个 stream 的完成 event**。下游（如 vLLM 的异步输出线程）必须显式等待 event 后再读取。

## 3. 与 vLLM 异步调度的衔接（约 25 秒）

顺着自研 vLLM 插件梳理完 D2H 点位后，确认 `AsyncScheduler` 本身不做 D2H，真正的拷贝在 worker 输出封装的独立 copy stream 上。普通 decode 的**下一步模型输入并不依赖 CPU 上的 `.tolist()`**，而是直接复用留在设备端的 `prev_sampled_token_ids`；CPU 回读主要服务于返回响应、`scheduler.update_from_output()` 和部分依赖历史输出 token 的约束（如 structured output grammar bitmask、repetition penalty）。

## 4. 三层验证与客观结论（约 40 秒）

验证我按 **PyTorch 同构建 A/B/C 契约测试 → 生命周期与微基准 → Qwen3-32B 端到端 A/B + short trace** 三层推进：

- **契约与生命周期**：同一份构建下对比 `A（O3 禁 fast path 同步回退）`、`B（O3 真异步）`、`C（O2 策略）`，全套回归无失败（A/C 显式跳过不适用的 deferred-event 断言）；设备与 Host 生命周期压力测试各跑 **32 轮**（pinned 指针复用 32 次），无提前释放或旧 DMA 覆写。
- **控制积压与微基准**：`16M int32` 控制积压下，Host submit 从 `5.97 ms` 降到 `0.053 ms`，wait 转移到 event 侧（`0.085 → 4.74 ms`）。
- **端到端 A/B（Qwen3-32B、BF16、单机 TP4、async scheduling 开启）**：每组每并发 24 个请求全成功，**8 并发吞吐中位数 `196.69 → 202.60 tok/s`（约 `+3.0%`），但单并发 `26.71 → 24.53 tok/s`（约 `-8.2%`）**。同时 short trace 证实 worker 主线程 `aten::_to_copy` 最大单次从 `6.26 ms` 降到 `0.10 ms`，完成等待迁移到了异步输出线程。由于是 3 轮小样本且未记录 A/B 生成文本 diff，我如实保留了正负结果和边界，没有夸大为全负载稳定加速。

## 5. 面试控场小贴士

- **最亮眼的三个工程细节**：① `pending_at_return` 在同步回退组居然也是 `true`（靠单个断言会误判！）；② `--enforce-eager` 会静默关掉 async scheduling；③ **敢于保留单并发 `-8.2%` 负结果**并诚实说明“原因未定、不能只报 `+3.0%`”。

---

# 二、核心技术追问 Q&A

## Q1：为什么旧的 `non_blocking=True` 实际上是同步的？

两层原因叠加：
1. **Runtime 硬条件**：runtime 判定 `(!isPinned/DMA-mapped) || (dmaSize != logicalSize && isD2H)` 时，直接设 `isAsync=false`，分配临时 Host buffer 做完同步拷贝再拷回用户内存。
2. **PyTorch 旧路径**：先同步拷到 pinned 临时区，再由 CPU `unpack` 还原芯片 padded layout，最后 `copy_` 给用户 tensor。所以必须**“pinned + `512 B` 对齐 + 设备侧 layout 转换”**三件套齐备才能真异步。

## Q2：为什么一定要拒绝共享 buffer 的 slice / view 作为 D2H 目标？

- 因为 DMA 按 **`padded_bytes = ceil(logical_bytes / 512) × 512`** 写入。
- 如果 `dst` 是某个大 tensor 的切片或与其他对象共享底层 storage，写入逻辑尾部之外的 padding 字节会**静默踩坏相邻内存的数据**（极难排查的内存破坏 Bug！）。
- 因此准入函数强制检查：`dst` 连续、非 view、唯一持有、由 Host 缓存分配器分配，且 `storage.nbytes() == aligned_d2h_bytes(src)`。

## Q3：异步返回后，怎么防止设备端和 Host 端 buffer 被 allocator 提前回收？

函数返回时，局部中间 tensor（`src`、`flat`、`dma_source`）马上离开作用域，引用计数归零后会被缓存分配器收回；如果下一个算子立刻复用同一块显存/内存，就会和还在队列里的 DMA 撞车：
- **设备侧**：对 `src`、`flat`、`dma_source` 逐个调用设备缓存分配器的 `recordStream(copy_stream)`，分配器在该 stream 完成前绝不把块分给其他 stream。
- **Host 侧**：通过 `CachingHostAllocator` 的 `recordEvent()` 把 pinned destination 绑定到同一个 stream，防止 Host 缓存块提前复用。
- **注意分工**：`recordStream / recordEvent` 只保**内存不被提前回收复用**，**不替调用方等待数据可读**！调用方仍必须 `event.synchronize()` 或 `wait_event` 后才能 `.tolist()`。

## Q4：为什么微基准里 `N=128` 时异步组 submit 反而略慢（`0.083 vs 0.056 ms`），且 `N=16385` 突然跳变？

- **小拷贝（`N=128/129/257`）**：新路径多了一次设备侧 compact/layout kernel 调度与 allocator/event 管理固定开销，而旧路径小包耗时本身才 ~`0.056 ms`，所以微基准 B 组 submit 略高（`0.083 ms`）；到 **`N=16,384`** 时优势彻底拉开（A `0.737 ms` vs B `0.083 ms`）。
- **`N=16,385` 跳变（`0.083 → 0.253 ms`）**：恰好跨过 **`16,384` 元素分块 compact 阈值**，触发多段分块调用防算子输入窗口越界。这也是微基准专门设计 `128 / 129`、`16384 / 16385` 边界点的原因！

## Q5：为什么 Qwen3-32B 单并发吞吐下降 `8.2%` 而 8 并发上升 `3.0%`？

- **收益公式直觉**：`Host 提交节省 ≈ 旧同步 staging 固定开销 - 新增 compact/layout kernel 开销 - event/allocator 管理开销`。
- **8 并发（`+3.0%`）**：batch queue 更容易保持非空，worker 提交完 D2H 后立刻有后续工作可做，更容易隐藏异步开销。
- **1 并发（`-8.2%`）**：本轮只有 3 轮小样本，**真实根因尚未最终定论**——新增 compact/layout kernel 与 event 固定开销在单并发下落回关键路径、以及小样本运行波动都是合理候选解释，不能在没做逐 step trace 消融前硬下单一结论。

## Q6：vLLM 里哪些路径现在**仍然**不能完全异步重叠？

- `scheduler.update_from_output()` 仍要等真实 sampled token 更新请求状态和 KV cache。
- **结构化输出（Structured Output）**：下一步 grammar bitmask 依赖上一步真实 token，会推迟下一步 sampling。
- 依赖历史 output token 的 **logits processor**（如 `repetition penalty`、`bad words`）。
- **Speculative decoding** 中 draft token / valid count 的预分配 `copy_` 路径不满足 fast path 准入条件。
- 异步等级设为 `O0/O1/O2` 或禁用设备布局开关时回退同步。

---

# 三、核心数据口径与分工边界速查表

## 1. 关键测量数据（`2026-11-02` 验证，Qwen3-32B / BF16 / 单机 TP4）

| 实验层级 | 组别 / 场景 | 关键结果 | 适用范围与不可外推点 |
| --- | --- | --- | --- |
| **PyTorch 回归** | A (fallback) / B (async) / C (O2) | 全部 PASS，0 失败（A 跳过 2 项、C 跳过 deferred-event 检查） | 限于已测 contract，不覆盖任意非连续 stride |
| **生命周期压测** | A / B 各 32 轮 | device & host lifetime 全 PASS，pinned 指针复用 32 次 | 不替代生产长期稳定性结论 |
| **16M int32 积压** | A vs B | submit `5.97 → 0.053 ms`；wait `0.085 → 4.74 ms`；`pending` 均 `true` | Host 提交耗时变化，**≠ DMA 加速比** |
| **端到端 C1** | A vs B（3 轮 × 8 prompts） | TPOT p50 `37.33 → 40.70 ms`（`+9.0%`）；吞吐 `26.71 → 24.53 tok/s`（**`-8.2%`**） | 24/24 成功；**保留负结果**，原因待定 |
| **端到端 C8** | A vs B（3 轮 × 8 prompts） | TPOT p50 `39.76 → 38.62 ms`（`-2.9%`）；吞吐 `196.69 → 202.60 tok/s`（**`+3.0%`**） | 24/24 成功；小样本正向观测，**未验证生成内容一致** |
| **Short Trace (rank0)** | 32 in / 8 out，单请求 | `_to_copy` 总 `20.52 → 2.74 ms`（max `6.26 → 0.10 ms`）；`EventSync` 总 `0.21 → 656.51 ms`（在异步输出线程） | 仅证等待线程迁移，**未证设备 DMA/compute 并行**；profiler 数值不当 SLA |

## 2. 个人职责 vs 协作边界

| 类别 | 具体事项 |
| --- | --- |
| **本人负责（作者）** | PyTorch 后端异步 D2H 方案与 C++ 实现（padded pinned 输出、准入校验、`input_format(src)` 修复、异步 DMA 提交、`recordStream`/host event 保护、`O3` 开关与同步回退）、A/B/C 回归与微基准、runtime 异步条件分析、vLLM 点位映射与 Qwen3-32B A/B 验证 |
| **算子团队负责** | compact 算子（strided get）与 8/16/64-bit 转 CPU 布局算子的底层 kernel 实现 |
| **其他团队负责** | 自研 vLLM 插件的生产正式接入、底层 runtime/driver 实现、生产端到端性能验收 |

---

# 四、NVIDIA SDET（测开）视角高频追问 6 题

### SDET-Q1：怎么测试一个异步 API 真的“异步执行”了，而不是挂羊头卖狗肉的同步实现？

**本案给了一个教科书级的反例**：在 `16M int32` 控制积压里，**同步回退组 A 和真异步组 B 返回时的 `event pending` 居然都是 `true`！** 单独写 `assert not event.query()` 会产生**假阳性**（小拷贝上同样没有稳定区分度）。
- **正确验证组合（四件套）**：
  1. **受控大积压 + submit/wait 拆分计时**：真异步表现为 `submit` 极短（`0.053 ms`）、耗时落在 `event wait`（`4.74 ms`）；同步回退表现为 `submit` 很长（`5.97 ms`）、`wait` 几乎为 0（`0.085 ms`）。
  2. **同构建开关对照（A/B/C）**：固定同一份二进制，只切 D2H fast path 开关排除构建噪声。
  3. **完成后数据校验**：等 event 后逐元素比对数值，防“提前返回但没拷贝/拷错字节序”。
  4. **Trace 验证等待线程归属**：确认阻塞从 worker 主线程迁到了 async output 线程。

### SDET-Q2：为什么测试同步回退路径（A 组 / C 组）时要“显式 SKIP”而不是删断言或改 `xfail`？

- 在同步模式下，`deferred-event` 断言**语义上本就不适用**（设计意图就是同步完成），但其余数据正确性、shape/dtype 契约、slice/transpose、生命周期压测**仍然必须跑完**。
- 在测试报告里显式打印带原因的 `SKIP`（例如 `fallback mode intentionally completes synchronously`），既能做到**一套测试代码覆盖 A/B/C 三组配置**，又保证审计透明度——不会把真正的异步退化静默忽略。

### SDET-Q3：怎么在测试里设计“内存/显存提前释放与复用”的压力用例？

- 仅跑一次 `.to("cpu", non_blocking=True)` 再 `.synchronize()` 几乎不可能撞出生命周期 Bug，因为释放的块还没被别人覆写。
- **有效压测套路**：
  1. 在提交大块异步 D2H 后、**`synchronize()` 之前**，立刻 `del src` 和中间临时 tensor，并紧接着分配同尺寸新 tensor 写入**不同毒药值 / 填充模式**（强制触发 CachingAllocator 复用空闲块）。
  2. Host 侧同理，连续循环 **32 轮**分配/释放同尺寸 pinned 输出，验证 `CachingHostAllocator` 在安全复用指针（记录到 32 次 pointer reuse）的同时，**旧 DMA 绝不覆写新 buffer**，且每轮 `wait` 后数据逐位正确。

### SDET-Q4：本轮测 Qwen3-32B 时踩过哪三个“测试环境/工具假象”坑？

1. **开关联动静默失效**：历史实验加了 `--enforce-eager`，结果插件**静默关闭了 async scheduling**，根本没测到 D2H 重叠！最终改为 `mode=none + cudagraph_mode=NONE` 不传 `--enforce-eager`，并在服务启动日志里显式断言 `Asynchronous scheduling is enabled.`。
2. **退出噪声误判失败**：压测结束后脚本发 `SIGTERM` 关服务，日志末尾出现 `EngineDeadError`——核对 `vllm bench serve` 返回码为 `0` 且 `24/24` 完成，确认是关闭阶段噪声而非请求失败。
3. **Profiler 自身超时污染数据**：首版开启 `torch_profiler_with_stack=true` 在 `/stop_profile` 阶段超时导致 trace 截断；**坚决丢弃不完整 trace**，改关 stack 重采并通过 `gzip -t` 完整性校验。

### SDET-Q5：为什么你的微基准专门测 `1, 128, 129, 257, 1024, 16384, 16385, 65536` 这些奇怪数字？

典型的**等价类 + 边界值分析（Boundary Value Analysis）**：
- `1`：最小有效元素（测 `512 B` 最小对齐 padding）。
- `128 / 129`：int32 下 `128 × 4 B = 512 B` 恰好整页对齐，`129` 跨入第 2 个 `512 B` 块！
- `257`：跨过 `1024 B` 边界（`256 × 4 B`）。
- `16384 / 16385`：恰好压在设备侧 compact **分块阈值**两侧，立刻测出了 `0.083 → 0.253 ms` 的阶跃。

### SDET-Q6：端到端 24/24 请求都成功、C8 快了 3%、C1 慢了 8.2%，如果让你写上线评审建议，你会怎么批？

- **结论：不建议直接无条件全量上线，给出三项准出补测**：
  1. **补齐生成内容一致性校验**：`HTTP 200 / completed=24` 不证明 A/B 输出 token 序列一致，必须对相同 prompt + greedy + 固定 seed 落盘比对输出。
  2. **定位单并发 `-8.2%` 退化**：在低并发（C1/C2/C4）补多轮测试和逐 step trace，判断是固定 kernel 开销还是运行噪声；若低并发确实负收益，可考虑按 batch/size 阈值门控或仅在高并发服务场景开启。
  3. **扩大样本与持续负载**：3 轮 × 8 prompts 只是一波请求，p95/p99 无生产代表性，需补持续流量（open-loop / multi-wave）与开启 Graph 后的完整矩阵（前提是先修掉 Qwen3 patch 与 graph 的接口分派不兼容）。

---

# 五、英文面试口述与表达库（NVIDIA SDET 二面直用）

## 1. 完整项目英文口述（SDET 视角，约 75–85 秒，183 词）

> Even though `vLLM V1` supports async scheduling, I found that `.to("cpu", non_blocking=True)` on our self-developed PyTorch backend was still **effectively synchronous**. The old path ran CPU staging and unpacking, and our runtime forced `isAsync=false` whenever host memory wasn't pinned or a D2H transfer wasn't 512-byte aligned.
>
> I implemented the true async D2H fast path in our PyTorch C++ backend: allocating 512-byte padded pinned host outputs while preserving logical shapes, enforcing strict eligibility checks with synchronous fallback, wiring in device-side compaction and layout kernels written by the operator team, and protecting both device and host buffer lifetimes with `recordStream` and host allocator events.
>
> For verification, I ran a three-group same-build matrix—fallback, async, and an O2 policy baseline—plus 32-round lifetime stress tests with active pointer reuse and boundary microbenchmarks around 512-byte and 16K chunking thresholds. On Qwen3-32B (BF16, single-node TP4, async scheduling verified ON), 24 of 24 requests succeeded per concurrency: concurrency-8 median throughput rose roughly **3.0%** (`196.69` to `202.60 tok/s`), while concurrency-1 dropped **8.2%** (`26.71` to `24.53 tok/s`). I kept both results transparent and flagged text-parity and sustained-load checks as prerequisites before production rollout.

## 2. 三个高频英文深挖短答（40–50 秒/题）

### EN-Q1：How did you verify the copy was genuinely asynchronous?
> A classic trap we actually hit: on a 16M-int32 backlog test, `event pending` returned `true` for **both** the sync fallback and the async path. So a single pending check isn't enough. Instead, I split `submit` versus `wait` timing: fallback spent 5.97 ms in `submit` and 0.085 ms in `wait`, whereas async returned in **0.053 ms** and shifted the 4.74 ms wait to the event side—combined with post-sync data checks and rank-0 traces confirming the wait moved off the worker main thread.

### EN-Q2：Why reject shared slices as the D2H destination?
> Because the async DMA writes `padded_bytes` rounded up to a 512-byte multiple. If the destination is a view or slice of a larger shared buffer, writing padding past the logical tail would silently corrupt neighboring memory. So the fast path strictly requires a contiguous, non-view, uniquely owned pinned storage of exact aligned size—otherwise it safely falls back to the synchronous copy.

### EN-Q3：How do you explain the negative `-8.2%` result at concurrency 1?
> I don't hide negative results. With only 3 rounds per setting, I wouldn't lock onto one single cause without per-step traces, but the main candidates are fixed overhead from launching the device layout kernel and event tracking on tiny single-request payloads, plus small-sample variance. At concurrency 8, the batch queue stays busier so submit savings have more room to help. Before enabling it broadly, I'd investigate low-concurrency overhead and run output-parity plus sustained-load benchmarks.

## 3. 项目专属英文高频表达速查

| 中文概念 | 地道英文表达 |
| --- | --- |
| 名义异步、实际同步 | nominally async, effectively synchronous |
| 逻辑 Shape 与物理 Storage 分离 | decouple logical shape/stride from padded physical storage |
| 唯一持有（防 DMA 踩邻近内存） | uniquely owned destination (preventing DMA tail overwrite) |
| 准入校验与同步回退 | eligibility checks with safe synchronous fallback |
| 双端内存生命周期保护 | device `recordStream` + pinned host allocator event binding |
| 同构建 A/B/C 对照 | same-build A/B/C controlled comparison (isolating the fast-path flag) |
| 带原因的显式跳过 | explicit `SKIP` with rationale (not silently deleting assertions) |
| 边界值微基准（跨对齐/分块阈值） | boundary microbenchmarks straddling alignment and chunking thresholds |
| 开关静默关闭异步调度 | flag silently disabling async scheduling (`--enforce-eager` trap) |
| 请求成功不等于输出一致 | request completion doesn't prove output token parity |
