# vLLM V1 异步 H2D 精度修复项目面试准备文档（NVIDIA SDET 二面版）

> **更新日期**：`2026-12-05`（依据 [vLLM-V1-async-H2D-project.md](../../自我准备/projects/vLLM-V1-async-H2D-project.md) 整理）
> **配套文档**：[NVIDIA-SDET二面准备手册.md](../NVIDIA-SDET二面准备手册.md) ｜ [自我介绍-NVIDIA-SDET.md](../自我介绍-NVIDIA-SDET.md) ｜ [GLM-5.3-Flash 模型适配项目面试准备文档.md](<GLM-5.3-Flash 模型适配项目面试准备文档.md>) ｜ [PyTorch 后端异步 D2H 项目面试准备文档.md](<PyTorch 后端异步 D2H 项目面试准备文档.md>)
> **定位说明**：这是四个项目里**最贴合 NVIDIA AI Model SDET 的排障主案**——直接命中低概率偶发 Bug（Heisenbug / 观察者效应）、现场请求集重放（固定采样）、临时规避与根因修复分离、异步依赖链与 CI 防回归。
> **对外口径与脱敏原则**：
> - 对外统一称**“自研 AI 加速芯片”**、**“自研后端”**，不泄露客户信息、内部接口、硬件参数或未恢复的 commit 号。
> - **与异步 D2H 严格分开**：本项目是 **Qwen3-32B 低概率正确性缺陷修复**；[异步 D2H](<PyTorch 后端异步 D2H 项目面试准备文档.md>) 是独立的 PyTorch 后端新能力与性能实验，**绝不混说成同一个 `H2D/D2H bug`**。
> - **严守未核字段边界**：不补造修复前精确故障率、不混入未经核实的旧听写数字，不把“168 条请求 × 5 轮 = 840 次”夸大为“840 个独立场景”或“所有负载零故障”。

---

## 核心事实速览（30 秒抓重点）

| 维度 | 已确认事实 | 必须守住的边界 |
| --- | --- | --- |
| **项目性质** | 客户现场低概率精度异常排查与框架/后端修复（`2026-05` 起） | 具体修复完成日期、框架/后端 commit、并行配置与 dtype 待核 |
| **模型与栈** | `Qwen3-32B`、`vLLM V1`、`PyTorch`、自研芯片后端 | 不用公开课程配置代替现场版本 |
| **触发与现象** | 启用高等级异步拷贝后低概率出现：**Think 标签不闭合、乱码、空回复、重复循环** | 不把所有客户问题都归因于本次依赖缺口 |
| **关键难点** | **观察者效应**：加入较多 Tensor Dump 后异常消失 | 异常消失只说明时序影响复现，不等于根因已确认或问题已修复 |
| **根因链** | 缺少前置阶段等待：完整链应为 `CPU Padding 完成 → H2D 提交 → 设备拷贝完成 → 下游消费`，原等待只覆盖已进设备队列的任务 | 不将早期 Sampling Metadata 阻塞（消除越界/Hang）混成最终修复 |
| **修复层级** | 本人在**框架 / 后端层**补齐 Padded Tensor 的异步标记与等待；**Runtime 无需修改** | 不扩张为修改或开发底层 Runtime |
| **回归结果** | 恢复原异步配置、撤掉临时阻塞与额外诊断等待后，**168 条现场请求 × 5 轮 = 840 次**未再复现原异常 | 同一请求集重复执行；修复前同条件异常次数未恢复，**不算下降百分比** |

---

# 一、完整项目口述稿（2.5～3 分钟标准版）

> 面试时按 **“现象与背景 → 观察者效应与控制变量 → 两阶段根因链 → 框架层修复与干净回归 → 测开沉淀”** 五步讲，节奏最稳。

## 1. 背景与故障现象（约 25 秒）

