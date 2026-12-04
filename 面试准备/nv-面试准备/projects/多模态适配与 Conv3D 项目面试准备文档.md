# 多模态适配与 Conv3D 项目面试准备文档（NVIDIA SDET 二面版）

> **更新日期**：`2026-12-04`（依据 [multimodal-inference-project.md](../../自我准备/projects/multimodal-inference-project.md) 整理）
> **配套文档**：[NVIDIA-SDET二面准备手册.md](../NVIDIA-SDET二面准备手册.md) ｜ [自我介绍-NVIDIA-SDET.md](../自我介绍-NVIDIA-SDET.md) ｜ [W4 账本（单元四多模态与 M-RoPE）](../../../计划/八周冲刺进度/W4.md)
> **定位说明**：提醒邮件明确点名 **`LLM/Multimodal model knowledge`**。本项目既能证明你懂多模态推理（视觉分块、Conv3D patch embedding、M-RoPE、图片/视频动态输入），又能展现极强的 **OOM 定位、基线隔离（3B vs 32B / 图片 vs 视频）与诚实归因（联合方案不独占收益）**。
> **对外口径与脱敏原则**：
> - 对外统一称**“自研 AI 加速芯片”**（类 TPU 架构），末维硬件对齐粒度统一用变量 **`A`** 表示，**不披露具体对齐字节数、底层接口与内部仓库**。
> - **已确认模型范围**：`Qwen2.5-VL`（3B/7B/32B/72B）、`Qwen3-VL`（32B/30B-A3B）、`ERNIE 4.5-VL`；**不把旧稿的 `Qwen3-Omni` / 语音并入已确认范围**，也不声称每个型号做了同等回归。
> - **已废弃旧口径（绝不再说）**：❌ “Qwen3-VL 下降 40%”；❌ “Qwen2.5-VL 和 Qwen3-VL 的 Conv3D 权重形状相同”；❌ 用 3B 视频耗时冒充 32B 视频优化前基线。

---

## 核心事实速览（30 秒抓重点）

| 维度 | 已确认事实 | 必须守住的边界 |
| --- | --- | --- |
| **背景与时间** | `2025-04`–`2026-03`；交通业务客户对道路摄像头图像/视频分析需求 | 客户细节不展开 |
| **模型与框架** | `Qwen2.5-VL` / `Qwen3-VL` / `ERNIE 4.5-VL`；Conv3D 案例记录为 **`vLLM 0.9.3`** | 内部 fork commit 待核；不拿学习用新版 vLLM 替代 |
| **首次故障** | **`Qwen2.5-VL-32B` 视频输入 OOM**，调用栈指向 PyTorch `Conv3D` | 32B 视频优化前 OOM，**无优化前 TTFT 基线** |
| **关键 Shape** | Qwen2.5-VL 权重 `(1280, 3, 2, 14, 14)`；图片单例 `(2356, 3, 2, 14, 14)`、视频单例 `(14040, 3, 2, 14, 14)`（BF16） | Qwen3-VL 权重不同，公开配置为 **`(1152, 3, 2, 16, 16)`**；单例 Shape 不等于数据集全部样本 |
| **根因机制** | 设备 `view` 不分配内存；`Conv3D` 内部重排成 **channels-last `(N, T, H, W, C)`** 生成新存储，小通道 `C=3` 在海量空间位置逐个按 `A` 补齐，造成显存膨胀与无效 DMA | 输出 buffer 与算子工作区也可能占显存，不宣称已排除全部其他分配 |
| **个人与协作** | 本人负责复现、Shape 提取、显存 snapshot 分析、模型调用重构、初始化权重展平 `(out_c, K)` 与算子/模型验证；**专用 Conv3D Kernel 由算子同事实现** | **联合方案收益**，无消融实验，不能单独拆分模型侧与算子侧各自贡献 |
| **正确性验证** | ① 视频 Shape 单算子对标 CPU BF16 Conv3D，容差 **`rtol=0.1, atol=0.05`** 通过；② `Qwen2.5-VL-32B` 从 `vision-arena-bench-v0.1` 随机抽 **10 个图片测例**（`temp=0, seed=1234`），生成 Token 序列 **10/10 一致** | 容差通过 **≠ 逐位相等**；**没有做视频的模型级精度回归**！ |
| **性能结果** | **对外主口径（Qwen2.5-VL-32B 10 图片均值，单并发）**：平均 TTFT **分钟级 → 5 秒以内**；Profile 中 Conv3D cycle 占比 **约 `95%` → `0.03%`** | 3B 单个视频也从分钟级 → 5 秒以内，但与 32B 图片分开报告；精确原始秒数无留存 |

