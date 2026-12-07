# NVIDIA 面试 · 两份本地转写的逐项对照

时间窗取自完整音轨的采样位置。SenseVoiceSmall 和 Paraformer 分别解码相同的 202 个窗口，均未输入另一份文字。以下保留对复盘有影响的 32 项判断。逐字回拼和字符区间核验只证明引用与识别输出一致。

| 问题 | 核查项 | 对照结果 | 采用的判断与位置 |
| --- | --- | --- | --- |
| Q1 | 岗位开场 | 两路对应 | 录音从半句话开始，不能补写未录开场。 [L002 · 00:16](../transcripts/interview-nvidia-recording-01.local-indexed.md#l002) |
| Q1 | 岗位预期 | 两路对应 | 谈到 AI 发展后测试的价值。 [L005 · 00:51](../transcripts/interview-nvidia-recording-01.local-indexed.md#l005) |
| Q2 | 项目职责 | 两路对应 | 框架接入由候选人说明。 [L010 · 02:10](../transcripts/interview-nvidia-recording-01.local-indexed.md#l010) |
| Q2 | 上线分工 | 两路对应 | 算子、运行时、云部署的贡献分别记录。 [L014 · 02:57](../transcripts/interview-nvidia-recording-01.local-indexed.md#l014) |
| Q3 | 模型规模 | 数字分歧 | 两路总量都近 320B，118B 与十八 B 的差异需用原声和模型卡分别核查。 [L015 · 03:12](../transcripts/interview-nvidia-recording-01.local-indexed.md#l015) |
| Q3 | 缓存类型 | 两路对应 | 按本场自述保留就地更新与 checkpoint 线索。 [L023 · 04:55](../transcripts/interview-nvidia-recording-01.local-indexed.md#l023) |
| Q3 | 层数与拆池 | 两路对应 | 34 个 KDA 层与公开配置相容。每层又分两类状态。 [L032 · 07:07](../transcripts/interview-nvidia-recording-01.local-indexed.md#l032) |
| Q4 | AWQ | 两路对应 | 量化方法与存储格式需区分。 [L038 · 08:32](../transcripts/interview-nvidia-recording-01.local-indexed.md#l038) |
| Q4 | 上下文数字 | 数字分歧 | 长上下文是设计目标；末尾单位听辨不稳，没有将单机 1M 作为实测。 [L043 · 09:50](../transcripts/interview-nvidia-recording-01.local-indexed.md#l043) |
| Q5 | 择岗 | 两路对应 | 候选人也表述希望拓宽 LLM 生态视野。 [L053 · 12:21](../transcripts/interview-nvidia-recording-01.local-indexed.md#l053) |
| Q6 | 英文自介 | 英文专名待核 | 按职责概括，不把模型错写的专名当说错。 [L057 · 13:25](../transcripts/interview-nvidia-recording-01.local-indexed.md#l057) |
| Q7 | 笔试题名 | 专名待核 | 题名音近；未取得笔试原题、代码、评分用例。 [L065 · 15:08](../transcripts/interview-nvidia-recording-01.local-indexed.md#l065) |
| Q7 | 笔试结果 | 两路对应 | 无法从零分反推具体哪一步写错。 [L067 · 15:35](../transcripts/interview-nvidia-recording-01.local-indexed.md#l067) |
| Q8 | 后端服务经验 | 英文专名待核 | 区分曾使用 REST API 与构建对外服务。 [L072 · 16:43](../transcripts/interview-nvidia-recording-01.local-indexed.md#l072) |
| Q9 | 请求链路 | 两路对应 | 结构化输出只在相关请求中需要。 [L083 · 19:20](../transcripts/interview-nvidia-recording-01.local-indexed.md#l083) |
| Q9 | 首个输出 | 两路对应 | 首 token 与客户端首个可见文本可以有额外步骤。 [L094 · 21:46](../transcripts/interview-nvidia-recording-01.local-indexed.md#l094) |
| Q10 | KV 生命周期 | 两路对应 | 举出写入/读取、通知与消费，属于机制阐述。 [L099 · 22:56](../transcripts/interview-nvidia-recording-01.local-indexed.md#l099) |
| Q11 | TTFT | 两路对应 | 有排队、资源配置等条件。 [L113 · 26:43](../transcripts/interview-nvidia-recording-01.local-indexed.md#l113) |
| Q11 | 用户选型 | 两路对应 | 不同负载和资源应压测再选。 [L119 · 28:08](../transcripts/interview-nvidia-recording-01.local-indexed.md#l119) |
| Q12 | 已有能力 | 两路对应 | 容器内可重复运行是答题者提出的组成部分。 [L129 · 30:27](../transcripts/interview-nvidia-recording-01.local-indexed.md#l129) |
| Q12 | 本地 Skill | 两路对应 | 候选人回应封装为 Skill，工具品牌需谨慎。 [L131 · 30:56](../transcripts/interview-nvidia-recording-01.local-indexed.md#l131) |
| Q13 | 经验与假设 | 两路对应 | 后面是设计设想。 [L140 · 33:06](../transcripts/interview-nvidia-recording-01.local-indexed.md#l140) |
| Q13 | 追问变化 | 两路对应 | 问题粒度与候选人延续知识库话题之间有错位。 [L146 · 34:31](../transcripts/interview-nvidia-recording-01.local-indexed.md#l146) |
| Q13 | 数据库更新 | 两路对应 | 是否重建取决于索引与分块策略。 [L153 · 36:04](../transcripts/interview-nvidia-recording-01.local-indexed.md#l153) |
| Q13 | 第二次收束 | 两路对应 | 面试官再次请先拉出整体框架。 [L155 · 36:32](../transcripts/interview-nvidia-recording-01.local-indexed.md#l155) |
| Q13 | 现场收束 | 两路对应 | 不要将云端自动触发补写为此时已经答出。 [L161 · 38:06](../transcripts/interview-nvidia-recording-01.local-indexed.md#l161) |
| Q14 | 固定显存 | 两路对应 | 加机器改变原设的总资源条件。 [L168 · 39:49](../transcripts/interview-nvidia-recording-01.local-indexed.md#l168) |
| Q15 | KV 字节 | 两路对应 | 前后文补齐 heads、D 与序列长度；公式校准独立于原话。 [L178 · 42:19](../transcripts/interview-nvidia-recording-01.local-indexed.md#l178) |
| Q16 | 乱码定位 | 两路对应 | 保留已经讲出的顺序；单次乱码仍有其他原因。 [L185 · 43:58](../transcripts/interview-nvidia-recording-01.local-indexed.md#l185) |
| Q17 | 目标解释 | 两路对应 | 十人与两人的例子是设计情境。 [L188 · 44:45](../transcripts/interview-nvidia-recording-01.local-indexed.md#l188) |
| Q17 | 云端运行 | 两路对应 | 归属面试官在反问时的补充。 [L193 · 46:04](../transcripts/interview-nvidia-recording-01.local-indexed.md#l193) |
| Q17 | 固定步骤 | 两路对应 | 流程与实现分工是面试官回答，不作为独立作答成绩。 [L197 · 47:00](../transcripts/interview-nvidia-recording-01.local-indexed.md#l197) |

## 重点复听

- **模型规模，03:12–03:41**。改变窗口边界后，两套识别仍分别给出类似 `118B` 和“十八 B”。公开模型卡给出 18B 激活参数。正文按后者解释模型事实，同时保留原话不确定性。
- **单机上下文，09:48–10:08 附近**。可以听出减少权重占用、留给 cache、支持更长上下文。具体长度及是否实测没有稳定证据。
- **英文本，约 13:09–14:00**。Whisper-base.en 在中英混合起始窗产生了重复英文；重新截取英语为主的子窗，才和两套主 ASR 对学历、框架职责、调试和协作的语义大体相符。舍弃重复句和无法稳定辨识的专名字形。
- **算子 Skill，约 30:46–31:28**。面试官举本地 coding agent 的例子，候选人随后确认用 Skill 封装。能确认形态；平台产品品牌仍待回听。
- **归属，44:16–48:24**。云端运行、按事件或定时触发、固定步骤交给脚本、人看结果，是面试官在反问环节说明的需求。候选人此前已经提到知识来源、容器、单测、profiler 与迭代，不将这两段合并成一个人的答案。

[完整机器文本及时间索引](../transcripts/interview-nvidia-recording-01.local-indexed.md) · [64 条机器原文的字符区间](interview-nvidia-recording-01.local-evidence.json) · [技术条件与资料](interview-nvidia-recording-01.technical-audit.md)