这个项目是我在自研 AI 加速芯片上处理过最棘手的一次低概率精度排障。场景是 **Qwen3-32B** 跑在 **`vLLM V1`** 上：V1 引入了 Persistent Batch，在输入准备阶段更系统地使用异步 H2D（比如提前把 Block Table 这类元数据拷到设备端，与后续 CPU 准备重叠）。

我们在自研后端开启高等级异步拷贝后，客户现场开始**低概率**出现四类输出异常：**Think 标签不闭合、乱码、空回复和重复循环**。现场同事把触发过异常的请求收集回来，由我牵头做临时规避、离线复现、根因定位、修复和回归验证。

## 2. 排查思路与“观察者效应”（约 55 秒）

面对这种偶发精度问题，我没有盲目改代码，而是先搭了一套**可复现、可切变量的排查框架**：

1. **统一请求集与异常分类**：先把固定 HTTP 错误、已知不稳定请求和异步路径相关异常分开记账，避免噪声干扰。
2. **现场请求集重放（固定采样）+ 首个分叉 Token**：把现场收集的 168 条客户请求作为离线重放 benchmark（在当时的异步配置下，整批跑下来几乎一定会触发异常），并把 `temperature` 等采样参数设为确定性配置以消除采样随机性（注：线程与设备调度时序本身仍是非确定性的）。排查时只追**第一次发生分叉的 Token**，比对该位置的 logits 和 Top-k 候选，再沿前向查中间 Tensor——避免把首次分叉后通过 KV Cache 放大的下游差异错当成起因。
3. **遭遇观察者效应（Heisenbug）**：往路径里加了较多 Tensor Dump 后，**异常直接消失了**。这时候不能误以为问题好了，它说明**诊断操作本身拉慢并改变了执行时序**。
4. **分路径 Blocking / Async 对照**：我把输入、Sampling、Attention、KV Cache、输出等拷贝点拆出独立开关。早期把 Sampling Metadata 改成阻塞后，采样参数越界和相关 Hang 先消失了，但其他输出异常还在；随后**单独把异步 H2D 切为阻塞路径**，现场请求重放里的异常彻底消失。

到这一步，我们做了两件事：一是立刻用“关闭异步 H2D”给客户提供了**临时规避方案（Workaround）**止血；二是把根因范围精准锁死在异步 H2D 的准备、提交与消费时序上。

## 3. 根因定位与修复（约 45 秒）

顺着拷贝链路往下追，发现问题不是简单的“忘了同步 device stream”，而是一条**跨 CPU 和设备的两阶段依赖缺口**：

```text
CPU Padding 完成 ──► H2D 提交 ──► 设备拷贝完成 ──► 下游消费
```

具体来说，后台任务会先在 CPU 上把原始 Tensor Padding 到 Staging Tensor，再向设备 Stream 提交异步 H2D。但**原有的等待机制只覆盖“发起等待那一刻已经进入设备 Stream 的任务”**，没有覆盖前面 **CPU Padding 完成** 和 **H2D 提交** 两个阶段。当消费者跑得够快、提前发起等待时，设备队列里暂时还没有这条拷贝任务，等待就空转提前返回了；结果后台随后才把数据准备好并提交拷贝，下游算子却已经开始读这块还没写完的内存。

修复是在**框架和后端层**完成的，复用既有 Runtime 能力，**没有改动底层 Runtime**：我在 CPU Padding 阶段就把产生的 Padded Tensor 纳入设备异步任务的统一标记与等待管理，让下游同步完整覆盖“CPU 准备 → 拷贝提交 → 设备完成”全链条。

## 4. 干净回归与收尾（约 25 秒）

验证阶段我特别守住一条铁律：**必须先撤掉临时阻塞开关和所有额外诊断等待，完全恢复当初触发异常的异步配置**，否则就是在测“被观察者效应掩盖后的假绿灯”。在恢复后的配置下，我把现场收集的 **168 条请求连续重放 5 轮，共 840 次执行**，没有再出现 Think 标签不闭合、乱码、空回复或重复循环。