---

# 一、完整项目口述稿（2.5～3 分钟标准版）

## 1. 业务背景与适配范围（约 25 秒）

这个项目源于交通业务客户对道路摄像头图像和视频分析的需求——用多模态大模型替代过去为每个场景单独训练的小模型。在 `vLLM` 上，我先后参与并负责了 **Qwen2.5-VL、Qwen3-VL 和 ERNIE 4.5-VL** 在自研类 TPU 加速芯片上的框架适配、精度对齐和性能优化。

其中最有代表性的一个案例，是 **`Qwen2.5-VL-32B`** 上视觉编码器入口 **Conv3D（patch embedding）引发的 OOM 和分钟级 TTFT 问题**。

## 2. 问题发现与根因定位（约 50 秒）

项目首次跑 **32B 视频推理**时直接 **OOM**，调用栈指向 PyTorch `Conv3D`。按模型权重、KV Cache 和常规激活估算，显存原本不应该爆，所以我怀疑算子内部产生了预期外的大块临时存储。

我把视频输入 Shape 打印并抽成独立单例 `(14040, 3, 2, 14, 14)`，结合自研类 TPU 硬件**“新存储末维必须按固定粒度 `A` 补齐”**的约束检查内部路径，发现问题出在**重排后的小通道补齐膨胀**：

- 原始 Host 输入已经按每个视觉块展平成二维 **`(N, K)`**（其中 `K = C×T×H×W = 3×2×14×14 = 1,176`），H2D 只补齐二维末维。
- 进设备后，`view` 把它解释成 `(N, C, T, H, W)`——注意 **`view` 本身不分配大缓冲**。
- 真正炸显存的是 `Conv3D` 内部为了走 **channels-last**，新分配了一块 **`(N, T, H, W, C)`** 的物理存储。因为视觉输入通道 **`C = 3` 极小**，在 `N × T × H × W` 个空间位置上**每一个 3 通道切片都要单独按 `A` 补齐**！既把物理显存撑爆，又让 DMA 搬运大量无效填充字节。

为了验证假设，我在单例里把维度重排挪到 `Conv3D` 调用之前，用 PyTorch 显存 snapshot 分阶段观测，确认显存是在重排那一步骤然跃升的。

## 3. 联合解法与职责分工（约 35 秒）

定位清楚后，我和算子同事一起设计了二维直通接口（**模型侧和接口重构由我负责，专用 Conv3D 内部 Kernel 由算子同事实现**）：

- **输入侧**：模型保留二维 `(N, K)`，直接沿用原二维 H2D 路径，只把原始 `(C, T, H, W)` 作为维度元数据传下去。
- **权重侧**：在模型初始化阶段就把权重 `(1280, 3, 2, 14, 14)` 展平为 `(1280, K)`，使用与输入完全一致的零起始展平索引 `k = c×T×H×W + t×H×W + h×W + w`，保证每个卷积窗口内的元素配对不变。
- **结果**：输入和权重两侧都**彻底取消了 channels-last 的新存储生成**，专用算子直接返回 `(N, 1280)`。同类小通道问题也复用到 Qwen3-VL（其权重形状不同，是 `(1152, 3, 2, 16, 16)`，但 `C=3, T=2` 的补齐问题一致）。

## 4. 分层验证与结果边界（约 40 秒）

验证分两层，严格按范围报结论：

- **单算子层**：在 CPU 上用 `torch.randn` 生成同一份 BF16 输入和权重，视频 Shape `(14040, 3, 2, 14, 14)` 对标 CPU `Conv3D` 输出（仅 squeeze 末尾三个单例维 `(1,1,1)`），在测试套件容差 `rtol=0.1, atol=0.05` 下通过。
- **模型层（图片组）**：在 `Qwen2.5-VL-32B` 上从 `vision-arena-bench-v0.1` 随机抽 **10 个图片测例**，设 `temperature=0, seed=1234`，专用 Conv3D 路径与 CPU Conv3D 路径生成的 Token 序列 **10/10 完全一致**。单并发客户端平均 **TTFT 从分钟级降到 5 秒以内**，Profile 里 Conv3D 的 cycle 占比从 **约 `95%` 降到 `0.03%`**。

