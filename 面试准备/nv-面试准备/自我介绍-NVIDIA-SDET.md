# NVIDIA AI Model SDET 自我介绍（中英定稿）

> **适用岗位**：NVIDIA Shanghai — Senior AI Model Test Developer, SDET（`JR2025044`）
> **更新日期**：`2026-12-04`（本目录唯一自我介绍真源；原 [面试题参考回答.md](面试题参考回答.md) 中的 `#45` 已移除）
> **配套文档**：[NVIDIA-SDET二面准备手册.md](NVIDIA-SDET二面准备手册.md) ｜ [面试题参考回答.md](面试题参考回答.md)
> **口径约定**：
> - 中文统一称“一家自研 AI 芯片公司”，英文称 `an AI chip company`；中文姓名保留 `xxx` 占位符，使用前替换。
> - **不在开场提及早年数据质量监控平台经历**，避免把追问引向细节已淡忘的内容。
> - **H2D 与 D2H 严格分开**：H2D 是低概率精度 Bug 修复，D2H 是独立的 PyTorch 后端异步回传新能力实现。
> - 具体数字、内部实现和底层机制留在追问时展开，不靠加快语速全塞进开场。

---

## 选稿速查

| 场景 | 选用版本 | 目标时长 |
| --- | --- | --- |
| 常规二面开场（对方要求“先做个自我介绍”） | **版本 A：标准二面版** | 约 75–90 秒 |
| 对方已看过一面面评，明确说“简单介绍一下” | **版本 B：精简快开场** | 约 35–45 秒 |

---

## 版本 A：标准二面版（约 75–90 秒，默认）

### 中文版

> 您好，我叫 xxx，硕士毕业于复旦大学应用统计专业。目前在一家自研 AI 芯片公司做 AI 框架开发，主要围绕 PyTorch 和 vLLM 负责大模型推理适配和优化以及相关问题排查。
>
> 虽然岗位名称是框架开发，但我日常也有一部分精力其实放在**质量验证和复杂问题的排查**上：新模型或新特性接入后，需要守住精度、稳定性和性能三条线；遇到异常时，通过隔离用例、请求重放和 Profile 区分是模型、框架、算子还是运行时的问题，再跟算子、运行时和云服务团队协作推动修复和回归，有时也会直接支持客户交付和测评中的问题复现。
>
> 举两个最近的例子。一个是 **GLM-5.3-Flash** 在单机 8 卡上的 vLLM 适配与交付，我负责模型接入、混合缓存状态管理、Decode Graph 适配，以及融合算子验收和框架侧发布回归，文本版已经由云服务团队上线，后续我也继续负责了 prefix caching、长上下文和 MTP 的功能适配、算子接入与验证。另一个是 **异步 H2D 导致的低概率精度异常**。在这个问题中，添加日志会影响时序，我用收集到的现场请求集做固定采样重放，配合异步/阻塞对照开关，最终定位到 CPU 准备与拷贝任务的提交缺少等待依赖并在框架层修复，恢复异步后现场请求多轮重放没有再复现。
>
> 这次想转到 AI 测试开发，是因为我觉得 AI Agent 越来越强、写代码越来越快，真正的瓶颈已经变成“怎么判断系统真的可靠”。测试不只是跑测例和找 Bug，更是在给研发和 Agent 划定方向、反馈和安全边界；而且大模型推理测试需要懂模型、框架到底层硬件，我之前的框架开发和排障经验正好能用来搭更扎实的自动化验证体系。

### English Version

> Hi, I'm Yinjieshen. I got my master's degree in Applied Statistics from Fudan University. Right now, I work as an AI Framework Engineer at an AI chip company, working on PyTorch and vLLM inference adaptation, optimization, and debugging.
>
> Even though my title is framework engineer, I also spend part of my daily work on quality verification and complex debugging. For every new model or feature, I check accuracy, stability, and performance. When issues show up, I use isolated test cases, request replay, and profiling to find model, framework, operator, or runtime causes, then drive fixes and regressions with cross-functional teams.
>
> Let me share two quick examples. First, I adapted GLM-5.3-Flash on an 8-card server in vLLM—covering hybrid cache state management, decode graph adaptation, operator verification, and release regressions. Our cloud team launched the text version, and I later added prefix caching, long context, and MTP support in the framework, including operator integration and validation. Second, I fixed a low-probability async H2D accuracy bug. Since adding logs affected the timing, I built a field-request replay test with deterministic decoding and async-versus-blocking switches. That helped me find a missing wait on CPU preparation and copy submission, and fix it in the framework—with no recurrence across repeated replays.
>
> I'm moving toward AI Test Development because as AI agents write more code, the real bottleneck is knowing whether the system is reliable. Testing isn't just running test cases and catching bugs—it sets direction, feedback, and safety boundaries for both engineers and agents, and my inference background helps me build more systematic verification infrastructure.

