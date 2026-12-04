# GLM-5.3-Flash 模型适配项目面试准备文档（NVIDIA SDET 二面版）

> **更新日期**：`2026-12-04`（同步 [GLM5-3-flash-project.md](../../自我准备/projects/GLM5-3-flash-project.md) 截至 `2026-12-03` 的最新进展）
> **配套文档**：[NVIDIA-SDET二面准备手册.md](../NVIDIA-SDET二面准备手册.md) ｜ [自我介绍-NVIDIA-SDET.md](../自我介绍-NVIDIA-SDET.md) ｜ [面试题参考回答.md](../面试题参考回答.md)
> **对外口径与脱敏原则**：
> - 对外统一称**“自研 AI 加速芯片”**、**“自研 vLLM 插件”**，不泄露内部代号、仓库名、设备节点、内部 issue 编号或 commit SHA（如需内部追溯，直接查[原项目档案](../../自我准备/projects/GLM5-3-flash-project.md)）。
> - 严格区分**三层状态**：① **原生产发布范围**（文本、TP=8、无 MTP/EP、`FULL_DECODE_ONLY`，已由云服务上线）；② **发布后优化主线**（`EP4 + MTP3 + prefix-cache + 1M 容量解耦 + Host 同步治理 + 三批算子优化`）；③ **试验/未落地分支**（`MegaKDA` 融合分支、远端 `fused decode` 实验路径）。
> - 严格区分**个人独立负责**与**算子 / 通信 / 云服务团队协作**边界。

---

## 本次相对旧稿的关键更新速览（2026-11-23 → 2026-12-03）

| 项目 | 旧稿口径（已过时） | 最新口径（截至 2026-12-03） |
| --- | --- | --- |
| **并行策略** | 仅讲 TP=8，把 EP 列为远期多机设想 | 原生产仍为 TP=8；优化线已实测 `TP8 / EP2 / EP4 / EP8` 与 `EPLB`，确认 **EP4** 为单机最优折中 |
| **MTP 规格** | `num_spec=1/2`（2 为候选） | 优化主线已切至 **`MTP=3`**（短 C1 吞吐约 `+38%`、TPOT 约 `-30%`）；MTP2 保留为早基线，MTP5 不用于高并发 |
| **整模基线** | 仅有原发布单请求 128/128 口径 | 新增 **`32×4K/512/C8`（EP4+MTP3）** 整模基线：冷跑 `5,992 ms / 70.3 ms / 96.9 tok/s`，缓存命中 `941 ms / 48.7 ms / 155.3 tok/s`（acceptance `54.0%`） |
| **容量口径** | 易误认为固定 171K 上限 | 确认 KV 池由 `max_num_seqs × max_model_len` 决定（171K 是 `max_num_seqs=64` 旧配置）；补入 32K/64K/128K prefix cache 实测 |
| **新增排障与优化** | 未涵盖 | 补入 **Host `aten::item` 88% 阻塞治理**、**MTP 混批 `HTTP 400 + 假 100% acceptance` 根因修复**、**三批算子多变量归因**、**MegaKDA 试验**、**远端 Fused Decode 边界**、**AIME26 CI 回归与“同 build 不可复现”二分** |
| **单位勘误** | 误写为 `542 KiB` / `786 KiB` | 修正为二进制准确值：**`530 KiB`（`542,720 B`，约 `0.518 MiB`）**与 **`768 KiB`（`786,432 B`，`0.75 MiB`）**，差值 `238 KiB` |
| **测开视角 & 英文** | 缺失 | 新增 **第四章：SDET 视角高频追问 8 题** + **第五章：英文完整口述、4 个高频短答与词表** |

---

# 一、完整项目口述稿（3～4 分钟标准版）

> 面 **NVIDIA AI Model SDET** 时，讲述重心放在**“异构模型的验证难度 → 如何用受控对照定位隐蔽 Bug → 如何用分层回归和统计口径守住质量底线”**，而不是单纯罗列写过的业务代码。

## 1. 项目背景与两阶段交付状态（约 35 秒）

面试官您好，我重点介绍一下我负责的 **GLM-5.3-Flash** 模型在自研 AI 加速芯片上的 vLLM 推理适配、排障与验证项目。

这是一个 321B 总参数、18B 激活参数的稀疏混合架构模型，采用 AWQ 4-bit 权重和 BF16 激活，部署在单机 8 卡自研芯片、`block_size=256` 的环境下。我作为 AI 框架开发工程师，独立负责它在既有 vLLM 硬件插件中的模型接入、缓存与状态管理、插件侧性能优化、疑难排障和发布验证，同时协同算子、后端和通信团队推进底层修复。

项目目前分两层状态：
- **原生产发布（TP=8、文本、无 MTP/EP）**已经由云服务团队正式上线：历史 OpenCompass 单轮 AIME26 评测拿到 `30/30`，与团队在 8 卡 H100 上跑出的准确率一致；单请求 128 输入 / 128 输出、开启 Decode Graph 和 replay cache 下，TPOT p50 为 `58.39 ms`，优于 `70 ms` 的验收目标。
- **发布后持续优化线**推进到了 **`EP4 + MTP3 + prefix-cache`**，最新 `32×4K/512/C8` 整模基线在缓存命中轮做到 TTFT `941 ms`、TPOT `48.7 ms`、`155.3 tok/s`（acceptance `54.0%`）；这部分仍在持续迭代验收，和原生产发布分开记账。

## 2. 相比传统 LLM 的适配与测试难点（约 40 秒）

相比纯 Transformer LLM，这个模型的复杂度和踩坑面大了一个量级：

- **架构高度异构，上游强依赖 CUDA 生态**：45 层按 `[3 层 KDA 线性注意力 + 1 层 512 维 NoPE 稀疏 MLA] × 11 + 1 层 KDA` 交替排列，叠加带 20 轮 Sinkhorn 的四路 mHC 残差、42 层 288 选 8 的 AWQ MoE，以及自带的第 45 层 MTP。上游依赖 Triton、TileLang 和 `torch.compile`，目标平台无法直接跑，必须先建可验证的 native 路径对齐语义，再逐项定义算子契约并验收融合算子。
- **混合状态缓存打破统一 KV Cache 假设**：同时存在 4 类异构缓存——11 层 full MLA、11 层 KPool index、11 层 KPool tail，以及 34 层 KDA 的 conv/recurrent 状态。单层 KDA 状态一页就要 `530 KiB`（`542,720 B`），远大于最初 `256 KiB` 的 MLA 页。上游 NVIDIA 路径靠统一 backing buffer 加 `as_strided` 重叠 view 复用内存，而我们的 runner 逐层独立分配且要求连续访问，直接移植立刻 OOM 加性能雪崩。
- **隐蔽缺陷在常规单测和 HTTP 200 下根本藏不住**：大显存高地址才触发的寻址回绕、warmup 跨阶段污染、混批 strided 预读导致的假 `100%` acceptance，以及 prefix cache 引发的“同 build 输出不可复现”，都倒逼我们做了非常细的隔离验证。

## 3. 最具代表性的四个攻坚案例（约 1 分 50 秒，现场按面试官兴趣选讲 2～3 个）

### 案例一：混合缓存两次 OOM + “状态拆池”，同时解决容量与百倍 Host 退化

