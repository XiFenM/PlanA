# W4a：SGLang 与推测解码

本周范围和验收依据见[八周冲刺计划 §9A](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，开周选材沿用[增强方案的 W4a 安排](../八周冲刺计划增强方案-AMD岗位.md#weekly-mapping)。

## 完成了什么

<a id="w4a-opening-20261123"></a>

2026-11-23 学习者开启 W4a，确认按下列五个单元推进。第五单元用自己的 GLM-5.3-Flash 项目衔接 MTP。同日开始[单元一](#w4a-u1-opening-20261123)，继续使用讲解页。

单元一已通过[前缀分叉](历史记录/W4a-学习验收记录.md#w4a-u1-prefix-check-20261123)、[保护引用与叶节点淘汰](历史记录/W4a-学习验收记录.md#w4a-u1-lifetime-check-20261123)和[不同匹配粒度下的块哈希](历史记录/W4a-学习验收记录.md#w4a-u1-block-check-20261123)三项检查。
在[双实例综合题](历史记录/W4a-学习验收记录.md#w4a-u1-routing-20261123)中，学习者能根据排队代价和前缀复用收益选择实例，并提出用同一请求比较首 token 延迟。

2026-11-23 学习者确认[单元一结课](历史记录/W4a-学习验收记录.md#w4a-u1-final-mastery-20261123)，同日开启[单元二「SGLang 调度与组批」](历史记录/W4a-学习验收记录.md#w4a-u2-opening-20261123)。

2026-11-25 学习者确认[单元二结课](历史记录/W4a-学习验收记录.md#w4a-u2-final-mastery-20261125)。本单元已通过[请求名额与选批](历史记录/W4a-学习验收记录.md#w4a-u2-admission-check-20261125)、[混合批次的输出归属](历史记录/W4a-学习验收记录.md#w4a-u2-mixed-output-check-20261125)两项变式复查，以及[同负载下比较 SGLang 与 vLLM 的综合题](历史记录/W4a-学习验收记录.md#w4a-u2-comparison-gate-20261125)。

2026-11-28 学习者确认[单元三结课](历史记录/W4a-学习验收记录.md#w4a-u3-final-mastery-20261128)。本单元已通过[编译缓存与位图初值检查](历史记录/W4a-学习验收记录.md#w4a-u3-compile-mask-check-20261126)、[小模型高并发空泡诊断与动态 Schema 缓存规范化复查](历史记录/W4a-学习验收记录.md#w4a-u3-cache-recheck-20261126)，以及[非 NV 加速器移植诊断与 60–90 秒全链口述综合验收](历史记录/W4a-学习验收记录.md#w4a-u3-acceptance-gate-20261128)。

2026-11-30 学习者确认[单元四结课](历史记录/W4a-学习验收记录.md#w4a-u4-final-mastery-20261130)。本单元已通过[并行验证截断与残差重采样无损检查](历史记录/W4a-学习验收记录.md#w4a-u4-check1-and-seg2-20261129)、[期望加速比与临界 τ 检查](历史记录/W4a-学习验收记录.md#w4a-u4-check2-and-acceptance-20261129)，以及[新变体无损判定、线上三现象归因与全链口述综合验收](历史记录/W4a-学习验收记录.md#w4a-u4-acceptance-gate-20261129)。

2026-11-30 学习者确认[单元五结课](历史记录/W4a-学习验收记录.md#w4a-u5-final-mastery-20261130)，W4a 原定五个单元收官。本单元已通过[四派选型与 MTP/EAGLE-3 检查](历史记录/W4a-学习验收记录.md#w4a-u5-check1-and-seg2-20261130)、[2026 并行/无历史演进与 GLM-5.3-Flash 异构回滚检查](历史记录/W4a-学习验收记录.md#w4a-u5-check2-and-acceptance-20261130)，以及[Coding Agent 跨流派评审、现场排障与 90 秒全景口述综合验收](历史记录/W4a-学习验收记录.md#w4a-u5-acceptance-gate-20261130)。

2026-12-02 学习者确认[扩展单元六「并行推测解码专题」结课](历史记录/W4a-学习验收记录.md#w4a-u6-final-mastery-20261202)。本单元已通过[扩散原理与 Medusa/DFlash 魔改预测检查](历史记录/W4a-学习验收记录.md#w4a-u6-check1-and-seg2-20261201)、[DFlash2/DSpark/DSpine 反事实源码诊断与 DLite 选型检查](历史记录/W4a-学习验收记录.md#w4a-u6-check2-and-acceptance-20261202)，以及[组合架构迁移、因果掩码变体与 90 秒全景口述综合验收](历史记录/W4a-学习验收记录.md#w4a-u6-acceptance-gate-20261202)。

<a id="w4a-units-20261123"></a>

## 已确认的五个单元

前三个单元沿用同一批请求。两个请求共用一段长系统提示词，各自问不同的问题，都要求返回指定格式的 JSON。先追输入的 KV，再看两个请求怎样进批，最后看每一步输出怎样满足格式要求。第四单元用一段短草稿理解推测解码，第五单元回到 GLM-5.3-Flash，追一个 MTP 候选 token 怎样产生、怎样被验证。

**本周讲解页的开篇方式。** 周首单元先交代整周安排、贯穿的学习项目和各单元的联系。每个单元先说明要解决的问题、整体思路和一次完整运行的过程，再把同一例子带入代码实践，由实践里遇到的问题引出各个学习节点。[单元一的周导览和机制导入](../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#w4a-overview)

| 单元 | 学习内容 | 面试时要能讲清的问题 |
| --- | --- | --- |
| 1 · [RadixAttention 与前缀缓存](#lesson-plana-jd-w4a-sglang-specdec) | 从第二个请求到达讲起。追 token 前缀匹配、已有 KV 的位置、仍需计算的后缀，以及节点引用计数与淘汰。与 vLLM 按块查找可复用前缀的方式对照。 | 两个请求共享一段提示词，第二个能省掉哪些计算？第一个请求结束后，谁还可能持有这段 KV，何时才能回收？ |
| 2 · [SGLang 调度与组批](#lesson-plana-jd-w4a-sglang-scheduling) | 沿一步调度看等待队列、已有 decode 批次、KV 空间和 token 预算。追新请求的 prefill 如何获配，以及较长的输入如何分块推进，再与 vLLM 的同一场景对照。 | 已有请求正在出词，又来了一条长提示词。哪些工作能进入下一批？这会怎样影响新请求等首字和旧请求等下一个 token 的时间？ |
| 3 · [结构化输出](#lesson-plana-jd-w4a-structured-output) | 用一个带枚举字段的 JSON Schema，看语法如何编译、每条请求如何维护匹配状态、怎样在采样前屏蔽非法 token，以及采样后如何推进状态。分析首次编译与逐步应用 mask 各自的开销。 | 普通采样里分数最高的 token 此刻不符合语法，生成器怎样处理？多条请求复用同一套约束，可能省下哪部分工作？ |
| 4 · [推测解码的正确性与收益](#lesson-plana-jd-w4a-specdec-theory) | 先用短草稿走完一次提出、验证、接受或拒绝。分开讨论贪心解码与随机采样，推导草稿被拒绝后如何补采样以保持目标分布。再用每轮实际提交的 token 数、草稿成本和目标模型验证成本推导加速比。 | 一轮里前两个候选被接受，第三个被拒绝，最后能交付哪些 token？即使接受率高，在什么条件下仍会变慢？ |
| 5 · [从主流推测解码全景到 GLM-5.3-Flash 的 MTP](#lesson-plana-jd-w4a-glm53-mtp) | 从项目做权重映射时跳过的 MTP 权重入手。看公开实现如何组合 token 的 embedding 和上一步的隐藏状态，产生下一位置的候选，再追目标模型的验证、采样和请求状态更新。结合训练时预测的未来位置，比较 MTP 与独立草稿模型怎样提供候选。 | 当时交付的文本模型为什么可以跳过这些权重？如果启用 MTP，第一枚候选 token 从哪里来？候选被拒绝后，哪些结果能够提交？ |

<a id="w4a-unit-5-glm-mtp"></a>

### 单元五从项目里的哪一行开始

项目档案记载，当时在自研芯片上交付的是 GLM-5.3-Flash-Mix 文本推理路径，MTP 未启用。权重审计按规则跳过了 **889 个 MTP 权重键**。这是讲述自己做过的工作时可以引用的事实。[项目概览](../../面试准备/自我准备/projects/GLM5-3-flash-project.md#项目概览) · [权重映射与审计](../../面试准备/自我准备/projects/GLM5-3-flash-project.md#1-建立模型路径与权重映射)

项目的 vLLM 基线记为 `0.30.1rc0`，原权重的具体 revision 待核。课程选用公开的 `zai-org/GLM-5.3-Flash` 做源码对照。其固定配置列有 45 个主干层和 1 个 NextN 预测层。沿公开索引中的 `model.language_model.layers.45.eh_proj.weight`，可以在 vLLM 的 `load_weights` 中找到对应模块，再看它如何把归一化并拼接的 embedding 和隐藏状态投影回隐藏维度。最后接回第四单元的“提出草稿 → 目标模型验证 → 提交结果”。自研芯片启用 MTP 后的接受率和加速比留待实际测量。[公开配置](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/04c4e9e95c5da8862dced7e5056455116f83a7e0/config.json) · [同版公开权重索引](https://huggingface.co/zai-org/GLM-5.3-Flash/resolve/04c4e9e95c5da8862dced7e5056455116f83a7e0/model.safetensors.index.json)

## 凭什么算完成

- **SGLang 三个机制。** 前缀缓存、调度、结构化输出各对应固定版本的源码，各用一个新情境独立解释或预测。前缀缓存和调度还要在相同请求条件下说清与 vLLM 的实现差异和取舍。
- **推测解码的推导。** 能说明随机采样为何保持目标模型的输出分布，写清速度估算的假设，并举出接受率低或草稿太贵时无法获益的反例。
- **推测解码的实现。** 能从 GLM-5.3-Flash 的一条公开 MTP 权重追到草稿生成、目标模型验证和结果提交，说明 MTP 的训练目标与推理用途，以及它和独立草稿模型的差别。项目经历按已交付的范围陈述。

**本周与前课的连接。** 复用 [W3 的 KV 分页与生命周期](W3.md#w3-u2-final-mastery-20261106)和 [W4 单卡调度与 trace 判读](历史记录/W4-学习验收记录.md#w4-u2-final-mastery-20261112)。增强重点是把 W4 已测过的首 token 延迟、相邻输出间隔和吞吐放回新场景，判断某项改动可能省在哪一步。W4 的测量配置关闭了前缀缓存和推测解码。本周先用本地固定源码和纸面推导学习，实际性能结论随相应设备上的受控对照记录。开源贡献沿用此前的暂缓安排。

**随单元查阅的资料**

| 单元 | 固定来源 |
| --- | --- |
| 1–3 | SGLang v0.5.17（`2948168`）的 [RadixCache](https://github.com/sgl-project/sglang/blob/29481685462732237d80d86076d6563e1f658102/python/sglang/srt/mem_cache/radix_cache.py#L352)、[Scheduler](https://github.com/sgl-project/sglang/blob/29481685462732237d80d86076d6563e1f658102/python/sglang/srt/managers/scheduler.py#L2925)、[XGrammar 的 token 状态与 mask](https://github.com/sgl-project/sglang/blob/29481685462732237d80d86076d6563e1f658102/python/sglang/srt/constrained/xgrammar_backend.py#L92)。用 vLLM v0.26.0（`568afb3`）的[前缀块缓存](https://github.com/vllm-project/vllm/blob/568afb3a13806beb53bb2e6bd518269357b237c0/vllm/v1/core/block_pool.py#L198)和[调度入口](https://github.com/vllm-project/vllm/blob/568afb3a13806beb53bb2e6bd518269357b237c0/vllm/v1/core/sched/scheduler.py#L425)对照。 |
| 4 | Leviathan 等人的[推测解码原始论文](https://proceedings.mlr.press/v202/leviathan23a.html)，用于随机接受、拒绝后的分布与速度模型。 |
| 5 | GLM 专题使用固定的公开 vLLM 提交 `d7ada3aace`。从 [MTP 权重加载](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/models/glm5next/common/mtp.py#L290)进入[预测层前向](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/models/glm5next/common/mtp.py#L80)和[草稿分数](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/models/glm5next/common/mtp.py#L176)。在同一提交追[候选生成](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/v1/worker/gpu_model_runner.py#L4743)、[使用目标模型 logits 验证采样](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/v1/worker/gpu_model_runner.py#L3454)与[请求状态更新](https://github.com/vllm-project/vllm/blob/d7ada3aace051fecec553c185225db2259c2ac6a/vllm/v1/core/sched/scheduler.py#L2110)。[DeepSeek-V3 技术报告 §2.2](https://arxiv.org/html/2412.19437v2#S2.SS2)作为 MTP 训练目标的原理对照。 |

<a id="lesson-plana-jd-w4a-sglang-specdec"></a>

### 单元一 · RadixAttention 与前缀缓存

- **Lesson ID** 为 `plana-jd-w4a-sglang-specdec`，单元一沿用本周原有候选标识。所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#program-plana-jd-ai-framework-4w)，阶段为 `complete`，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u1-final-mastery-20261123)。
- **讲解页**沿两个共享系统提示词的请求，串起输入、匹配、接续计算、引用与淘汰、vLLM 对照。[单元一讲解页](../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html)

| 目标 | 理解与源码依据 |
| --- | --- |
| `w4a-u1-o1-prefix` · 划定复用边界 | 对新请求独立判断哪些 token 位置能复用 KV，结合固定源码解释 token ID、已缓存槽位索引和本轮前向输入的关系。 |
| `w4a-u1-o2-lifetime` · 解释引用与淘汰 | 沿 SGLang 的引用计数和淘汰路径，在共享请求结束或显存吃紧时说明哪些位置仍受保护。 |
| `w4a-u1-o3-compare` · 比较前缀索引 | 对同一组请求和明确的分页条件，比较 SGLang 与 vLLM 的前缀复用粒度、代价与适用范围。 |

<a id="w4a-u1-opening-20261123"></a>

**2026-11-23 开课。** 已给出[两条请求的 token 对齐](../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#node-1)、[查到槽位后怎样计算后缀](../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#node-2)和[检查 1](../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-1)。用 W4 固定的 [Qwen 分词器与模板](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct/tree/989aa7980e4cf806f80c7fef2b1adb7bc71aa306)在 CPU 核得 A、B 分别有 21 和 20 个输入 token，前 12 个 ID 相同。缓存驻留与槽号属于教学设定，命中后的工作划分按 SGLang v0.5.17 源码推演。

<a id="lesson-plana-jd-w4a-sglang-scheduling"></a>

### 单元二 · SGLang 调度与组批

- **Lesson ID** 为 `plana-jd-w4a-sglang-scheduling`，所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，阶段为 `complete`，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u2-final-mastery-20261125)。
- **讲解页**沿同一张卡上的两条请求，追新请求从入队到前向以及旧请求何时继续出词。主线采用 SGLang v0.5.17，与 vLLM v0.26.0 的调度对照。[讲解页与固定源码入口](../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#spine)

| 目标 | 理解与源码依据 |
| --- | --- |
| `w4a-u2-o1-admission` · 判断本轮执行谁 | 沿请求入队、prefill 准入和批次选择，在新条件下解释请求名额、KV 空间与 token 预算怎样影响本轮前向。 |
| `w4a-u2-o2-batch` · 解释分块与混合组批 | 根据实际入批的请求和输入位置，判断长提示词怎样续算、何时能交付首个生成 token，以及已有 decode 请求本轮能否前进。 |
| `w4a-u2-o3-compare` · 比较 SGLang 与 vLLM | 在相同请求与明确配置下比较两套调度器的选择，解释对新请求 TTFT 和旧请求 ITL 的影响，说明怎样从批次和计时记录验证。 |

<a id="lesson-plana-jd-w4a-structured-output"></a>

### 单元三 · 结构化输出

- **Lesson ID** 为 `plana-jd-w4a-structured-output`，所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，阶段为 `complete`（2026-11-28 经用户确认结课，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u3-final-mastery-20261128)），固定源码基线为本地 SGLang v0.5.17（`29481685462732237d80d86076d6563e1f658102`）。
- **讲解页**沿复习助手同组请求的带枚举 JSON Schema，串起编译缓存、采样前 bitmask 拦截、状态推进与性能账本，并附[面试高频问答与反背书口述](../../课程网页/八周计划/plana-jd-w4a-structured-output.html#interview)。[讲解页与固定源码入口](../../课程网页/八周计划/plana-jd-w4a-structured-output.html#intro)

| 目标 | 理解与源码依据 |
| --- | --- |
| `w4a-u3-o1-compile-cache` · 编译与缓存复用 | 解释 JSON Schema 怎样编译为只读语法对象，以及多条请求共用同一 Schema 时的后台异步编译、缓存命中与每请求独立状态机。 |
| `w4a-u3-o2-mask-advance` · 位图拦截与状态推进 | 沿固定源码追清每步锁页 bitmask 分配与填充、非阻塞 H2D、采样前原地写 −∞，以及采样后推进状态机与终结判断。 |
| `w4a-u3-o3-overhead` · 开销拆解与取舍 | 拆解首次编译、缓存命中、CPU 填表 / H2D / GPU 掩码以及 overlap 与跳转对 TTFT 和吞吐的影响，能在新场景下诊断与取舍。 |

<a id="lesson-plana-jd-w4a-specdec-theory"></a>

### 单元四 · 推测解码的正确性与收益

- **Lesson ID** 为 `plana-jd-w4a-specdec-theory`，所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，阶段为 `complete`（2026-11-30 经用户确认结课，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u4-final-mastery-20261130)），固定方法基线为 Leviathan 等 *Fast Inference from Transformers via Speculative Decoding*（ICML 2023, PMLR v202 / `arXiv:2211.17192v2`）。
- **讲解页**沿一段普通英文短草稿，依次走完并行验证、随机拒绝采样严格无损证明、期望加速比推导与大批量带宽边界，并附[面试高频问答与反背书口述](../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#interview)。[讲解页与资料入口](../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#intro)

| 目标 | 理解与推导依据 |
| --- | --- |
| `w4a-u4-o1-loop` · 草稿提议与并行验证 | 走通“草稿提议 γ 枚 → 目标模型单次并行前向出 γ+1 份分布 → 逐位接受/拒绝截断 + 末位补采 1 枚”，解释每轮交付 1 到 γ+1 枚的因果与 KV 回滚。 |
| `w4a-u4-o2-distribution` · 随机拒绝采样无损性 | 推导接受概率 min(1, p/q) 与残差分布 norm(max(0, p−q))，证明输出分布严格等于目标模型 p，并能识别破坏无损性的反例。 |
| `w4a-u4-o3-speedup` · 期望收益与工程边界 | 基于接受率 α、步数 γ 与耗时比 c 推导期望交付量与理论加速比，说清带宽与批大小假设，举出高接受率仍变慢的反例。 |

<a id="lesson-plana-jd-w4a-glm53-mtp"></a>

### 单元五 · 从主流推测解码全景到 GLM-5.3-Flash 的 MTP

- **Lesson ID** 为 `plana-jd-w4a-glm53-mtp`，所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，阶段为 `complete`（2026-11-30 经用户确认结课，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u5-final-mastery-20261130)），固定基线为 2025–2026 主流推测解码论文（EAGLE-3 / DeepSeek-V3 MTP / DFlash / DSpark / DSpine / DLite）、本地 SGLang `43a3f956` 与 vLLM `d7ada3aa` 源码，以及只读项目档案 [GLM5-3-flash-project.md](../../面试准备/自我准备/projects/GLM5-3-flash-project.md) §9–§10。
- **讲解页**先建立主流推测解码四派全景与选型坐标，再拆无参数检索、原生 MTP vs EAGLE-3 与 2026 并行/无历史新浪潮，最后落回 GLM-5.3-Flash 第 45 层异构 MTP 工程实战，并附[面试高频问答与反背书口述](../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#interview)。[讲解页与资料入口](../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#intro)

| 目标 | 理解与工程依据 |
| --- | --- |
| `w4a-u5-o1-landscape` · 主流流派与选型坐标 | 按“草稿来源 × 串/并行 × 草稿 KV”归类四大流派，能针对低并发代码、高并发 MoE 与长上下文 Agent 场景选型并说明代价。 |
| `w4a-u5-o2-mechanisms` · 代表路线机制对比 | 讲清无参数派（N-gram/Suffix）、特征串行派（DeepSeek 原生 MTP vs EAGLE-3）与 2026 并行/无历史派（DFlash → DSpark/DSpine → DLite）各自解决的痛点与结构差异。 |
| `w4a-u5-o3-glm53-mtp` · GLM-5.3-Flash 异构 MTP 实战 | 结合固定源码与本人项目档案，讲清第 45 层 MTP 归属与权重加载、KDA/KPool 异构状态回滚、三类典型故障及吞吐口径判读。 |

<a id="lesson-plana-jd-w4a-parallel-specdec"></a>

### 单元六（扩展）· 并行推测解码专题

- **Lesson ID** 为 `plana-jd-w4a-parallel-specdec`，所属 Program 为[八周证据冲刺](../高级AI框架开发工程师-八周证据冲刺计划.md#9a-w4asglang-与-speculative-decoding)，阶段为 `complete`（2026-12-02 经用户确认结课，见[结课结论](历史记录/W4a-学习验收记录.md#w4a-u6-final-mastery-20261202)），固定基线为 Medusa（`arXiv:2401.10774`）、BD3-LM（`arXiv:2503.09573`）、DFlash（`arXiv:2602.06036`）、DSpark（`arXiv:2607.05147`）、DSpine（`arXiv:2609.36173`）、DLite（`arXiv:2610.23787`）以及本地 vLLM `d7ada3aa`（`qwen3_dflash.py`、`qwen3_dflash2.py`、`qwen3_dspark.py`、`adaptive_verification.md`、`adaptive_verification.py`、`lora_utils.py`）与 SGLang `43a3f956`。
- **讲解页**分两页呈现：[第 1 页（扩散基础、Medusa vs DFlash 与融合 GEMM）](../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#intro)与[第 2 页（DFlash2/DSpark/DSpine、DLite、串讲验收与面试高频问答）](../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#interview)。

| 目标 | 理解与工程依据 |
| --- | --- |
| `w4a-u6-o1-diffusion-medusa` · 扩散基础与 Medusa 对照 | 从零讲清离散掩码/块扩散原理、推测解码为何只需 1 步去噪，以及 Medusa 多头并行的计算流与头间独立短板。 |
| `w4a-u6-o2-dflash-family` · DFlash 系张量流拆解 | 走通并对比 DFlash、DFlash2、DSpark、DSpine 的张量级计算流，准确说清后三者修补“块尾衰减”的算子落点与工程代偿。 |
| `w4a-u6-o3-dlite-tradeoff` · DLite 无历史与六方案选型 | 讲清 DLite 无历史草稿 KV 的局部并行 + 隐空间顺序头流程，并能在低并发延迟、高并发吞吐与长上下文 Agent 场景下完成六大并行方案选型。 |

## 还缺哪些没完成

W4a 原定五个单元与扩展单元六「并行推测解码专题」均已完成结课；本周无剩余必学单元，保留“理论推导、逐算子源码锚点与既有项目档案复盘、不含新增真机 benchmark”的证明边界。