当然我也清楚它的边界：这是同一批请求集的 5 轮重复重放，不能外推成所有输入和并发绝对零故障。这次经历让我体会特别深——对异步系统，只靠常规单次功能测试抓不住竞态，必须有定向同步测试、现场请求集重放、无侵入诊断和专门的压力回归。

## 5. 面试控场小贴士

- **90 秒极简版**：压缩第 2 节为“先遇 Tensor Dump 观察者效应 → 改用分路径 Blocking/Async 开关隔离出 H2D 并先给客户止血”，把时间留给第 3 节四阶段依赖图和第 4 节“撤掉诊断等待 + 168×5 干净回归”。
- **绝不踩的两个坑**：① 别把 **异步 D2H** 混进来讲成同一个 Bug；② 别脱口而出“故障率从 X% 降到 0%”——修复前同条件异常次数未固化，直接诚实说明即可。

---

# 二、核心技术追问 Q&A

## Q1：为什么 `vLLM V1` 升级后异步 H2D 更容易暴露这类问题？

- 异步 H2D 并非 V1 首次引入，但 V1 引入 **Persistent Batch** 后，在输入准备阶段更系统地复用和提前提交元数据（如 Block Table 等），尽量让 H2D 与 CPU 准备/调度重叠。
- 一旦重叠度拉高，后端在 **pinned Host memory、CPU staging、异步 DMA 提交顺序、Stream Ordering 与缓冲区生命周期** 上任何一处隐含假设不成立，竞态窗口就会从“几乎撞不到”变成“客户现场低概率必现”。

## Q2：为什么说“加了 Stream 同步 / Event Wait”还不够？根因到底卡在哪？

- 常见误区是以为异步竞态只发生在**设备内部两个 Stream 之间**。但在这条路径里，生产者横跨 **Host 后台线程** 和 **设备 Stream**：
  - `T1`：后台线程在 CPU 上完成 Tensor Padding（写 Staging Tensor）
  - `T2`：Host 线程向设备 Stream 提交异步 H2D 任务
  - `T3`：设备 DMA 完成写入目标设备内存
  - `T4`：下游计算算子消费该设备内存
- 如果消费者在 `T2` **之前**就去等设备 Stream，队列里根本还没出现这条 H2D 任务，Stream wait 会“以为没事可等”而直接返回，导致 `T4` 抢跑在 `T1/T2/T3` 之前。
- 所以同步锚点必须**在任务真正提交之前（CPU Padding 产生 Padded Tensor 时）就建立异步标记**，把未提交的 Host 准备阶段也纳入消费者的等待对象。

## Q3：早期把 Sampling Metadata 改为阻塞后问题少了一部分，为什么不能算解决？

- 早期将 Sampling Metadata 单独改为阻塞拷贝后，**采样参数越界及相关 Hang 消失了**，但 Think 标签不闭合、乱码、空回复等其他输出异常仍然存在。
- 这说明“现象减少”不等于“根因唯一”——排查复杂异步问题必须**把每类现象单独分类追踪**，不能修掉一个 Hang 就宣布全案关闭。

## Q4：除了 Tensor Dump 和 Blocking 开关，当时还梳理/用了哪些诊断手段？

- **严格分层开关**：按输入、Sampling、Attention、KV Cache 和输出划分 Blocking/Async 控制，保证每次只动一个变量。
- **防御性检查与双回读 / Hash**：结合 H2D/D2D 屏障、数据 Hash 与双回读分析 CPU Staging、设备写入可见性与消费时机。
- **Copy / Consumer Trace 与 Storage–Stream 关联**：追踪同一块 Storage 被哪个 Stream 写、哪个 Stream 读。
- **抽离微型压力测试与 Canary**：把 Copy、Reformat、Writer 单独抽出来做压力测试和哨兵值检测，区分“专用 Kernel 错”、“目标 Storage 被后续覆盖”和“Runtime Completion 缺口”等假设。
- **诚实边界提醒**：面试时说明这些是当时使用的诊断方法论与候选假设框架；因原始 Trace 未保留，**不编造某条具体 Trace 的时间戳或逐项排除数值**。