启动阶段连续遇到两次 OOM：第一次是上游把 34 层 KDA 合并成 1 个共享页组核算，而我们逐层独立分配，规划器把 `num_blocks` 高估约 `6.5×`；我拆成 34 个独立 `MambaSpec` 组按真实 `542,720 B` 逐层计费，并补了离线单测覆盖完整核算链。第二次是平台层仍把 KDA 页从 `530 KiB` 强行补齐到 `768 KiB`（`786,432 B`），34 层白白多占约 `5.95 GiB`；跳过无效混合对齐后，在 `0.85` 显存利用率下顺利拉起 `148,762 tokens`。

跑通后又发现短 prompt 单步 Host 耗时高达 `179 s`（prefill）和 `120 s`（decode），CPU 跑满但芯片几乎空闲。我用 `py-spy`、profiler 和隔离微基准对照，定位到 conv 和 recurrent 打包在同一字节页里形成非连续 view，后端退化为 Host 逐元素搬运。于是我设计了 `MambaStatePool`，按 `512 B` 对齐把两类状态拆成两个独立连续池、共享同一个 `block_id`，不改调度器生命周期语义。总字节数不变，但相同短 prompt 的 Host 单步耗时降到 `5.7 s / 2.6 s`，卷积单次调用从近 2 秒回到亚毫秒级。

### 案例二：定位并根治两个 HTTP 200 下的隐蔽 NaN

服务一度出现 `/health` 和推理请求都返回 `HTTP 200`、但输出全是感叹号的异常。逐层探针把首个 NaN 锁在 layer 0 的 KDA state gather，可在低显存地址单独压测 1 万次全过。我在真实服务进程里把输出 buffer 预填 `42`（sentinel 对照），发现 Kernel 执行了但输出仍是 `42`——根本没写到目标地址。接着做 HBM 占位阈值实验，跨过 `16 GiB` 必现。查设备侧头文件，确认地址换算用了 `unsigned long`，目标 ABI 下只有 32 位，乘以 32 换算 4 B word 地址时超过 `16 GiB` 就回绕丢高位。我给算子同事提供复现和定位后，对方把全链路改成 64 位，我再通过先占 `18 GiB` 的高地址回归完成验收。

修完后首个 NaN 从 layer 0 挪到了 layer 3，顺藤摸瓜挖出第二个独立根因：V1 启动 dummy warmup 时没有真实 block table，全 0 `slot_mapping` 把 NaN 写进了预留的 `NULL_BLOCK_ID`（block 0）；正式请求跑稀疏 MLA 时，无效 top-k 索引映射到 block 0，在 mask 前把 NaN 读进了 QK 计算。我在全部 warmup 结束后、服务 ready 前让所有 rank 再次清零 block 0 并同步设备，彻底根治 NaN。

### 案例三：流水线 / Host 同步治理与 Decode Graph 适配

拆池后 Device trace 仍显示每步约 `389.5 ms` 设备空洞。发布期我一边验收接入融合算子（在 mHC 验收时专门加了**调用计数断言**，防住“native 和 fused 双侧都回退但数值一致”的假通过），一边合并 metadata H2D、消除阻塞 D2H 和 view 物化，让 profiled decode 的 view 物化 `204 → 0`、Kernel 下发 `3,888 → 1,982`、设备空洞 `389.5 → 29.1 ms`；随后适配 `FULL_DECODE_ONLY`（35 张 graph，最大 capture 256），修掉 bucket padding 行数与 `query_start_loc` 尾部边界不一致的越界问题。

发布后优化线里，我又通过 Host profile 抓到一处典型同步瓶颈：prefill 窗口 `2,188.6 ms` 里有 `1,927.6 ms`（约 `88%`）卡在 `aten::item`——CPU 明明已经算过有效 checkpoint 行，34 层 KDA 又在设备端做布尔掩码过滤，动态 shape 强制每层回 host 排空队列。把过滤前移到 host 后，`aten::item` 阻塞从 `1,927.6 ms` 降到 `0.2 ms`，`nonzero` 从 `68` 降到 `0`。

### 案例四（SDET 强加分）：MTP 混批假 `100%` acceptance 修复 & AIME CI 回归二分

在 `EP4 + MTP3` 扩展线里遇到两个特别有测开价值的案例：
- **MTP 混批损坏**：当 decode 步同时混入 spec 行和另一请求的 chunk prefill 行时，服务报 `HTTP 400`、输出乱码，但 MTP acceptance 反而飙到 **`4.00 / 100%`**——这是输出损坏后的复读假象，绝不是草稿变准。根因是 split projection 返回 strided view，KDA recurrent-decode kernel 越界预读破坏了部分 head。我们先在插件加了临时 contiguous workaround 止血，等算子侧修完后**立刻回退 workaround** 恢复零拷贝，C2/C4/C8 全通过且 acceptance 稳定在 `54%–63%`。
- **AIME26 CI 回归与不可复现排查（进行中）**：近期 CI 报 AIME26 准确率下降，我建了本地 30 题复现脚本。端点 `19/30` vs `20/30`（`max_tokens=16384`，30 题标准误约 `9%`，±1 题属噪声，且 CI 是随机采样不能和本地 greedy 混算）。更关键的是，我定位出“同 build 输出不可复现”来自 **prefix cache 改变 prefill 切块与状态恢复路径**（开启时 `c1` 仅 `3/6` 一致，关闭后 `6/6` 完全一致）。关掉 prefix cache 后，好/坏 kernel 在确定性条件下 `12/12` 全部不同、最早第 2 个 token 就分叉，说明存在真实数值变化，即使现有 op 单测全过——目前正用这个确定性探针二分中间 9 个 commit。

## 4. 后续进展收尾（约 25 秒）

除此之外，发布后优化线还完成了 **EP4 专家并行选型**（对比 TP8/EP2/EP4/EP8 和 EPLB）、**异构 prefix-cache 原生 checkpoint 导出**、**1M 上下文 per-group 独立 BlockPool 解耦**（启动总 KV 从 `43+ GiB` 压到 `29.25 GiB`），以及三批算子优化和试验性 MegaKDA 融合评估（尚未合入 release）。

这就是项目整体脉络，您对哪一块更感兴趣——比如**两个隐蔽 NaN 排查、AIME 回归与不可复现二分、MTP 混批故障，还是混合缓存与 EP4 选型**——我可以展开细讲。

## 5. 面试控场小贴士

- **2 分钟压缩版**：保留第 1 节 + 案例二（两个 NaN）+ 案例四（MTP 混批或 AIME 不可复现二选一），案例一用两句话带过。
- **投 NVIDIA SDET 时优先抛的钩子**：**低地址 1 万次单测通过但 `>16 GiB` 必现**、**双侧回退导致假通过的调用计数断言**、**fake `100%` acceptance**、**prefix cache 导致同 build 不可复现与 30 题统计噪声**——每一条都是资深测开秒懂的硬核信号。

---

# 二、核心技术追问 Q&A（含 2026-12-03 最新增量）

## Q1：为什么原发布选 TP=8，后续优化线又切到了 EP4？（含 TP8/EP2/EP4/EP8 与 EPLB 实测）

**分两阶段回答（原生产决策 + 后续实测演进）：**

