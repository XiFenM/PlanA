# NVIDIA 面试 · 技术核查与可复算的例子

记录 ID `interview-nvidia-recording-01`。下面的“现场”来自本场两份本地语音识别结果，L 编号链接到相同的 PCM 时间窗。公式、算例和可运行练习属于复盘补充。公开文档核对的是通用原理或指定的公开模型版本，自研芯片性能和候选人的个人改动还需要实现记录。

## 1. 混合注意力如何改变缓存管理

现场提到稀疏 MLA 和 KDA。普通全注意力推理要保留各历史位置的 K/V，MLA 可保存与位置对应的压缩表示；KDA 一步递推需要自己的卷积历史和上一时刻矩阵状态。前者随历史长度增长，后者在纯顺序、仅保留最新状态的前提下可以就地更新。要从旧前缀恢复、回滚或共享状态，才要确定保存哪些快照以及在哪里重新计算。现场提到 checkpoint，不能据此断定实现为每个 token 永久保留一份完整矩阵。[原声窗口 L021–L033](../transcripts/interview-nvidia-recording-01.local-indexed.md#l021) · [Kimi Linear/KDA 原论文](https://arxiv.org/abs/2510.26692)

GLM-5.3-Flash 的官方模型卡列 **320B 总参数、18B 激活参数**。固定 revision 的配置有 45 个文本层，其中 34 个为 KDA，线性注意力的 `num_heads=64`、`head_dim=128`、`short_conv_kernel_size=4`。两份本地转写对“118B／十八 B”有分歧，官方值能校准模型事实，不能裁定口头读音。候选人所述按 KDA 层独立分配、每层再分卷积状态和递推矩阵，与“34 层”这个维度相容。每个状态池实际 shape、并行分片、精度、槽位数，仍以部署版本为准。[L015–L017](../transcripts/interview-nvidia-recording-01.local-indexed.md#l015) · [模型卡](https://huggingface.co/zai-org/GLM-5.3-Flash) · [固定版本配置](https://huggingface.co/zai-org/GLM-5.3-Flash/blob/46a050bec13002ad29ee795c16e61cf4fa3c4a9c/config.json)

“平铺字节池 → view/slice → 后端走慢 copy”是候选人对原路径的描述。有类型视图可以共享存储，额外拷贝取决于实际 stride、对齐和算子支持的布局。要复现收益，应固定模型、请求、精度和并行度，分别记录旧/新布局的地址偏移、算子输入 stride、实际 copy 次数、耗时与输出误差。本场没有前后端到端加速数值。[L027–L034](../transcripts/interview-nvidia-recording-01.local-indexed.md#l027) · [PyTorch Tensor.view](https://docs.pytorch.org/docs/stable/generated/torch.Tensor.view.html)

## 2. 为什么选择 AWQ/INT4

你的回答给出了硬件低精度路径、激活分布校准和给缓存留显存三个理由。复盘时把三个问题依次讲清：权重以何种格式存，计算用何种输入/累加精度，相关后端内核能否高效读取和反量化。AWQ 是根据激活统计保护重要权重通道的量化方法，INT4、FP8、FP4 是数值格式。其他低精度方案也可以使用校准统计。“某种格式没有激活感知”不能作为普遍定律。压缩权重本身也不能保证对所有 batch 和硬件都提速，模型准确率、实际带宽和反量化开销可分别测。[L035–L043](../transcripts/interview-nvidia-recording-01.local-indexed.md#l035) · [AWQ 原论文](https://arxiv.org/abs/2306.00978)

单机部署若需容纳全部 320B 参数，假设所有权重均按 4 bit 紧密打包，**单算权重是 160 GB，约 149 GiB**。它是概念算例；实际还有不量化的权重、scale、元数据、工作区、状态池与碎片。每步只激活 18B 参数与驻留全部专家权重是两个口径。仅凭本场材料无法验证“单机能容纳的最长上下文”，不从其他面试搬用卡数或实测长度。

## 3. 从“介绍一下上海”到第一个可见输出

现场已覆盖 API server、chat template、tokenizer、token IDs 和采样参数经 IPC 进入 engine、调度时检查 token 预算与 KV 资源、worker/model runner 执行、末个 prefill chunk 后得到首个生成 token，以及 token ID 回传。chunked prefill 是否真正分成多块取决于提示长度和可用调度预算。结构化输出的 schema 编译与约束采样只在请求启用了这项能力时讨论。客户端读到文字还要经过 detokenization、按流或非流模式回传；token 与可见“一个字”也未必一一对应。[L076–L094](../transcripts/interview-nvidia-recording-01.local-indexed.md#l076) · [vLLM 架构](https://docs.vllm.ai/en/latest/design/arch_overview/) · [调度优化](https://docs.vllm.ai/en/stable/configuration/optimization/) · [结构化输出](https://docs.vllm.ai/en/latest/features/structured_outputs/)

把两种“并行”拆开说。单条请求必须取得足够的 prefill 状态才能继续自身 decode；同一服务可以在不同请求间混排 prefill 和 decode。将 P/D 分配到独立实例，是部署层的另一种选择。你提到源端暂时保留缓存、接收方准备目标空间、推送或拉取、收到完成信号再消费，这些属于传输正确性。不同 connector 选择首 token 的产生和交付位置、接力方式与缓存布局都有差异。[L095–L108](../transcripts/interview-nvidia-recording-01.local-indexed.md#l095) · [vLLM 分离式 prefill](https://docs.vllm.ai/en/latest/features/disagg_prefill/)

面试官追问用户选型时，你提及资源预算、交互时的出字流畅度、离线文档及压测。这部分应当保留。若首 token 由 P 侧先回客户端，KV 交接可能主要体现在第二个 token 的间隔；若交接、D 侧排队或第一步生成处在首 token 的关键路径，它们才会直接进入 TTFT。分离有机会压低长 prefill 对 decode 的干扰，效果取决于并发、长度分布、网络以及 P/D 配比。比较同等 GPU 数和输入流量的 p50/p99 TTFT、p99 ITL、满足延迟目标的请求数/秒和成本，才能判断用户应如何部署。[L109–L120](../transcripts/interview-nvidia-recording-01.local-indexed.md#l109) · [vLLM 对分离式 prefill 的适用说明](https://docs.vllm.ai/en/latest/features/disagg_prefill/)

## 4. 给普通注意力的一条请求算显存

你当场说到了历史 token 数、层数、KV heads、K/V 维度、存储精度，还区分了 GQA/MQA 与 MLA，并提到量化 scale 和 group size。可以把回答收成一个式子：

```text
单请求已驻留的 KV 字节数 ≈ T × L × H_kv × (D_k × bytes_k + D_v × bytes_v)
```

T 表示实际保留的 token 数（提示加已生成且已写入的部分），L 表示采用这种注意力结构的层数。若 K/V 都是 BF16、维度相同，括号内才简化为 `2 × D × 2 bytes`。这里用 KV head 数；GQA 可以让多个 query heads 共享一组 KV。举例取 32 层、8 个 KV heads、head dim 128、BF16，每个 token 是 **131,072 bytes = 128 KiB**，4096 个 token 是 **512 MiB**。这是练习用的单请求逻辑数据量，没有算页块尾部、量化元数据、前缀共享、跨卡分片或复制。[L170–L179](../transcripts/interview-nvidia-recording-01.local-indexed.md#l170) · [GQA 原论文](https://arxiv.org/abs/2305.13245)

答“固定显存怎么放更多 token”时，权重量化释放给 KV 的空间，KV 量化降低每个 token 的驻留字节，卸载改变冷热驻留比例并引入传输时延；这三条都能在固定设备预算内讨论。增加机器能扩大总容量，需要另列为改变资源预算。混合模型应逐类按各自状态计费；不能把普通注意力的公式乘上所有层作为 KDA 的精确估算。

## 5. 偶发乱码如何缩小范围

你已经给出“首个异常 token/step → 哪一层 → 哪个算子”的定位顺序，也考虑到了全量 tensor dump 会过大。NaN/Inf 是一个可检验的精度假设。先用相同权重、tokenizer、chat template、输入 token IDs、解码参数和随机性设置复现，再比较参考实现的第一个分歧。若服务端 token IDs 相同而客户端显示不同，应优先看 detokenizer、流分块与字符拼接；若 IDs 已经分歧，才继续对齐 logits、采样、KV 槽位和设备计算。可先记录 finite 计数与摘要，在疑点 step/层抓小范围张量。后半是建议排查顺序，现场明确说出的部分见原文。[L180–L185](../transcripts/interview-nvidia-recording-01.local-indexed.md#l180)

## 6. API 与自动化系统怎样练

笔试只听到题名近似 *get movie title(s)*、使用 HTTP 请求、该题未得分。接口协议、分页字段、排序要求和提交代码均不可见。可自拟一个本地练习，起一个有两页电影数据的 mock 服务，再写客户端处理查询编码、分页、空结果、超时、非成功状态和非法 JSON。通过断言逐项验收，避免把自拟测试复述成面试原题。[L060–L075](../transcripts/interview-nvidia-recording-01.local-indexed.md#l060) · [Requests 官方快速上手](https://requests.readthedocs.io/en/latest/user/quickstart/)

“知识库放 Git 还是数据库”属于系统的一个局部决策。文件适合版本化与审阅，数据库可以逐条更新，向量索引也可以仅重算变更片段，是否重建取决于具体设计。面试官两次把焦点拉回整套服务如何启动和运行。先交代触发、隔离的执行环境、正确性对照、性能验收、终止条件与人工处理，再展开知识的存储方式，会更贴合当时的问题。[L140–L161](../transcripts/interview-nvidia-recording-01.local-indexed.md#l140)