## Q5：怎么证明关闭异步 H2D 只是“相关/缩小范围”，而不是盲猜根因？

- 把异步 H2D 改成阻塞会同时带来两个效应：① 真正补上了 H2D 同步依赖；② **额外拉长了 CPU 侧执行时间**，可能“顺便”掩盖了别的异步路径（例如其他并发拷贝或内存释放）的竞态窗口！
- 因此“Blocking 后不复现”只能支撑两件事：**① 缩小排查范围到 H2D 相关时序；② 作为客户临时规避方案**。最终确认根因仍靠沿着 `CPU Padding → 提交 → 完成 → 消费` 的代码与依赖时序审计，以及补齐精确依赖后撤掉 Blocking 仍稳定通过。

## Q6：这项工作和你的异步 D2H 项目是什么关系？

- **完全独立的两个项目**，只是都体现“异步执行与缓冲区生命周期”能力：
  - **异步 H2D（本项目）**：`2026-05` 起，**历史正确性 Bug 修复**（漏等 CPU Padding 与 H2D 提交），产物是框架/后端依赖修复与 `168 × 5` 现场请求回归。
  - **异步 D2H**：`2026-10`–`11`，**PyTorch 后端新能力实现**（512B padded pinned 输出 + 接入算子团队布局转换 + `recordStream`/host event 保护 + 同步回退），产物是 A/B/C 契约回归与 Qwen3-32B TP4 端到端 A/B 实验。

---

# 三、核心数据口径与分工边界速查表（防踩坑）

## 1. 关键事实与边界对照

| 项 | 准确口径 | 禁止扩张的说法 |
| --- | --- | --- |
| **修复后回归规模** | 恢复原异步配置、撤掉临时阻塞与额外诊断等待后，**168 条现场请求 × 5 轮 = 840 次**未再复现原异常 | 不说“840 个独立场景”；不说“所有模型/并发/版本绝对零故障” |
| **修复前对比** | 阻塞 H2D 可使重放中的异常消失 | 修复前同条件异常次数未固化，**不编造故障率下降百分比**，不混用未核实的“125/30”等旧数字 |
| **精确版本与配置** | Qwen3-32B、`vLLM V1`、`PyTorch`、自研后端 | revision、异步等级开关名、采样/并发细节及首分叉原始日志待核，不现编 |
| **性能代价** | 未在当前档案记录修复前后吞吐对比 | 不编造“零性能损失”或“吞吐提升 X%” |

## 2. 个人职责 vs 协作边界

| 类别 | 具体事项 |
| --- | --- |
| **本人负责** | 现场请求集重放方案（固定采样参数）、异常分类与日志规范、首个分叉 Token 与中间 Tensor 排查、分路径 Blocking/Async 控制实验、客户临时规避方案、框架侧时序分析、**在框架/后端层补齐 Padded Tensor 的异步标记与等待**、现场 `168 × 5` 修复后回归 |
| **现场同事负责** | 收集客户环境中的异常请求和必要运行信息，提供离线重放输入 |
| **Runtime 范围** | 复用既有 Runtime 能力，**本次修复无需修改底层 Runtime** |

---

# 四、NVIDIA SDET（测开）视角高频追问 7 题

### SDET-Q1：遇到“加日志 / 加 Dump 就不复现”的 Heisenbug，你的标准排查 SOP 是什么？