1. **原生产发布为什么选 TP=8**：
   - **显存排除纯 DP**：321B 参数即使 AWQ 4-bit + 混合缓存，单卡/2/4 卡放不下，必须切到 8 卡。
   - **低延迟排除 PP**：验收红线是单请求 TPOT `< 70 ms`；PP 串行接力拉高单请求延迟，且 `[KDA×3 + MLA]` 异构层容易气泡不均。
   - **低并发交付确定性**：单请求 decode 每次只激活 Top-8 专家，TP=8 把每个激活专家均匀切到 8 卡、吃满 8 卡 HBM 带宽，同时按 head 维干净切分 34 层 KDA 状态，依托成熟 AllReduce + `FULL_DECODE_ONLY` Graph 按期交付（TPOT p50 `58.39 ms`）。
2. **发布后优化线为什么选 EP4（MTP3 实测对比）**：
   后续我们把 288 个路由专家从 TP8 改做 EP 切分，在同一单机 8 卡上系统测了四种切法：

   | 配置 | 专家 / rank | intermediate 切片 | 实测表现 |
   | --- | ---: | ---: | --- |
   | **TP8（原生产）** | 288 | `1/8` | decode 稳定，但 prefill GEMM 较窄 |
   | **EP8（纯 EP）** | 36 | 全量 | prefill/短并发快，但 **2K C8 decode 反而 `-7.6%`** |
   | **EP4（当前推荐）** | **72** | **`1/2`** | **短 C16 `+11.4%`、C32 `+10.8%`，2K C8 冷 TTFT `-10.5%`（`7.69 → 6.88 s`），热吞吐 `+1.9%`** |
   | **EP2** | 144 | `1/4` | 比 EP4 低 `3–4%`，均衡收益没抵过 GEMM 变窄的算力损失 |

   - **EP4 胜出的机理**：EP 的主要收益在 prefill（每 rank 只算 `1/ep` 专家，GEMM 更饱满）。纯 EP8 在 decode 变慢，是因为逐层 allreduce 放大了 hot-expert **straggler 抖动**，且 BF16 partial 舍入粒度从 1 次变成 8 次；EP4 让同组两个 rank 持有同一组专家、只切 `1/2` intermediate，把 straggler 减半，是统计均衡与 GEMM 饱满度的最佳折中。
   - **为什么没上 EPLB（动态专家负载均衡）**：实测当前负载的专家偏斜属于**内容驱动的随机抖动**（Fano 约 `3.19`），逐层重排或初始化重排只带来 `+0.3~1.2pp`，只有持续偏斜 `max/mean > ~4` 才划算；而且当前 W4A16 kernel 也不支持冗余专家。

**延伸备忘**：TP=8 下 **KDA 状态不冗余**（按 head 切分，每卡 8 个 head），**只有 11 层 512 维稀疏 MLA 的 compressed KV 在各 rank 间冗余一份**。

## Q2：混合缓存整体是如何设计的？为什么不能直接沿用上游 NVIDIA 共享页方案？

上游 NVIDIA 路径申请统一 `int8` backing buffer，再用 `as_strided` 为不同 group 建重叠 view，依赖两个前提：
1. **逻辑所有权互斥**：同一个全局 `block_id` 同一时刻只属于一个 cache group。
2. **设备算子支持按 stride 高效寻址**。

目标平台当时两项都不满足：runner **逐层独立分配**，且后端算子描述符路径要求**紧凑、无 storage offset 的连续张量**，非连续 view 会触发严重的 Host 搬运退化。

**四步演进**：
1. **对齐分组与计费（修第一次 OOM）**：把 34 层 KDA 从合并的 1 组拆成 34 个独立 `MambaSpec` 组，按真实 `542,720 B`（`530 KiB`）逐层求和，修掉 `num_blocks` 高估约 `6.5×` 的问题。
2. **去除无效共享页 Padding（修第二次 OOM）**：跳过混合 block size 对齐，保持 `page_size_padded=None`，避免每页从 `530 KiB` 补到 `768 KiB`（`786,432 B`），省下 `34 × 771 × 238 KiB ≈ 5.95 GiB` 显存；修复后 `0.85` 利用率下启动报告 `148,762 tokens`。
3. **物理状态拆池（修百倍 Host 退化）**：用 `MambaStatePool` 按 `512 B` 对齐拆出 `conv_pool`（BF16 `[P, 3, 3072]`）和 `rec_pool`（FP32 `[P, 8, 128, 128]`）两个独立连续池，共享同一个 `block_id`；短 prompt Host 单步从 `179 s / 120 s` 降到 `5.7 s / 2.6 s`。
4. **Per-Group 独立 BlockPool 解耦（支撑 1M 上下文与 prefix-cache）**：sparse MLA、KPool index、KPool tail 和 34 层 KDA 各自拥有独立 `BlockPool`、独立 block 数和逐组 admission，1M 配置启动总 KV 从 `43+ GiB` 压到 `29.25 GiB`。

## Q3：`MambaStatePool` 容器具体需要实现哪些功能？

定位：继承自 Python `list` 的轻量容器类。既能承载同一层内不同 shape/dtype 的独立连续张量（支持解包），又方便框架用 `isinstance(cache, MambaStatePool)` 精准识别。

| 环节 | 核心功能 | 解决什么问题 |
| --- | --- | --- |
| **分配与对齐准入** | 读取 `get_state_shape()` / `get_state_dtype()`，校验各状态单 block 字节数是否满足 `512 B` 对齐（本模型 conv `36×512 B`、recurrent `1024×512 B`）；满足则拆池，否则回退打包页 | 零配置自动启用，向后兼容非对齐模型 |
| **模型侧绑定校验** | 扩展 `MambaBase.bind_kv_cache`：识别容器后跳过字节切片 view，校验各子张量 shape、dtype、block 数与 `is_contiguous()`，绑定为 tuple | 模型前向零感知，启动期拦截非连续张量 |
| **同步清零** | block 清零器遇到 `MambaStatePool` 时遍历池内每个子张量，对同一批 `block_ids` 同步清零 | 保证同一 `block_id` 在两池中生命周期严格一致 |
| **Runner 生命周期兼容** | cache 清理、日志统计等通用遍历路径兼容容器条目 | 防止默认条目必为 `torch.Tensor` 触发属性错误 |

## Q4：根据 `block_id` 取单个 block 怎么取？

- **Python / 调试 / 清零侧**：解包 `conv_pool, rec_pool = self.kv_cache`，沿第 0 维用同一 `block_id` `b` 索引 `conv_pool[b]`（BF16 `[3, 3072]`）和 `rec_pool[b]`（FP32 `[8, 128, 128]`），取出即连续零拷贝 view。
- **推理热路径**：绝不在 Python 逐块切片，也不依赖通用 `index_copy_`（拆池后它仍会扫描整个 `584 MiB` recurrent pool）。热路径直接把连续池基址和 batch 的 `state_indices`（MTP 下 `[B, next_n]`）交给**专用 state gather/scatter 与 KDA 融合算子**，在设备端用 **64 位偏移寻址**按页读写。

## Q5：`MambaStatePool` 的 `block_id` 和 MLA cache pool 是同一个吗？调度器如何分配？