---

## 版本 B：精简快开场（约 35–45 秒）

### 中文版

> 您好，我叫 xxx，目前在一家自研 AI 芯片公司做 PyTorch 和 vLLM 的框架适配。日常除了模型和后端接入，重点负责大模型推理的精度对齐、性能分析、偶发问题复现和发布回归。近期主要交付了 8 卡 GLM-5.3-Flash 的 vLLM 适配与验收，并排查修复过 vLLM V1 异步 H2D 的低概率竞态精度 Bug，也独立做过 PyTorch 异步 D2H 路径及契约验证。这次应聘 AI Model SDET，是希望把模型和框架的底层理解转成更系统化的测试基建与自动化验证能力。

### English Version

> Hi, I'm Yinjieshen. I'm currently an AI Framework Engineer at an AI chip company, working on PyTorch and vLLM adaptation. Beyond model bring-up, my daily focus is accuracy alignment, performance analysis, intermittent bug reproduction, and release regression for LLM inference. Recently, I delivered the 8-card GLM-5.3-Flash vLLM adaptation and validation, fixed a low-probability async H2D timing bug in vLLM V1, and separately built and tested an async D2H path in PyTorch. I'm applying for AI Model SDET to turn my full-stack inference and debugging experience into systematic test infrastructure and automation.

---

## 追问展开与口径速查（不在开场念完）

| 面试官追问点 | 可展开的已核实事实 | 必须守住的边界 |
| --- | --- | --- |
| **GLM-5.3-Flash 验证与结果** | **原发布（已上线）**：单机 8 卡 TP8、AWQ 4-bit / BF16；静态审计 `111,346` 个权重 key；修完混合 KV/KDA 两次 OOM（省约 `5.95 GiB`）；两个 NaN（`16 GiB` 回绕 + `block 0`）；发布回归 `161 passed`；历史 OpenCompass 单轮 AIME26 `30/30`（与 8×H100 参考一致），TPOT p50 `58.39 ms`。**优化线（至 `2026-12-03`）**：推进至 **`EP4 + MTP3`**（`32×4K/512/C8` 缓存命中 `155.3 tok/s / TPOT 48.7 ms`），关闭 MTP 混批假 `100%` acceptance 故障，AIME `12-03` 回归仍在二分（详查 [GLM 准备文档](<projects/GLM-5.3-Flash 模型适配项目面试准备文档.md>)） | 融合 Kernel 由算子团队实现，生产部署归云服务团队；`EP4 / MTP3` / prefix caching / 长上下文均未进入原生产交付；`MegaKDA` 与远端 `fused decode` 为未落地试验分支 |
| **异步 H2D 根因与回归** | Qwen3-32B 出现低概率乱码、空回复、Think 标签不闭合；加 Tensor Dump 后因观察者效应消失；依赖链 `CPU Padding → H2D 提交 → 设备完成 → 消费` 缺前两段等待；框架/后端层补齐（Runtime 未改）；撤掉临时阻塞后 **168 条现场请求 × 5 轮 = 840 次**未复现 | 840 次是同一请求集重复重放，不代表所有输入或并发零故障；与异步 D2H 分开表述 |
| **异步 D2H 做了什么** | PyTorch 后端独立新能力：对齐 pinned Host 输出、设备/Host 生命周期保护、同步回退；A/B 生命周期压测各 32 轮通过；Qwen3-32B BF16 TP4 端到端实验并发 8 吞吐 `196.69 → 202.60 tokens/s`（约 `+3.0%`），单并发 `26.71 → 24.53`（约 `−8.2%`） | 正负结果一起保留；请求成功不等于 A/B 输出内容一致；layout Kernel 由算子团队实现 |
| **为什么从开发转测开** | 顺接英文 [#46](面试题参考回答.md) 思路：AI 时代写代码变快，验证可靠性才是瓶颈；测试为 Agent 划边界；大模型测试需要全栈理解，开发背景是优势 | 不吐槽前公司或团队，聚焦想把质量与测试基建当核心工程来做 |
| **如果对方看简历问到早年经历** | 简短诚实说明当时参与过数据质量监控工具相关工作，时间较早、近年精力已完全聚焦在 AI 推理框架与模型验证上，顺势把话题拉回近两年项目 | 不硬编已淡忘的模块细节、规模或数字 |

## 取材依据

- [能力与经历总表.md](../自我准备/能力与经历总表.md)
- [GLM5-3-flash-project.md](../自我准备/projects/GLM5-3-flash-project.md)
- [vLLM-V1-async-H2D-project.md](../自我准备/projects/vLLM-V1-async-H2D-project.md)
- [async-d2h-project.md](../自我准备/projects/async-d2h-project.md)