1. **先保留原样复现基线**：不动生产/异步开关，把触发样本和环境指纹冻结下来，确认“不加诊断时确实能复现”。
2. **用低侵入手段替代重 Dump**：重 Tensor Dump 会触发同步 D2H 和磁盘 I/O，直接破坏竞态窗口。优先用**轻量环形日志、事件时间戳、异步哨兵/Canary、按路径的最小粒度开关**。
3. **控制变量二分隔离**：保持输入与随机性不变（`temperature=0`），按模块（输入 / Sampling / Attention / KV / 输出）逐一从 Async 切到 Blocking，先锁定嫌疑路径并产出 Workaround。
4. **验证修复时“剥光诊断代码”**：回归测试必须在**完全移除额外 Dump、同步等待和临时规避**的目标配置下跑多轮，防止测出“被诊断拖慢后的假稳定”。

### SDET-Q2：Workaround、最小修复和底层根因修复，在测试验收上怎么区分？

| 阶段 | 本案对应方案 | 验收目标 | 能否关闭 Bug 单？ |
| --- | --- | --- | --- |
| **临时规避（Workaround）** | 关闭异步 H2D（切为阻塞路径） | 快速验证客户现场异常消失、无新功能破坏，评估可接受的性能代价 | **不能**，挂跟踪单限制生效范围 |
| **根因修复（框架/后端层）** | 把 CPU Padding 产生的 Padded Tensor 纳入统一异步标记与等待 | **撤掉 Workaround** 后恢复原异步等级，重放现场集多轮零复现 + 不破坏同步回退与其他路径 | 可关闭该缺陷，转入长期回归 |
| **长期防线（CI 化）** | 定向同步单测 + 异步竞态压测 + 现场请求集重放 | 防止后续重构再次漏掉 Host 准备阶段的依赖标记 | 随版本持续运行 |

### SDET-Q3：针对异步 H2D 的时序根因，应该补充哪些专项测例？如何放进长期 CI？

- **两条前提**：不能只靠 PR 门禁跑 1 次常规功能测试（低概率竞态单次通过率很高，很容易漏网），也**绝对不能靠 `pytest --reruns 3` 掩盖失败**（偶发一次失败就该红灯告警）。
- **复盘本案可补充的 5 类专项测例**（覆盖“单测把竞态打成必现 → 生命周期与路径覆盖 → 并发抢占与数据竞争 → 端到端多轮重放”）：
  1. **延迟注入 / 主动放大竞态窗口单测（PR 门禁，核心）**：通过 Hook 或 `DEBUG` 开关，在后台 CPU Padding 线程提交 `H2D submit` 前注入可控延迟（例如 `sleep 50 ms`），或用 `Barrier / Event` 显式卡住提交动作；主线程同时调用消费者 `wait + read`。这样能把原本靠运气撞上的低概率竞态变成 **100% 确定性用例**——修复前必读到哨兵值或旧数据而失败，修复后消费者必须阻塞等到 CPU Padding 与 DMA 都完成才返回。
  2. **哨兵值（Sentinel）+ 源 Buffer 提前篡改 / 释放测试（PR / 单卡门禁）**：先将目标设备 Buffer 预填为固定哨兵值（如 `42` 或 `0xdeadbeef`）；在异步 H2D 提交后、完成前，立即在 Host 侧改写或释放原始输入 CPU Tensor。断言设备端消费者读到的是**逐位一致的提交前原始快照**——既不能读到哨兵值（提前消费），也不能读到篡改后的脏值或撕裂数据（Staging / 生命周期缺口）。
  3. **强制命中 Padding 分支的边界 Shape 矩阵 + 路径命中断言（PR / 单卡门禁）**：用 `@pytest.mark.parametrize` 覆盖非对齐 shape、奇数长度、单元素极小 Tensor、跨页大 Tensor（拉长 Padding 耗时）、多种 dtype 与非连续切片；**必须配套路径命中计数或日志断言**，确认用例真的走了“后台 CPU Padding + 异步 H2D”分支，而不是静默回退到同步拷贝导致假绿灯。
  4. **高频并发 + CPU 抢占压力测试 + `TSan`（合入后 / Nightly）**：多线程 / 多请求紧循环交叉执行 `CPU Padding + 异步 H2D + 下游计算`，同时叠加人为 CPU 争抢（如用 `stress-ng` 抢占 CPU 核，拖慢后台 Padding 线程、让消费者更容易抢跑）。断言全程零数据损坏、零死锁 / Hang（配超时强杀）。同时在 C++ 异步标记读写路径上开启 **TSan（ThreadSanitizer）**，直接抓数据竞争与 `memory_order` 缺陷。
  5. **端到端 Nightly 多轮现场请求集重放 + 属性断言 + 零容忍重试（Nightly GPU）**：开启生产最高异步等级、**不加任何额外同步等待或 Tensor Dump**，固定采样参数（`temperature=0`）对脱敏后的 168 条现场请求集连续重放多轮，配合轻量属性断言（空回复、未闭合 `<think>`、`\ufffd` 乱码、高 n-gram 重复循环，详见 `SDET-Q5`）。只要出现 **1 次**失败就立刻红灯告警并打包请求 ID、日志和环境快照，绝不做静默重试洗白。