**不是同一个。** 真正共用同一个 `block_id` 的，只有同一层 `MambaStatePool` 里的 `conv_pool` 和 `rec_pool`；同一请求在 MLA 组和 KDA 组各有独立 `block_table`。

- **原发布阶段（共享全局 BlockPool）**：各 group 指向同一个全局空闲队列（`1 .. num_blocks-1`，`0` 保留为 null block），按组顺序弹号，编号天然互斥。
- **后续 1M 解耦阶段（Per-Group 独立 BlockPool）**：每个 group 维护自己的 `BlockPool` 和独立编号空间（各池均独立保留 block `0` 作 null block），调度器先做 **per-group admission**，全部满足后再各自取号。

## Q6：调度器一共分了哪些 Group？

45 层主体模型共划分 **37 个 KV cache group**（4 类）：

| 类别 | Group 数 | 覆盖层数 | 合并方式 | 1M 解耦 block 数 | Prefix-Cache |
| --- | --- | --- | --- | --- | --- |
| full MLA 组 | 1 | 11 层 MLA 主 cache | `UniformTypeKVCacheSpecs` 合并 | `4,096` | 支持 |
| KPool index 组 | 1 | 11 层压缩 K cache | 同规格合并 | `4,096` | 支持 |
| KPool tail 组 | 1 | 11 层尾池 scratch | 同规格合并 | `2`（`max_num_seqs + 1`） | 不支持（每请求私有） |
| KDA 状态组 | 34 | 34 层 KDA（每层 1 组） | 逐层独立 `MambaSpec` | 每组 `896` | 支持（256-token checkpoint） |

## Q7：`MambaSpec` 组做了哪 5 项核心适配改动？

1. 拆为 **34 个独立 `MambaSpec` 组**，按真实 `542,720 B` 逐层求和计费（修第一次 OOM）。
2. 强制**关闭共享页 Padding**（`page_size_padded=None`，修第二次 OOM）。
3. 基于 Spec 规格做 **`512 B` 对齐自动拆池**，否则回退打包页。
4. **Prefix-Cache Checkpoint 与独立 BlockPool**（扩展）：`mamba_cache_mode=align`、`num_prefill_checkpoint_blocks=1`、`prefill_checkpoint_alignment=64`，原生 prefill 算子直接导出 checkpoint。
5. **MTP 多 token 状态规格**（扩展）：conv 滑窗扩为 `state_len = 3 + num_spec`，recurrent 接收 `[B, next_n]` 索引并按 accepted 数提交快照。

## Q8：MTP 原理是什么？为什么主线从 MTP2 切到 MTP3？有哪些代表排障？

- **原理**：不是独立草稿小模型，而是 checkpoint 自带的**第 45 层 Multi-Token Predictor**（含 MLA/KPool indexer、288-expert MoE、`enorm/hnorm/eh_proj`，BF16 权重约 `13.84 GiB`，复用主模型 embedding 与 `lm_head`）。必须保留 KPool indexer 语义，不能退化成纯 dense MLA。
- **执行链**：`target decode → proposer 左移重排 → 第 45 层 drafter 预测 num_spec 个草稿 token → scheduler 写 spec_token_ids → target 并行 verify (1 + num_spec) 行 → rejection sampler 决定 accepted 数`。
- **规格演进（最新口径）**：
  - 早期验证用 `num_spec=1/2`；**截至 `2026-12-03` 优化主线已切至 `MTP=3`**：冷 prefill 矩阵（cache off）下短 C1 吞吐 `38.6 vs 27.9 tok/s`（约 **`+38%`**）、TPOT `24.1 vs 34.4 ms`（约 **`-30%`**），短 C8 `126.4 vs 107.1 tok/s`。
  - `MTP=2` 保留为早期基线与 1M/C1 容量验证；`MTP=5` 在高并发下 acceptance 掉到约 `40%`，不作为服务配置。**注意：MTP 仍不在原生产交付范围内。**
- **四个代表性排障**：
  1. **Token 分叉（MoE FP32 累加顺序）**：固定 seed + greedy 逐层定位到 layer 11 及后续 MoE expert 分组与 FP32 reduction 顺序随 batch 变化；固定每 token expert 累加顺序 + 开启通信侧确定性 ordered allreduce 建立基线，eager `50/50`、graph `20/20` 通过。
  2. **`num_spec > 1` + Graph 报 `query_start_loc[0] != 0`**：capture 内临时 `qsl.clone()`，host check 立刻 D2H 读到未 materialize 的 graph pool 旧数据（kernel 内断言反而不触发）。改为 **per-graph-bucket 持久 buffer**，capture 内零 clone 复用，host check 改为 capture-safe。
  3. **异步 H2D + Graph 启动卡死与 `bad_vld_base`**：metadata H2D 提在独立 copy stream，graph capture 未建立可靠跨 stream 依赖（外部 event wait 也不生效）。改为 **caller-stream 方案**：H2D 仍走异步 DMA，但直接提交到 caller/capture stream 同流排队，既保异步又无需 host synchronize。
  4. **MTP 混批损坏（`HTTP 400` + 假 `100%` acceptance）**：见下方 **Q13**。

## Q9：为什么 Draft Forward 前要进行 Proposer 重排？

1. **算法语义（左移一位错位配对）**：第 45 层把位置 `i` 的 target hidden state（`h_i`）与位置 `i+1` 的确定 token embedding（`t_{i+1}`）融合预测 `t_{i+2}`。target 输入 `[a1, b1, b2]` 采样出 `b3` 后，送入 drafter 必须左移重排为 `[b1, b2, b3]`。
2. **运行时语义（剔除拒绝位）**：batch verify 后各请求 accepted 数不同，重排同步过滤被拒草稿位并拼入新 bonus token，防止第 45 层自身 MLA/KPool cache 被脏 token 污染。

## Q10：KPool 稀疏缓存事务怎么做的？为什么放 Graph 外？

- **为什么必须做事务**：KPool 每 4 个 token 压缩成 1 个 pooled key；verify 时新草稿会与旧 tail 混合触发 `append + compress`，覆盖旧 tail 并写出含脏草稿的 pooled key，没法像普通 KV cache 那样靠退 `seq_len` 恢复。
- **4 步统一事务（放 Graph Replay 之外，避免动态回滚破坏静态图）**：① verify 前 snapshot touched rows（tail + pooled index）→ ② target verify forward（走 graph replay）→ ③ rejection sampling → ④ graph 外 rollback 恢复快照，再仅用 accepted prefix 重放一次 `append + compress`。全拒 / 部分接受 / 全接受走同一套逻辑。

## Q11：KPool 用在哪里？Prefix-Cache 为什么会出现 `4K: 0 / 0 / 3584`？容量口径如何修正？

