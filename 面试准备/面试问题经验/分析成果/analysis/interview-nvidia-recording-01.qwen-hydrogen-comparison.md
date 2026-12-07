# NVIDIA 面试 · Qwen 与 Gemini 逐题对照

这份核查沿用原报告的 17 组问答。Qwen 独立转写 10 个音频分片，Gemini Hydrogen 独立听整条音轨。P 编号定位 Qwen 原文，L 编号定位前一版从原片切出的短音频窗口。读数、提示归属和面试官阐述的岗位要求分别核查。

共 39 项，相互支持 22 项，补充线索 5 项，读法或解释有差异 5 项，证据仍有限 7 项。

[Qwen 原文索引](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md) · [Gemini 完整底稿](understand-nvidia-hydrogen-stream-20261207-retry.audio.md) · [引文及字符区间](interview-nvidia-recording-01.qwen-hydrogen-comparison.json)

## Q1　测试与评测工作预期

- **开场已在讨论工作（相互支持）**　两者都从拉起环境后的调用检查和评测谈起。录音没有岗位介绍的完整开头，不能由文件名推断官方职衔。 [P001](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p001) · [L001](../transcripts/interview-nvidia-recording-01.local-indexed.md#l001)
- **为什么愿意做测试（相互支持）**　候选人给出的理由与 Agent 普及、能力边界有关，可以在下次回答中进一步接上真实回归案例。 [P001](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p001) · [L004](../transcripts/interview-nvidia-recording-01.local-indexed.md#l004)

## Q2　开源框架和团队职责

- **框架适配的边界（相互支持）**　面试官用 adapter 概括接入位置，候选人确认，框架职责包括跑通和精度、稳定性、性能排查。 [P003](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p003) · [L011](../transcripts/interview-nvidia-recording-01.local-indexed.md#l011)
- **运行时与上线的分工（相互支持）**　个人负责框架适配，算子与运行时同事提供支持，云服务团队执行最终部署。 [P003](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p003) · [L014](../transcripts/interview-nvidia-recording-01.local-indexed.md#l014)

## Q3　稀疏 MLA、KDA 与缓存布局

- **320B 总参、18B 激活（补充线索）**　两份新材料澄清本地‘118B／十八 B’歧义，正式复盘采用 18B。官方模型卡可核查模型规格。 [P003](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p003) · [L015](../transcripts/interview-nvidia-recording-01.local-indexed.md#l015)
- **每层状态池的拆分（相互支持）**　候选人说按 34 个 KDA 层独立分配，并在层内分别组织卷积尾部和递推矩阵。原话和官方层配置相容，未取得插件源码和加速比。 [P008](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p008) · [L032](../transcripts/interview-nvidia-recording-01.local-indexed.md#l032)
- **回退时的 checkpoint（证据仍有限）**　录音提到回退要用快照。具体策略、频率及是否每一步均永久保留不清楚。普通 Attention 的历史 KV 与 MLA 的压缩缓存也不能假定布局相同。 [P006](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p006) · [L024](../transcripts/interview-nvidia-recording-01.local-indexed.md#l024)
- **view 与慢 copy（证据仍有限）**　这是特定后端的自述。view 本身可共享存储，慢路径需要通过输入 stride 和 profiler 验证。 [P007](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p007) · [L030](../transcripts/interview-nvidia-recording-01.local-indexed.md#l030)
- **MLA 物理缓存不能照搬普通 KV（读法或解释有差异）**　Qwen 保留了“类似”及按位置留存的意思。Gemini 把普通 K/V 的具体形态一并归给 MLA；MLA 可以缓存低秩表示，需区分按位置增长与实际存储内容。 [P006](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p006) · [L025](../transcripts/interview-nvidia-recording-01.local-indexed.md#l025)

## Q4　AWQ 与 INT4 选型

- **量化方法与硬件格式（相互支持）**　保留基于激活统计选择 AWQ 的理由。FP8、FP4 是数值格式，是否利用校准另取决于量化方案。 [P009](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p009) · [L038](../transcripts/interview-nvidia-recording-01.local-indexed.md#l038)
- **单机上下文的口述数字（补充线索）**　新结果让‘一兆’有可引用的文字。收录为单机上下文容量的自述；没有卡数、输入输出长度、并发与日志支持‘已实测达到 1M’。 [P011](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p011) · [L043](../transcripts/interview-nvidia-recording-01.local-indexed.md#l043)

## Q5　求职方向与岗位动机

- **求职动机和经验范围（相互支持）**　保留框架岗位的技术延续性，以及通过这份工作拓宽生态视野的意愿。其他公司的进度按当时自述。 [P013](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p013) · [L054](../transcripts/interview-nvidia-recording-01.local-indexed.md#l054)

## Q6　英语自我介绍

- **英文自介的信息（补充线索）**　新材料补清跨团队协作和 accuracy、stability、performance 的表达。Gemini 对时态与语法的整理不当作逐字原话或发音评分。 [P014](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p014) · [L059](../transcripts/interview-nvidia-recording-01.local-indexed.md#l059)

## Q7　笔试及 get movie title(s) 回顾

- **题名和得分的来源（相互支持）**　题名和该题未得分的问答更清楚。缺少笔试题面、提交代码和评测反馈，无法归因为漏分页、排序或某个语法错误。 [P016](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p016) · [L065](../transcripts/interview-nvidia-recording-01.local-indexed.md#l065)
- **写代码与做题的差别（证据仍有限）**　原文先强调一直写代码，再解释业务代码、脱离辅助工具做题的熟悉度。不能把一题表现概括为普遍工程编码能力退化。 [P015](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p015) · [L063](../transcripts/interview-nvidia-recording-01.local-indexed.md#l063)
- **第二个编码工具仍不确定（证据仍有限）**　Codex 有直接提及，另一个产品只能记录为候选。日常接受 AI 辅助也不能单独证明手写能力普遍退化。 [P016](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p016) · [L064](../transcripts/interview-nvidia-recording-01.local-indexed.md#l064)

## Q8　REST API 与后端经验

- **后端示例与回答归属（补充线索）**　FastAPI 是面试官举的服务端例子；候选人有 REST API 使用、数据开发和质量检查经历，明确说这类对外提供接口的服务未做过。 [P017](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p017) · [L072](../transcripts/interview-nvidia-recording-01.local-indexed.md#l072)

## Q9　从请求到第一个可见输出

- **模板、分词及 IPC（相互支持）**　输入处理、跨进程交接、调度、执行和结果回传均由候选人讲到。Engine Core / vLLM 拼写按上下文校准。 [P019](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p019) · [L083](../transcripts/interview-nvidia-recording-01.local-indexed.md#l083)
- **结构化输出是可选分支（相互支持）**　现场有条件判断，不能写成每个普通请求都要编译 schema。是否 chunked 也取决于配置与调度预算。 [P020](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p020) · [L084](../transcripts/interview-nvidia-recording-01.local-indexed.md#l084)
- **首 token 与用户看到的文字（证据仍有限）**　保留原答中的 token ID 回传。补 detokenize 和流式交付属于复盘完善项，模型对流程的高评价不能代替版本或实现核查。 [P022](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p022) · [L094](../transcripts/interview-nvidia-recording-01.local-indexed.md#l094)

## Q10　Prefill/Decode 分离及状态交接

- **保活与交接（相互支持）**　两路都保留预留目标、推送/拉取、完成通知、消费前等待。已解释生命周期，不证明本人实现过每种 connector。 [P023](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p023) · [L099](../transcripts/interview-nvidia-recording-01.local-indexed.md#l099)
- **首 token 在哪一端采样（读法或解释有差异）**　Qwen 保留了试探性措辞，Gemini 写成确定流程。首 token 的产生位置和交接是否落在 TTFT 关键路径取决于部署。 [P023](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p023) · [L097](../transcripts/interview-nvidia-recording-01.local-indexed.md#l097)

## Q11　用户如何选混部与分离

- **TTFT、尾部 ITL 与离线负载（相互支持）**　是候选人在面试官给出可能判断后补充条件。保留排队、传输和 decode 干扰，是否改善高分位要压测。 [P027](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p027) · [L113](../transcripts/interview-nvidia-recording-01.local-indexed.md#l113)
- **‘蹦 token’与负载假设（读法或解释有差异）**　Qwen 这里描述用户看到的出字是否平滑。没有证据把‘并发平稳’列成候选人明说的前提，也无法由此推断发生了 OOM。 [P028](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p028) · [L119](../transcripts/interview-nvidia-recording-01.local-indexed.md#l119)
- **选择混部的例子（相互支持）**　候选人举离线作业可考虑混部，结尾强调看具体情况测试。尚无同负载下对两种部署的优劣测量。 [P028](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p028) · [L119](../transcripts/interview-nvidia-recording-01.local-indexed.md#l119)

## Q12　已有算子优化 Skill

- **现有算子优化能力（相互支持）**　候选人此前就讲到已有算子库、经验、容器、单测与 profile 迭代，不能把原回答压缩为只有提示词。 [P030](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p030) · [L128](../transcripts/interview-nvidia-recording-01.local-indexed.md#l128)
- **现有封装与品牌（补充线索）**　Qwen 转出面试官举 Codex 例子，Gemini 也归入本地 coding agent + Skill。可确认封装形态；内部工具/版本没有独立资料。 [P031](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p031) · [L131](../transcripts/interview-nvidia-recording-01.local-indexed.md#l131)

## Q13　团队级算子优化系统设计

- **已做经历与题目假设（相互支持）**　后面的系统方案是现场设想。面试官用 10 人、2 人举例说明批量处理常规任务，并非证实的人员安排。 [P033](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p033) · [L140](../transcripts/interview-nvidia-recording-01.local-indexed.md#l140)
- **两次要求讲整体工程（相互支持）**　对方在知识可用的假设下要求搭服务，Qwen 下一片又记录‘先框架上给我拉’。这是原报告把系统设计列为第一优先级的直接依据。 [P034](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p034) · [L146](../transcripts/interview-nvidia-recording-01.local-indexed.md#l146)
- **交付依据与已定义的验收门槛（读法或解释有差异）**　说到按测试与 profile 交付是现场内容；量化验收阈值、资源预算、停止与异常接手规则是应补的设计，录音未给出具体值。 [P037](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p037) · [L161](../transcripts/interview-nvidia-recording-01.local-indexed.md#l161)
- **Git 与数据库的争论（证据仍有限）**　两者均转述了这项担忧。能否局部更新取决于索引设计，不必将整库重建视作必然。 [P035](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p035) · [L153](../transcripts/interview-nvidia-recording-01.local-indexed.md#l153)

## Q14　固定显存下增加 token 容量

- **同显存可用的手段（相互支持）**　实际讲到了权重量化、KV 量化和 CPU/远端卸载。‘加机器’另列为扩容，不能算固定总显存下的收益。 [P038](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p038) · [L164](../transcripts/interview-nvidia-recording-01.local-indexed.md#l164)

## Q15　单请求 KV cache 公式

- **普通 KV 的各项因子（相互支持）**　回答包含序列长度、层数、KV heads、head dim 与 dtype，也提及量化 scale；使用 KV heads 而非 query heads 的理由可保留。 [P040](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p040) · [L175](../transcripts/interview-nvidia-recording-01.local-indexed.md#l175)
- **‘2×2’的含义（证据仍有限）**　两路能定位这段连读，但不能证明候选人最后把容量多算一倍。板书时明确 K/V 两份与 BF16 每元素 2 字节的两个独立因子。 [P041](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p041) · [L177](../transcripts/interview-nvidia-recording-01.local-indexed.md#l177)

## Q16　偶发乱码排查

- **先找异常 step 再逐层（相互支持）**　先 step、再层、再算子的顺序已有直接证据，也提到了全量 dump 的体积问题。 [P043](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p043) · [L185](../transcripts/interview-nvidia-recording-01.local-indexed.md#l185)
- **‘逐层’与‘二分’（读法或解释有差异）**　逐层/逐算子比对有依据，‘已使用二分算法’缺乏依据。NaN/Inf 是个人排障假设，还应检查 token ID、采样和输出解码。 [P042](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p042) · [L183](../transcripts/interview-nvidia-recording-01.local-indexed.md#l183)

## Q17　Skill 和托管工作流的反问与告别

- **谁提出托管和自动触发（相互支持）**　属于候选人反问后面试官介绍的目标；不是候选人在前一道设计题中已给出的调度方案。 [P045](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p045) · [L193](../transcripts/interview-nvidia-recording-01.local-indexed.md#l193)
- **固定脚本、按需用模型与人工看结果（相互支持）**　面试官说明 token 成本、稳定性与末端人工 review；保留这个岗位工作方式的口头线索。 [P046](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p046) · [L197](../transcripts/interview-nvidia-recording-01.local-indexed.md#l197)
- **人力数字是设问（相互支持）**　面试官明确作为假设举例，末段说明目标是效率。没有与裁撤人数相对应的招聘事实。 [P033](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p033) · [L138](../transcripts/interview-nvidia-recording-01.local-indexed.md#l138)

每个判断的两条短引文都能按 JSON 中的字符起止位置从对应文件提取。Gemini 的概述并非独立的逐字稿，音频来源相同，模型之间的吻合无法验证代码、部署容量、测评分数或招聘结果。