### SDET-Q4：168 条现场请求连续重放 5 轮（840 次）就能确保修好了吗？如何保证？

- **直接结论**：**单靠“168 × 5 = 840 次零复现”本身，不能在数学上保证 100% 修好。** 我们判定这个已结项项目修复完成，靠的是**“根因机制闭环 + 干净重放无反例”两根支柱**；而要进一步提高保证级别、防止后续回归，靠的是 `SDET-Q3` 的 5 类专项测例。
  1. **根因机制闭环（为什么修对了）**：代码与时序审计确认 CPU Padding 阶段漏掉了异步任务跟踪；补齐后 `CPU Padding 完成 → H2D 提交 → 设备拷贝完成 → 下游消费` 这条 happens-before 依赖链在机制上闭合了。
  2. **干净重放实证无反例（排除假绿灯）**：先撤掉临时阻塞开关和所有额外诊断等待，完全恢复当初几乎必现异常的原异步配置；在该条件下 168 条现场请求连续跑 5 轮（840 次）零复现。
  3. **统计与覆盖边界（诚实不夸大）**：这 840 次是 **168 条相同请求重复 5 轮**，不是 840 个独立场景，主要检验同一批高危输入在时间交错下的稳定性；即便按独立伯努利试验粗算（Rule of Three：`3 / N`），840 次零失败对应的 95% 置信上限仍约为 `0.36%`，更罕见的竞态仍可能漏过。
- **口述避坑**：**不要单独说**“已经压到客户场景下难以观察的可容许范围内，所以算修好了”——缺少前面的“机制闭环”前提，听起来会像没修掉根因、只是把竞态概率降了点碰运气过关。
- **中文参考口述（约 45 秒）**：
  > “不能，单靠 168 条请求重放 5 轮本身，没法在数学上保证 100% 没问题。首先这 840 次是同一批请求的 5 轮重复，不是 840 个独立场景；就算按独立试验的 Rule of Three 粗算，95% 置信上限也还有大约 `0.36%`。
  >
  > 当时我们判定修复可以收尾，靠的是两件事合在一起：第一，**根因机制上已经闭环**——代码里明确查到了 CPU Padding 漏掉异步跟踪，补齐后 `Padding 完成 → H2D 提交 → 拷贝完成 → 消费` 的 happens-before 依赖链已经建起来了；第二，**实证上没有反例**——在撤掉临时阻塞和所有额外诊断等待、恢复当初几乎必现异常的原异步配置后，168 条现场请求连续 5 轮零复现，说明在客户高危场景下，异常已经从几乎必现降到未再观察到。
  >
  > 不过从现在回头看，只靠当时的端到端重放是不够的。要真正把保证级别拉高、防止后续改动把问题引回来，我会补针对时序根因的专项测例——最核心的是在后台 CPU Padding 线程做延迟注入或 `Barrier` 单测，把低概率竞态打成 100% 必现，再配合哨兵值与源 Buffer 提前篡改测试、强制命中 Padding 分支的 shape 矩阵，以及 Nightly 的 CPU 抢占压测和 `TSan`。”