这里我也会明确守住三条边界：① 这是**布局重构 + 专用算子的联合收益**，没有单独消融拆分；② 32B 视频优化前 OOM，没有可比的优化前 TTFT（3B 单个视频也从分钟级降到 5 秒以内，但两者不混用）；③ **当时没有补做视频输入的模型级精度回归**。

## 5. 面试控场小贴士

- **为什么 NVIDIA 面试官会喜欢这个案例**：哪怕在 CUDA GPU 上（FP16/BF16 Tensor Core、动态分辨率视频 VLM），**layout 重排引发临时显存暴涨 + 视觉预处理成 TTFT 瓶颈 + 图片/视频测试基线分离**都是极其真实的日常问题。

---

# 二、核心技术追问 Q&A

## Q1：用公式算一下 channels-last 为什么会让物理显存暴涨？

设元素字节数 `s`（BF16 下 `s = 2`），硬件最内层对齐粒度为 `A`，单个内层段物理字节数为 `R(x) = ceil(x × s / A) × A`：
- **优化后二维展平 `(N, K)`**：输入物理容量 = `N × R(K)`，只需补齐 `N` 次（`K = 3×2×14×14 = 1,176`，BF16 有效 `2,352 B`）。
- **优化前 channels-last `(N, T, H, W, C)`**：输入物理容量 = `N × T × H × W × R(C)`，要补齐 **`N × 2 × 14 × 14 = 392N` 次**！而每次有效数据只有 `C × s = 6 B`！
- 只要 `A` 稍微大一点（比如典型类 TPU/向量硬件的数百字节对齐），`392 × R(3)` 会把每块 `2,352 B`（约 `2.3 KiB`）的有效数据膨胀几十倍，权重侧（把 `N` 换成 `out_channels`）同理。
- **边界声明**：这是**布局容量推导**，不能直接当成 allocator 实测峰值（还要考虑输出 buffer、workspace 和同时存活对象）。

## Q2：展平前后的 Conv3D 为什么数学上等价？有什么前提？

- 在 `Qwen2.5-VL` 里，patch embedding `Conv3D` 的 **`kernel_size == stride == (2, 14, 14)`、无 bias、无卷积边界 padding**——意味着每个卷积窗口**互不重叠**，每个 `(C, T, H, W)` 视觉块和权重 `(out_c, C, T, H, W)` 之间本质上就是一个**无重叠内积（等价于 GEMM `(N, K) @ (K, out_c)^T`）**！
- 只要输入和权重用**相同的零起始展平映射** `k = c×T×H×W + t×H×W + h×W + w`，内积求和项一一对应。
- **如果换成有重叠（`stride < kernel_size`）或带 padding 的通用 Conv3D**，就不能这么直接零拷贝展平，需要 `im2col` 或专用滑窗取数。

## Q3：`Qwen2.5-VL` 的多模态数据在 `vLLM` 里是怎么流转到语言模型的？`M-RoPE` 怎么工作？

> 注：该部分结合了你 W4 单元四对公开 `Qwen2.5-VL` 源码的系统理解，回答架构机制极稳。

1. **端到端主链**：
   - `Processor`：把图片/视频按动态分辨率切 patchify（视频按时间步采样/补齐），生成展平视觉特征输入和 `grid_thw`（时间/高/宽网格元数据），并在文本 token 序列中插入对应数量的视觉占位 token。
   - `Vision Encoder`：先过 **Conv3D patch embedding**，再走 Vision Attention / Merger 输出紧凑视觉 embedding。
   - `Embedding 合并`：在语言模型输入阶段，按占位 token 下标把视觉 embedding 写入文本 embedding 序列的对应位置。
   - `LLM Forward`：带位置编码进入 Transformer Decoder，走常规 prefill / decode 与 KV cache 管理。
2. **M-RoPE（多维旋转位置编码）**：
   - 普通 1D RoPE 只有一条递增位置轴；**M-RoPE 把 Q/K 的旋转维度拆成 `T（时间）/ H（高）/ W（宽）` 三轴**。
   - 文本 token 的三轴位置取相同递增序号（退化为普通 1D RoPE）；视觉 token 按其在 `grid_thw` 里的真实 `(t, h, w)` 坐标分别旋转，保留时空二维/三维相对位置关系。
   - **经典前缀变化变式**：如果同一张图前面多了 3 个文本 token，**10 个视觉特征向量本身可以复用（Vision Encoder 输出不变）**，但它们在合并序列里的**占位下标和 M-RoPE 起始坐标必须整体后移 3**！