- **作用与位置**：用在 11 层稀疏 MLA 和第 45 层 MTP，每 4 个 token 池化为 1 个 pooled key 做轻量粗排 top-k，凑不满 4 个暂存私有 `tail cache`（`prefix_cacheable=False`）。
- **联合命中与 `0 / 0 / 3584` 时序**：effective hit length 取 `MLA / KPool index / KDA` 三者最小值，受限于 KDA `256-token` 边界，开 MTP 因 EAGLE block drop 再退 1 个 block（4096 → 3840 → **`3584` = 87.5% 结构上限**）。连续 3 次 4K 精确 prompt 出现 `0 / 0 / 3584`，是因为第 1 次写出 3840 和 4096，第 2 次在 shared-prefix junction 停在 3584 补写 KDA state，第 3 次才命中 3584——**不是命中率统计 Bug**。把 chunk 改小到 512 虽可第 2 次命中，但 16K/32K/64K 冷 TTFT 会暴涨到 `44.6 / 93.9 / 202.5 s`，不可取。
- **冷热输出翻转**：早期无原生 checkpoint 导出时，fallback 把 prefill 拆两段拼接，与热请求单段路径数值不等价，3584/4096 出现 greedy 翻转（no-MTP 也复现）。接入原生 KDA checkpoint 导出后移除 fallback 主路径。
- **最新容量口径修正（`2026-12-02`）**：KV 池大小由 **`max_num_seqs × max_model_len`** 决定，不是固定的“171K 硬上限”（171K 来自旧 `max_num_seqs=64` 配置）。例如 `8 × 131,072 = 1,048,576` tokens（约 `14 GiB`），`8 × 32,768 = 262,144` tokens（足够覆盖 `32×4K=128K` 工作集，第二遍命中约 `93.4%`）。但 32 个互异 128K 请求工作集达 `4.1M` tokens，不可能第二遍全命中；64K C8 仍受 `39.9 GiB > 29.8 GiB` 显存约束。

## Q12（新增）：Host 同步治理里，prefill 88% 的 `aten::item` 阻塞是怎么定位和消掉的？

- **现象**：Host profile 显示 prefill 窗口 `2,188.6 ms` 中有 `1,927.6 ms`（约 `88%`）耗在 `aten::item` 阻塞，正好对应 34 层 KDA 每层一次 `gt → index → nonzero → count_nonzero → item`。
- **根因**：不是设备算子慢！上游 checkpoint builder **已经在 CPU 上算过有效行**，但 `kda.py` 又在设备侧用 `dest_indices > 0` 做布尔掩码过滤；布尔索引产生动态 shape，必须回 host 取 count，导致每层排空一次执行队列。
- **三类优化与实测结果**：
  - **H1（KDA checkpoint 过滤前移）**：直接用 host block table 一次解析并上传 compact `valid_indices / dest_indices`，删掉每层两次布尔掩码 → `aten::item` 阻塞 **`1,927.6 → 0.2 ms`**，`nonzero` **`68 → 0`**，`copy_` 阻塞 `1,966.3 → 17.8 ms`。
  - **H2（KPool 推测快照去 D2H/H2D）**：复用 index tensor、host 侧生成 pool/tail rows（配 CPU 一致性校验开关）→ 每 step H2D **`22 → 2` 次**（C1 预计省约 `1 ms/step`）。
  - **GDN 元数据两项纯 Python 优化（已合入远端 release）**：① `lazy` 跳过——单请求 MTP decode 中约 **`81%`** 的 group-step 状态页窗口未移动，跳过 34 组 gather+copy（TPOT `31.38 → 31.03 ms`，`-0.35 ms/token`）；② 34 个 KDA group 共享同一 `num_accepted_tokens` buffer，每 step `34 → 1` 次 D2D copy（TPOT `30.95 → 30.16 ms`，`-0.80 ms/token`）。**注意**：两者来自不同基线不可直接相加，且本机工作区尚未拉取这两笔远端提交。

## Q13（新增）：MTP 混批为什么同时出现 `HTTP 400`、乱码和 `100%` acceptance？

- **触发条件**：一个 decode step 同时存在 **spec 行**和**非 spec 行**（另一请求在做 chunk prefill）。spec 行 hidden state 变成 NaN，返回 `HTTP 400 Out of range float values`、乱码，MTP acceptance 退化为 **`4.00 / 100%`**。
- **为什么 `100%` acceptance 反而是报警信号**：模型输出已经损坏成重复 token，draft 和 target 一起复读垃圾，于是“全中”。这说明**绝不能孤立看 acceptance 指标，必须联合看 HTTP 错误码、logprobs 和输出内容**。
- **根因**：`_rearr()` 对 split projection buffer 返回 strided view，底层 KDA `recurrent_decode` kernel 的 strided preload 路径读错 lane / 越界预读，部分 head 产生 NaN。
- **两步闭环**：① 插件先加临时 contiguous token-major workaround 止血（代价：每 2K-token prefill 多约 `0.4 GB` 拷贝）；② 算子团队修复 `N<=8` 越界预读后，**回退该 workaround** 恢复零拷贝路径。复测 C2/C4/C8、EP4+MTP3、`32×4K/512` 全部 0 失败，acceptance 稳定在 `54%–63%`。

## Q14（新增）：MegaKDA 试验与远端 Fused Decode 做到了什么？为什么没进 release？

- **MegaKDA（KDA conv + recurrent + epilogue 融成单 kernel，试验分支）**：
  - 生产形状 `H=8 / B=8 / T=4 / 6 宽 conv 池`下，op 级加速 **`2.19×–2.27×`**（`514.5 → 226.2 µs/call`），整模 `32×4K/512/C8` warm TPOT **`48.7 → 45.1–45.5 ms`（`-6.6%~-7.4%`）**，吞吐 **`+2.8%~+5.5%`**。
  - **关键踩坑**：最初整模只快 `1–3%`，因为 wrapper 里每层调用 `starts[0].item()` / `starts[-1].item()` 做偏移校验，**`34 × 2` 次 D2H 同步直接吃掉了 megakernel 收益**！改成仅在 debug 开关下校验后立刻回到 `6–7%`。
  - **暂不进 release 的原因**：① `B=8, T=1` 配 6 宽池仍有 conv 池差 `1.81` 的待确认项；② serving partial-accept ABI 与跨 4 个仓库分支的维护成本高。
- **远端 Fused Decode（将 target / 采样 / KPool / MTP drafting 融成一张固定图，实验路径）**：
  - 带 profiler 的 B1 对照周期为 `110.21 → 70.19 ms`，但**默认关闭**、仅覆盖 `TP4 / B1..4 / 纯 decode`（不支持 prefill/混批/async scheduling/EPLB/grammar/logprobs），且本地 release 未合入，**只能作为技术方向讨论，绝不写成已交付能力**。

## Q15（新增）：2026-12-03 的 AIME26 CI 精度回归是怎么排查的？为什么同 build 输出不可复现？

- **背景与口径陷阱**：CI 报 AIME26 准确率下降，但 CI 配置是 `eager + TP8 + 无 MTP/EP + max_out_len=21248 + 随机采样 (temp=1.0, top_p=0.95)`；本地建立 30 题可复现脚本（提取最后一个 `\boxed{}`）后，在 `EP4+MTP3 + greedy + C8 + max_tokens=16384` 下跑好/坏 kernel 端点：
  - 好点 **`19/30`**（13/30 触及 16384 截断）vs 坏点 **`20/30`**（好→坏 1 题，坏→好 2 题）。
  - 30 题样本的标准误约 **`9%`**，±1 题纯属统计噪声；且不能与历史 `30/30` 混算。
