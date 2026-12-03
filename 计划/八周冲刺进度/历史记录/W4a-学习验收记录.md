# W4a 学习验收记录

<a id="w4a-u1-prefix-check-20261123"></a>

### 单元一 · 前缀分叉后的 KV 复用（2026-11-23）

学习者在[检查 1](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-1)中独立判断 C 可以复用 A 的第 1–4 个位置，并解释了第 5 个 token 改变后，为何相同 ID、相同位置的后缀也要在新的上文中重新做前向。该变式通过，参考要点已放回原题。

随后沿 A、B 的例子讲到[保护引用与叶节点淘汰](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#node-3)。图中的槽位计数按 SGLang v0.5.17 设备端实现推演。[检查 2](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-2)已提出，待学习者说明两条请求先后结束时的回收条件。

<a id="w4a-u1-lifetime-check-20261123"></a>

### 单元一 · 保护引用与叶节点淘汰（2026-11-23）

学习者在[检查 2](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-2)中独立说明了 B 结束后 D 仍持有一份保护引用。D 也结束后，共享前缀还要等最后一个驻留子节点被淘汰才具备回收条件，是否继续回收取决于还缺多少槽位。引用与淘汰这一项目标通过。

<a id="w4a-u1-block-check-20261123"></a>

### 单元一 · 不同匹配粒度与块哈希（2026-11-23）

学习者在[检查 3](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-3)中独立判断了首次在第 20 个位置分叉时的复用边界。SGLang 每页 1 个 token 可复用前 19 个位置，vLLM 按 16 个 token 整块查找可复用前 16 个位置。学习者用第二块哈希的变化解释了第三块即使 ID 相同也无法单独命中。

学习者随后追问两种实现采用相同粒度时的区别。讲解页补上了[同粒度下的树、块哈希和回收方式](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#add-4-1)，并沿 A、B 的请求做了[单元串讲](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#synthesis)。

<a id="w4a-u1-routing-20261123"></a>

### 单元一 · 缓存命中与排队之间的取舍（2026-11-23）

学习者在[双实例综合题](../../../课程网页/八周计划/plana-jd-w4a-sglang-specdec.html#q-a1)中独立写明，甲排队后复用讲义的 2,048 个位置，乙可以立刻为整条输入做前向。学习者按排队代价与省下的前向时间选择实例，并提出向两台分别发同一请求、比较首个生成 token 的到达时间。这个新场景的书面技术验收通过。

反馈进一步明确，两条路径实际 prefill 耗时之差用于估算命中收益。复测时要分别记录客户端 TTFT，每轮恢复甲、乙各自的初始缓存和排队条件。

<a id="w4a-u1-final-mastery-20261123"></a>

**2026-11-23 最终结课结论。** 学习者确认 W4a 单元一「RadixAttention 与前缀缓存」结课，阶段登记为 `complete`。[前缀分叉](#w4a-u1-prefix-check-20261123)、[保护引用与淘汰](#w4a-u1-lifetime-check-20261123)、[两种索引的复用边界](#w4a-u1-block-check-20261123)和[缓存命中与排队取舍](#w4a-u1-routing-20261123)均已通过独立作答验收。

<a id="w4a-u2-opening-20261123"></a>

### 单元二 · 从运行批次追到本轮前向（2026-11-23）

学习者确认开始「SGLang 调度与组批」。[新讲解页](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#intro)先沿复习助手的一轮调度走完全流程，再对照 SGLang v0.5.17 的普通单卡循环，追 A 继续生成、B 分块读入提示词时的批次与输入位置。页面中的 token 数按源码和给定条件推演。[检查 1](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-1)已提出，待独立作答。

<a id="w4a-u2-admission-followup-20261125"></a>

**2026-11-25 请求名额与选批。** 学习者在检查 1 中认出了 prefill 优先的分支，但将仍在等待名额的 B 当作已经获准的请求。反馈沿准入和选批两步解释了这一轮为何由 A 做 decode。改用两个名额的[检查 2](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-2)复核独立判断。

<a id="w4a-u2-admission-check-20261125"></a>

**2026-11-25 准入复查通过。** 学习者在[两个名额的变式](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-2)中明确要核对 C 的请求是否结束、是否已退出运行批次并释放名额，据此判断 B 获准还是继续排队。反馈说明了 B 获准后先进入 prefill 批次，处理完提示词且还要生成时再并入运行批次。随后沿同一个长请求讲到[分块续算与混合组批](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#node-3)。

<a id="w4a-u2-mixed-output-followup-20261125"></a>

**2026-11-25 混合批次的输出归属。** 学习者在[检查 3](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-3)中识别出 A 的一枚 decode 输出，并提出查 `decoding_reqs` 核对 D 是否参与本轮。反馈区分了 B 轮前的输出长度和本轮处理最后一块后可能追加的首 token。[检查 4](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-4)用明确的输入区间复核这个时间点。

<a id="w4a-u2-mixed-output-check-20261125"></a>

**2026-11-25 输出归属复查通过。** 学习者在[检查 4](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-4)中根据第 800 位是提示词末尾，独立指出 B 的输出长度由 0 变为 1。A、D 各完成一步 decode，全批应追加 3 个 token，因此合计为 2 的日志与逐请求记录不符。

<a id="w4a-u2-comparison-gate-20261125"></a>

**2026-11-25 同负载调度对照通过。** 学习者在[综合题](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#q-a1)中解释，B 首次获准且只剩 500 个输入位置时，两边的 A 都生成 1 个 token。SGLang 的混合批次给 B 排入 496 个位置，vLLM 的分块 prefill 给 B 排入全部 500 个位置，B 只有在后一种配置中能于第一轮产出首 token。学习者提出在客户端比较 B 的 TTFT 和 A 的 ITL。此项按书面推演与测量方案验收，参考回答补充了两端的缓存初态和到达负载怎样对齐。

<a id="w4a-u2-final-mastery-20261125"></a>

**2026-11-25 最终结课结论。** 学习者补充讲解页后，确认 W4a 单元二「SGLang 调度与组批」结课，阶段登记为 `complete`。[请求准入与选批](#w4a-u2-admission-check-20261125)、[分块与混合批次的输出归属](#w4a-u2-mixed-output-check-20261125)和[同负载下两种调度器的取舍与验证方案](#w4a-u2-comparison-gate-20261125)均已通过验收。课后复习可直接查看[讲解页中的面试问题与口述回答](../../../课程网页/八周计划/plana-jd-w4a-sglang-scheduling.html#interview)。

<a id="w4a-u3-opening-20261126"></a>

### 单元三 · 语法编译缓存与采样前位图拦截（2026-11-26）

学习者确认开启「结构化输出」（固定基线 SGLang v0.5.17 `29481685462732237d80d86076d6563e1f658102`）。[新讲解页](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#intro)沿复习助手带枚举字段的 JSON Schema，讲完[节点 1（后台异步编译、缓存复用 `CompiledGrammar` 与独立 `GrammarMatcher`）](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#node-1)和[节点 2（锁页 `int32` 位图、跳过非约束行、非阻塞 H2D 与 Triton 原地置 −∞）](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#node-2)。[检查 1](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-1)已提出，待学习者作答。

<a id="w4a-u3-compile-mask-check-20261126"></a>

**2026-11-26 编译缓存与位图初值检查通过。** 学习者在[检查 1](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-1)中首答无提示通过两问：(a) 说明同 Schema 命中缓存后经 `copy()` 拿到独立 `GrammarMatcher` 进度状态、不同 Schema 字符串进后台线程池与 `grammar_queue` 异步轮询；(b) 准确推导出初值改 `0` 后，非约束请求 C 未被填表保留全 `0`，被 Triton kernel 全部掩码为 −∞。随后追加[节点 3（状态推进、终结与回退）](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#node-3)、[节点 4（开销账本与延迟采样 overlap）](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#node-4)与[检查 2](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-2)。

<a id="w4a-u3-overhead-followup-20261126"></a>

**2026-11-26 开销诊断补差与复查。** 学习者在[检查 2](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-2)中 (b) 问首答通过，准确指出几百条复杂嵌套请求在 CPU 串行填 bitmask 的耗时超过小模型 GPU 并行前向窗口、导致采样等待空泡并提出缩减批大小缓解；(a) 问把动态 `"title"` 引起的缓存失效与后台冷编译误归因到了运行时 `update_regex_vocab_mask()` 填表开销。反馈补正了冷编译缓存键 `("json", key_string)` 与热路径填表的区分，提出[检查 3](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-3)复核冷编译与规范化边界。

<a id="w4a-u3-cache-recheck-20261126"></a>

**2026-11-26 缓存规范化复查通过，进入串讲与综合验收。** 学习者在[检查 3](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-3)中准确区分：场景甲只是字符串序列化格式变动，服务端规范化后可统一命中缓存救回 TTFT；场景乙每次塞入不同 `enum` 改变了约束内容，规范化仍无法命中，耗时落在 Schema 冷编译阶段，且长期运行会令 `self.cache` 持续膨胀占内存。检查 2 与检查 3 均已关闭，随后给出[导师串讲](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#synthesis)与两道综合验收题（[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-a1)、[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-a2)）。

<a id="w4a-u3-acceptance-gate-20261128"></a>

**2026-11-28 综合验收评审通过，进入结课确认。** 学习者独立完成[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-a1)与[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#q-a2)：(1a) 准确追溯到 `}` 后收尾阶段 `GrammarMatcher` 未在 bitmask 中只留 EOS 为 `1`，并提出核查 `GrammarMatcher` 与更新/拷卡后的 bitmask，导师补准了初始化 `TokenizerInfo` 的 `stop_token_ids`/`vocab_size` 对齐这一上游根因；(1b) 准确指出去 `pin_memory=True` 导致同步阻塞拷贝拖慢 CPU 调度，以及把 logits 拷回 CPU 掩码再拷回会放大传输量、CPU 掩码变慢并彻底打断前向与掩码的 overlap，导师校准了位图相对 FP32 logits 的压缩比为 1/32（往返 D2H+H2D 约 64 倍）而非 1/4；(2) 文字口述完整串起编译缓存与独立 `GrammarMatcher`、锁页异步 bitmask 掩码、EOS 收尾、前向/填表 overlap 及冷 Schema/小模型高并发两个变慢边界，导师顺手补提示了口述中可顺带点明 `accept_token()` 推进、XGrammar 预计算与 `future_map` 显存接棒。三项目标的理解与源码对应证据充分，无必需阻塞项；两道验收题已关闭并补充[面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#interview)。

<a id="w4a-u3-final-mastery-20261128"></a>

**2026-11-28 最终结课结论。** 学习者明确确认关闭 W4a 单元三「结构化输出」，阶段登记为 `complete`。[编译缓存与位图初值检查](#w4a-u3-compile-mask-check-20261126)、[开销诊断补差与缓存规范化复查](#w4a-u3-cache-recheck-20261126)和[非 NV 加速器移植诊断与全链口述综合验收](#w4a-u3-acceptance-gate-20261128)共同覆盖三项目标，阻塞项为 0，保留前述两处细节校准及“B 级源码与理解验收、不含真机实测”的证明边界；未提供用户确认的实际学习时长，本次不登记。课后复习可直接查看[讲解页中的面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-structured-output.html#interview)。

<a id="w4a-u4-opening-20261128"></a>

### 单元四 · 并行验证与随机拒绝采样的严格无损性（2026-11-28）

学习者确认开启「推测解码的正确性与收益」（主线方法基线：Leviathan 等 ICML 2023 / `arXiv:2211.17192v2`）。[新讲解页](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#intro)沿普通英文短草稿 `"KV cache keeps past"` + 3 枚草稿，讲完[节点 1（因果掩码并行验证、贪心截断替换与 Roofline 动机）](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#node-1)和[节点 2（削峰填谷拒绝采样规则与分布严格等价推导）](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#node-2)。[检查 1](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-1)已提出，待学习者作答。

<a id="w4a-u4-check1-and-seg2-20261129"></a>

**2026-11-29 检查 1 通过，补充讨论与通用推导，推进至节点 3–4 与检查 2。** 课中讨论澄清了目标模型微型 prefill + 全位置 `lm_head`、末位新词接力下一轮起点、草稿 KV 维护与回滚，以及残差补采的双重工程/数学目的，均已收入[节点 1 补充](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-1-1)与[节点 2 补充](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-2-1)（含改从原始分布 `p` 补采的通用偏差推导与精确分界 `q(x)/p(x) ≷ β`）。学习者在[检查 1](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-1)两问均通过：(a) 准确说明 `x_2` 依赖已拒的 `x_1` 必须截断作废，且只喂 `[x_0, x_1, x_2]` 因未见 `x_3` 而无法产奖励词、最多交付 3 词；(b) 准确算出改从原始 `p` 补采时 `weights` 升至 `0.14 > 0.10`、`values` 偏低，导师微调了记号（乘的是整步总拒绝概率 `1 - β`）并用通用推导细化了分界条件。检查 1 已关闭；随后新增[节点 3（期望交付词数与壁钟加速比）](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#node-3)、[节点 4（大 batch 算力受限与 Roofline 拐点）](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#node-4)及[检查 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-2)，待学习者作答。

<a id="w4a-u4-check2-and-acceptance-20261129"></a>

**2026-11-29 检查 2 通过，进入导师串讲与综合验收。** 课中学习者主动纠偏了节点 4 中“ITL”指标措辞（厘清推测解码真正压低的是单请求 TPOT / 抬高单请求输出速率，而单轮变长成批吐字反而可能抬高相邻 chunk 间隔与高分位 ITL）并揪出了网页符号色槽误用 bug，均已原地修正。学习者在[检查 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-2)两问均通过：(a) 准确算出 `γ=1`（`E=1.50`、`1.20×`）优于 `γ=4`（`E=1.9375`、`0.96875×`），并讲清草稿成本线性上涨与等比边际递减的矛盾；(b) 准确反推出 `τ > 2.383` 跌破 `1×`，解释了高并发算力受限拉高 `τ` 导致吞吐倒挂，并提出实测 `τ=3.0` 时调低 `γ` 或关闭推测解码的策略。课中追问的最优 `γ*` 边际准则与 `α` 的离线/在线获取方式已写入[节点 3 补充](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-3-1)；检查 2 已关闭，随后追加[导师串讲](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#synthesis)与[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-a1)、[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-a2)，待学习者作答。

<a id="w4a-u4-acceptance-gate-20261129"></a>

**2026-11-29 综合验收评审通过，进入结课确认。** 课中追加了 SGLang（`AdaptiveController`）与 vLLM（`num_speculative_tokens_per_batch_size` / `enable_adaptive_verification`）动态步数源码核对，以及长上下文 GQA Attention 与 `lm_head`/FP32 logits 读写开销扩展（收入[节点 4 补充](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-4-1)）。学习者独立完成[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-a1)与[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#q-a2)：(1a) 准确判定方案甲放宽接受率破坏无损，并在方案乙中独立揪出“草稿改贪心后实际分布变为 100%-0% one-hot，若验证侧仍沿用旧分布则无法对齐、破坏无损”这一核心错位坑，导师补足了镜像结论（只要验证侧同步将 `q` 置为 one-hot，套回原规则依然严格无损，也是 N-gram / 贪心 MTP 保无损的原理）；(1b) 准确归因三处线上监控现象——代码补全与创意写作的接受率差异、`1 + γc` 串行草稿耗时拉长相邻 chunk 间隔（ITL）、以及高峰并发冲过 Roofline 拐点吃掉收益；(2) 口述完整覆盖 decode 访存瓶颈与并行验证、非贪心削峰填谷无损原理、低并发 `E[#tokens]/(1+γc)` 与高并发验证膨胀两类变慢边界，以及降 TPOT 不降 ITL 的指标口径，导师仅建议面试时顺手报出 `min(1, p/q)`、`norm(max(0, p-q))` 与 `1/(1-α)` 三个精炼锚点。三项目标理解与定量推导证据充分，阻塞项为 0（证明边界：理论推导、理解验收与 vLLM/SGLang 源码口径核对，不含真机实测与 GLM-5.3-Flash MTP 实码）；两道验收题已关闭并补充[面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#interview)，整页语言终审通过，待学习者确认关闭。

<a id="w4a-u4-final-mastery-20261130"></a>

**2026-11-30 最终结课结论。** 结课前学习者又追问并补齐了两处底层数学细节，均已收进讲解页并通过语言审查：一是总拒绝率 `1 - β` 的全概率含义、被拒高估词绝不会被残差分布再抽中，以及 `R_{≠x}·p'(x) ≡ (1 - β)·p'(x)` 恒等式（[节点 2 补充 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-2-2)）；二是每轮交付词数期望的教科书定义展开与非负整数尾概率期望公式的严格等价推导（[节点 3 补充 2](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#add-3-2)）。学习者随后明确确认关闭 W4a 单元四「推测解码的正确性与收益」，阶段登记为 `complete`。[检查 1 与通用偏差推导](#w4a-u4-check1-and-seg2-20261129)、[检查 2 与最优步数/在线追踪](#w4a-u4-check2-and-acceptance-20261129)以及[综合验收与框架源码校准](#w4a-u4-acceptance-gate-20261129)共同覆盖三项目标，阻塞项为 0，保留“理论推导、理解验收与 vLLM/SGLang 源码口径核对，不含真机实测与 GLM-5.3-Flash MTP 实码”的证明边界；未提供用户确认的实际学习时长，本次不登记。课后复习可直接查看[讲解页中的面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-specdec-theory.html#interview)。

<a id="w4a-u5-opening-20261130"></a>

### 单元五 · 主流推测解码全景与 GLM-5.3-Flash 的 MTP（2026-11-30）

学习者确认按扩展方案开启「从主流推测解码全景到 GLM-5.3-Flash 的 MTP」（基线：2025–2026 主流论文、本地 SGLang `43a3f956` 与 vLLM `d7ada3aa` 源码，以及本人项目档案 `GLM5-3-flash-project.md` §9–§10）。[新讲解页](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#intro)已交付[节点 1（主流推测解码四派全景地图）](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#node-1)和[节点 2（无参数派与 DeepSeek 原生 MTP vs EAGLE-3）](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#node-2)。[检查 1](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-1)已提出，待学习者作答。

<a id="w4a-u5-check1-and-seg2-20261130"></a>

**2026-11-30 检查 1 通过，补齐 EAGLE-3 源码细节与默认选层，推进至节点 3–4 与检查 2。** 课中讨论厘清了 EAGLE-3 的 `2d` `qkv_proj`、高频子词表 `lm_head` + `d2t` 翻译表、动态草稿树与 Tree Attention 流程、DeepSeek 原生 MTP 链式设计与 SGLang 运行时嫁接差异，以及 EAGLE-3 默认 `[2, L // 2, L - 3]` 三层特征抽取规则（分别收入[节点 2 补充 1](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#add-2-1)与[节点 2 补充 2](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#add-2-2)），并给图 2.1 补齐了方向箭头。学习者在[检查 1](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-1)两问均通过：(a) 三组场景选型与排除理由均准确；(b) 准确结合 `E[L]/(1+γc)` 从同构解码层体量 `c`、共享大 `lm_head` vs 裁剪高频头、以及原生 `D=1` 预训练 vs EAGLE-3 Training-Time Test 三个维度讲透最优步数差异，导师仅顺手补提了 EAGLE-3 的三层特征融合。检查 1 已关闭；随后新增[节点 3（2026 并行与无历史新浪潮 DFlash → DSpark/DSpine → DLite）](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#node-3)、[节点 4（GLM-5.3-Flash 第 45 层 MTP 归属、异构回滚与排障实战）](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#node-4)及[检查 2](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-2)，待学习者作答。

<a id="w4a-u5-check2-and-acceptance-20261130"></a>

**2026-11-30 检查 2 通过，补齐四代 2026 方案计算流程图，进入串讲与综合验收。** 学习者在[检查 2](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-2)两问均通过：(a) 准确为高并发尾部验证浪费选 DSpark（置信度头 + 硬件曲线裁剪）、为 64K Agent 长上下文选 DLite（抛弃草稿历史 KV + 轻量顺序头），并用一句话精准切分 DSpark（主干外挂 Markov 偏置）与 DSpine（主干内每层特征注入）；(b) 准确讲透 KDA 递推原地更新须预留多步状态槽按接受提交、KPool 每 4 token 压缩无法任意退指针须统一回滚事务重放，以及 `prefix_repetition` 100% 接受率虚高不能当生产承诺（导师顺手补强了 `target_step ≈ TPOT × acceptance_length` 拆分公式）。课中追问的 DSpine/DLite 引擎现状及四代 2026 方案计算流程图（4 面板交互 SVG）已收入[节点 3 补充](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#add-3-1)；检查 2 已关闭，随后追加[导师串讲](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#synthesis)与[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-a1)、[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-a2)，待学习者作答。

<a id="w4a-u5-acceptance-gate-20261130"></a>

**2026-11-30 综合验收评审通过，进入结课确认。** 学习者独立完成[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-a1)与[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#q-a2)：(1a) 准确驳回 7B 独立草稿模型（32K–64K 挤压主 KV、拖慢草稿延迟且 `B=128` 算力饱和）与 70B 重训原生 MTP（绑定预训练成本过高）两个低性价比提议，给出“短期零训练上 Suffix/N-gram → 中长期借鉴 DSpark 置信度动态裁剪扛高并发 + DLite 去历史 KV 破长上下文”的分阶段方案；(1b) 准确拆解两处 GLM-5.3-Flash 真实排障——由 layer 11 表象继续拆分 `self_attn`/`hc_post`/`MoE` 锁定 MoE 动态负载均衡改变 FP32 reduction 顺序并固定每 token expert 累加序，讲透 Graph capture 临时 `clone` 只录不执行致 D2H 读旧内存与 per-graph-bucket 持久 staging buffer 修法，并严守“扩展链路打通 vs 待完成正式基线”边界；(2) 口述清晰串起四大流派、2026 并行与无历史趋势、GLM-5.3-Flash 归属特征复用原生 MTP 及 KDA/KPool 异构状态回滚难点，导师仅建议真面试时顺口点出各流派代表名、第 45 层 BF16 稀疏 MLA/KPool + 288 专家 MoE 特例、以及 1 处排障闭环以增强说服力。三项目标证据充分，阻塞项为 0（证明边界：理论/机制对比、固定源码锚点与本人既有项目档案复盘，不含新硬件压测）；两道验收题已关闭并补充[面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#interview)，整页语言终审通过，待学习者确认关闭。

<a id="w4a-u5-final-mastery-20261130"></a>

**2026-11-30 最终结课结论（W4a 全周五单元收官）。** 学习者明确确认正式关闭 W4a 单元五「从主流推测解码全景到 GLM-5.3-Flash 的 MTP」，阶段登记为 `complete`。[流派选型与 MTP/EAGLE-3 检查](#w4a-u5-check1-and-seg2-20261130)、[2026 新浪潮与 GLM-5.3-Flash 异构回滚检查](#w4a-u5-check2-and-acceptance-20261130)以及[Coding Agent 跨流派评审、现场排障与 90 秒全景口述综合验收](#w4a-u5-acceptance-gate-20261130)共同覆盖三项目标，阻塞项为 0，保留“理论/机制对比、本地 vLLM/SGLang 固定源码锚点与本人既有项目档案复盘，不含新硬件压测，严守扩展链路打通与正式发布基线边界”的证明口径；未提供用户确认的实际学习时长，本次不登记。至此 W4a 全部五个单元均已结课，课后复习可直接查看[单元五面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-glm53-mtp.html#interview)。

## 单元六（扩展）· 并行推测解码专题（`plana-jd-w4a-parallel-specdec`）

<a id="w4a-u6-opening-20261130"></a>

**2026-11-30 开课并交付节点 1–2 与检查 1。** 应学习者追加要求开启 W4a 扩展单元六，围绕 8B 级代码续写主例（`d = 4096`、`8 个 KV head × 128 维`、`V = 151,936`、BF16），从零基础离散掩码扩散与块扩散切入，对比 Medusa 与 DFlash 的逐算子张量级计算流。已完成[讲解页开课导入](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#intro)、[节点 1（离散扩散、块扩散与单步去噪）](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#node-1)、[节点 2（Medusa vs DFlash 张量计算流）](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#node-2)及[检查 1](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#q-1)（只读子 Agent 语言审查 PASS，页面 `check` 0 错误 0 警告，暂未在浏览器中验证），待学习者作答检查 1。

<a id="w4a-u6-check1-and-seg2-20261201"></a>

**2026-12-01 检查 1 通过，补充 vLLM 单步调度与 5 层融合 GEMM 形状流，续页交付节点 3–4 与检查 2。** 课中追问逐层踩实了离散掩码扩散的按置信度排序揭空、块扩散块间自回归保 KV、DFlash 锚点 `bonus_token` 进块原因、vLLM `execute_model` 先验旧草稿再阶段 A 消化增量特征最后阶段 B+C 产新草稿的步序，以及 5 层融合 KV GEMM 的精确张量变形（后两项已收入[节点 2 补充](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#add-2-1)，并将页面原“全句”措辞统一改为“全序列”）。学习者在[检查 1](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#q-1)两问均通过：(a) 准确预判删掉目标特征直注改重跑 5 层草稿将同时丢失深层特征并大幅抬升计算开销，以及不切块全序列双向扩散使历史 KV 失效、随上下文陡增计算量；(b) 准确诊断 Medusa 缩单链因头间互盲致分支错配、留 64 节点树在 64 路并发下扩成 4,096 验证 token 越过 Roofline 拐点拖垮吞吐，以及 DFlash 末步独立边缘采样导致块尾不确定性下滑；对“强行 2 步去噪”准确判断能缓解尾崖且代价是延迟/ITL 翻倍，导师微调了机制措辞（并非缩短总块长，而是第 1 步先锁定前 7 个离散草稿词供第 2 步接力条件化）。检查 1 已关闭；因单页接近篇幅上限，经 `continue` 自动续建第 2 页并交付[节点 3（DFlash2 / DSpark / DSpine 张量流精拆）](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#node-3)、[节点 4（DLite 无历史路线与六大并行方案选型）](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#node-4)及[检查 2](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-2)（只读子 Agent 语言审查 PASS，两页 `check` 均 0 错误 0 警告，暂未在浏览器中验证），待学习者作答检查 2。

<a id="w4a-u6-check2-and-acceptance-20261202"></a>

**2026-12-02 检查 2 通过，补齐 DFlash2/DSpark 精确形状流，推进至导师串讲与综合验收。** 课中追问逐行拆透了 `DFlashGroupedConv` 单次投影 `reshape` 复用两端与块边界截断、`_score_edges` 低秩双线性码本的 `[B, γ, K, r] → [B, γ, K, K]` 变形，以及 DSpark 的 `dspark_draft_topk` 双路径切换、`logit_scale` 来源与“循环 γ 步 Markov + 1 次批量 Confidence”结构（已收入[节点 3 补充](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#add-3-1)）。学习者在[检查 2](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-2)两问均通过：(a) 准确诊断 DSpark 改 4 卡 TP 切分在串行热路径放大通信延迟、DFlash2 放开全词表致 `[V, V]` 边打分矩阵显存平方爆炸，并抓住 DSpine 缺逐层监督与白化空间会导致浅层因果注入不足与信息混杂（导师补细了“浅层未对齐半成品注给右邻等于灌噪、PCA 白化去公共主方向，以及 DSpark 吃的是末层采样后的离散词 ID”三处精确因果）；(b) 准确为高并发剧烈波动的业务甲选 DSpark（置信度头 + 硬件耗时曲线裁剪）、为 64K Coding Agent 业务乙选 DLite 并想到结合无参数 Suffix 检索补齐历史原文精确复述（导师顺手厘清了盲区根因在单锚点隐态 `h` 容量上限，以及 Suffix 与 DLite 宜走“检索优先路由”而非串联重跑神经网络）。检查 2 已关闭；随后在第 2 页追加[导师串讲](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#synthesis)与[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-a1)、[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-a2)（只读子 Agent 语言审查 PASS，两页 `check` 均 0 错误 0 警告，暂未在浏览器中验证），待学习者作答两道验收题。

<a id="w4a-u6-acceptance-gate-20261202"></a>

**2026-12-02 综合验收评审通过，进入结课确认。** 学习者独立完成[综合验收 1](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-a1)与[综合验收 2](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#q-a2)：(1b) 准确判断将 DFlash 5 层改回因果下三角掩码仍只需 1 次前向，且因末步独立并行采样无法消灭块尾衰减（并丢掉块内双向协同）；(1a) 准确点出 64K 长上下文下草稿历史 KV 扫描与接受率退化，导师对照本地 vLLM 源码纠偏补齐了三处真实引擎边界——`DSparkConfidenceHead` 的 `confidence_head_with_markov` 默认 `False` 与 `dflash2/speculator.py` 已原生兼容 `enable_adaptive_verification`、PP 限制源于耗时曲线/置信度仅驻留末级 rank 无法指挥第 1 级验证、LoRA 限制源于 CPU 预构 per-token 映射与 GPU 动态截断长度冲突；(2) 90 秒全景口述逻辑连贯流畅，从零完整串起扩散 → 块扩散 → 推测解码 1 步去噪 → 对比 Medusa → DFlash 块尾衰减 → DFlash2/DSpark/DSpine 三路修补 → DLite 无历史长程 Agent 演进链（导师建议真面试时顺手补半句“隐空间顺序头”和 1 组具体规模锚点如 `1.25 GiB` 或融合 GEMM）。三项目标证据充分，阻塞项为 0（证明边界：理论推导、逐算子张量流与本地 vLLM/SGLang 固定源码核对，不含真机压测）；两道验收题已关闭并补充[面试高频问答与反背书口述](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#interview)，整课两页语言终审通过（`PASS`），两页 `check` 均 0 错误 0 警告，待学习者确认正式关闭。

<a id="w4a-u6-final-mastery-20261202"></a>

**2026-12-02 最终结课结论（W4a 扩展单元六收官）。** 学习者明确确认正式关闭 W4a 扩展单元六「并行推测解码专题」，阶段登记为 `complete`。结课前追问补齐了 DFlash2/DSpark/DSpine 平行分叉关系、vLLM `adaptive_verification.py` FULL CUDA Graph 耗时曲线与 CPU/GPU 两拍解耦、`lora_utils.py` 多租户 LoRA 映射错位（已收入[第 2 页 · 节点 3 补充 2](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#add-3-2)并过语言审查 PASS），以及全序列双向注意力从第 1 层起使前序隐藏状态与 KV 失效的底层原理。[扩散机制与 Medusa/DFlash 检查](#w4a-u6-check1-and-seg2-20261201)、[DFlash2/DSpark/DSpine 与 DLite 检查](#w4a-u6-check2-and-acceptance-20261202)以及[组合架构迁移、因果掩码变体与 90 秒全景口述综合验收](#w4a-u6-acceptance-gate-20261202)共同覆盖全部三项目标，阻塞项为 0，保留“理论推导、逐算子张量流与本地 vLLM/SGLang 固定源码核对，不含新增真机压测，讲解页未在浏览器中验证”的证明口径；未提供用户确认的实际学习时长，本次不登记。至此 W4a 原定五单元与扩展单元六全部收官，课后复盘可直接查看[第 1 页](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec.html#intro)与[第 2 页面试高频问答](../../../课程网页/八周计划/plana-jd-w4a-parallel-specdec-part2.html#interview)。
