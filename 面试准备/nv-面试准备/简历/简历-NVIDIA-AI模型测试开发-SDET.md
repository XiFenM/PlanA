# 姓名（待填写）

手机：待填写 ｜ 邮箱：待填写 ｜ 目标地点：上海

**求职方向：AI 模型测试开发工程师（Senior AI Model Test Developer, SDET｜JR2025044）**

## 个人概述

具备 3 年以上软件开发经验，2024 年起从事自研非 CUDA 加速芯片上的 PyTorch、vLLM 大模型及多模态推理适配。深度参与模型上线前的精度对齐、性能基准测试、稳定性回归与跨层疑难排障，擅长结合源码、Profile／Trace、确定性重放与受控 A/B 实验，定位模型、框架、算子与运行时之间的隐性缺陷，并推动自动化验证落地。

## 专业能力

- **测试验证与模型评测**：使用 `pytest` 编写单元测试、契约校验与定向回归套件；具备 `OpenCompass` 基准评测、`vllm bench serve` 性能压测（`TTFT / TPOT / ITL / 吞吐`）、确定性解码对照、logits／容差校验、内存生命周期压测及统计噪声判读经验。
- **大模型与多模态推理**：具备 `PyTorch`、`vLLM` 源码修改与后端调试经验；熟悉 `vLLM V1` 请求执行链、`Scheduler / Worker / ModelRunner` 分工、混合 KV cache、`Prefix Cache`、`MTP` 推测解码、`TP / EP` 并行、`AWQ` 量化及 `Qwen-VL` 多模态推理链路。
- **跨层排障与性能分析**：熟练使用 `py-spy`、PyTorch／vLLM Profiler、Trace、显存 Snapshot、哨兵值校验与隔离微基准，定位 OOM、NaN、Host 同步阻塞及低概率异步竞态（观察者效应隔离、临时规避与根因闭环）。
- **编程与系统环境**：熟练使用 `Python`、`Linux`、`Bash`、`Git`，具备 `C++` 框架／后端适配与调试经验；理解 `Tensor / Storage / stride`、异步 DMA、Stream／Event 依赖与缓冲区生命周期；熟悉 AI 辅助编程与验证工作流。

## 工作经历

### 中昊芯英／上海泰则｜AI 框架开发工程师

2024.06 — 至今

- 负责 `vLLM` 与 `PyTorch` 在自研 AI 加速芯片上的模型接入与后端适配，覆盖大语言模型及多模态模型，独立承担框架侧验收、回归用例补充与发布交付。
- 负责大模型推理的精度、性能与稳定性质量保障，建立静态权重审计、确定性请求重放、受控 A/B 对照与隔离微基准，排查并推动修复跨层缺陷。
- 负责 PyTorch 后端数据拷贝、内存布局与异步执行相关功能及契约验证，维护与算子库、Runtime 之间的调用与回退接口。
- 协同算子、通信、Runtime 与云服务团队推进问题复现、根因定位与回归验收；支持客户部署与第三方测评，沉淀压测与排障文档。

### 国药控股数字科技｜助理架构师

2023.04 — 2024.04（2023.04 — 2023.06 为实习）

- 参与数据质量监控相关功能与工具研发，支持数据质量检查、指标血缘追踪与异常定位。

## 代表项目

### GLM-5.3-Flash 模型推理适配、发布验收与持续优化

2026.09 — 至今

模型为 321B 总参数／18B 激活参数的异构稀疏架构（34 层 KDA 线性注意力 + 11 层稀疏 MLA／KPool + mHC 残差 + 288 选 8 AWQ MoE）。独立负责既有 vLLM 硬件插件内的模型接入、缓存管理、疑难排障、性能优化与发布验证。

- **原生产交付与全链路验收**：编写 safetensors 静态审计脚本核对 **111,346 个权重 key**（显式跳过未启用 MTP key），先建原生路径对齐语义，再逐项验收算子团队融合实现，并加入**调用计数断言**防范双侧静默回退导致的假通过。交付 **单机 8 卡 TP8、AWQ 4-bit／BF16** 文本版，由云服务团队生产上线；定向回归 **`161 passed`**，OpenCompass 单轮 AIME26（`temperature=0`，LLM-as-judge）获 **30/30**（与团队 8 卡 H100 参考一致），单请求 `128/128`（开 Graph 与 replay cache，0 预热 3 次平均）**TPOT p50 为 58.39 ms**（优于 70 ms 目标）。
- **混合缓存 OOM 与状态拆池**：按 KDA 逐层分配修正混合 KV 计费模型并跳过无效共享页 Padding，解决两次启动 OOM（省约 **5.95 GiB** 额外分配），补齐离线核算单测；用 `py-spy` 与隔离微基准定位非连续打包页触发的 Host 退化，设计 `MambaStatePool` 拆为连续池（共享 `block_id`），短 prompt 插桩 Host 单步 prefill／decode 由约 **179 s / 120 s 降至 5.7 s / 2.6 s**。完成 `FULL_DECODE_ONLY` Graph 序列边界与状态槽适配。
- **两个 HTTP 200 隐蔽 NaN 根治**：针对服务返回 200 但输出异常感叹号的问题，通过逐层探针、输出哨兵值（sentinel）校验与 HBM 高地址占位实验，定位 KDA 地址换算在 32 位目标 ABI 下超过 **16 GiB 回绕**（算子团队改 64 位后由本人完成高地址回归验收）；独立定位并修复 dummy warmup 污染预留空块 `block 0` 的问题（所有 rank warmup 后清零并同步）。
- **发布后优化与 CI 回归排查（未计入原生产交付）**：扩展打通第 45 层 **MTP=3**、原生 KDA checkpoint **Prefix Cache**、per-group 独立 `BlockPool`（1M 配置启动 KV 估算压至 **29.25 GiB**，`max_num_seqs=1`）及 **EP4** 专家并行对比；将 KDA checkpoint 布尔掩码过滤前移至 Host，消除 prefill `aten::item` 阻塞（**1,927.6 → 0.2 ms**）。定位并关闭 MTP 混批 `HTTP 400`／乱码／**虚假 100% acceptance** 故障（strided view 越界预读，临时规避后在算子修复落地时回退并多并发复验通过）；针对 CI AIME 波动搭建本地 30 题复现与确定性探针，区分采样与小样本噪声，定位 **prefix cache 引发的同 build 输出不可复现**，关闭后稳定复现 kernel 数值差异并推进 commit 二分。

