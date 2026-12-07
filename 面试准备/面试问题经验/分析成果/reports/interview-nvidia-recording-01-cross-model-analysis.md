# NVIDIA 面试复盘 · Qwen 与 Gemini 对照版

**下次最值得重答的是算子优化系统设计。** 在约 31:28–38:21 的追问里，你已经给出了技术内核：让模型读取算子库，在带编译工具的容器里改代码，用单测和 profiler 驱动下一次迭代。面试官接着问，工程师离开本地电脑后，整个团队怎样批量运行这件事。你先谈知识库该放在哪里，对方两次请你回到整体框架。缺的那一段，是谁提交任务、谁调度、怎样判定完成，以及失败后谁接手。结尾对方亲口解释定时运行、固定流程和人工 review，进一步说明了这个追问的意图。[设计题原文](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p033) · [第二次引导](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p036) · [反问与回应](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p045)

**P/D 分离选型是这场讲得较好的一段。** 面试官把问题从 KV 如何传输转到用户如何部署，你明确说首 token 时延未必变小，指出资源、排队和传输开销，又区分交互输出的流畅度与离线文档吞吐。下次把这段决策放到开头，再讲源端保活、目标端缓冲区和完成通知，既能直接回答用户问题，也保留你熟悉的实现细节。[25:41–28:42 的本地窗口](../transcripts/interview-nvidia-recording-01.local-indexed.md#l109) · [Qwen P026–P028](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p026)

记录 ID `interview-nvidia-recording-01`。报告日期 2026-12-07。原片长 48:24.333，音轨内容长 48:24.277。开头已在讨论工作，结尾录到双方告别。公司名来自文件名和对话，正式职衔、轮次、面试日期与结果未确认。本版沿用[本地版](interview-nvidia-recording-01-analysis.md)的 17 组题目。Gemini 将若干追问合在一起，列为 13 个主题。

## 这次对照改变了哪些判断

| 项目 | 本次听到的内容 | 修订后的结论 |
| --- | --- | --- |
| GLM-5.3-Flash 参数 | Qwen 在说话者重启句子后写出“总参数量是320B……是18B”，Gemini 独立整理为 320B 总参、18B 激活。此前一套本地转写出现过 118B。 | 采用 **320B 总参、18B 激活**。这与公开模型卡相符。34 层指候选人提到的 KDA 层数，层内还要分别管理卷积尾状态和递推状态。[P003](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p003) · [P008](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p008) · [官方模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) |
| 单机上下文 | 第二、三片接缝处，Qwen 写出“在一台机器里面……1兆上下文”，Gemini 也辨为 1M。 | 本版可以明确记为**你在量化讨论中提到单机 1M 上下文**。录音没有给卡数、并发、实际输入长度、成功请求或测量日志；Gemini 的“团队最终实现”超出了能独立验证的范围。[P010–P011](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p010) |
| 英文自介与 API 题 | Qwen 保留了 `PyTorch`、`accuracy`、`stability`、`performance`、算子/云团队与客户等词。两路均识别出 *Get Movie Title* 和面试官举的 FastAPI 服务示例。 | 自介的职责与协作对象更清楚。可以确认候选人近期对 HTTP 请求写法生疏，面试官说该题未得分；具体错误仍需原题和提交代码。分页与排序可以作为练习条件，原题是否要求仍待题面确认。[P013–P017](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p013) |
| 混部与分离 | 两路都保留“具体测试”和离线文档的例子。Qwen 记下的是输出时“蹦 Token”的对话；Gemini 把“并发相对平稳”列进选分离的条件。 | 报告采用可听出的用户诉求，即减少流式输出中的长停顿。突发流量、并发分布和 KV 搬运是否进入 TTFT 应由基准测试和首 token 返回位置决定。[P026–P028](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p026) |
| Skill 与工程系统 | Qwen 记录“包装成一个 skill”，Gemini 也保留了“没有完整 Agent 落地经验”的自述。两路均显示云端定时/事件触发与末端人工 review 出现在反问环节。 | 现有 Skill 的运行反馈是真实讲出的内容，批量托管系统是现场设计题。应补的是把已有组件串成可运行任务的能力。面试官“10 人、2 人”的例子属于题设，后来明确说用意是提高效率。[P030–P036](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p030) · [P043–P047](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p043) |
| KV 公式与乱码定位 | Qwen 记录到“KV 是两份，2×2”，随后另讲 BF16 每元素 2 字节和请求长度；乱码时说“先从 step 开始定位……定位到层……定位到算子”。 | 公式的关键因子齐全，连读不足以判定最终多乘了 2。乱码题可以肯定的是先缩小时间步、再查层与算子；Gemini 的“二分”是额外解释。NaN/Inf 属于候选人的经验假设。[P040–P043](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p040) |

## 逐题复盘

下表用本地短窗标注原片时间，每题链接到 Qwen 的对应段落。精确引文另有 Qwen 与 Gemini 双方文本的字符位置。[39 项证据对照](../analysis/interview-nvidia-recording-01.qwen-hydrogen-comparison.md) · [机器可读引文映射](../analysis/interview-nvidia-recording-01.qwen-hydrogen-comparison.json)

| 题目与原片窗口 | 实际回答、追问和准备重点 |
| --- | --- |
| [Q1 · 00:00–01:07　岗位预期](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p001) | 对方举了一键拉起后检查 API、Agent 调用、benchmark 的工作例子。你表示愿意做，理由是 AI 应用增加后需要测试守住边界。可接上一个实际做过的精度回归案例，让岗位意愿更具体。 |
| [Q2 · 01:07–03:12　插件与个人分工](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p003) | 面试官用 adapter 确认你的工作位置。你讲了基于开源框架的硬件插件和模型适配，算子与运行时同事提供支持，云服务团队负责最后部署。两份材料均支持这一分工。 |
| [Q3 · 03:12–07:46　混合缓存与改造](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p006) | 你区分按历史位置保留的注意力缓存和就地更新的 KDA 状态，并说明回退需要快照。具体做法是按 KDA 层独立分配，再分开卷积尾部与递推矩阵，以适应后端连续访存要求。实际 copy 次数、快照频率和性能收益要用运行记录核对。 |
| [Q4 · 07:46–10:07　AWQ INT4](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p009) | 你提到硬件原生低精度路径、激活分布校准、访存带宽和长上下文容量。可分别解释“怎么定量化尺度”“权重怎么存”“用什么 kernel 计算”。低精度格式本身不能决定是否使用激活统计。 |
| [Q5 · 10:07–12:56　求职方向](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p012) | 你说其他在面机会多为芯片公司的框架岗，框架方向有技术延续性，来 NVIDIA 则希望拓宽对 LLM 生态的了解。与 Q1 连起来，可举例说明你怎样把模型适配中的故障变成服务级测试。 |
| [Q6 · 12:56–14:07　英语自介](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p014) | 自介覆盖应用统计背景、AI 芯片公司框架工作、调试精度/稳定性/性能，以及跨团队协作。Gemini 的英文较规整，Qwen 和本地原窗保留更多重复音。报告采用内容概要，未做发音或语法打分。 |
| [Q7 · 14:07–16:05　笔试与 HTTP 请求](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p016) | 你确认独立作答，谈到时间紧、业务编码多、调用接口的写法有些生疏，也提到以前做数据开发时接触过 REST API。可见证据是面试官说这道题没有得分；缺少源代码和判题反馈，不能定位到某个 bug。 |
| [Q8 · 16:05–17:35　服务端经验](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p017) | 对方举出用 FastAPI 起服务并暴露接口的例子。你确认这类服务没有直接开发经历，自己的工程经验集中在框架与模型适配。可准备一个可启动、有测试的服务演示。 |
| [Q9 · 17:35–22:02　从请求到首个输出](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p019) | 你沿 chat template、分词、IPC、调度器 token/KV 预算、worker/model runner、prefill 与采样讲到 token ID 回传。结构化输出和 chunked prefill 需说明触发条件。最后加上 detokenization 和客户端流式交付，才能答完整“用户看到第一个字”。 |
| [Q10 · 22:02–25:41　P/D 交接](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p023) | 源端保活、目标缓冲区、push/pull、完成通知与消费前等待，这几个环节都有现场证据。Qwen 保留了“可能……不做……采样”的试探措辞，Gemini 将其写成固定步骤。讲具体实现时应先约定哪端回首 token。 |
| [Q11 · 25:41–28:42　用户怎样选部署](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p027) | 面试官追问应用场景后，你指出分离引入资源、排队与传输代价，也减少长 prefill 对 decode 的干扰。你给了交互与离线两种负载并提出压测。可进一步指定同等 GPU 预算、到达率、长度分布、p99 TTFT/ITL 和满足延迟目标的请求数/秒。 |
| [Q12 · 28:42–31:28　现有算子优化 Skill](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p030) | 你介绍已有算子知识和代码、开发容器、单测与 profiler 反馈。面试官举 Codex 加 Skill 为例，你确认采用类似封装。证据支持辅助简单算子或小规模优化，不足以证明已经有完整生产平台。 |
| [Q13 · 31:28–38:21　怎样做成团队工程](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p034) | 你主动交代缺少完整落地经历。对方假设知识与工具已具备，你先比较文件仓库与数据库，后来讲到隔离环境、编译、测试、profile、迭代和交付。最大的表达缺口是没有先走完一项任务从触发到验收的过程。提交标准、失败处理和人工接手可以补为设计建议。 |
| [Q14 · 38:21–40:22　同样显存多放 token](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p038) | 回答包括权重量化、KV 量化、冷数据卸载与添加机器。前三项结合精度、带宽和延迟在原设备预算内比较；添加机器应单列为扩容。 |
| [Q15 · 40:22–42:55　单请求 KV 字节](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p041) | 你从 KV heads、维度、层数讲到 K/V 两份、dtype、scale/group size 和序列长度。普通 Attention 可写作 `T × L × H_kv × (D_k × bytes_k + D_v × bytes_v)`。本地版的 512 MiB 算例属于复盘演算，不能算作现场已经报过的结果。 |
| [Q16 · 42:55–44:16　偶发乱码](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p043) | 你先把异常缩小到 token/step，再逐层逐算子找异常值，避免全量导出。改进点是先比较输入和输出 token IDs、参考 logits 与采样设置；若 IDs 一致而显示不同，可优先查 detokenizer 和流式拼接。 |
| [Q17 · 44:16–48:24　为何需要整套 Agent](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md#p045) | 你的反问换来了具体需求。对方谈 token 成本、稳定步骤写成脚本、托管、定时或工程触发，最后由人 review。对方也说明目标是让同样的人做更多有意义的事。前面十人、两人的数字只属于设计题情境。 |

## 下次可以怎样重答

**Q13 先用一个任务把系统讲全。** 例如：“先选一个有参考实现和基准输入的算子。定时任务或一次提交生成工单，工单保存代码版本、硬件、预算和验收门槛。worker 在固定镜像中复跑基线，让模型提出改动。编译、数值校验、性能回归由脚本执行。结果达标就交补丁、测量报告和复现命令；预算用尽、结果波动或连续失败就保留最佳版本并交给人。”这是后续可练的设计，实际经历部分仍应按你已经做过的容器、单测和 profile 来讲。

**Q11 先答部署者怎么选。** 可从“流式交互更关心尾部 ITL，离线任务更看总完成时间”开头。随后说明第一 token 的返回位置如何改变关键路径，再给混部和分离的同资源压测方案。分离式 prefill 的公开实现也将 TTFT/ITL 的独立调节和控制尾部 ITL 作为使用理由，实际指标须用具体负载测量。[vLLM 分离式 prefill 文档](https://docs.vllm.ai/en/latest/features/disagg_prefill/)

**Q7/Q8 用一次小型验收补经验。** 自拟电影目录接口，在本地 mock 服务验证分页、空结果、超时和错误响应；再写客户端和服务端两组断言。让对方可以一条命令运行，并查看一个故意失败的用例及诊断结果。这是根据失分题型准备的练习，不预设笔试原题要求分页或排序。

## 回听和验证范围

第一优先级是 Q13 的两次澄清与 Q17 的岗位回应。要回听英文自介、参数量或 Q11 的选型讨论，可从已定位的 8 段原声开始。[本地回听片段目录](/root/workspace/learning/daily-work/work/managed/interview-video-analysis/derived/nvidia-20261206-review-clips/clip-index.json) · [技术核查](../analysis/interview-nvidia-recording-01.technical-audit.md)

本次通过 ZenMux 重试上次遭拒的完整音频理解和首个 ASR 片，再首次提交余下九片。Qwen 10 份正文共 15,810 个原始 UTF-16 单元，索引 P001–P047 能逐片拼回原文。九片通过时长一致性检查，第十片音轨内容为 206.077 秒、MP3 容器为 206.172 秒，接口计量为 199 秒，超出 ±5 秒阈值。末片两路均包含告别；具体是否有语音遗漏仍待逐字回听。Qwen 这些响应均没有可用服务端请求 ID，操作账本据实保留 `unknown`，文本和文件摘要均可核查。

Gemini 的完整音频请求正常以 `stop` 和约定结束标记结束，回执 `e6daf6cefd5542ae9b16fa2d58df8e48`。对照覆盖 17 组问答、39 个核查点，共 78 条可定位的模型文本引文。两路输入都是这场录音，跨模型相符仅增强对现场转述的支持。没有人工逐字稿、笔试源码、部署日志或正式 JD，报告不推断招聘结果。[Qwen 转写](../transcripts/interview-nvidia-recording-01.qwen-asr-indexed.md) · [Gemini 底稿](../analysis/understand-nvidia-hydrogen-stream-20261207-retry.audio.md)