### SDET-Q5：如何自动检测“Think 标签不闭合、空回复、乱码、重复循环”这类 LLM 输出异常？

在推理自动化测试框架的 Oracle 层，这类**属性断言（Property-Based Assertions）**非常廉价且高信号，适合挂在所有并发/压测任务后：
- **空回复检查**：非故意设 `max_tokens=0` 时，校验生成 token 数 `> 0` 且 strip 后非空。
- **结构标签配对**：推理模型若输出 `<think>`，且未触发 `finish_reason == "length"` 截断，必须存在成对闭合的 `</think>`。
- **乱码 / 非法字符率**：检测 Unicode 替换符 `\ufffd`、异常控制字符比例突增或 token logprob 含 `NaN / Inf`。
- **退化重复循环**：滑动窗口检测连续重复的 n-gram（或单字符如连续 `!` 占比超阈值）。

### SDET-Q6：如果二面面试官追问“能给我看看修复的具体代码行和修复前失败率吗”，怎么答？

- **直接诚实、不圆谎**：
  > “当时修复是在公司内部自研后端仓库完成的，原始 commit、具体内部接口名和修复前同条件的精确失败次数我没有带出、也没做独立归档。我可以很清楚地讲出排查方法、四阶段依赖链、为什么只改框架层不改 Runtime，以及我如何为这种问题设计放大竞态窗口的确定性单测。”

### SDET-Q7：你们用 168 条客户请求做离线重放，算严格意义上的“确定性重放”吗？

- **直接结论**：**不算全链路调度级的确定性重放**，更准确地说是**半确定性**的现场请求集重放——锁住了输入与采样，没有锁住并发调度时序。

| 层次 | 是否确定性 | 具体说明 |
| --- | --- | --- |
| **输入与采样层** | **是（确定性）** | 固定同一批 168 条客户现场请求，配合固定采样参数（如 `temperature=0` / 固定随机种子），排除输入变化和解码随机性 |
| **并发与时序调度层** | **否（非确定性）** | 后台 CPU Padding 线程耗时、OS 线程调度和设备 Stream 提交顺序都没有锁死；单条请求并不保证每次必现，只是整批 168 条在当时配置下几乎一定会撞出异常 |

- **推荐对外校准口径**（避免笼统自称“确定性重放” / `deterministic replay`）：
  - **中文**：`固定现场请求集（168 条）+ 确定性采样（temperature=0）的离线重放` / `现场请求集重放（固定采样参数）` / 简称 `请求重放`。
  - **英文**：`a field-request replay benchmark with deterministic decoding` / 简称 `field-request replay`。
- **中文参考口述（约 25 秒）**：
  > “严格来说不算全链路调度级的确定性重放。我们锁住的是**输入和采样层**——固定客户现场收集的 168 条请求、把采样参数设为确定性配置，排除解码随机性；但**并发和线程调度时序**本身是非确定性的，单条请求并不保证每次都挂，只是整批 168 条在当时的异步配置下几乎一定会触发问题。所以更准确的说法是‘带确定性采样的现场请求集重放’；如果要做真正确定性的时序验证，还得靠延迟注入或 `Barrier` 单测。”

---

# 五、英文面试口述与表达库（NVIDIA SDET 二面直用）

## 1. 完整项目英文口述（SDET 视角，约 75–85 秒，186 词）

