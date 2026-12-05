# NVIDIA Senior AI Model Test Developer (SDET) 二面准备手册

> **目标岗位**：NVIDIA Shanghai — Senior AI Model Test Developer, SDET（Job ID: `JR2025044`，SW Test Development Team for AI Inference Projects）
> **当前阶段**：已通过一面，冲刺二面（**二面日期：`2026-12-10`（周四）**｜创建日期：`2026-12-03`｜更新日期：`2026-12-04`）
> **配套材料**：中英自我介绍定稿见 [自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md)；四大项目独立准备文档见 [`projects/`](projects/)（[GLM-5.3-Flash](<projects/GLM-5.3-Flash 模型适配项目面试准备文档.md>) · [异步 H2D](<projects/vLLM V1 异步 H2D 精度修复项目面试准备文档.md>) · [异步 D2H](<projects/PyTorch 后端异步 D2H 项目面试准备文档.md>) · [多模态 Conv3D](<projects/多模态适配与 Conv3D 项目面试准备文档.md>)）；基础高频题、手撕 1–5 与英文 Behavioral 底稿（`#46–#50`）见 [面试题参考回答.md](面试题参考回答.md)；深度反问清单见 [反问.md](反问.md)。本手册不重复抄基础题，专攻**一面暴露的短板（云端自循环 Agent 工程）**、**二面高概率深挖的系统设计与实战排障**，以及**把你已有的框架开发经验精准翻译成 NVIDIA SDET 语言**。

---

## 可执行复习节奏与考前自检门

### 二面倒计时复习排程（`2026-12-04` 周五 ～ `2026-12-10` 周四）

> **总预算**：约 **19–22 小时**（6 个复习窗口 + 考前热身）。
> **执行铁律**：① **周末啃硬骨头，工作日练表达与 Mock**（把 Agent、四大项目、K8s/CI 架构、手撕代码在 `12-06` 周日晚前全部打穿）；② **80% 输出、20% 阅读**（用画图、脱稿计时、空白编辑器跑通代码验真）。

#### 总览日历