- **定位“同 build 输出不可复现”**：开启 prefix cache 时，同一 build `c1` 仅 `3/6` prompt 的 token 序列完全一致（logprob 漂移 `0.10–0.18`）；**关闭 `--enable-prefix-caching` 后，`c1` 连续 3 次 `6/6` 一致，`c1+c8` 两次 `6/6` 一致**。原因：跨请求 prefix cache 命中会改变 prefill 切块与状态恢复路径。
- **证实存在真实数值变化**：在 `关 prefix cache + eager + 无 MTP + TP8` 的确定性条件下，好/坏 kernel 的 `c1+c8` **`12/12` 全部不同**，最早在第 2 个 token 就分叉，logprob 漂移达 `0.32`（而坏点自身复测 `c1 6/6`、`c8 5/6` 一致）。**即使坏点上现有全部 op 单测都 PASS**，这个确定性探针依然抓到了真实数值变化，正在用来二分中间 9 个 commit，定位后再反向补 op 形状单测。

---

# 三、核心数据口径与分工边界速查表（防踩坑）

## 1. 原生产发布基线（2026-11-02 确认，已上线）

| 指标项 | 准确数字 | 测量口径与边界 |
| --- | --- | --- |
| **AIME26 历史评测** | `30 / 30` | OpenCompass、单轮、每题 1 次、`temperature=0`、LLM-as-judge 数学等价校验；与 8×H100 同模型准确率一致（不等同逐 token/logits 一致；**不与 12-03 CI 回归混算**） |
| **单请求 TPOT** | `58.39 ms/token`（p50） | 128 in / 128 out、Graph + replay cache 开启、0 预热、正式 3 次；优于 `70 ms` 目标 |
| **单请求 TTFT / 吞吐** | TTFT p50 `243.89 ms`；均值 `17.12 tok/s` | 同上配置；平均吞吐与 TPOT p50 不直接互相换算 |
| **状态拆池 Host 单步** | Prefill `179,434 → 5,703 ms`；Decode `119,962 → 2,579 ms` | 相同短 prompt 插桩 Host 耗时；卷积 `1,941 / 1,835 → 0.40 / 0.19 ms` |
| **Profiled Decode** | view 物化 `204 → 0`；下发 `3,888 → 1,982`；空洞 `389.5 → 29.1 ms` | 带 Profile 对照，消除 `223 ms/step` 阻塞 D2H；不与干净服务计时混算 |
| **AllReduce 偏斜** | `220.5 → 90.4 ms` | 尚未达到 `≤ 20 ms` 目标；计算通信重叠未进原发布 |
| **发布定向回归** | `161 passed, 10 subtests passed` | 另有定向高地址 gather/scatter 回归与 NaN 服务回归 |

## 2. 发布后优化线最新增量（截至 2026-12-03，未进原生产交付）

| 验证项 | 准确数字 | 测量口径与边界 |
| --- | --- | --- |
| **`32×4K/512/C8` 整模** | 冷 `5,992 ms / 70.3 ms / 96.9 tok/s`（acc `54.8%`）；热 **`941 ms / 48.7 ms / 155.3 tok/s`**（acc `54.0%`） | `EP4 + MTP3 + FULL_DECODE_ONLY`，`max_model_len=32768`（KV 池 `262,144` token），32/0 完成；相对 12-02 热吞吐 `+18.7%` 混入了多项算子改动 + MoE 路径回退，**不可归因给单一算子** |
| **EP4 vs TP8** | 短 C16 `+11.4%`、C32 `+10.8%`；2K C8 冷 TTFT `-10.5%` | `MTP3`、单次运行；纯 EP8 热吞吐 `-7.6%`；EP2 低 `3–4%` |
| **MTP3 vs no-MTP** | 短 C1 `38.6 vs 27.9 tok/s`（TPOT `24.1 vs 34.4 ms`）；短 C8 `126.4 vs 107.1 tok/s` | 冷 prefill 矩阵、cache off；收益主要在 decode |
| **Prefix-Cache × 长上下文** | `32K/64K/128K`（约 90% 命中）TTFT `3.18 / 7.31 / 19.96 s`（冷跑约 `7.7× / 7.6× / 7.0×`）；早先 1M 配置 32K `79.77 → 1.109 s` | 前者为 MTP3 单请求（冷 128K ≈ `140 s`）；后者为 MTP2 + 1M 解耦验证，两组不混算 |
| **1M 容量解耦启动** | 总 KV `29.25 GiB`，`1,048,576 tokens`，`1.00x` | `max_num_seqs=1`、`N=820`；**完整 1M 生成尚未跑** |
| **Host 同步治理** | `aten::item` 阻塞 `1,927.6 → 0.2 ms`；KPool H2D `22 → 2`/step；GDN 两笔提交 `-0.35` / `-0.80 ms/token` | GDN 两笔在远端 release、本机未拉取，且基线不同不相加 |
| **MegaKDA（试验分支）** | op 级 `2.19×–2.27×`；整模 warm TPOT `48.7 → 45.1–45.5 ms`（`-6.6%~-7.4%`） | **不在 release**；存在 `B=8, T=1` 差 `1.81` 与 ABI 成本 |
| **AIME26 12-03 回归** | 好点 `19/30` vs 坏点 `20/30`（`max_tokens=16384`，13 题截断）；确定性探针 `12/12` 不同 | 30 题 stderr 约 `9%`；**中间 9 个 commit 仍在二分中** |

## 3. 个人职责 vs 跨团队协作边界

| 类别 | 具体事项 |
| --- | --- |
| **本人独立负责** | 模型注册与权重映射（含 `111,346` key 静态审计）、native 路径与算子验收契约、混合缓存分组与去 Padding、`MambaStatePool` 拆池与绑定/清零、插件流水线与 Host H1/H2 同步治理、Decode Graph metadata/padding 修复、**warmup 后清零 null block 代码修复与验收**、发布定向回归（`161 passed`）、MTP / 原生 prefix-cache / 1M 解耦 / EP4 对比 / AIME 本地复现与二分脚本 |
| **本人定位与验收 + 算子团队改码** | KDA 高地址 `16 GiB` 回绕改为全链路 64 位；KPool 长上下文 select/top-k 并行优化；MTP 混批 `kda_recurrent_decode` 越界预读修复（修完后本人回退插件 workaround）；三批融合 Kernel 与 MegaKDA kernel 实现 |
| **其他团队负责** | 芯片 Runtime、驱动、集合通信库与编译器后端实现；云服务团队负责正式生产部署与历史 AIME26 `30/30` 反馈 |

---

# 四、NVIDIA SDET（测开）视角高频追问 8 题

> **为什么单独练这 8 题？** 框架岗面试官爱问“你怎么写代码实现”；NVIDIA SDET 面试官爱问**“你怎么证明没假通过、怎么设计回归防线、怎么区分噪声和真 Bug、怎么把排障方法沉淀进 CI”**。

### SDET-Q1：怎么验证一个新接入的大模型真的“跑对了”，而不是 HTTP 200 假通过？