## Q4：为什么 `Qwen2.5-VL` 和 `Qwen3-VL` 可以复用同一套优化思路，却不能共用同一个权重形状？

- 相同点：视觉入口都用 `Conv3D` 做无重叠 patch embedding，都是 **`in_channels=3`、时间步长 `2`**，都会撞上小通道末维补齐膨胀，因此优化路径一致。
- 不同点：公开配置中 `Qwen2.5-VL` 权重是 **`(1280, 3, 2, 14, 14)`**（`K = 1,176`），而 `Qwen3-VL` 是 **`(1152, 3, 2, 16, 16)`**（`K = 1,536`）——patch 从 `14×14` 变到 `16×16`，输出通道从 `1280` 变到 `1152`。测试用例绝不能把 shape 写死！

## Q5：除了 Conv3D，你还做过多模态的哪些工作？

- 打通 `Qwen2.5-VL`、`Qwen3-VL`、`ERNIE 4.5-VL` 的端到端框架适配（模型注册、配置解析、输入映射、设备算子支持）。
- 围绕 Vision Attention、Flash Paged Attention、GELU、Scatter、Index 等算子建真实模型形状单测与 CPU Fallback 对照。
- 参与多维 Col-major Matmul 接入及 Fused Rotary Embedding / 多模态 RoPE 接口重构（回答时说明具体细节归属，不扩展到未确认的 Omni/语音模型）。

---

# 三、核心数据口径与分工边界速查表

## 1. 三组性能对照（严格隔离，绝不混用）

| 对照组 | 样本与统计方式 | 准确结果 | 严格边界 |
| --- | --- | --- | --- |
| **32B 图片（对外主口径）** | `vision-arena-bench-v0.1` 10 个图片测例，单并发，每例 1 次，算术平均 | 平均 TTFT **分钟级 → 5 秒以内**；Conv3D cycle 占比 **约 `95%` → `0.03%`** | 精确秒数无留存；均值上界 ≠ 每条请求上界；单算子图片 Shape `(2356,...)` 不代表这 10 例输入 |
| **3B 视频** | 数据集外随手选取的 1 个视频，单样本单次 | TTFT **分钟级 → 5 秒以内** | 单样本，不能当平均或稳定性统计 |
| **32B 视频（首次故障）** | 初次触发 OOM 的视频 | **优化前 OOM，无 TTFT 基线** | **绝不用 3B 视频冒充基线**；无视频模型级精度回归 |

## 2. 正确性验证层级对照

| 验证层级 | 对象 | 参考路径与参数 | 结果与边界 |
| --- | --- | --- | --- |
| **单算子** | 视频 Shape `(14040, 3, 2, 14, 14)`，BF16 `torch.randn` | CPU BF16 `Conv3D`（squeeze 末尾 3 个 `1` 维），**`rtol=0.1, atol=0.05`** | 通过；新旧设备未直接互比；**非逐位相等** |
| **模型级（图片）** | `Qwen2.5-VL-32B`，10 个随机图片测例 | 模型走 CPU `Conv3D` 路径，`temperature=0, seed=1234` | 生成 Token **10/10 完全一致** |
| **模型级（视频）** | — | — | **未执行（如实说明！）** |

## 3. 个人职责 vs 协作边界

| 类别 | 具体事项 |
| --- | --- |
| **本人负责** | 问题复现、输入 Shape 提取、框架调用链与显存 snapshot 分析、模型侧 `(N, K)` 调用重构、初始化权重展平 `(out_c, K)`、算子与模型级验证 |
| **共同参与** | 与算子同事联合分析根因，约定二维输入/权重布局及算子接口元数据 |
| **算子同事负责** | 专用 Conv3D Kernel 内部计算、访存与片上 SRAM 实现（细节不掌握、不冒领） |

---

# 四、NVIDIA SDET（测开）视角高频追问 6 题

### SDET-Q1：如果让你给一个 VLM（多模态大模型）推理服务写完整测试计划，会覆盖哪些纯文本 LLM 没有的用例？