### vLLM V1 异步 H2D 低概率精度异常修复

2026.05 起

- 针对 `Qwen3-32B` 启用高等级异步拷贝后客户现场低概率出现的 Think 标签不闭合、乱码、空回复和重复循环，建立异常分类、确定性请求重放与分路径 Blocking／Async 控制开关；识别重 Tensor Dump 导致的**观察者效应**，先以阻塞 H2D 为客户提供临时规避并锁定嫌疑路径。
- 从首个分叉 Token 与中间 Tensor 追踪，定位原等待仅覆盖已进入设备 Stream 的任务，未覆盖后台 CPU Padding 完成与 H2D 提交前置阶段；在框架／后端层补齐 Padded Tensor 的异步标记与等待（复用既有 Runtime，无需修改）。
- **恢复原异步配置并撤去临时阻塞与额外诊断等待**后，对 **168 条现场请求连续重放 5 轮（共 840 次）**未再观察到原异常（结论限定于该请求集与配置范围）。

### PyTorch 后端异步 D2H 能力实现与契约验证

2026.10 — 2026.11

- 针对 `.to("cpu", non_blocking=True)` 因非 pinned 或未 512 B 对齐被 runtime 强制同步的问题，负责 PyTorch C++ 侧异步 D2H 路径实现：分配 512 B 对齐的 pinned Host 输出（保留逻辑 shape／stride）、建立唯一持有等严格准入校验与同步回退、衔接算子团队的布局转换算子，并通过设备 `recordStream` 与 Host allocator event 保护双端缓冲区生命周期。
- 设计同构建 **A（同步回退）／B（异步）／C（旧策略）** 回归套件（同步路径显式跳过不适用断言）、**32 轮**设备与 Host 指针复用生命周期压测及跨 512 B／16K 分块阈值的边界微基准，识别单次 `event pending` 假阳性；在 `Qwen3-32B`（BF16、单机 **TP4**、async scheduling 开启）完成多并发 A/B 请求链路验证（0 失败），结合 Trace 确认等待线程迁移，并如实记录高并发正向与单并发回退的负载边界（另标记输出文本一致性为后续准出项）。

### 多模态模型适配与视觉 Conv3D 布局优化

2025.04 — 2026.03

- 负责 `Qwen2.5-VL`、`Qwen3-VL`、`ERNIE 4.5-VL` 在 `vLLM` 中的端到端适配、算子形状单测与精度回归；针对 `Qwen2.5-VL-32B` 首次视频推理 OOM，提取真实输入 shape 单例并用显存 snapshot 定位到 `Conv3D` 内部 channels-last 重排导致小通道（`C=3`）在海量空间位置重复补齐膨胀。
- 重构模型侧调用保留二维展平输入并在初始化阶段预展平权重，与算子团队约定元数据接口（专用 Kernel 由算子同事实现）；视频 shape 单算子在 CPU BF16 参考下通过容差检查（`rtol=0.1, atol=0.05`）；**Qwen2.5-VL-32B 的 10 个图片测例**（`temperature=0`）输出 Token 与 CPU 路径 **10/10 一致**，联合方案使单并发平均 TTFT 从分钟级降至 **5 秒以内**、Conv3D cycle 占比由约 **95% 降至 0.03%**（32B 视频原 OOM 无基线，未执行视频模型级精度回归）。

## 个人技术实践

- **GPU 算子与数值验证**：独立实现 Triton MatMul、Fused Softmax、LayerNorm（前向与两阶段反向）、FlashAttention 式 FP16 Attention 前向、Grouped／Persistent GEMM 及 MXFP4 Block-scaled MatMul 练习，完成多档边界与 GPU 数值验证。
- **系统与并发诊断**：实现 C++ CPU 多线程单槽并发缓冲区（含发布／消费／关闭与所有权复用），通过功能用例与 ASan 对照验证；完成 Linux ELF／动态库错载诊断（`readelf / nm / ldd / maps`）与启动脚本修复练习。

## 教育背景

- **复旦大学｜应用统计硕士，大数据学院**｜2021.09 — 2023.06
- **上海大学｜数学与应用数学学士，理学院**｜2017.09 — 2021.06