**答法要点（用你的真实分层验证打样）**：
1. **加载期静态审计**：不等跑崩才查，先写 safetensors header/index 静态审计脚本扫全量权重 key（本模型 `111,346` 个 key，无 missing / unexpected / 重复目标，显式白名单跳过未启用的 `889` 个 MTP key）。
2. **防“双侧回退”假阳性**：验收 mHC 融合算子时，曾遇到 native 和 fused 两侧都静默回退到同一路径、数值比对居然 PASS。之后专门加了**真实调用计数断言**，确认融合路径真的被命中。
3. **哨兵值（Sentinel）+ 真实内存布局**：预填非零/NaN/42 的 sentinel 检查输出是否真被覆盖，并在接近生产的 HBM 高地址下测试。
4. **分层端到端门禁**：`temperature=0` 确定性输出/logits 对照（eager vs graph、cold vs hot、no-MTP vs MTP）→ 标准任务基准（如 OpenCompass AIME）→ 并发与长上下文稳定性。

### SDET-Q2：同一个 build 连续跑两次输出不一致，怎么判断是环境噪声还是真 Bug？

**答法要点（直接讲 `2026-12-03` 实案）**：
1. **先锁死所有可控变量**：关随机采样（`temperature=0`、固定 seed）、统一 batch/并发、固定通信顺序（ordered allreduce）和 MoE reduction 顺序。
2. **检查隐藏的状态依赖——尤其是 Prefix Cache**：我们在 `2026-12-03` 遇到同 build `c1` 只有 `3/6` prompt 一致（logprob 漂移 `0.10–0.18`）；**关闭 prefix cache 后立刻变成连续 3 次 `6/6` 一致**，因为跨请求缓存命中会改变 prefill 切块和 KDA 状态恢复路径。
3. **做“同 build 自检底噪” vs “跨 build 差异”对比**：确认自身可复现（`6/6`）后，再比好/坏 kernel（`12/12` 不同、第 2 个 token 就分叉、logprob 漂移 `0.32`），才能站得住脚地启动 commit 二分。

### SDET-Q3：CI 报 AIME 30 题准确率掉了，你怎么设计调查与回归方案？

**答法要点**：
1. **先核对评测配置是否可比**：CI 是 `temp=1.0 / top_p=0.95` 随机采样、`max_out_len=21248`、`TP8 eager`；不能拿本地 `greedy + EP4+MTP3 + 16384`（13/30 被截断）的数字直接相减。
2. **先算统计显著性，避免追着噪声跑**：30 题二项分布的标准误约 **`9%`**，`19/30` vs `20/30`（±1 题）完全在噪声带内；应看**逐题配对变化**（好→坏 vs 坏→好）以及多次重复采样，而不是单轮总分。
3. **用快而敏的确定性探针做 `git bisect`**：拿 30 题超长推理直接二分太慢太贵；改用“关 prefix cache + greedy + 固定 6–12 条 prompt 的 token/logprob 探针”，几分钟就能定位最早引入数值漂移的 commit，再对那个 commit 做针对性分析和完整评测。

### SDET-Q4：为什么所有单算子测试都 PASS，整模服务还是出 NaN 或数值漂移？怎么补强测试金字塔？

**答法要点（一口气举出 4 个真实反例，杀伤力极强）**：
1. **地址空间失真**：低地址跑 1 万次 KDA gather 全过，真实服务加载权重后 state 落在 `34.38 GiB`（超过 32 位 word 地址上限 `16 GiB`）才回绕 → **补强**：CI 里加 HBM 占位高地址单测（如先占 `18 GiB` 再测真实页几何）。
2. **跨阶段状态污染**：初始化清零单测通过，但 V1 dummy warmup 用全 0 `slot_mapping` 污染了 `block 0`，正式请求读无效 top-k 槽才炸 → **补强**：启动就绪探针前断言 `null block` 全零 + warmup 后端到端冒烟。
3. **输入布局失真**：单算子单测喂的是连续张量，真实服务混批时 `_rearr()` 喂进来的是 strided view，越界预读爆 NaN → **补强**：单测矩阵显式覆盖 **non-contiguous / strided / 混批（prefill+spec decode 同 step）**。
4. **形状与组合盲区**：`12-03` 坏 kernel 过了全部既有 op 单测，但整模第 2 个 token 就分叉 → **补强**：二分出根因 commit 后，把触发漂移的真实模型形状、dtype 和边界补进 op 回归集（Escaped Defect RCA 闭环）。

### SDET-Q5：MTP 验收时看到 `acceptance = 100% (4.00)` 是好事吗？怎么做防误判测试？

**答法要点**：
- **绝不是默认好事！** 我们实踩过两次假象：① 混批越界损坏时，模型陷入复读乱码，acceptance 反而飙到 **`100%`（4.00）**，同时伴随 `HTTP 400`；② 用 `prefix_repetition` 合成数据压测也能打出 `100%` acceptance，但这不能当真实吞吐基线（因为 `target_step ≈ TPOT × acceptance_length`，step 本身没变快）。
- **测试门禁设计**：给 acceptance 设**上下双阈值告警**（太低查 draft 退化，异常贴近 100% 强制查复读/退化），并与 `HTTP 状态码`、重复 n-gram 检测、`logprobs` 有限性检查（无 NaN/Inf）联合判定；同时把 **4K `0/0/3584` 预期时序**和 **3584/4096 cold/hot 一致性**写进 prefix-cache 自动化断言，防止误报或漏报。

### SDET-Q6：线上/测试线遇到阻塞 Bug 时，临时 Workaround 怎么管理？

**答法要点（结合 MTP 混批 `contiguous` workaround）**：
- **何时允许上 Workaround**：需要快速解除其他团队阻塞或保线上稳定时（如先把 strided q/k/v 转 contiguous，每 2K prefill 多 `0.4 GB` 拷贝）。
- **必须配套三条治理纪律**：① 记录明确的性能/显存税与关联根因单（Track Issue）；② 绝不把 Workaround 留在主干“顺便掩盖底层 Bug”；③ 底层算子修完后，**强制先撤掉 Workaround 再做全套回归验证**（C2/C4/C8 零失败 + acceptance 恢复 `54%–63%`），确认真根因已闭环。

### SDET-Q7：一次版本升级吞吐涨了 `+18.7%`，你作为 SDET 怎么写报告才严谨？

**答法要点（结合 `12-03` vs `12-02` 基线）**：
- `12-03` `32×4K/512/C8` 缓存命中吞吐确实从 `130.8` 涨到 `155.3 tok/s`（`+18.7%`），TPOT `57.7 → 48.7 ms`（`-15.6%`），但我会在报告里**显式标红变量混淆**：这次 release 同时合入了三项新算子优化**并移除了一项旧 MoE 改动**，其中单看索引算子只占 decode cycles 约 `1.5%`，绝不能把 `+18.7%` 记在单个 PR 头上。
- 此外还要把**精确版本指纹**打进报告——比如明确记录“本机插件 HEAD 落后远端 release 两个 GDN 提交，安装库与 git HEAD 不能混为一谈”，避免别人拿本地旧包复现不出报告数字。

### SDET-Q8：op 级 `2.2×` 的 MegaKDA 最初端到端只快 `1–3%`，对写测试代码有什么启发？