1. **输入格式与动态分辨率矩阵**：极小图、超宽/超高长条图（测试极端 aspect ratio 切块）、多图混排（单请求 1/4/16 张图）、损坏/截断/非 RGB（灰度、RGBA、CMYK）图片容错（应返回 4xx 而非炸 worker）。
2. **视频专属边界**：不同帧率/时长采样、奇数帧补齐到时间步 `T=2`、`grid_thw` 极大时的显存峰值与 **OOM 保护**（就像本案 32B 图片能跑但视频直接 OOM！）。
3. **图文混合与 Prefix Caching**：图在前 vs 图在后、**相同图片配不同前置文本**（验证视觉向量复用且占位下标 + M-RoPE 三轴坐标正确后移）、多轮对话反复引用同一图片。
4. **预处理与跨进程传输**：Base64 / URL / 本地路径超时与大小限制、Processor CPU 耗时成为吞吐瓶颈、图片解码内存泄漏。
5. **模型级质量基准**：除文本外增加 **MMMU / DocVQA / ChartQA / Video-MME** 等多模态基准，图片和视频**必须分别过精度门禁**。

### SDET-Q2：单算子测试用了 `rtol=0.1, atol=0.05`——作为 SDET，这个容差算不算太宽？你怎么看？

**非常尖锐的好问题，这样答最加分**：
- 坦白说，**`rtol=0.1, atol=0.05` 确实偏宽**——它只适合挡住严重的结构性错误（如索引映射错位、stride 读错、NaN/数量级错），对 BF16 下 `K = 1,176` 的长内积累加误差来说，不能只靠一个宽松的 `assert_close` 就宣告高精度对齐。
- **如果我今天来补强这套单算子门禁，会加四件事**：
  1. 用 **FP32 CPU 参考**（而不只是 BF16 CPU）分开量化“输入/权重 BF16 舍入”和“设备内部累加精度误差”。
  2. 记录**误差分布指标**（max abs error、p99 abs error、RMSE、**余弦相似度**），而不是只有一个 pass/fail 布尔值。
  3. 除 `torch.randn` 外，加入**真实归一化后的图像像素分布、极值、全零、稀疏、非对齐首维 `N`**（如 `N=1, 7, 14040`）。
  4. **固定随机种子**保证单测可复现，并补上新旧设备路径的直接对照。

### SDET-Q3：你没做视频的模型级精度回归，为什么敢只拿 10 张图片说通过？二面被挑战“覆盖不足”怎么接？

- **不辩解，直接承认缺口并讲清当时取舍 + 补齐方案**：
  - 当时已覆盖的是“视频 Shape 单算子数值对照 + 32B 10 张图片 `temp=0` 端到端 Token 一致 + 32B 视频 OOM 消除”，**我从不把这包装成“视频模型级精度已验证”**。
  - 为什么图片通过不能自动推出视频通过？因为视频额外经过了**帧采样、时间维 `T` 跨帧切块、`M-RoPE` 时间轴频率和更长视觉序列的 Attention/KV 路径**。
  - **补齐方案**：至少补一组固定种子的短视频/长视频抽样回归（对比 CPU 参考或 H100 CUDA 参考）+ 标准视频基准（如 Video-MME 子集）进入 Nightly。

### SDET-Q4：优化前 32B 视频直接 OOM，没有基线耗时，你的性能测试报告怎么写才不出错？

- **严禁拿 3B 视频或 32B 图片的数据去填 32B 视频的“优化前”格子！**
- 规范做法是把 **`OOM → 可运行`** 单独列为**能力/容量解锁结果（Availability / Memory Gate）**，并记录优化后的稳定 TTFT 和显存峰值；把可比的加速结论严格限定在**优化前后都能跑通的同模型同输入组**（如 `Qwen2.5-VL-32B` 10 图片均值：分钟级 → `< 5 s`）。

### SDET-Q5：如何把“隐性 Layout 重排导致显存暴涨”这类问题提前拦在 CI 里？

- **显存峰值回归门禁（Peak VRAM Regression Gate）**：对代表性图片/视频 Shape，在 CI 里用 `torch.cuda.max_memory_allocated()`（或对应设备 memory snapshot）记录单层/整模峰值显存，**一旦单 PR 导致峰值显存涨幅超过阈值（如 +5% 或触发 OOM）直接告警**。
- **静态/动态分配审计**：针对核心入口算子（如 Conv3D patch embedding），检查前向是否产生了预期外的大块临时 contiguous/transpose copy，防止无意改写 layout 引发隐性膨胀。

### SDET-Q6：如何区分“模型侧改布局”和“算子同事写新 Kernel”各自贡献了多少收益？