> On **Qwen3-32B** with **vLLM V1**, we hit a low-probability accuracy bug after enabling high-level async H2D copy on our self-developed AI chip. Customer prompts occasionally produced unclosed think tags, garbled text, empty replies, or repetition loops.
>
> The trickiest part was the **observer effect**: when I added tensor dumps to inspect intermediate outputs, the timing shifted and the bug disappeared. So I built a field-request replay benchmark using collected customer prompts with deterministic decoding (temperature set to zero), and isolated each copy path with async-versus-blocking toggles. Switching async H2D to blocking made the failures vanish—which gave customers an immediate workaround and narrowed down the root cause.
>
> Tracing from the first diverging token revealed a two-stage dependency gap: a background CPU thread padded tensors before submitting async H2D, while the downstream wait only covered tasks already in the device stream. When a consumer waited early, it returned before CPU padding and copy submission even finished.
>
> I fixed the dependency tracking in the framework layer without touching the runtime, removed all temporary blocking and extra diagnostic waits, and replayed 168 field prompts for 5 rounds—840 runs total—with zero recurrence.

## 2. 三个高频英文深挖短答（40–50 秒/题）

### EN-Q1：Why wasn't a normal device stream sync enough here?
> Because the producer spanned both a background CPU thread and the device stream. The true chain was **CPU padding complete → H2D submit → device copy complete → consumer read**. The old wait only synced tasks already queued on the device stream. If the consumer waited before `H2D submit` happened, the queue looked empty and the wait returned early—so the consumer read stale or incomplete memory. We had to register the padded tensor into unified async tracking *during* CPU preparation.

### EN-Q2：How would you catch this kind of race condition permanently in CI?
> Never rely on blind retries—masking one flaky failure can hide a real data race. First, in PR unit tests, I'd inject a controlled delay or barrier during CPU padding to **widen the race window** so a missing dependency fails deterministically instead of intermittently, paired with sentinel values, early source-buffer mutation or free checks, and path-hit assertions across unaligned shapes. Second, under high concurrency, I'd add CPU-contention stress tests and C++ ThreadSanitizer on async flag paths. Third, in nightly GPU runs, I'd run multi-round field-request replay with deterministic decoding under full async mode and lightweight property assertions—checking empty replies, unclosed think tags, replacement characters, and repetition loops—and alert on any single-run anomaly.

### EN-Q3：Is 840 passing runs proof of zero bugs across all workloads?
> No, and I wouldn't overclaim it. Those 840 runs are 168 field prompts replayed 5 times—not 840 independent scenarios—so replay alone cannot prove zero bugs across all workloads. Our confidence to close the fix came from two pillars together: first, closing the happens-before dependency gap in code by tracking CPU padding before submission; second, zero recurrence across 5 clean rounds once all temporary blocking and extra diagnostic waits were removed under the original failing async config. For stronger long-term regression protection, I'd pair that replay with deterministic delay-injection unit tests, sentinel and buffer-lifetime checks, and CPU-contention stress tests.

## 3. 项目专属英文高频表达速查

| 中文概念 | 地道英文表达 |
| --- | --- |
| 偶现时序竞态 / 海森堡 Bug | intermittent race condition / Heisenbug |
| 观察者效应（加日志后消失） | observer effect (tensor dumps shifted execution timing) |
| 固定现场请求集 + 确定性采样重放 | field-request replay benchmark with deterministic decoding |
| 首个分叉 Token | first diverging token (avoiding downstream KV cache error propagation) |
| 异步/阻塞分路径开关 | per-path async-versus-blocking control toggles |
| 客户侧临时规避方案 | temporary customer workaround (kept separate from root-cause fix) |
| CPU 后台 Staging / Padding | background CPU padding into a staging tensor |
| 先行发生依赖（机制闭环） | happens-before dependency closed in code |
| 等待提前返回（流上暂时为空） | wait returned prematurely while the device stream was still empty |
| 撤掉诊断等待后的干净回归 | clean regression after stripping out temporary blocking and diagnostic waits |
| 主动放大竞态窗口 | intentionally widen the race window (via fault/delay injection) |
| 属性断言（查乱码/空回/复读） | property-based output assertions (empty, unclosed tags, repetition loops) |