**答法要点**：
- 根因是 wrapper 里每层跑了两次 `.item()` 做边界校验，`34 × 2` 次 D2H 同步把 megakernel 省出来的微秒全吃光了；挪到 debug 开关后整模立刻恢复 `-6.6%~-7.4%` TPOT 收益。
- **对 SDET 的两条硬规则**：① **正确性重校验与性能发布路径解耦**（重检查/同步断言挂在 `DEBUG` 标志下在功能回归里开，性能门禁必须关掉）；② **绝不用带 profiler / debug dump / cycle 采集的计时去报生产吞吐**（比如远端 fused decode 的 `110.21 → 70.19 ms` 就是带 profiler 的 B1 数据，只能看相对方向，不能换算 SLA）。

---

# 五、英文面试口述与表达库（NVIDIA SDET 二面直用）

## 1. 完整项目英文口述（SDET 视角，约 85–95 秒，216 词）

> I led the vLLM inference adaptation and validation for **GLM-5.3-Flash** on an 8-card self-developed AI chip server. It's a 321B-total, 18B-active hybrid sparse model using AWQ 4-bit weights and BF16 activations—mixing 34 KDA linear-attention layers, 11 sparse MLA layers with KPool indexers, mHC residuals, and 288-expert MoE.
>
> We treat the project in two clear tracks. First, our **original text production release**—TP=8, decode graph only, no MTP or EP—was launched by the cloud team. It matched our 8-card H100 reference on a single-round AIME26 benchmark at 30 out of 30, and hit 58.39 ms p50 TPOT on a 128-in/128-out single request, beating our 70 ms target.
>
> Second, on the **post-release optimization track**, I extended it to **EP4, MTP=3, prefix caching, and 1M-context pool decoupling**, hitting 155.3 tokens/s and 48.7 ms TPOT on warm 32-by-4K concurrency-8 runs.
>
> From a quality-engineering perspective, the most valuable part was catching silent bugs that normal unit tests missed. Before launch, I isolated two independent NaN bugs behind HTTP 200 responses—a 32-bit address wraparound above 16 GiB HBM and warmup pollution in the reserved null block. Recently, I also closed a mixed-batch MTP corruption that looked like a fake 100% acceptance rate, and traced a non-reproducible CI accuracy alert down to prefix-cache path changes so we could bisect the real kernel diff cleanly.

## 2. 四个高频英文深挖短答（45–60 秒/题）

### EN-Q1：Tell me about the two NaN bugs behind HTTP 200.
> Both `/health` and inference returned HTTP 200, yet outputs were repeated exclamation marks. Layer-wise probes pointed to KDA state gather in layer 0, but standalone unit tests passed 10,000 times at low HBM addresses.
>
> Inside the real service, I filled the output buffer with a sentinel value of 42 and saw it stayed untouched even though the kernel executed. By pre-allocating dummy HBM buffers, I found it consistently broke above 16 GiB. Auditing the device header showed a 32-bit `unsigned long` wrapping around when converting 128-byte addresses into 4-byte word addresses. The operator team widened the full path to 64-bit, and I verified it with a high-address regression after reserving 18 GiB.
>
> Then the first NaN shifted to layer 3. We found dummy warmup used all-zero slot mappings and wrote NaN into the reserved `null block 0`, which sparse MLA read for invalid top-k slots before masking. I added an explicit block-0 zeroing plus device sync across all ranks right after warmup, and the NaN disappeared.

### EN-Q2：How did you debug the non-reproducible AIME CI accuracy regression?
> When CI flagged an AIME26 drop, I first checked config parity: CI used random sampling (`temp=1.0`, `top_p=0.95`), whereas my local baseline was greedy with 16K max tokens—giving 19/30 versus 20/30, with 13 truncated. On 30 questions, standard error is roughly 9%, so a one-question swing is just noise.
>
> More importantly, the same build wasn't reproducible: with prefix caching enabled, only 3 out of 6 prompts matched token-for-token because cache hits altered prefill chunking and state restoration. Turning prefix caching off restored 6 out of 6 repeatability across runs. Under that clean deterministic setup, the good and suspect kernels diverged on 12 out of 12 prompts—as early as token two—even though all existing op unit tests passed. That gave us a fast deterministic probe to bisect the nine intermediate commits.

### EN-Q3：Tell me about the MTP mixed-batch bug and fake 100% acceptance.
> Whenever a decode step mixed speculative rows with a chunked-prefill request, hidden states turned into NaN, returning HTTP 400 and garbled output—while MTP acceptance spiked to 100%. Of course, that didn't mean great draft quality; it meant the model was repeating corrupted tokens.
>
> The root cause was a strided view from split projections hitting an out-of-bounds preload bug in the KDA recurrent-decode kernel. We landed a temporary contiguous-copy workaround first to unblock testing, and once the operator team shipped the kernel fix, I reverted the workaround to restore zero-copy performance and verified zero failures across C2, C4, and C8 with normal 54–63% acceptance.

### EN-Q4：How did you handle hybrid cache OOM and choose EP4 over TP8/EP8?
> Unlike a uniform Transformer KV cache, this model mixes sparse MLA, KPool index, KPool tail, and 34 KDA state layers. Because our runner allocates per layer and needs contiguous tensors, I fixed two startup OOMs—splitting KDA into 34 independent spec groups and removing unused shared-page padding that wasted about 5.95 GiB—then split `conv` and `recurrent` states into separate contiguous pools sharing the same `block_id`, cutting short-prompt host step time from 179/120 seconds down to 5.7/2.6 seconds.
>
> For launch, we picked TP=8 to hit low single-request latency cleanly. Later, under MTP=3, we benchmarked TP8, EP2, EP4, and EP8: pure EP8 boosted prefill but regressed decode by 7.6% due to hot-expert stragglers, while **EP4** gave the best balance—cutting cold TTFT by ~10.5% and raising short C16/C32 throughput by ~11%.

## 3. 项目专属英文高频表达速查

| 中文概念 | 地道英文表达 |
| --- | --- |
| 混合异构缓存（线性状态 + 稀疏 KV） | hybrid heterogeneous cache (recurrent/conv state + sparse KV) |
| 逐层独立分配 vs 共享 backing buffer | per-layer allocation vs unified backing buffer with overlapping views |
| 状态拆池（保持 block_id 语义） | state-pool splitting (preserving shared `block_id` lifecycle) |
| 哨兵值校验 / 高地址占位回归 | sentinel value check / high-address reservation regression |
| 32 位地址换算回绕 | 32-bit address wraparound / integer overflow |
| 预热污染预留空块 | warmup pollution of the reserved null block (`block 0`) |
| 双侧静默回退导致假通过 | false positive from dual-side silent fallback (caught by call-count assertions) |
| 虚假 100% 接受率（复读损坏输出） | deceptive / fake 100% acceptance caused by corrupted token repetition |
| 临时规避与修复后回退 | temporary workaround, reverted once the root-cause kernel fix landed |
| 布尔掩码触发隐式 Host 同步 | dynamic-shape boolean masking triggering implicit D2H/host sync (`aten::item`) |
| 统计噪声与标准误 | statistical noise / standard error (~9% on a 30-item benchmark) |
| 跨请求前缀缓存改变数值路径 | cross-request prefix cache hits altering chunking and numerical paths |
| 多变量混淆（不能归因给单个提交） | confounded variables (cannot attribute the full gain to a single PR) |
| 专家并行中的热点拖尾节点 | hot-expert straggler jitter in pure EP8 |