- 本案因为两者同时替换且没有保留消融实验，所以**严格报告为联合方案收益**，绝不拍脑袋五五分。
- 如果在规范的 SDET 性能评审里需要拆归因，可以做 **2×2 控制矩阵**（在显存允许的小 `N` 如 3B/图片下）：`旧布局 + 旧算子` → `仅去掉外部多余重排` → `新二维布局 + 通用 GEMM 等价路径` → `新二维布局 + 专用融合 Conv3D`，再同时看 `Device cycles` 和 `峰值显存` 两张表。

---

# 五、英文面试口述与表达库（NVIDIA SDET 二面直用）

## 1. 完整项目英文口述（SDET 视角，约 70–80 秒，177 词）

> I worked on adapting multimodal models—including **Qwen2.5-VL**, **Qwen3-VL**, and **ERNIE 4.5-VL**—on our self-developed TPU-like AI chip with `vLLM`.
>
> A representative issue was an **OOM** on **Qwen2.5-VL-32B** during our very first video inference run, pointing to the vision encoder's `Conv3D` patch embedding. Checking the memory path, the host input arrived flattened as 2D `(N, K)`, and a `view` reshaped it to `(N, C, T, H, W)` without allocating. However, `Conv3D` internally materialized a **channels-last** `(N, T, H, W, C)` buffer. Because our hardware aligns the innermost dimension to a fixed granularity, padding the tiny 3-channel axis at every spatial position blew up both memory and DMA traffic—confirmed by moving the reorder before `Conv3D` and capturing memory snapshots.
>
> Together with the operator team—who implemented the dedicated kernel—I kept inputs 2D `(N, K)`, pre-flattened weights at initialization with matching index order, and removed the channels-last allocation. On the **Qwen2.5-VL-32B 10-image set**, generated tokens matched the CPU `Conv3D` path **10 out of 10** (`temp=0`), average TTFT dropped from **minutes to under 5 seconds**, and `Conv3D` cycles fell from **~95% to 0.03%**.

## 2. 三个高频英文深挖短答（40–50 秒/题）

### EN-Q1：What was the difference between your image and video validation?
> I always keep those buckets strictly separate. For the original 32B video, it **OOM'd before the fix**, so there is no valid before-TTFT baseline—and I don't borrow the 3B single-video timing as a substitute. On accuracy, I verified the video shape `(14040, 3, 2, 14, 14)` at the single-op level against CPU BF16 `Conv3D` within tolerance (`rtol=0.1, atol=0.05`), and ran deterministic token-parity regression on **10 random images** on 32B (10/10 match). We did **not** run a video model-level accuracy regression, which I'd explicitly add using temporal/video benchmarks in a full CI gate.

### EN-Q2：Is `rtol=0.1, atol=0.05` strict enough for a single-op test?
> Honestly, it's quite loose—good for catching major layout bugs, wrong indexing, or NaNs, but not enough for tight precision gating. To harden it, I'd compare against an **FP32 CPU reference** to separate input quantization from accumulation error, log full error distributions like p99 error and cosine similarity instead of just a boolean pass, fix random seeds, and test realistic normalized pixel inputs plus odd boundary sizes of `N`.

### EN-Q3：How do you attribute the TTFT speedup between your layout change and the new kernel?
> Since both the 2D layout change and the dedicated kernel landed together without an ablation run, I report it honestly as a **joint solution gain** rather than splitting credit arbitrarily. To separate them cleanly in a benchmark suite, I'd run a small-`N` ablation comparing old channels-last, 2D layout with a generic GEMM equivalent (since kernel size equals stride with no padding), and 2D layout with the dedicated fused kernel.

## 3. 项目专属英文高频表达速查

| 中文概念 | 地道英文表达 |
| --- | --- |
| 视觉分块嵌入（无重叠卷积） | vision patch embedding (non-overlapping `Conv3D`, `kernel_size == stride`) |
| 通道末置布局导致小通道补齐膨胀 | channels-last layout causing severe small-channel padding inflation |
| 末维硬件对齐粒度 | innermost-dimension hardware alignment granularity |
| 显存快照分段定位 | staged memory snapshot inspection |
| 视图本身不分配新存储 | `view` reuses storage without allocating; materialization happens on reorder |
| 初始化阶段权重展平 | pre-flatten weights at initialization with matching index mapping |
| 联合方案收益（不做无依据拆分） | joint solution gain (no ablation to split layout vs kernel credit) |
| 容差通过 ≠ 逐位一致 | tolerance pass (`assert_close`), not bit-exact equality |
| 不跨模型替换基线 | keep 3B/32B and image/video baselines strictly isolated |
| 峰值显存回归门禁 | peak VRAM regression gate |