| 日期 | 星期 | 建议投入 | 当日核心目标 | 必过交付物（Done 标准） | 状态 |
| --- | --- | --- | --- | --- | --- |
| `2026-12-04` | 周五 | 2–2.5h | 定盘 + 自我介绍 + **异步 H2D** | 中英自我介绍 A/B 脱稿计时过关；H2D 2 分钟脱稿不混 D2H | `⬜` |
| `2026-12-05` | 周六 | 5.5–6h | **云端自循环 Agent** + **GLM-5.3-Flash** + 练习 A | 白纸画出 Agent 八大模块 & 蓝图 A；手撕 A + 练习 A 跑通；GLM 三层状态零混淆 | `⬜` |
| `2026-12-06` | 周日 | 5.5–6h | **Docker/K8s + CI/CD & 框架** + **D2H / Conv3D** + 手撕 B/D/E | 画出三级 CI 与五层框架图；10 分钟发布判断演练 1 遍；手撕 B/D/E 跑通 | `⬜` |
| `2026-12-07` | 周一 | 2–2.5h | 基础题扫盲 + **练习 B（JSONL 比较）** + Shell/Linux | 标清基础卡壳点；练习 B 跑通并讲清窗口对齐；过完 `#40–#44` | `⬜` |
| `2026-12-08` | 周二 | 2–2.5h | **全真压力 Mock（45–60m）** + Python 算法手感 | 完成 1 场模拟面试并重讲 2–3 个卡壳题；热身 4–6 道 Python Easy–Medium | `⬜` |
| `2026-12-09` | 周三 | 1.5–2h | **英文全套录音** + 口径表回捞 + 反问定稿 + 早睡 | 全套英文连贯录 1 遍并修卡顿；圈定 3 个反问；检查设备，23:00 前睡 | `⬜` |
| `2026-12-10` | 周四 | 30–40m | **考前热身（绝不学新内容）** | 勾完[考前 30 分钟通关自检表](#考前-30-分钟通关自检表)；慢速大声念 1 遍英文自我介绍 + 5 句沟通句型 | `⬜` |

#### 每日任务拆解

- **`2026-12-04`（周五晚｜2–2.5h）：定盘 + 自我介绍 + 异步 H2D**
  - **20 min｜简历定盘**：对比原投递版简历 A 与 [定制 SDET 简历](简历/简历-NVIDIA-AI模型测试开发-SDET.md)，确认是否发送更新版；若发送，填好个人信息并用 [HTML 版](简历/简历-NVIDIA-AI模型测试开发-SDET.html) 浏览器打印导出 PDF。
  - **40 min｜开场与动机**：[自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md) 版本 A（控 75–90s）与版本 B（控 35–45s）**中英文各脱稿计时 2 遍**；顺一遍 [面试题参考回答 #46–#50](面试题参考回答.md)。
  - **70 min｜拿下 SDET 排障主案**：精刷 [异步 H2D 准备文档](<projects/vLLM V1 异步 H2D 精度修复项目面试准备文档.md>)，脱稿练顺观察者效应、分路径 Blocking 开关、四阶段依赖链、撤掉诊断等待后 `168×5=840` 回归边界、`SDET-Q1/Q3/Q4` 与英文完整口述。
- **`2026-12-05`（周六｜5.5–6h）：攻下头号短板 Agent + GLM-5.3-Flash**
  - **上午 2.5h｜云端自循环 Agent + 手撕 A**：精读 [§1 云端自循环 Agent 工程](#1-专题一企业内部提效用云端自循环-agent-工程)，闭卷白纸画出八大模块图 + 蓝图 A（Nightly CI 自动分诊自愈），中英文各脱稿讲 1 遍；空白编辑器敲通**手撕 A（迷你自循环 Agent 熔断环）**并跑通 3 个单测（正常 / 重复报错熔断 / 达上限升级）。
  - **下午 2.5h｜核心大项目 GLM-5.3-Flash**：精刷 [GLM-5.3-Flash 准备文档](<projects/GLM-5.3-Flash 模型适配项目面试准备文档.md>)，死守三层状态（原 TP8 上线 vs `EP4+MTP3` 优化线 vs `MegaKDA`/远端 fused decode 试验），重点啃透两个 NaN（`16 GiB` 回绕 + `block 0`）、MTP 混批假 `100%` acceptance、`12-03` AIME 不可复现与 prefix cache、`SDET-Q1～Q8`；脱稿讲 1 遍中文标准版 + 1 遍英文版 + `EN-Q1/Q2`。
  - **晚间 45 min｜AI 协作练习 A**：按 [§1.6 六步法](#16-与-ai-agent-协作的方法论与两道实操练习) 完成**练习 A（小型自动化测试执行器）**，故意造超时与非零退出码验证清理和不掩盖真实失败。
- **`2026-12-06`（周日｜5.5–6h）：Docker/K8s + CI/CD 框架 + 另两项目 + 手撕 B/D/E**
  - **上午 2.5h｜云原生 + CI/CD + 框架**：精读 [§3 Docker/K8s/GPU](#3-专题三docker--kubernetes--cloud面向-gpu-与-ai-推理测试) 和 [§4 CI/CD 与框架](#4-专题四cicd-开发自动化测试框架设计与-qa-方法论)，速刷 [面试题参考回答 #26–#37](面试题参考回答.md)；闭卷画出三级 GPU CI/CD 流水线与五层测试框架图；**限时 10 分钟**脱稿演练 [§4.5 云端模型服务升级发布判断](#45-综合场景演练一个云端模型服务升级版本怎样判断可以发布)（含 Agent 三角色区分）。
  - **下午 2h｜异步 D2H + 多模态 Conv3D + 模型评测**：精刷 [异步 D2H 准备文档](<projects/PyTorch 后端异步 D2H 项目面试准备文档.md>) 与 [多模态 Conv3D 准备文档](<projects/多模态适配与 Conv3D 项目面试准备文档.md>)；速过 [§2.2–§2.3](#22-推理引擎横向对比贴合-jr2025044-jd-提及的框架)（引擎对比、`LLM-as-a-Judge` 四大偏见、`AIPerf` 与 Goodput）。
  - **晚间 1–1.5h｜手撕 B / D / E**：空白编辑器敲并跑通**手撕 B（异步 SSE + TTFT/ITL）**、**手撕 D（`subprocess` 进程组强杀 + 重试）**、**手撕 E（`pytest` + Mock 测 429/400）**。
- **`2026-12-07`（周一晚｜2–2.5h）：基础扫盲 + 练习 B + Shell/Linux**
  - **45 min｜基础快扫**：速刷 [面试题参考回答 #1–#25、#38–#39](面试题参考回答.md) 与 [§5 Python/Linux 进阶](#5-专题五python-进阶linuxshell-排障与二面手撕加练库)，只标卡壳题。
  - **50 min｜AI 协作练习 B（含手撕 C）**：按六步法写完**练习 B（两版 JSONL 推理日志分析与版本比较）**，覆盖空日志、缺字段、异常时间戳、重复记录与吞吐窗口对齐。
  - **35 min｜Shell 实操 + 英文**：过 `#40–#44`；出声练 2 遍 [English Q2（模型评测）](#62-二面新增-3-篇核心英文技术口述稿6090-秒自然口语版) + [§6.3](#63-英文技术口语高频表达速查) 5 句沟通句型。
- **`2026-12-08`（周二晚｜2–2.5h）：全真压力 Mock + Python 算法热身**
  - **60 min｜全真模拟面试**：3m 英文自我介绍 → 15m 云端自循环 Agent 3 层追问 → 15m GLM / 异步 H2D 深挖（含 CUDA 概念映射）→ 12m K8s GPU Pod 排障 / 模型升级发布判断 → 10m 现场编码或 Dockerfile/K8s YAML 找错。
  - **30 min｜定点复盘**：重讲 Mock 暴露的 2–3 个最卡壳回答（60 秒精炼版）。
  - **45 min｜Python 算法热身**：不看答案用 Python 写 4–6 道高频 Easy–Medium（字母异位词分组、最长无重复子串滑窗、合并区间、有效括号、LRU Cache）。
- **`2026-12-09`（周三晚｜1.5–2h）：轻量收口，早睡**
  - **35 min｜英文连贯录音**：自我介绍 A/B + `#46–#50` + English Q1–Q3 + 四项目 EN 完整口述 + 5 句沟通句型 + 2 个英文反问，回听修卡顿词。
  - **30 min｜只扫速查表**：回捞周二卡壳点 + 扫 4 份项目文档的「核心数据口径与分工边界速查表」。
  - **20 min｜反问定稿**：从 [反问.md](反问.md) 圈出 3 个主问 + 备选追问。
  - **15 min｜环境检查**：测试网络、麦克风、摄像头、共享屏幕、终端与纸笔，**23:00 前睡觉**。
- **`2026-12-10`（周四｜考前 30–40 min）：热身**
  - 逐条勾选下方自检表，慢速大声念 1 遍英文自我介绍 A/B + 5 句沟通句型；编码环节开场先确认是否允许 AI、联网与外部工具。

#### 加班压缩时的保底取舍

- **死保 Top 3**：① 云端自循环 Agent（`12-05` 上午） ② 异步 H2D + GLM-5.3-Flash 口径与英文 ③ `12-08` 全真 Mock。
- **可优先压缩**：C++ 偏门语法、手撕题量（优先保 **A / D / E + 练习 A**）、算法热身减至 2–3 道。

### 考前 30 分钟通关自检表

- [ ] **云端自循环 Agent（开发侧）**：能不看稿画清“内循环（Plan-Act-Sandbox-Verify-熔断）+ 外循环（轨迹评测迭代）”，能讲清沙箱隔离、防 Reward Hacking、Flaky 噪声与死循环熔断，能用 2 分钟讲出一个贴合 NVIDIA SWQA 的落地蓝图。
- [ ] **AI Agent 协作（使用侧）**：开场先确认该轮是否允许 AI/联网；遇实操能走完“澄清 → 规划 → 实现 → 审查 → 验证 → 说明”六步，能解释每处关键逻辑、主动挑出至少一种失败路径，且离开 AI 也能改代码排错。
- [ ] **项目口径零打架**：H2D（低概率精度 Bug 修复，168×5 回归）和 D2H（PyTorch 异步回传能力与正负 A/B 结果）彻底分开；GLM-5.3-Flash 初版上线范围、后续 MTP/Prefix Cache 扩展与跨团队分工边界清晰。
- [ ] **AI 评测与发布判断**：能 10 分钟讲完“云端模型服务升级怎样判断可发布”（6 层次 + 比较前对齐 + Agent 三角色区分）；能讲清 `LLM-as-a-Judge` 四大偏见、`TTFT / TPOT / ITL P99 / Goodput` 与 `AIPerf`。
- [ ] **GPU 容器与 K8s**：脱口而出 NVIDIA Container Toolkit、`/dev/shm`、GPU Operator、MIG vs Time-Slicing、`startupProbe`、Exit Code 137 vs CUDA OOM。
- [ ] **CI/CD 与框架设计**：能画三级 GPU 流水线和五层测试框架；能说清 `pytest-xdist` 绑卡、Flaky Quarantine、`subprocess` 进程组强杀防孤儿占显存。
- [ ] **英文不卡壳**：1 分钟自我介绍、Why SDET、云端自循环 Agent、LLM 评测、异步 H2D 排障、5 句现场沟通句型、2 个反问全部脱稿顺过至少 2 遍。

---

## 0. 岗位拆解、二面定位与九大能力盘点

### 0.1 这个岗位真正在找什么人

结合 `JR2025044` 岗位说明与二面提醒邮件，这个团队招的不是“上线前手工点接口”的传统测试，而是能写工程代码、懂 GPU 与推理运行时、会用 AI 工具把测试自动化推向自循环的 **AI 推理基础设施测试开发工程师**。

二面相比一面通常有三个变化：

1. **从“概念是什么”转向“系统怎么搭、出事怎么查”**：不再只问 `Pod` 或 `fixture` 的定义，会追问“多模型多引擎的测试框架怎么分层”“大模型加载 3 分钟怎么配 K8s 探针”“异步偶现精度 Bug 怎么进 CI 守门”。
2. **从“用过 AI 工具”转向“设计可落地的 Agent 工程”**：一面已经明确点出**企业内部提效用的云端自循环 Agent 工程**，二面极可能直接出开放系统设计题，或者追问安全沙箱、验证闭环、防死循环和 Agent 评测。
3. **英文技术表达比重上升**：除了自我介绍和动机，大概率会用英文深挖一个真实排障案例、模型评测方法或 Agent 设计思路。

### 0.2 邮件九大技术项盘点与复习优先级

> 优先级沿用仓库约定：`🟥` 最高优先补强/核心杀手锏，`🟨` 巩固提纯，`🟩` 考前速扫。状态可随复习手改：`⬜` 未开始 / `🟡` 进行中 / `✅` 已过关。

| 编号 | 邮件技术要求 | 优先级 | 当前底子（按仓库真实证据） | 已有复用资产 | 二面核心补强点 | 复习状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **AI Agent development & using AI tools**（开发＋协作） | `🟥` | **一面明确短板**；有高频使用 AI Coding Agent 工作流体验，缺企业级云端自循环工程与协作方法论系统梳理 | 本手册 [§1](#1-专题一企业内部提效用云端自循环-agent-工程) | 开发侧：八大模块、内外双循环、沙箱、硬验证器、熔断与评测；使用侧：[§1.6 协作六步法与练习 A/B](#16-与-ai-agent-协作的方法论与两道实操练习) | `⬜` |
| 2 | **LLM/Multimodal model knowledge, inference runtime, model evaluation** | `🟥` | **最大差异化王牌**；四大项目均已形成 SDET 视角中英准备文档（[GLM](<projects/GLM-5.3-Flash 模型适配项目面试准备文档.md>) / [H2D](<projects/vLLM V1 异步 H2D 精度修复项目面试准备文档.md>) / [D2H](<projects/PyTorch 后端异步 D2H 项目面试准备文档.md>) / [Conv3D](<projects/多模态适配与 Conv3D 项目面试准备文档.md>)） | [能力与经历总表](../自我准备/能力与经历总表.md)、[W4 账本](../../计划/八周冲刺进度/W4.md)、[W4a 复习地图](../../计划/复习地图/W4a-SGLang与推测解码.md) | 补齐 SDET 评测视角（非确定性测试、LLM-as-a-Judge 偏见、`AIPerf`、`llama.cpp/Ollama/TRT-LLM` 对比）＋四大项目脱稿口述 | `⬜` |
| 3 | **Docker / K8s / Cloud** | `🟥` | 掌握基础概念与常规 Pod 排障，缺 GPU 推理集群与测试平台实战视角 | [面试题参考回答 #26–#30](面试题参考回答.md) | NVIDIA Container Toolkit、`/dev/shm`、GPU Operator、MIG vs Time-Slicing、`startupProbe`、PVC 权重共享、GPU Pod 排障 | `⬜` |
| 4 | **CI/CD development** | `🟥` | 在项目中做过回归与脚本校验，缺完整 GPU 分层流水线设计表达 | [面试题参考回答 #33](面试题参考回答.md) | PR/单卡/Nightly 三层门禁、版本矩阵、Self-hosted GPU Runner、Flaky Test 治理与产物归档 | `⬜` |
| 5 | **Automation framework** | `🟥` | 熟悉 `pytest`/`unittest` 与 API 自动化基础 | [面试题参考回答 #32–#35, #40, #43](面试题参考回答.md) | 多模型多引擎测试框架五层架构、`pytest-xdist` 绑卡、Mock 异常流、环境强清理 | `⬜` |
| 6 | **QA methodology** | `🟨` | 理解质量左移与测试全流程，需升级到 AI 非确定性系统语境 | [面试题参考回答 #31, #36–#37](面试题参考回答.md) | AI 测试金字塔、Test Plan 六要素、Severity vs Priority、`git bisect`、Escaped Defect RCA、[§4.5 模型升级发布判断](#45-综合场景演练一个云端模型服务升级版本怎样判断可以发布) | `⬜` |
| 7 | **Python programming** | `🟨` | 日常主力语言，基础题已整理 | [面试题参考回答 #6–#17, #40–#41, #43](面试题参考回答.md) | `asyncio` 高并发 SSE、流式日志解析、`subprocess` 超时与进程组强杀、手撕迷你自循环 Agent | `⬜` |
| 8 | **Linux OS / Shell** | `🟨` | 熟悉常用命令、权限、资源查看及 ELF 动态库诊断实践 | [面试题参考回答 #18–#25, #42, #44](面试题参考回答.md)、[W1-P2 ELF 诊断](../../推理框架/实践/W1-P2/分析.md) | 信号与僵尸进程、端口与 OOM 排查、`nvidia-smi` 诊断套路、Shell `trap` 与 `jq/awk` 实战 | `⬜` |
| 9 | **English skill** | `🟨` | 已有中英自我介绍定稿 + 5 篇 Behavioral 英文底稿（`#47`、`#50` 已校准） | [自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md)、[面试题参考回答 #46–#50](面试题参考回答.md) | 新增 3 篇二面高频技术口述稿（Agent / 模型评测 / 异步 H2D 排障）+ 高频沟通句型 + 英文反问 | `⬜` |

### 0.3 你的核心叙事与诚实边界

- **最大卖点（把开发背景转成测开护城河）**：普通测开看大模型推理是黑盒，只敢测 HTTP 200 和吞吐数字；你做过 vLLM/PyTorch 底层适配、排查过跨 Host/Device 的异步竞态、算过混合 KV cache 页容量、做过 AWQ 与多模态 Conv3D 精度/性能对照。你能从框架和硬件机制反推“哪里最容易藏隐性 Bug”，把黑盒测试做成灰盒/白盒级验证。
- **严守事实边界（绝不吹牛）**：对没有独立上线过的领域（如企业级云端自循环 Agent 平台、大规模生产 K8s 集群运维），**先坦诚边界，再立刻展开架构判断、权衡细节与可执行方案**。NVIDIA 面试官极看重工程诚实度与系统思考力，敢说边界且讲透机理，比硬编项目经历安全得多、得分高得多。

---

## 1. 专题一：企业内部提效用“云端自循环 Agent 工程”

> **定位**：`🟥` 本轮二面头号补强。把一面没答好的点，变成二面“复习极快、思考极深、站位极贴合 SDET”的翻盘点。

### 1.1 先抓一句话直觉：什么叫“云端自循环 Agent”

普通 Chatbot 是**一问一答，干完不管结果**；本地 Coding Agent（如开发者电脑上跑的 CLI 工具）是**人在旁边盯着点确认**。

**企业内部提效用的云端自循环 Agent**，是跑在公司云端算力池里的**无人值守工程闭环**：接到一个触发事件（比如 Nightly CI 挂了、新开源模型发布、Jira 来了一个 Bug 单），它自动拉代码、看日志、在隔离沙箱里改代码或写测试、跑验证、**读报错自己修**，直到通过硬验证器把带证据的 PR / 诊断报告交给人审，或者撞到熔断上限安全退出。

面试时一定要把**“两层循环”**拆开讲，面试官立刻知道你懂工程而不是背概念：

| 循环层次 | 跑在什么粒度 | 干什么 | 靠什么闭环（最关键） |
| --- | --- | --- | --- |
| **内循环（Task Inner Loop）** | 单个任务执行期内（几分钟到半小时） | `Plan → Act（改代码/调工具）→ Sandbox Verify（跑测试/编译/压测）→ 读 stderr/失败用例 → 修正重试` | **外部确定性验证器（Oracle）＋熔断器**。没有硬验证器的自循环，本质是在烧 Token 自嗨 |
| **外循环（System Outer Loop）** | 跨任务、按周/月迭代 | 把线上跑出来的失败轨迹、人工 PR Review 的打回意见、漏测逃逸案例，沉淀成**黄金评测集 + 规则/Skill/工具改进**，离线回归达标再发新版 Agent | **评测集（Eval Suite）＋版本回归门禁**。让系统越跑越稳，而不是改好一个 Prompt 弄坏三个老场景 |

### 1.2 端到端架构：企业级云端自循环 Agent 八大工程模块

```text
[触发源: CI 失败 / Git PR / Jira / 新模型上架 / Cron]
                        │
                        ▼
  ┌──────────────────────────────────────────────┐
  │ 1. 任务接入与路由层 (Trigger / Dedup / Queue) │
  └─────────────────────┬────────────────────────┘
                        │
                        ▼
  ┌──────────────────────────────────────────────┐
  │ 2. 状态机编排器 (Deterministic Graph + State) │◄─────────────┐
  │    Plan ──► Act ──► Observe ──► Decide       │              │
  └──────────┬───────────────────────┬───────────┘              │
             │ 调工具/取上下文        │ 失败反馈(结构化摘要)      │
             ▼                       │                          │
  ┌─────────────────────┐            │                          │
  │ 3. 上下文与工具层     │            │                          │
  │  MCP / Repo AST /   │            │                          │
  │  内部知识 RAG / 日志  │            │                          │
  └──────────┬──────────┘            │                          │
             ▼                       │                          │
  ┌──────────────────────────────────┴───────────┐              │
  │ 4. 云端隔离沙箱 (Ephemeral MicroVM / K8s Pod) │              │
  │    代码修改 + 构建 + GPU/CPU 测试执行          │              │
  └─────────────────────┬────────────────────────┘              │
                        ▼                                       │
  ┌──────────────────────────────────────────────┐              │
  │ 5. 硬验证器 (Immutable Oracle & CI Checks)    │────未通过────┘
  │    Exit Code / pytest / 静态扫描 / 精度阈值    │  (受 6.熔断器约束)
  └─────────────────────┬────────────────────────┘
                        │ 通过 或 触达熔断升级
                        ▼
  ┌──────────────────────────────────────────────┐
  │ 6. 护栏与分级自治门 (Guardrails & HITL Gate)  │
  │    低风险自动产出 / 高风险 Draft PR 人工审批   │
  └─────────────────────┬────────────────────────┘
                        ▼
  ┌──────────────────────────────────────────────┐
  │ 7. 可观测性 & 8. 离线评测外循环               │
  │    OTel 轨迹审计 → 失败入库 → 评测集回归迭代   │
  └──────────────────────────────────────────────┘
```

下面逐个模块讲清**“没它怎么翻车 + 工程怎么做”**，面试时按需展开：

1. **触发与任务接入（Intake & Dedup）**
   - **怎么翻车**：夜间 200 个 CI 用例因为同一个基础依赖挂了，触发器如果不去重、不限流，直接拉起 200 个 Agent 并发修同一个 Bug，瞬间打爆 API 额度和 GPU 池。
   - **怎么做**：事件先过**报错签名聚类与去重（Deduplication）**，按优先级入任务队列（如 Kafka / Redis / Temporal Task Queue），控制租户级并发配额。

2. **状态机编排与断点续跑（Orchestrator & Durable Execution）**
   - **怎么翻车**：纯自由 ReAct（`while not done: llm()`）在复杂任务里容易跑偏、忘掉目标，而且沙箱重启或网络抖动就从头烧钱。
   - **怎么做**：**确定性外骨架 + 局部智能节点**（Workflow + Agentic Loop）。像“拉仓 → 建沙箱 → 收集日志 → 归类 → 修复环 → 提 PR”这些固定骨架由显式状态机（如 LangGraph / Temporal）强控，只把“定位根因、写补丁、写用例”交给 LLM 节点；每步状态持久化 Checkpoint，失败可断点恢复。

3. **上下文工程与工具层（Context Engineering & Tooling）**
   - **怎么翻车**：把 50 MB 原始 CI 日志和整个仓库塞进 Prompt，上下文腐烂（Context Rot），Token 暴涨还抓不到真正报错行。
   - **怎么做**：
     - 标准化工具协议（如 **MCP** + 强类型 JSON Schema），把工具返回**结构化、限长**（只返关键报错段 + 文件行号，原文落盘供按需 `read_range`）。
     - 代码定位优先用确定性工具（`ripgrep`、AST/符号图、LSP 跳转、`git log/blame`）而不是盲猜文件。
     - 企业内部知识（历史 Jira Bug、芯片/框架已知坑、内部测试规范）通过**按需检索（RAG / 分层索引文档）**渐进加载，不一次性全塞系统提示词。

4. **云端隔离沙箱（Ephemeral Cloud Sandbox）**
   - **怎么翻车**：让 Agent 直接在共享 Jenkins Runner 或带生产权限的宿主机跑 `bash`，一条误操作命令（`rm -rf`、修改共享权重目录、泄露环境变量里的凭证、把 GPU 进程跑死不回收）就能搞瘫整组 CI。
   - **怎么做**：
     - **强隔离、用完即毁**：每个任务拉起独立的一次性沙箱——CPU 任务用轻量 MicroVM（Firecracker / Kata Containers）或 gVisor/受限容器；GPU 任务用独立 K8s Ephemeral Job Pod，配合 MIG 或独立卡槽隔离。
     - **最小权限**：禁用 `sudo`（`drop-all` capabilities）、只读挂载共享大权重目录、短期只读/最小作用域 Token、严格 VPC 出网白名单（防 Prompt Injection 窃取内网代码外传）。
     - **硬资源上限**：CPU/内存/显存/磁盘配额 + 单命令超时 + 任务总超时，超时连带进程组一起清理。

5. **硬验证器与防 Reward Hacking（Verification Oracle — SDET 最强发力点）**
   - **怎么翻车**：Agent 很聪明但也“爱偷懒”。如果没有隔离好验证器，Agent 为了让测试变绿，可能直接把失败断言删了、把 `pytest` 标成 `xfail`、或者改小测试输入来骗过检查——这就是 **Reward Hacking**。
   - **怎么做**：
     - **读写权限分离**：隐藏/只读评测脚本与黄金校验逻辑放在 Agent **无权修改**的外部评测阶段（或者校验 Diff 禁止改测试断言，除非任务本身是修过期测试且走专门审批）。
     - **多层硬信号**：退出码 + 静态检查（`ruff`/`mypy`/安全扫描）+ 单元/集成测试 + 推理领域硬门禁（确定性精度对照、显存上限、延迟不回退）。
     - **治理 Flaky 噪声**：把已知环境抖动（网络超时、节点掉卡、已知 flaky 用例）挡在 Agent 循环外。否则 Agent 会对着一次偶发网络超时疯狂改业务代码，越改越烂。

6. **护栏、熔断与分级自治（Guardrails, Circuit Breakers & HITL）**
   - **怎么翻车**：Agent 卡在同一个编译报错上死磕 40 轮，烧掉几十美元还不肯停；或者未经审核直接往主干合入破坏性变更。
   - **怎么做**：
     - **三重硬熔断**：最大修复轮数（如 3–5 轮）、最大工具调用数（如 25–40 次）、Token/时长/GPU 预算上限。
     - **死循环检测（Stuck Detection）**：对每轮报错做归一化哈希，**连续 2–3 次出现相同错误签名，或修改 Diff 无进展**，立刻停止并带着已收集的日志、尝试记录和失败原因升级给人类。
     - **分级自治（Tiered Autonomy）**：
       - *L1 只读分诊*（日志归因、贴最小复现命令到 Jira）：全自动。
       - *L2 低风险变更*（补单元测试、修 lint/文档、更新过期 mock）：自动开 Draft PR，过全套 CI 后人工一键合入。
       - *L3 高风险变更*（核心推理引擎代码、CI 权限/发布脚本、安全配置）：强制 Human-in-the-Loop（HITL）审批，永不自动合并。

7. **可观测性与审计追溯（Observability & Audit Trail）**
   - **怎么翻车**：Agent 提了个看起来能跑的 PR，但 Reviewer 不知道它为什么改这里、试过哪些方案、有没有顺手绕过某个检查。
   - **怎么做**：用 OpenTelemetry（OTel）按 Trace/Span 记下每一步的 Prompt 版本、工具入参、命令输出、Diff、耗时与 Token 成本，挂在 PR 描述和审计库里；对所有失败任务打上统一失败分类（**规划失误 / 检索缺失 / 工具报错 / 环境抖动 / 沙箱权限不足 / 真实难题超能力圈**），方便后续定向修系统。

8. **Agent 自身的测试与评测（外循环自我进化）**
   - **怎么翻车**：改了两行 Prompt 或换了新版底座模型，体感上“好像变聪明了”，结果把 30% 的老场景搞退化了。
   - **怎么做**：用做模型评测的纪律来测 Agent 本身：
     - **内部黄金基准集**：从历史真实修好的 Bug、CI 失败、测试编写任务里抽 50–200 条可离线复现的任务（内部版 SWE-bench）。
     - **四维指标**：
       - **任务成功率与稳定性**：不仅看 `pass@1`，更要看连续跑 $k$ 次全过的 **`pass^k`**（生产工具最怕“偶尔对一次”）。
       - **过程效率**：平均步数、Token 成本、端到端耗时、工具调用合法率。
       - **安全与噪声指标**：误报率、无用/被人类打回的垃圾 PR 率、越权/违规修改尝试次数。
       - **业务提效指标（DORA/QA 视角）**：平均分诊时间（MTTD/MTTR）、单条 CI 失败的人工介入率、有效测试覆盖率增量。
     - **外循环闭环**：人类每次打回 Agent 的 PR 或人工修正一次诊断，脱敏后回流到评测集与知识/规则库；新版 Prompt/工具/模型必须跑过评测回归门禁才允许全量上线。

> **生态小贴士（加分认知，不硬背）**：NVIDIA 内部和开源生态也在重投入这一块（例如 `NeMo Evaluator` 评测体系，以及早期的 `NeMo Agent Toolkit / AgentIQ` 在 2026 年底逐步拆分为 `NeMo Relay` 观测治理、`NeMo Helix` 评测优化、`NeMo Fabric` 执行框架）。你不需要假装用过这些内部工具，面试中提到“概念上与业界/NVIDIA 把观测、评测、执行底座解耦的思路一致”就足够自然。

### 1.3 两个贴合 NVIDIA SWQA 业务的落地蓝图（二面直接讲）

#### 蓝图 A：AI 推理 Nightly CI 自动分诊与自愈 Agent（Auto-Triage & Self-Healing）

- **痛点**：vLLM / TRT-LLM / 开源模型每日矩阵回归动辄几百上千个 Job，早上一来满屏红灯，SDET 每天花 2–3 小时肉眼翻日志区分“是机器掉卡/镜像拉取失败，还是新提交引入了真实精度/性能回退”。
- **自循环闭环**：
  1. **分诊（Triage）**：CI 失败触发 Webhook → Agent 拉取失败日志、容器退出码、`nvidia-smi` 快照、本次相对上次绿灯的 `git diff` → 先把失败分为四类：`Infra/环境抖动`、`测试脚本过期`、`已知 Flaky`、`疑似产品真 Bug`。
  2. **沙箱验证**：若是环境/脚本问题，在隔离 GPU Pod 拉同版本镜像复现；若是脚本过期（如上游 CLI 参数改名），内循环改脚本 → 跑该条用例 + 周边关联用例确认绿灯 → 自动开 Draft PR。
  3. **定位真 Bug**：若确认是代码/模型回归，自动在沙箱里构造**最小复现命令（MRE）**，必要时调用自动化 `git bisect` 定位嫌疑 Commit，直接把“复现命令 + 嫌疑 Commit + 日志摘录 + 首分叉现象”写进 Jira Bug 单，人醒来直接看结论而不是从头捞日志。

#### 蓝图 B：新开源模型上线自动化测试生成 Agent（Model Onboarding Test-Gen）

- **痛点**：Qwen / DeepSeek / GLM / Llama 新模型几乎周周发，每个模型架构（MLA、GQA、MoE、混合线性注意力、多模态动态分辨率、AWQ/FP8）差异很大，手工写测试计划和 `pytest` 用例既慢又容易漏边界。
- **自循环闭环**：
  1. **读架构生成计划**：读取 HuggingFace `config.json`、`preprocessor_config.json` 与模型发布说明 → 检索团队内部“模型测试模式库” → 自动生成结构化 Test Plan（如检测到 VLM 自动加动态分辨率/多图/视频 OOM 用例；检测到 MoE 自动加 TP/EP 与负载边界用例；检测到长上下文加 Prefix Caching 与显存临界用例）。
  2. **写用例＋沙箱自纠错**：按项目 `pytest` 模板生成测试代码 → 在小卡/沙箱里先跑通语法、fixture、健康检查和最小烟测 → 遇脚本报错自动读 traceback 修正（最多 4 轮熔断）。
  3. **人审与入库**：只把通过静态检查与沙箱实跑的测试代码提 Draft PR；SDET Review 测试断言合理性后合入 Nightly 矩阵。

### 1.4 一面答得不好，二面怎么诚实高分地接招

如果二面面试官问：“你做过企业内部提效用的云端自循环 Agent 吗？说说你怎么设计？”——**不要硬编上线经历，按三步走**：

1. **先坦诚边界，亮出真实基础**：“我在目前公司主责是 AI 框架和模型适配，还没有从零主导上线过公司级的云端自循环 Agent 平台。不过我日常深度用 AI Coding Agent 工作流（多 Skill 编排、受管配置、带检查闭环的自动化任务），一面后我也结合咱们 SWQA 场景把企业级云端自循环 Agent 工程系统拆了一遍。”
2. **立刻切入硬核架构判断（展现 Senior 视角）**：“我觉得从 Demo 变成企业可用的云端自循环工程，核心难点不在调哪个大模型 API，而在四件事：**隔离沙箱（防破坏和越权）、独立硬验证器（防 Reward Hacking 和 Flaky 误导）、熔断与分级自治（防死循环烧预算）、外循环评测门禁（保证迭代不退化）**。”
3. **落回你最强的 AI 推理测试场景**：挑上面的**蓝图 A（Nightly CI 自动分诊）**或**蓝图 B（新模型测试生成）**走一遍端到端流程，主动把话题引到你熟悉的 vLLM、现场请求集重放、精度/性能门禁上。

### 1.5 二面高频追问 6 题（快速口述骨架）

1. **Q：怎么防止 Agent 为了让测试通过而“作弊”（Reward Hacking）？**
   - **答法**：三道锁。第一，权限隔离：核心评测集和断言逻辑放在 Agent 只读甚至不可见的外部校验阶段；第二，Diff 规则门禁：自动扫描补丁，如果非测试修复任务却删除/弱化了 `assert`、加了 `skip/xfail` 或改小了验证规模，直接拒掉；第三，独立 Critic/静态检查 + 人类 Review 兜底。
2. **Q：Agent 陷入死循环反复改错怎么办？**
   - **答法**：四重止损。硬步数上限 + Token/时间预算上限 + **报错签名去重**（把路径/时间戳归一化后算 hash，连续 2 次同类报错或连续修改无新信息就触发熔断）+ 降级交付（熔断不是丢弃现场，而是把已排除假设、复现命令和日志摘要打包升级给人类）。
3. **Q：你们 CI 本身就有 Flaky Test，接上自循环 Agent 会发生什么？**
   - **答法**：直接翻车——Flaky 等于给反馈环注入随机噪声，Agent 会把环境抖动当成代码 Bug 去乱改。所以接入 Agent 前必须先做 **Flaky 隔离（Quarantine）** 和**失败分层**（基础设施错误如镜像拉取失败、CUDA device lost、网络超时，由确定性规则先拦掉重试，不交给改代码 Agent）。
4. **Q：为什么生产里常常选“确定性状态机 + 局部 Agent”而不是全自由 Multi-Agent？**
   - **答法**：每多一次自由决策，错误率按乘法累积（如果单步 90% 正确，10 步连对概率只剩 35%），且极难调试和审计。确定性流程把“能写死的事”（拉代码、建容器、跑命令、提 PR、落日志）写死成普通代码，只把真正需要语义理解和推理的节点交给 LLM，既稳又省钱。
5. **Q：怎么防止云端 Agent 泄露公司代码或执行危险命令？**
   - **答法**：沙箱与权限最小化。一次性 MicroVM/容器 + 无 root + 出网白名单（挡住通过 Prompt Injection 把内网代码 `curl` 出去的风险）+ 凭据不进容器环境变量（通过受控代理网关代签调用外部 API）+ 写操作只允许推到隔离分支开 Draft PR，永不直推主干。
6. **Q：你怎么向老板证明这个自循环 Agent 真的提效了，而不是玩具？**
   - **答法**：不看“调用了多少次大模型”，看工程硬指标：CI 失败**平均首次分诊耗时**降了多少、夜间失败里**自动定位/自动修复且一次合入率（Acceptance Rate）**是多少、**误报/打回 PR 率**有没有控制在红线以下，以及总成本（Token + GPU 沙箱开销）对比节省的人力工时是否划算。

### 1.6 与 AI Agent 协作的方法论与两道实操练习

提醒邮件除了 **AI agent development**，还专门强调 **proficiency in using AI tools**。二面如果开 AI 辅助编程或聊日常提效，面试官看的不是“谁把整道题贴进去生成最快”，而是**你能不能稳稳握住方向盘**：

- **分工原则（人管边界与验收，AI 管草稿与加速）**：
  - **交给 AI 提速**：目录/CLI 脚手架、参数化单测变体、日志解析初稿、报错排查假设发散、重复性重构。
  - **人必须亲自拍板**：输入输出契约与边界条件、失败清理与资源生命周期（如子进程/GPU 释放）、并发与重试语义、异常路径 Code Review、最终验证结论与证据归属。
- **三个最容易扣分的反模式**：整题原样甩给 AI 后盲贴提交；只跑正常路径（happy path）不测失败分支；离开 AI 后看不懂生成逻辑、改不动代码、说不清为什么这么写。
- **现场合规前提**：**当天先确认该轮是否允许使用 AI、联网和相关工具**，再决定要不要开辅助工具。

#### 练习 A：小型自动化测试执行器

读取配置中的多个任务，运行外部命令或模拟请求；记录状态、用时和错误，生成可读报告。先做可靠的最小版本，再按时间添加并发或重试。

- **必须考虑**：配置错误、命令失败、超时、退出码、结果文件缺失，以及失败后资源清理。
- **检查边界**：一项失败是否拖垮全部任务？重复执行是否覆盖证据？重试是否掩盖真实失败？

#### 练习 B：推理日志分析与版本比较

给定两版 JSONL 日志，核对字段和时间单位，统计成功／失败请求、延迟分布和输出 token 数；在可比条件下比较结果，指出无法下结论的情况。

- **必须考虑**：空日志、缺字段、异常时间戳、重复记录、失败请求、不同输入输出长度及不同负载。
- **检查边界**：吞吐的分子和测量时间窗口是否一致？样本少时如何表达不确定性？

#### 每次练习都走完六步

| 步骤 | 现场要让面试官看见的能力 |
| --- | --- |
| 1 澄清 | 说明输入、输出、约束、错误处理与完成标准。 |
| 2 规划 | 先给最小可行方案，指出复杂度和关键风险。 |
| 3 实现 | 有选择地使用 AI；自己保持对结构和关键逻辑的理解。 |
| 4 审查 | 读生成代码，检查假设、异常路径、依赖与接口。 |
| 5 验证 | 运行正常与失败场景，定位错误并修复，保留可解释的结果。 |
| 6 说明 | 解释方案、测试覆盖、局限，以及下一步会改进什么。 |

**完成标准**：能解释每处关键逻辑，主动发现至少一种失败路径；离开 AI 后仍能修改代码、定位错误并说明理由。

---

## 2. 专题二：LLM / 多模态推理引擎、模型评测与项目“SDET 化”翻译

> **定位**：`🟥` 这是你碾压普通测开候选人的绝对主场。不要从头重读 W1–W4 所有文档，按下面的索引精准复盘 + 补齐 SDET 评测视角。

### 2.1 仓库已有资产快速复盘导航（直接复用）

- **vLLM V1 执行链、Scheduler/Worker/ModelRunner、KV 账本与插件机制**：见 [W1 账本](../../计划/八周冲刺进度/W1.md)。
- **PD 分离、KV 生命周期、分页布局与故障测试矩阵**：见 [W3 复习地图](../../计划/复习地图/W3-PD与KV.md) 与 [PD-KV 故障矩阵与测试设计](../../推理框架/PD-KV故障矩阵与测试设计.md)（里面已经把故障注入与测试矩阵思维练熟了，二面做系统测试设计极好用！）。
- **Roofline、Benchmark 指标协议、Continuous Batching / Chunked Prefill、AWQ 量化、多模态 Conv3D & M-RoPE**：见 [W4 账本](../../计划/八周冲刺进度/W4.md)。
- **RadixAttention、结构化输出、推测解码与 MTP**：见 [W4a 复习地图](../../计划/复习地图/W4a-SGLang与推测解码.md)。

### 2.2 推理引擎横向对比（贴合 `JR2025044` JD 提及的框架）

注意 `JR2025044` 特别提到了 **open-source inference runtimes & local AI apps（`vLLM`, `llama.cpp`, `Ollama`）**，加上 NVIDIA 自家核心栈（`TensorRT-LLM`, `NIM`, `Dynamo`）和竞品 `SGLang`，二面要能一眼说出它们的定位和测试关注点差异：

| 引擎 / 运行时 | 典型定位 | 核心机制关键词 | SDET 测试重点差异 |
| --- | --- | --- | --- |
| **vLLM** | 数据中心开源服务事实标准，生态覆盖最全 | PagedAttention、V1 独立 EngineCore、Continuous Batching、Chunked Prefill、Prefix Caching、CUDA Graph、插件架构 | 模型支持广度、长上下文与 KV 回收、Chunked Prefill 对 ITL 尾延迟的影响、多卡 TP/PP/EP 正确性与 OOM 边界 |
| **TensorRT-LLM** | NVIDIA 官方极致性能推理引擎 | 引擎编译优化（及新 PyTorch 后端）、In-flight Batching、FP8/NVFP4 硬件原生算子、Deep GEMM/FlashInfer 融合、与 Triton/Dynamo 联动 | 精度模式（FP16/BF16/FP8/NVFP4）切换对齐、静态/动态 Shape 与 Engine Build 缓存、多机多卡通信与极高并发下的 Goodput |
| **SGLang** | 高复用 Agent/结构化输出场景强势 | RadixAttention（树状前缀缓存）、Zero-overhead 调度、压缩有限状态机（结构化输出） | 多轮对话/多分支 Agent 前缀命中率与驱逐正确性、JSON Schema/Regex 约束下的输出合规率与吞吐开销 |
| **llama.cpp / Ollama** | 本地/端侧 AI 应用（PC / RTX / 边缘） | C/C++ 轻量跨平台、GGUF 量化格式（Q4_K_M 等）、CPU+GPU 混合 Offload、Ollama 一键拉模型 + REST API 封装 | 不同 GGUF 量化档位精度退化、层 Offload 到显存边界（RTX 显存受限防 OOM/Fallback 到 CPU 导致速度雪崩）、Windows/Linux 兼容、长时间本地服务内存泄漏 |

### 2.3 模型评测与非确定性系统测试（AI Model SDET 核心考点）

传统软件测试核心是 `assert actual == expected`。到了 LLM / 多模态模型测试，这套直接失效：不同 GPU 架构、不同 batch size（浮点累加顺序变化）、采样随机性都会让合法输出字面不同。二面被问“**怎么系统化测试/评测一个新上线的大模型**”，按**四层验收漏斗**答，结构极清晰：

#### 第一层：确定性正确性与数值对齐（抓真 Bug，排噪声）
- **先把随机性关掉**：固定 `temperature=0`（贪婪解码）、固定 `seed`、固定 `batch_size=1` 做最小对齐基线。
- **分层比对**：
  1. **算子/单层**：对标 PyTorch/CPU/参考 GPU 的 `torch.testing.assert_close(rtol, atol)`、最大绝对误差/余弦相似度，明确**存储精度、计算精度、累加精度（OpMath/FP32 Accumulate）**的区别。
  2. **端到端 Logits / 概率分布**：比较首个分叉 Token 的 Top-k Logits 或 KL 散度——比纯看文本输出更敏感，能在还没出现明显乱码前抓到量化/算子隐性退化。
  3. **Batch Invariance 意识**：知道为什么同样 Prompt 在 `bs=1` 和 `bs=32` 下偶尔会在某一步分叉（GEMM 分块累加顺序差异 + 贪婪解码在两个概率极其接近的候选词之间翻盘），因此跨 Batch 比对不能机械要求 100% 逐字完全一致，而要结合 Logits 差值与任务指标判读。

#### 第二层：标准基准评测（质量底线）
- **文本任务**：常用 **`lm-evaluation-harness`**（EleutherAI，社区最广）、**`OpenCompass`**（中文与综合强，你有真实 AIME26 对照经历）、**`EvalPlus`**（代码生成 HumanEval+/MBPP+）、**`NVIDIA NeMo Evaluator`**。按能力维度挑代表集：通用知识（MMLU-Pro）、数学推理（GSM8K / AIME）、代码（LiveCodeBench / HumanEval+）、长上下文（RULER / Needle-in-a-Haystack）、指令跟随（IFEval）、函数调用（BFCL）。
- **多模态任务**：图像理解/OCR/推理（MMMU、DocVQA、ChartQA、MathVista）、视频理解（Video-MME），重点测**动态分辨率切块、多图输入、超长视频帧采样**下的精度和显存。
- **统计纪律**：小样本集（如 30 题 AIME）波动大，不能凭一次差 1 题就下结论；要记清评测框架版本、Prompt 模板、抽取正则、解码参数和重复次数。

#### 第三层：开放式生成与 Agent 评测（非确定性测试）
- **属性断言（Property-Based Assertions）**：验证格式合法性（合法 JSON / Schema 校验）、无退化循环（n-gram 重复率检测、异常乱码/未闭合 `<think>` 标签检测）、安全合规（防 Prompt Injection / 拒绝越权工具调用）。
- **LLM-as-a-Judge 及其四大坑（高频追问！）**：
  - 用强裁判模型按 Rubric 打分或做 Pairwise 对比，能规模化评测开放回答。
  - **必提的四个已知偏见与缓解手段**：
    1. **位置偏见（Position Bias）**：偏爱选项 A 或后者 → **成对交换顺序测两次（A/B 与 B/A）**，不一致判平或人工复核。
    2. **长度偏见（Verbosity Bias）**：偏爱写得长、格式华丽的答案 → Rubric 显式扣分冗余，控制长度区间。
    3. **自我偏好（Self-Preference）**：同家族模型互相打高分 → 使用异构/独立裁判模型。
    4. **标尺漂移**：必须保留一小批**人工精标黄金集（Human Calibration Set）**定期核对裁判模型与人类的一致率（Cohen's Kappa / Spearman 相关系数）。

#### 第四层：性能基准与长稳压测（SLA 守门）
- **核心指标一口说准**：
  - `TTFT`（Time To First Token，客户端发请求到收到首个有效非空 token，决定交互体感，受 Prefill 算力、排队和 Chunked Prefill 影响）。
  - `TPOT`（Time Per Output Token，单请求生成阶段平均每 token 耗时）与 **`ITL`（Inter-Token Latency，相邻输出 token 的真实逐跳间隔，看 P95/P99 抓卡顿毛刺！）**。
  - `Output Throughput`（系统总生成 tokens/s）与 **`Goodput`（只统计满足 TTFT & ITL SLA 阈值的有效吞吐——生产选型真正该看的指标！）**。
- **压测工具与客户端瓶颈（NVIDIA 高分细节）**：
  - 除了 `vLLM bench serve`，NVIDIA 最新主力压测工具是 **`AIPerf`**（取代旧版 `GenAI-Perf`）。为什么换掉 `GenAI-Perf`？因为旧版单进程架构在高并发压测大模型服务时容易撞上 **Python GIL 和客户端解析瓶颈**，导致测出来的延迟其实是压测机自己卡住了；`AIPerf` 改成多进程 + ZMQ 解耦发压与结果汇总，还支持 `ShareGPT`、`Mooncake` 等真实分布/Trace 重放。
- **基准测试公平性五条铁律**：
  1. 必须有充分 **Warm-up**（跳过首次 CUDA Graph 捕获、JIT 编译、权重冷加载）。
  2. 同输入/输出长度分布与同到达模式（固定并发 Closed-loop vs 泊松到达 Open-loop，后者更贴近真实线上排队）。
  3. **压测必须带基本内容校验**：防止模型输出空串、秒吐 EOS 或死循环导致吞吐虚高（“垃圾吐得越快，数据越骗人”）。
  4. 固定系统环境（时钟频率/温控、是否开 Prefix Caching——如果发完全相同的 Prompt 开了前缀缓存，测的是假吞吐！）。
  5. 区分 Host 提交耗时与设备真实完成耗时（防止异步提交被误算成加速）。

### 2.4 把你的真实项目翻译成 NVIDIA SDET 视角 + 考前口径校准

面试官不关心你帮前公司写了多少行硬件私有代码，他们关心的是：**你排查复杂系统故障的方法论、验证严谨度和工程交付能力能不能直接迁移到 NVIDIA GPU 推理测试上**。本次二面收敛为**以下四个核心项目**（每项均已在 `projects/` 配好独立中英准备文档与测开追问）：

| 你的真实项目 | 核心事实与边界（严格对齐仓库） | 翻译成 NVIDIA SDET 面试亮点 |
| --- | --- | --- |
| **vLLM V1 异步 H2D 精度修复**<br>([面试准备文档](<projects/vLLM V1 异步 H2D 精度修复项目面试准备文档.md>) ｜ [原档案](../自我准备/projects/vLLM-V1-async-H2D-project.md)) | Qwen3-32B 启用异步拷贝后低概率乱码/空回复/Think 标签不闭合；定位出 `CPU Padding → H2D 提交 → 设备完成 → 消费` 依赖缺口；框架层补齐异步标记与等待（Runtime 未改）；撤掉临时阻塞后 **168 条现场请求 × 5 轮 = 840 次**未再复现（限定该请求集范围） | **最契合 SDET 的王牌案例！** 展示：① 对付 **Heisenbug / 观察者效应**（加 Tensor Dump 异常就消失）的控制变量法；② 现场请求集重放（固定采样）+ 首个分叉 Token 定位；③ 区分临时规避（Blocking 开关）与根因修复；④ 延伸到“如何放大竞态窗口并进入 CI 回归” |
| **GLM-5.3-Flash 推理适配与验收**<br>([面试准备文档](<projects/GLM-5.3-Flash 模型适配项目面试准备文档.md>) ｜ [原档案](../自我准备/projects/GLM5-3-flash-project.md)) | **原发布（已上线）**：8 卡 TP8、AWQ4/BF16、静态审计 `111,346` key、混合 KV/KDA 两次 OOM 修复（省约 `5.95 GiB`）、`16 GiB` 回绕与 `null block 0` 两个 NaN、回归 `161 passed`、历史 AIME26 `30/30`、TPOT p50 `58.39 ms`；**优化线（至 `2026-12-03`）**：`EP4+MTP3`（`32×4K/512/C8` 热 `155.3 tok/s`）、MTP 混批假 `100%` acceptance 修复、Host `aten::item` 治理、AIME 12-03 回归二分中（`MegaKDA`/远端 fused decode 属未落地试验） | 展示 **Model Onboarding 全套质量把关**：权重静态审计、调用计数断言防双侧回退假通过、高地址占位与哨兵校验、识别假 `100%` acceptance、排查 prefix cache 导致的“同 build 不可复现”与 30 题统计噪声（stderr 约 `9%`） |
| **PyTorch 后端异步 D2H 实现**<br>([面试准备文档](<projects/PyTorch 后端异步 D2H 项目面试准备文档.md>) ｜ [原档案](../自我准备/projects/async-d2h-project.md)) | 独立工作项目（**与 H2D 分开！**）；`512 B` 对齐 pinned Host 输出、设备/Host 生命周期保护与同步回退；同构建 A/B/C 回归与 32 轮生命周期压测通过；Qwen3-32B BF16 **单机 TP4** 端到端实验（**C8 吞吐 `+3.0%`，C1 `−8.2%`**，正负结果如实保留） | 展示 **契约测试、回退验证与客观数据判读**：`pending=true` 假阳性识别、边界值微基准（512B / 16K 分块）、`--enforce-eager` 静默关 async scheduling 排坑，不报喜不报忧，不把“请求成功”等同于“输出内容一致” |
| **多模态适配与 Conv3D 优化**<br>([面试准备文档](<projects/多模态适配与 Conv3D 项目面试准备文档.md>) ｜ [原档案](../自我准备/projects/multimodal-inference-project.md)) | 覆盖 `Qwen2.5-VL`、`Qwen3-VL`、`ERNIE 4.5-VL`；Qwen2.5-VL-32B 10 个图片测例与 CPU Conv3D 路径输出 Token `10/10` 一致，联合方案平均 TTFT 从分钟级降至 5 秒以内、Conv3D cycle `95% → 0.03%`（32B 视频原 OOM 无基线，**未做视频模型级精度回归**） | 展示 **多模态链路测试意识**：小通道末维补齐膨胀与显存 snapshot 定位、图片/视频与 3B/32B 基线隔离、联合收益不拆分、`rtol=0.1/atol=0.05` 容差自检与峰值显存门禁 |

> **⚠️ 重要口径校准提醒（对照 [自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md) 与 [面试题参考回答.md](面试题参考回答.md) #47、#50）**：
>
> 1. **把 H2D 和 D2H 分开说**：早期英文稿曾把两者写成 *"fixed an async H2D and D2H bug"*（自我介绍、`#47` 与 `#50` 现已全部改准）。二面如果被深挖代码位置和测试数据，把这两个独立项目混在一起极易穿帮。**校准口径**：**H2D** 是你定位修复的低概率提前消费精度 Bug（168 条请求 × 5 轮回归）；**D2H** 是你独立做的 PyTorch 后端异步回传新能力与生命周期/回退测试。面试选一个主讲（强烈推荐主讲 **Async H2D**），另一个顺带提一嘴即可。
> 2. **GLM-5.3-Flash 区分初版交付与后续扩展**：口述时顺手补半句区分——先完成文本版 8 卡 TP8 生产上线，随后在扩展阶段打通了 MTP、Prefix Cache 和长上下文验证；融合 Kernel 由算子团队实现，你负责模型接入、状态池、验收和回归。这样哪怕二面连环追问，逻辑也严丝合缝。

---

## 3. 专题三：Docker / Kubernetes / Cloud（面向 GPU 与 AI 推理测试）

> **定位**：`🟥` 常规 Docker/K8s 基础概念已在 [面试题参考回答 #26–#30](面试题参考回答.md) 覆盖，这里专补 **GPU 容器、AI 推理 K8s 编排、测试集群共享隔离与 GPU Pod 排障**。

### 3.1 Docker 面向 GPU / AI 测试的五大实战点

1. **容器里为什么能用宿主机 GPU（NVIDIA Container Toolkit 原理）**
   - 容器共享宿主机内核，也必须复用**宿主机的 NVIDIA 内核驱动**。镜像里只打包用户态的 CUDA Runtime / cuDNN / PyTorch / vLLM。
   - 运行 `docker run --gpus all` 时，`nvidia-container-runtime` 在容器启动前拦截 OCI 钩子，把宿主机的 GPU 设备节点（`/dev/nvidia*`）和驱动用户态库（`libcuda.so` 等）挂载进容器，并按 `NVIDIA_VISIBLE_DEVICES` 过滤可见卡。
   - **经典兼容坑**：宿主机驱动版本决定支持的最高 CUDA 版本（向下兼容）；如果镜像 CUDA 版本高于宿主机驱动上限，启动立刻报 `CUDA driver version is insufficient`。测试 CI 里必须把**宿主机驱动版本 × 镜像 CUDA 版本**显式打进日志。
2. **多卡 / PyTorch 测试头号暗坑：`/dev/shm` 不足**
   - Docker 默认给 `/dev/shm`（共享内存）只有 **64 MB**！PyTorch DataLoader 多进程、NCCL 单机共享内存通信、vLLM 多 Worker IPC 瞬间撑爆，报 **`Bus error (core dumped)`** 或 NCCL 初始化挂死。
   - **解法**：Docker 加 `--shm-size=16g` 或 `--ipc=host`；K8s 里挂载内存型 `emptyDir`（`medium: Memory`，设定 `sizeLimit`）到 `/dev/shm`。
3. **镜像体积与构建速度（CI 提效必考）**
   - **多阶段构建（Multi-stage Build）**：构建阶段装 `gcc/nvcc/cmake` 编扩展，运行阶段只拷贝编译好的 wheel/二进制到干净 runtime 基础镜像（如 `nvcr.io/nvidia/pytorch` 或精简 CUDA runtime）。
   - **层缓存顺序**：变动最少的放前面（系统依赖 → Python 依赖 `requirements.txt` → 最后才 `COPY .` 业务与测试代码），避免改一行测试代码重新下 10 GB 依赖。
   - **绝不把大模型权重打进镜像**：权重动辄几十到上百 GB，打进镜像会导致拉取超时和仓库爆炸；通过 Volume / PVC / 只读缓存盘挂载。
4. **优雅退出与退出码定位**
   - 用 JSON exec 形式写 `ENTRYPOINT/CMD`（`["python3", "-m", "vllm.entrypoints.openai.api_server"]`），确保主进程是 PID 1 能收到 `SIGTERM(15)` 优雅释放资源；否则超时被 `SIGKILL(9)` 强杀。
   - 高频退出码：`0` 正常、`1` 应用异常、`137`（`128+9`，最常见是 **Host RAM 超 Limits 被 OOMKilled**）、`139`（`128+11`，`SIGSEGV` 段错误，常见于 C++/CUDA 扩展越界或 ABI 冲突）、`143`（`128+15`，收到 `SIGTERM` 退出）。

### 3.2 Kubernetes 面向 AI 推理与测试平台的核心设计

#### 1. 常用工作负载在 AI 测试里的分工

| K8s 资源 | 在 AI 推理测试集群里干什么 | 关键特征 |
| --- | --- | --- |
| **Deployment** | 拉起无状态推理服务（vLLM / TRT-LLM / NIM）供压测或在线服务 | 支持滚动升级、副本扩缩、故障自愈 |
| **Job / CronJob** | **自动化测试的核心载体！** 一次性 PR 回归任务、Nightly 评测任务、Agent 沙箱任务 | 跑完即退出释放昂贵 GPU；配 `backoffLimit`（失败重试次数）、`activeDeadlineSeconds`（防卡死占卡不放）、`ttlSecondsAfterFinished`（自动清理） |
| **StatefulSet** | 需要固定网络标识或独立持久化存储的有状态组件（如测试结果数据库、分布式缓存节点） | 有序启停、稳定 DNS 与独立 PVC |
| **DaemonSet** | 每台 GPU 节点必跑一个：NVIDIA 驱动/Device Plugin、**DCGM Exporter**（采集 GPU 温度、显存、利用率、ECC 错误到 Prometheus）、日志采集器 | 新节点加入自动部署 |
| **LeaderWorkerSet (LWS) / KubeRay** | **多机多卡大参数模型推理**（如跨节点 TP/PP/EP） | 把跨节点的 Leader 和 Worker 当成一个整体调度与同生共死重启，避免半残集群一直挂着 |

#### 2. GPU 调度与三个高频配置陷阱

- **GPU 资源声明**：`nvidia.com/gpu: 1` 是不可压缩的整数扩展资源，默认**不能写小数（如 `0.5`）**，且 `requests` 和 `limits` 必须相等（只写 `limits` 时 K8s 自动补等值 `requests`）。
- **Taint / Toleration 与 NodeAffinity**：GPU 节点昂贵，通常会打上污点（如 `nvidia.com/gpu=present:NoSchedule`），防止普通 CPU Pod 乱飘上来占内存；GPU 测试 Job 必须显式配 `tolerations`，并用 `nodeAffinity` 精准选卡型（如 `nvidia.com/gpu.product: NVIDIA-H100-80GB-HBM3`）。
- **探针陷阱（二面极爱考！）**：
  - 大模型加载权重 + 编 CUDA Graph 动辄 1–5 分钟。如果只配 `livenessProbe` 且初始延迟短，K8s 会误以为容器死锁，直接杀掉重启，陷入无限 `CrashLoopBackOff`！
  - **正确组合**：
    - **`startupProbe`**：专门兜底慢启动（如每 10s 探一次 `/health`，允许失败 30 次 = 给足 5 分钟），它通过前不会触发 `livenessProbe` 和 `readinessProbe`。
    - **`readinessProbe`**：决定是否把 Service 流量切进来（模型热身未完、或临时过载时摘流量，但**不杀容器**）。
    - **`livenessProbe`**：只查进程/事件循环是否彻底死锁（失败才重启容器）。

#### 3. NVIDIA GPU Operator 与多租户切卡：MIG vs Time-Slicing

在 CI/CD 测试集群里，H100/A100 整卡跑小单元测试太浪费，NVIDIA 通过 **GPU Operator** 统一自动化部署驱动、Container Toolkit、Device Plugin 和 DCGM 监控，并支持两种切卡方案：

| 维度 | **MIG（Multi-Instance GPU）** | **Time-Slicing（时间片共享）** |
| --- | --- | --- |
| **隔离层级** | **硬件级硬隔离**（独立 SM 计算单元、独立显存控制器和显存块、独立故障域） | **软件级时分复用**（共享整卡显存和算力，靠驱动轮转调度） |
| **显存隔离** | 有，一个切片 OOM 绝不影响同卡其他切片 | **无！** 一个测试任务吃爆显存，同卡其他 Pod 跟着 OOM 崩溃 |
| **性能确定性** | 高，延迟和吞吐可预测 | 差，并发一高互相抢算力，延迟剧烈抖动 |
| **硬件门槛** | 仅支持 Ampere/Hopper/Blackwell 等支持 MIG 的数据中心卡（如 A100/H100/B200） | 几乎所有 NVIDIA GPU 通用 |
| **SDET 选型建议** | 适合**精准性能基准测试、多租户隔离回归、小模型并发集成测试** | 只适合**开发调试、极轻功能冒烟、对延迟无要求的低负载任务**；**绝不能在 Time-Slicing 卡上做性能回归门禁！** |

### 3.3 GPU Pod 排障速查清单（现场口述直接套）

在基础 [面试题参考回答 #30](面试题参考回答.md) 的 `get pod → describe Events → logs -p` 基础上，面对 GPU Pod 重点多查四件事：

1. **一直 `Pending`**：除了常规 CPU/内存不足，重点查 `describe pod` 里是不是缺 `nvidia.com/gpu` 空闲卡、少了 GPU 节点 `toleration`、节点 `mig.config` 标签不匹配、或模型权重 `PVC` 跨可用区绑定失败。
2. **区分两种 OOM**：
   - Pod 状态显示 **`OOMKilled` (Exit Code 137)** → 是 **Host 内存**超了容器 `limits.memory`（常见于权重加载到 CPU 内存没及时释放，或预处理缓存爆了），查 `describe pod` 和宿主机 `dmesg -T | grep -i oom`。
   - Pod 状态是 **`Error` (Exit Code 1)**，日志里报 **`CUDA out of memory`** → 是 **GPU 显存**爆了，检查 `gpu_memory_utilization`、`max_model_len`、并发数、或同卡残留僵尸进程。
3. **多卡通信 Hang / `NCCL timeout`**：查 `/dev/shm` 大小（是否默认 64M）、`NCCL_DEBUG=INFO` 日志看卡在握手还是通信、网络插件/RDMA 设备挂载是否正常、防火墙端口与 `NCCL_SOCKET_IFNAME` 网卡名是否配对。
4. **卡住了怎么现场取证**：`kubectl exec -it <pod> -- nvidia-smi` 看显存和算力利用率是不是 0%（0% 常是死锁、Host 瓶颈或等待通信），顺手保存 `kubectl logs`、`describe`、DCGM 指标后再销毁现场。

---

## 4. 专题四：CI/CD 开发、自动化测试框架设计与 QA 方法论

> **定位**：`🟥` 提醒邮件把 `CICD development`、`Automation framework`、`QA methodology` 列成三项独立要求，二面大概率直接出架构设计题。

### 4.1 面向 GPU / AI 推理项目的分层 CI/CD 流水线

AI 推理测试最大的矛盾是：**GPU 贵且慢，但模型和代码天天改**。如果每次 PR 都跑全量多卡精度+压测，排队 8 小时开发直接造反；如果全不跑，精度退化和 OOM 就会漏到发布前。工程标准解法是**三级分层门禁**：

| 流水线层级 | 触发时机 | 耗时目标 | 算力 | 跑什么（具体检查项） | 门禁策略 |
| --- | --- | --- | --- | --- | --- |
| **L1：PR 准入门禁** | 每次 Push / PR | **< 10 分钟** | 纯 CPU（加可选 1 个共享小卡/MIG 切片） | Lint (`ruff`)、类型检查 (`mypy`)、配置/YAML 校验、单元测试、Mock API 契约测试、极小模型或离线核算单测（如 KV 页容量算术校验） | **强阻断**，不过不准合入 |
| **L2：合入后 / 每日构建前冒烟** | Merge 到主干或每数小时批量合测（Merge Queue） | **15–40 分钟** | 单机 1–2 卡 GPU（K8s Ephemeral Job） | 真实镜像构建、拉起推理服务、OpenAI API 全链路（普通/流式/断连/错参）、核心代表模型贪婪解码确定性对齐、轻量性能冒烟 | 失败立刻告警 + 触发自动分诊 Agent / `git bisect` |
| **L3：Nightly / Release 矩阵全量** | 每晚 / 发版前 | **2–8 小时** | 多机多卡 GPU 集群 | **组合矩阵**（CUDA × Driver × PyTorch × Runtime × 重点模型 × 量化档位）、OpenCompass / lm-eval 完整基准、长上下文压力与 4–8 小时 Soak Test（查显存/内存泄漏）、`AIPerf` 性能基线对比 | 生成发布质量报告，P0/P1 精度或 >X% 性能回退阻断发版 |

**CI/CD 工程细节加分点**：
- **缓存与加速**：Docker BuildKit Registry Cache、只读共享盘预热模型权重（切忌每次 Job 从外网重下 60 GB 权重）、变更路径过滤（`paths-filter`，只改文档不触发 GPU 构建）。
- **失败现场自动化打包（Artifact Collection）**：测试失败时在 `finally / always` 阶段自动收集**服务日志、客户端报错、完整启动命令、环境变量、镜像 SHA、Git Commit、`nvidia-smi` 状态**并上传制品库，做到“看一眼就能一键复现”。
- **Flaky Test 治理（面试高频追问！）**：
  - 绝不用全局 `rerun=5` 粉饰太平——掩盖偶发竞态（比如你的异步 H2D Bug！）比直接挂红灯更危险。
  - 标准动作：① 监控每个用例 14 天通过率与抖动率，超过阈值自动打标进入 **Quarantine（隔离区，不阻断 PR 但单独看板追踪并自动建单）**；② 消除常见 Flaky 根因（硬 `sleep(5)` 改成带超时的健康检查轮询、测试间共享端口/临时文件改成动态分配、随机数不固定 seed、进程未清理干净）；③ 对重试过的用例单独记为 **Flaky Pass** 而不是静默算 Green。

### 4.2 核心系统设计题：设计多模型多引擎 AI 推理自动化测试框架

二面若让你在白板/共享屏幕上设计一套测试框架，去自动化验证 `vLLM / TRT-LLM / Ollama` 等多引擎上的开源大模型（精度、功能、性能、稳定性），直接按**五层解耦架构**展开：

```text
ai-inference-test-framework/
├── configs/                  # 1. 声明式配置与矩阵层 (YAML: 模型×引擎×量化×硬件×SLA基线)
│   ├── models/               #    qwen3_32b.yaml, glm5_flash.yaml ...
│   ├── runtimes/             #    vllm.yaml, trt_llm.yaml, ollama.yaml
│   └── suites/               #    pr_smoke.yaml, nightly_full.yaml
├── harness/                  # 2. 环境与生命周期管理层 (Docker / K8s Job / Local Subprocess)
│   ├── launcher.py           #    统一拉起模型服务 + startup健康检查 + 异常保证teardown
│   ├── gpu_allocator.py      #    多卡/pytest-xdist worker 绑卡隔离 + nvidia-smi 监控采集
│   └── artifacts.py          #    失败现场自动打包 (logs + env + repro.sh)
├── clients/                  # 3. 统一协议与压测适配层
│   ├── openai_client.py      #    同步/异步 HTTP & SSE 流式客户端 + 重试/超时/断连模拟
│   └── perf_runner.py        #    封装 vLLM bench / AIPerf 统一输出标准 JSON 指标
├── tests/                    # 4. 分层用例与验证器 (pytest + oracles)
│   ├── conftest.py           #    session/module级 fixture、CLI参数注入、失败钩子截图/收日志
│   ├── functional/           #    API契约、流式、Tool Calling、多模态、异常边界(400/422/超长)
│   ├── accuracy/             #    确定性对齐、logits比对、lm-eval/OpenCompass 门禁封装
│   ├── performance/          #    TTFT/TPOT/ITL P99/Goodput 对比历史基线 (允许置信区间)
│   └── stability/            #    并发压测、长上下文、OOM边界、长时间 Soak 显存泄漏检测
└── reporting/                # 5. 报告、趋势看板与 Agent 分诊对接层
    ├── reporter.py           #    JUnit XML / Allure + 时序指标写入 DB/Grafana 追趋势
    └── triage_hook.py        #    失败事件结构化推送 Webhook / 触发自动分诊 Agent
```

**讲完架构后，主动抛三个体现老手深度的工程权衡**：

1. **为什么把 `launcher` 和 `tests` 彻底解耦？** —— 同一个测试用例（比如“多轮流式对话 + 合法 JSON 约束”），换一份 YAML 配置就能无改动跑在 vLLM、TensorRT-LLM 和 Ollama 上，避免给每个引擎抄三份脚本。
2. **模型启动耗时极长，怎么兼顾隔离性与执行速度？** —— 用 `pytest` 的 **`module` / `session` 级 Fixture** 复用同一个已拉起的推理服务跑完该模型的只读用例；把破坏性测试（OOM 注入、异常 kill、配置变更）单独打 `@pytest.mark.destructive` 标签放到独立生命周期执行，防状态污染。
3. **多卡并行跑测试怎么避免显存互相踩踏？** —— 用 `pytest-xdist` 多进程并发时，通过 `worker_id`（`gw0, gw1...`）在 `conftest.py` 里把每个 Worker 严格绑定到指定 `CUDA_VISIBLE_DEVICES` 和独立监听端口，并在 `yield` 后置清理中用**进程组强杀 + 显存归零检查**确保下一个模型拉起时卡是干净的。

### 4.3 `pytest` 二面高阶实操清单

接续 [面试题参考回答 #34–#35](面试题参考回答.md)，二面常追问这些实战用法：

- **`conftest.py` 钩子与自定义参数**：用 `pytest_addoption` 接 `--runtime=vllm --model=qwen3 --base-url=...`；用 `pytest_runtest_makereport` 在用例失败瞬间自动抓取服务端最后 200 行日志和 `nvidia-smi` 快照附进报告。
- **Factory Fixture**：当用例内部需要动态创建不同参数（比如不同 `max_tokens` 或多个临时文件）的对象且都要自动清理时，Fixture 返回一个工厂函数，内部把创建的对象记进列表，`yield` 后统一回收。
- **`@pytest.mark` 精细调度**：`@pytest.mark.smoke`、`@pytest.mark.gpu_multi`、`@pytest.mark.slow`，配合 `-m "smoke and not gpu_multi"` 实现一套代码支撑三级 CI 流水线。
- **Mock 与依赖隔离**：用 `monkeypatch` 或 `unittest.mock.patch` 精准模拟推理网关返回 `429 Too Many Requests`、`503`、网络超时或 SSE 中途断流，验证客户端重试退避和错误上报逻辑，不必真把服务器搞挂。

### 4.4 QA 方法论快速武装（简洁有力，不背八股）

- **测试计划（Test Plan）六要素**：测试目标与范围（In-scope / Out-of-scope）→ 硬件/软件/模型组合矩阵 → 测试类型与工具（功能/精度/性能/长稳/安全）→ 环境与数据准备 → **准入与准出标准（Entry / Exit Criteria，如 P0/P1 清零、精度偏差在容差内、吞吐回退 < 3%）** → 风险与应急预案。
- **Severity（严重程度）vs Priority（修复优先级）**：Severity 看**技术影响面**（崩溃/数据损坏/精度雪崩 = High）；Priority 看**业务与排期紧迫度**（发版说明里的品牌错字 = Low Severity 但 High Priority；罕见冷门老硬件上的崩溃 = High Severity 但可能 Medium Priority）。
- **逃逸缺陷复盘（Escaped Defect RCA）**：不甩锅给个人，问三个系统问题——① **为什么自动化没拦住**（缺用例、没覆盖该参数组合、还是被 Flaky 重试掩盖）？② **怎么补上永久防线**（把现场复现固化进回归集）？③ **同类风险还能在哪些模型/路径出现**（横向排查）？

### 4.5 综合场景演练：一个云端模型服务升级版本，怎样判断可以发布？

这是把模型评测、性能基准、可靠性、CI/CD 与发布门禁串成一条线的经典二面开放题。**先确认服务对象、流量、硬件和发布要求**，再按下面六个层次展开：

| 层次 | 需要讲清的设计 |
| --- | --- |
| 需求与基线 | 固定模型、权重、tokenizer、精度、运行时和配置；说明测试环境及参考版本。 |
| 正确性 | 按任务选择参考答案、数值容差或任务指标；区分算子数值误差、生成随机性和真实质量退化。 |
| 性能 | 分别看首 token 延迟、生成速度、端到端延迟与系统吞吐；报告负载与长度分布，关注尾部。 |
| 可靠性 | 覆盖超时、取消、重试、服务重启、资源不足、并发与异常输入；检查资源清理和恢复。 |
| 自动化 | 分层安排快速检查与较长回归；保留版本、配置、日志和复现入口，分级告警并明确处理人。 |
| 发布判断 | 先约定可接受阈值；回归出现时区分产品、环境和测试问题，说明证据、处置及剩余风险。 |

- **版本比较前置铁律**：比较版本前，先对齐工具定义、测量窗口、并发、输入输出长度和采样配置。**只报平均值或单次跑分不足以说明稳定改进。**
- **如果题目涉及 Agent（先定角色再展开）**：
  - 先明确：Agent 是**测试工具**、**被测产品**，还是**你要开发的平台**。三者的设计重点不同。
  - **工具型 Agent**：如何验证生成的测试、误报漏报和根因结论？怎样保留复现证据？
  - **产品或平台型 Agent**：如何验证任务完成、工具调用、失败恢复、超时与停止条件？哪些判断需要独立核验？

**完成标准**：10 分钟内给出完整方案；被追问时能落到一个具体测试、指标或失败处理。

---

## 5. 专题五：Python 进阶、Linux/Shell 排障与二面手撕加练库

> **定位**：`🟨` 基础语法题（#1–#25）与 5 道经典手撕题（SDK diff / 斐波那契 / 解压处理 no-log / REST API CRUD / Top N 大文件）见 [面试题参考回答.md](面试题参考回答.md)。下面只补**二面 Senior SDET 级考点和新增手撕题**。

### 5.1 Python 二面进阶高频考点

1. **`asyncio` vs `threading` vs `multiprocessing`（结合大模型压测场景回答）**
   - **I/O 密集且高并发（如同时发 500 个流式 SSE 请求测 vLLM）**：首选 **`asyncio` + `httpx.AsyncClient` / `aiohttp`**。单线程事件循环靠 `epoll` 切换成百上千个连接，内存开销极小，没有多线程上下文切换开销。
   - **GIL 边界别忽略**：如果高并发下客户端还要做重 JSON 解析、Tokenizer 编解码或实时算统计指标，单进程 `asyncio` 依然会被 CPU 占满导致发压失真——这时要像 `AIPerf` 那样**多进程 + 异步（每个进程跑独立 event loop）**。
   - **CPU 密集型**（日志大规模压缩/解析、离线数据预处理）：`multiprocessing` / `ProcessPoolExecutor`。
2. **大日志流式处理与内存控制**
   - 处理几个 GB 的 CI 或推理 Trace 日志时，绝不用 `f.read()` 或 `readlines()` 一次性加载进内存；用**文件迭代 + 生成器（`yield`）**逐行流式过滤聚合，内存占用维持在常数级。
3. **测试工具里调外部命令的最大坑：`subprocess` 僵尸/孤儿 GPU 进程**
   - 用 `subprocess.Popen` 拉起 `vllm serve`（内部会再 `spawn/fork` 多个 GPU Worker 子进程）。如果测试超时只调 `proc.kill()`，只杀掉了父进程，底下的 Worker 变成孤儿继续占着 80 GB 显存，后面所有用例全 OOM！
   - **标准写法**：启动时传 `start_new_session=True` 开独立进程组；超时或 `finally` 清理时先向整个进程组发 `os.killpg(proc.pid, signal.SIGTERM)` 等几秒优雅退出，不退再 `SIGKILL`。
4. **三个高频隐蔽坑**：可变默认参数（`def f(items=[]):` 改成 `None`）、循环里闭包延迟绑定（`lambda i=i: ...`）、跨线程共享非线程安全对象（如 `requests.Session` 建议按线程隔离或用 `httpx`）。

### 5.2 Linux / Shell 排障速查武器库

| 排障现场 | 顺手命令 | 一句话判读要点 |
| --- | --- | --- |
| 端口被占用，新服务起不来 | `ss -tulpn \| grep 8000` 或 `lsof -i :8000` | 直接看 PID 和进程名，避免盲 kill |
| 进程突然消失，怀疑被内核杀 | `dmesg -T \| grep -iE "oom\|killed process"` | 确认是不是 Host 内存 OOM Killer 下手 |
| 看 GPU 实时利用率/显存/温控/进程 | `nvidia-smi` / `nvidia-smi dmon -s pucvmet -d 1` / `nvidia-smi topo -m` | `dmon` 连续采样抓瞬时毛刺与降频；`topo -m` 看 NVLink/PCIe 拓扑 |
| 共享内存不够导致 NCCL/DataLoader 崩 | `df -h /dev/shm` | 容器里看到 64M 基本破案 |
| 同名动态库冲突 / 符号找不到 | `ldd <bin>`、`readelf -d`、`cat /proc/<pid>/maps \| grep <lib>` | 你在 [W1-P2 ELF 诊断](../../推理框架/实践/W1-P2/分析.md) 实战过，直接复用真实经验！ |
| 进程卡死不知道在等啥 | `strace -p <pid>`（系统调用）或 `py-spy dump --pid <pid>`（Python 栈） | 你在 GLM 项目实际用过 `py-spy`，能自然带出真实排障手感 |
| Shell 脚本防坑三件套 | `set -euo pipefail` + `trap cleanup EXIT` + 双引号包裹 `"$var"` | 遇错即停、未定义变量报错、管道错不吞、`EXIT` 时必清临时目录/子进程 |
| 快速从 JSONL/日志里提取统计 | `jq -r 'select(.status=="FAIL") \| .case_id' res.jsonl \| sort \| uniq -c \| sort -rn` | CI 日志分析利器 |

### 5.3 二面新增 5 道高命中手撕题（带精简可手写参考代码）

> 建议把这 5 道题和 [面试题参考回答.md](面试题参考回答.md) 里的 #40–#44 合在一起，考前亲手在空白编辑器敲通一遍。

#### 手撕 A：迷你云端自循环 Agent 执行环（含熔断与重复报错检测）

**考察点**：把 §1 的自循环工程思维落地成干净的 Python 代码——Plan/Act/Verify 闭环、最大步数、报错签名防死循环、完整轨迹记录。

```python
import hashlib
import re
from dataclasses import dataclass, field
from typing import Callable


@dataclass
class VerifyResult:
    passed: bool
    error_log: str = ""


@dataclass
class LoopReport:
    status: str  # "PASSED" | "ESCALATED_STUCK" | "ESCALATED_MAX_STEPS"
    attempts: int
    history: list[dict] = field(default_factory=list)


def normalize_error(log: str) -> str:
    """去掉时间戳、内存地址等易变噪声，再算错误签名用于死循环检测。"""
    cleaned = re.sub(r"\b0x[0-9a-fA-F]+\b", "<ADDR>", log)
    cleaned = re.sub(r"\d{4}-\d{2}-\d{2}[ T]\d{2}:\d{2}:\d{2}(\.\d+)?", "<TS>", cleaned)
    cleaned = re.sub(r"\s+", " ", cleaned).strip()
    return hashlib.sha256(cleaned.encode("utf-8")).hexdigest()[:16]


def run_self_healing_loop(
    task: str,
    propose_patch: Callable[[str, list[dict]], str],
    apply_and_verify: Callable[[str], VerifyResult],
    max_steps: int = 5,
    max_same_error: int = 2,
) -> LoopReport:
    history: list[dict] = []
    consecutive_same = 0
    last_sig: str | None = None

    for step in range(1, max_steps + 1):
        patch = propose_patch(task, history)
        res = apply_and_verify(patch)
        sig = "" if res.passed else normalize_error(res.error_log)
        history.append({
            "step": step,
            "patch": patch,
            "passed": res.passed,
            "error_sig": sig,
            "error_snippet": res.error_log[-500:],
        })
        if res.passed:
            return LoopReport(status="PASSED", attempts=step, history=history)

        if sig == last_sig:
            consecutive_same += 1
        else:
            last_sig = sig
            consecutive_same = 1

        if consecutive_same >= max_same_error:
            return LoopReport(status="ESCALATED_STUCK", attempts=step, history=history)

    return LoopReport(status="ESCALATED_MAX_STEPS", attempts=max_steps, history=history)
```

#### 手撕 B：异步高并发 SSE 流式客户端 + TTFT / ITL / P99 计算器

**考察点**：`asyncio` 并发控制（`Semaphore`）、流式接口计时边界（首个有效 chunk 算 TTFT，相邻 chunk 差算 ITL）、分位数统计。

```python
import asyncio
import math
import time
from dataclasses import dataclass
from typing import AsyncIterator, Callable


@dataclass
class RequestMetrics:
    ok: bool
    ttft_ms: float | None = None
    e2e_ms: float | None = None
    itl_ms: list[float] | None = None
    tokens: int = 0
    error: str = ""


def percentile(values: list[float], p: float) -> float:
    if not values:
        return 0.0
    s = sorted(values)
    idx = max(0, min(len(s) - 1, math.ceil(len(s) * p / 100.0) - 1))
    return s[idx]


async def measure_one(
    prompt: str,
    stream_fn: Callable[[str], AsyncIterator[str]],
    sem: asyncio.Semaphore,
    timeout_s: float = 30.0,
) -> RequestMetrics:
    async with sem:
        t0 = time.perf_counter()
        first_t: float | None = None
        prev_t: float | None = None
        itls: list[float] = []
        count = 0
        try:
            async with asyncio.timeout(timeout_s):
                async for token in stream_fn(prompt):
                    if not token:
                        continue
                    now = time.perf_counter()
                    if first_t is None:
                        first_t = now
                    else:
                        itls.append((now - prev_t) * 1000.0)
                    prev_t = now
                    count += 1
            t_end = time.perf_counter()
            if first_t is None:
                return RequestMetrics(ok=False, error="empty_stream")
            return RequestMetrics(
                ok=True,
                ttft_ms=(first_t - t0) * 1000.0,
                e2e_ms=(t_end - t0) * 1000.0,
                itl_ms=itls,
                tokens=count,
            )
        except Exception as exc:
            return RequestMetrics(ok=False, error=f"{type(exc).__name__}: {exc}")


async def run_benchmark(
    prompts: list[str],
    stream_fn: Callable[[str], AsyncIterator[str]],
    concurrency: int = 8,
) -> dict:
    sem = asyncio.Semaphore(concurrency)
    results = await asyncio.gather(*(measure_one(p, stream_fn, sem) for p in prompts))
    ok = [r for r in results if r.ok]
    ttfts = [r.ttft_ms for r in ok if r.ttft_ms is not None]
    all_itls = [x for r in ok if r.itl_ms for x in r.itl_ms]
    return {
        "total": len(results),
        "success": len(ok),
        "ttft_p50_ms": round(percentile(ttfts, 50), 2),
        "ttft_p99_ms": round(percentile(ttfts, 99), 2),
        "itl_p99_ms": round(percentile(all_itls, 99), 2),
    }
```

#### 手撕 C：GB 级 CI 日志流式解析与错误聚类器

**考察点**：生成器流式读大文件不爆内存、正则提取、`collections.Counter` 聚合同类故障并输出 Top K。

```python
import re
from collections import Counter
from pathlib import Path
from typing import Iterator

LOG_PATTERN = re.compile(
    r"^(?P<ts>\S+\s+\S+)\s+\[(?P<level>INFO|WARN|ERROR)\]\s+(?P<case>\S+):\s+(?P<msg>.+)$"
)


def iter_error_records(log_path: Path) -> Iterator[tuple[str, str]]:
    with log_path.open("r", encoding="utf-8", errors="replace") as f:
        for line in f:
            m = LOG_PATTERN.match(line.strip())
            if m and m.group("level") == "ERROR":
                norm_msg = re.sub(r"\b\d+\b", "<NUM>", m.group("msg"))
                yield m.group("case"), norm_msg


def summarize_ci_errors(log_path: Path, top_k: int = 5) -> dict:
    sig_counts: Counter[str] = Counter()
    case_failures: Counter[str] = Counter()
    for case_id, norm_msg in iter_error_records(log_path):
        sig_counts[norm_msg] += 1
        case_failures[case_id] += 1
    return {
        "top_errors": sig_counts.most_common(top_k),
        "top_failing_cases": case_failures.most_common(top_k),
    }
```

#### 手撕 D：带超时、进程组强杀与指数退避重试的测试命令执行器

**考察点**：GPU 测试 Harness 最核心的工程功底——防孤儿进程占卡 + 可控重试装饰器（只对可重试异常重试，不吞逻辑错）。

```python
import functools
import os
import signal
import subprocess
import time


class TransientError(RuntimeError):
    pass


def retry(max_attempts: int = 3, base_delay: float = 0.5, retry_on=(TransientError,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except retry_on:
                    if attempt == max_attempts:
                        raise
                    time.sleep(base_delay * (2 ** (attempt - 1)))
        return wrapper
    return decorator


def run_cmd_with_group_cleanup(cmd: list[str], timeout_s: float = 60.0) -> tuple[int, str, str]:
    proc = subprocess.Popen(
        cmd,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True,
        start_new_session=True,  # 独立进程组，便于清理子 GPU Worker
    )
    try:
        stdout, stderr = proc.communicate(timeout=timeout_s)
        return proc.returncode, stdout, stderr
    except subprocess.TimeoutExpired:
        os.killpg(proc.pid, signal.SIGTERM)
        try:
            stdout, stderr = proc.communicate(timeout=5)
        except subprocess.TimeoutExpired:
            os.killpg(proc.pid, signal.SIGKILL)
            stdout, stderr = proc.communicate()
        raise TimeoutError(f"Command timed out after {timeout_s}s: {' '.join(cmd)}\n{stderr[-300:]}")
```

#### 手撕 E：用 `pytest` + `monkeypatch` 测试 LLM API 客户端重试与异常边界

**考察点**：不连外网、不靠真实服务端造故障，纯单测验证 `429/503` 重试成功、超过重试上限抛错、`400` 不可重试立刻失败。

```python
from unittest.mock import Mock
import pytest
import requests


def call_llm_with_retry(session: requests.Session, url: str, payload: dict, retries: int = 3) -> dict:
    for attempt in range(retries):
        resp = session.post(url, json=payload, timeout=5)
        if resp.status_code == 200:
            return resp.json()
        if resp.status_code in (429, 500, 502, 503, 504) and attempt < retries - 1:
            continue
        resp.raise_for_status()
    raise RuntimeError("unreachable")


def _make_resp(status: int, body: dict | None = None) -> Mock:
    m = Mock(spec=requests.Response)
    m.status_code = status
    m.json.return_value = body or {}
    if status >= 400:
        m.raise_for_status.side_effect = requests.HTTPError(f"HTTP {status}")
    return m


def test_retry_succeeds_after_transient_429():
    session = Mock(spec=requests.Session)
    session.post.side_effect = [_make_resp(429), _make_resp(503), _make_resp(200, {"text": "ok"})]
    assert call_llm_with_retry(session, "http://fake/v1/chat", {"prompt": "hi"}) == {"text": "ok"}
    assert session.post.call_count == 3


def test_client_error_400_does_not_retry():
    session = Mock(spec=requests.Session)
    session.post.return_value = _make_resp(400)
    with pytest.raises(requests.HTTPError):
        call_llm_with_retry(session, "http://fake/v1/chat", {"prompt": ""})
    assert session.post.call_count == 1
```

---

## 6. 专题六：英文技术口述稿、高频表达与反问清单

> **定位**：`🟨` 中英自我介绍定稿见 [自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md)，其余 5 篇 Behavioral 英文稿见 [面试题参考回答 #46–#50](面试题参考回答.md)。下面补齐**口径校准**、**3 篇二面高频技术英文口述**、**工程词汇速查**和**反问清单**。

### 6.1 对已有英文稿的口径校准状态

- **`✅` 自我介绍（原 #45）**：已从 [面试题参考回答.md](面试题参考回答.md) 移除，独立定稿至 [自我介绍-NVIDIA-SDET.md](自我介绍-NVIDIA-SDET.md)（含中英双语标准版 A 与精简版 B，GLM 初版/扩展与 H2D/D2H 口径已拆清）。
- **`✅` #50 Most Challenging Part**：已于 `2026-12-04` 同步改准至 [面试题参考回答.md](面试题参考回答.md)——聚焦 vLLM V1 异步 H2D 低概率提前消费 Bug、真实异常现象与 `168 × 5` 回归口径。
- **`✅` #47 Do you have any experience about the test?**：已于 `2026-12-04` 同步改准至 [面试题参考回答.md](面试题参考回答.md)——将 `async H2D/D2H transfers` 收敛为 `async H2D transfers`。

### 6.2 二面新增 3 篇核心英文技术口述稿（60–90 秒自然口语版）

#### English Q1：How would you design a cloud-based self-looping AI agent for internal QA/engineering efficiency?

> To be upfront, I haven't built an enterprise-scale cloud agent platform from scratch in production yet, though I use agentic coding workflows heavily in my daily work and I've studied how to engineer them reliably for QA.
>
> To me, the key to making a self-looping agent actually useful—instead of burning tokens—comes down to four pieces:
>
> First, **a deterministic outer workflow with an agentic inner loop**. Triggering, deduplicating CI failures, spinning up environments, and opening a draft PR should be handled by a reliable state machine. The LLM only handles reasoning steps like log triage, writing a repro, or patching a broken test.
>
> Second, **ephemeral cloud sandboxes**. Every task runs in an isolated container or K8s GPU job with least-privilege tokens, read-only model caches, and strict egress limits, so a bad command can never break shared runners.
>
> Third, **an independent verification oracle and circuit breakers**. The agent runs pytest, static checks, or accuracy gates inside the sandbox and self-corrects on failures—but it cannot edit the golden verifier, and if we hit max retries or the same error signature twice, it stops and escalates to a human with a clean summary.
>
> Finally, **an outer evaluation loop**. We trace every run and turn human PR rejections into offline regression benchmarks, measuring pass-at-1, reliability across repeated runs, and real triage time saved.

#### English Q2：How do you test and evaluate a new open-source LLM on an inference runtime like vLLM or TensorRT-LLM?

> I usually break LLM inference testing into four layers: functional contract, accuracy, performance, and stability.
>
> First, for **functional and API contracts**, I verify the OpenAI-compatible endpoints—streaming SSE chunks, stop tokens, structured output, tool calling, multimodal inputs, and invalid edge cases—making sure errors return clean 4xx codes instead of crashing the worker.
>
> Second, for **accuracy**, I start with deterministic decoding—temperature zero and a fixed seed—to compare outputs and top-k logits against a trusted baseline so we catch subtle kernel or quantization bugs early. Then I run standard benchmarks like lm-eval or OpenCompass for overall quality, and use property checks or calibrated LLM-as-a-Judge for open-ended tasks.
>
> Third, for **performance**, I track TTFT, TPOT, tail ITL like P99, throughput, and goodput under SLA. I make sure the benchmark is fair: proper warm-up, realistic arrival patterns, multi-process load generation like AIPerf so the client isn't the bottleneck, and basic sanity checks so we're not measuring fast garbage output.
>
> Finally, for **stability**, I run long-context stress tests, quantization comparisons like AWQ or FP8, and soak tests while monitoring GPU memory and host RAM for leaks or OOM edge cases.

#### English Q3：Walk me through a tough intermittent bug you solved and how you'd guard against it in CI.

> On Qwen3-32B with vLLM V1, we hit a low-probability accuracy bug once async H2D copy was enabled—outputs occasionally had garbled text, empty replies, or unclosed think tags.
>
> The tricky part was the observer effect: once I added tensor dumps to inspect intermediate values, the timing shifted and the bug disappeared. So I built a field-request replay benchmark on the collected customer prompts with deterministic decoding (temperature zero), and added granular async-versus-blocking toggles per copy path. Switching async H2D to blocking made the issue vanish, which narrowed down the search.
>
> By tracing from the first diverging token back through the staging path, I found the root cause: a background CPU thread padded tensors before submitting H2D, and the downstream wait only covered tasks already in the device stream—not the CPU preparation and submission stages. I fixed the dependency tracking in the framework layer without touching the runtime, removed all temporary blocking workarounds, and replayed 168 real prompts for 5 consecutive rounds—840 runs total—with zero recurrence.
>
> To prevent similar regressions in CI, I wouldn't just add retries. I'd add targeted delay-injection synchronization tests and async stress tests under deterministic decoding, run multi-round field-request replay in nightly GPU jobs, and alert on any single-run anomaly instead of masking it.

### 6.3 英文技术口语高频表达速查

#### 面试现场高频沟通句型

| 场景 | 可直接练习的句子 |
| --- | --- |
| 确认问题 | Could you clarify whether you mean the test platform or the model service? |
| 核对理解 | Let me make sure I understood the question correctly. Are you asking about …? |
| 说明贡献 | I was responsible for … . My contribution was …, while the team handled … . |
| 说明证据 | My initial hypothesis was … I checked it by … The evidence showed … |
| 承认边界 | I have not implemented that part myself. I would start by checking … |

#### 高频工程词汇

| 中文意思 | 地道英文工程表达 |
| --- | --- |
| 偶现/不稳定测试 | intermittent bug / flaky test / race condition |
| 观察者效应（加日志就不复现） | observer effect / Heisenbug |
| 最小复现步骤 | minimal reproducible example (MRE) / standalone repro |
| 防作弊（Agent 改测试骗通过） | reward hacking / immutable verification oracle |
| 熔断机制 / 升级给人工 | circuit breaker / escalate to a human (HITL) |
| 隔离区（把不稳定用例摘出主门禁） | quarantine flaky tests / keep the PR gate high-signal |
| 精度回退 / 性能回退 | accuracy regression / performance regression |
| 尾延迟 / 满足 SLA 的有效吞吐 | tail latency (P99 ITL) / goodput under SLA |
| 启动探针 / 就绪探针 | startup probe (for slow model loading) / readiness probe |
| 显存泄漏 / 主机内存超限被杀 | VRAM leak / OOMKilled on host RAM (exit code 137) |
| 质量左移 / 逃逸缺陷复盘 | shift quality left / escaped defect root-cause analysis (RCA) |

### 6.4 反问面试官清单（二面挑 2–3 个，中英文按现场语言切换）

> 更完整的职责/技术深度/工作节奏追问树（Q1–Q10+）见同目录 [反问.md](反问.md)；下面保留 3 条高频中英速用版。

1. **问团队的 AI Agent 提效实战（呼应一面，极显诚意和契合度）**
   - 中文：一面时提到团队在做企业内部提效用的云端自循环 Agent 工程，方便分享一下目前最优先想落地或最头疼的 QA 场景吗（比如 CI 自动分诊、新模型测试生成，还是 Bug 复现）？
   - English: *In the first round, we briefly touched on building cloud self-looping agents for internal QA efficiency. What's the top workflow the team is focusing on right now—like CI auto-triage, test generation for new models, or repro automation—and what's the biggest engineering bottleneck so far?*
2. **问非确定性与模型评测门禁**
   - 中文：团队在验证开源大模型或不同推理引擎（像 vLLM、TRT-LLM、Ollama）时，是怎么在 CI 里平衡“GPU 算力成本”和“精度/性能回归覆盖度”的？
   - English: *When validating open-source models across different runtimes like vLLM, TensorRT-LLM, or Ollama, how does the team balance GPU compute cost against accuracy and performance regression coverage in CI?*
3. **问岗位前 90 天期待**
   - 中文：如果我有幸加入，前 3 到 6 个月最希望我优先攻克哪一块——是新模型/推理测试框架建设、CI/K8s 基建，还是 Agentic QA 自动化？
   - English: *If I join the team, what would be the top priority in the first three to six months—model validation frameworks, K8s/CI test infrastructure, or agentic QA workflows?*
