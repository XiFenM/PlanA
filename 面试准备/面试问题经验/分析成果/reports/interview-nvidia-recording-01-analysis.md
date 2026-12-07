# NVIDIA 面试复盘

**最值得重新演练的是 31:28–38:21 的算子优化系统设计。** 你已经讲出了算子库、工程师经验、开发容器、单元测试和 profiler 反馈。面试官追问的是另一层工作：假设这些条件都有了，一项任务怎样被触发，怎样自己反复试验，达到什么标准就交付？你先解释知识放在 Git 还是数据库，对方在约 34:32 和 36:32 两次把问题拉回“工程上怎么搭”。这道题直接连接了面试开头的测试与 benchmark 职责，也解释了结尾为什么会谈到云端定时运行。[设计题](../transcripts/interview-nvidia-recording-01.local-indexed.md#l133) · [第一次澄清](../transcripts/interview-nvidia-recording-01.local-indexed.md#l146) · [结尾反问](../transcripts/interview-nvidia-recording-01.local-indexed.md#l189)

**应当保留的回答是 P/D 分离的用户选型。** 你先讲了 KV 传输，面试官说明想听部署者怎么选。你随后指出分离未必改善首 token 时延，回答转向资源是否够用、交互请求能否平滑出字、离线文档是否更重吞吐，最后提出要压测。这一段已经有条件、有取舍。下一次把后半段移到开头，先给用户决策，再讲 KV 生命周期，听者会更容易跟上。[25:41–28:42](../transcripts/interview-nvidia-recording-01.local-indexed.md#l109)

记录 ID `interview-nvidia-recording-01`。复盘日期 2026-12-06。公司名依据用户提供的 `nvidia.mkv`，实际面试日期、正式岗位名称、级别、轮次与结果未提供。录音开头已经在讨论工作，结尾有致谢和告别。全片 48:24.333，完整音轨 48:24.277。角色按问答语义判断。下列 17 组是为了复盘而归并的主题，各自包含相关追问。[转写时间索引](../transcripts/interview-nvidia-recording-01.local-indexed.md) · [识别差异与证据](../analysis/interview-nvidia-recording-01.asr-comparison.md) · [画面抽查](../analysis/interview-nvidia-recording-01.visual-evidence.md)

## 17 组问答

| 原片时间 | 对方问了什么 | 你的回答和复盘判断 |
| --- | --- | --- |
| [Q1 · 00:00–01:07](../transcripts/interview-nvidia-recording-01.local-indexed.md#l001) | 开场谈到环境拉起、API/Agent 调用检查、评测与 benchmarking。这些工作符合换岗预期吗？ | 你回答愿意做，理由是 AI 应用增多后，测试可以守住行为边界、帮助判断功能方向。可以再举自己怎样把一次精度或稳定性问题沉淀为自动回归的实例。录像没有录下完整职位介绍。 |
| [Q2 · 01:07–03:12](../transcripts/interview-nvidia-recording-01.local-indexed.md#l006) | 是基于开源 vLLM 做适配吗？本人负责哪部分？GLM 项目是独立完成的吗？ | 你把工作定位在自研芯片与开源推理框架之间的硬件插件，模型除了跑通，还要处理精度、稳定性与性能。框架适配主要由你承担，算子和运行时同事提供支持，云服务团队接手最终部署。这个分工讲清楚了，值得保留。 |
| [Q3 · 03:12–07:46](../transcripts/interview-nvidia-recording-01.local-indexed.md#l015) | 混合架构与传统注意力有什么差别，额外适配工作在哪里？ | 你介绍 GLM-5.3-Flash 的稀疏 MLA 与线性 KDA，解释卷积历史与递推矩阵就地更新、回退需考虑状态快照。旧字节池的 view/slice 在该后端可能引出慢 copy，你描述了按 34 个 KDA 层分配，再分别组织每层两类状态。这个回答能从模型差异落到个人改动。公开模型卡为 320B 总参数、18B 激活参数，后一个数字在两份转写中有歧义。没有 trace 可以确认 copy 占比或加速比。 |
| [Q4 · 07:46–10:07](../transcripts/interview-nvidia-recording-01.local-indexed.md#l035) | 为什么选 INT4，有哪些其他精度可选？ | 你给出后端对 FP8/FP4 原生路径支持有限、AWQ 利用校准数据的激活分布、权重压缩能减少带宽占用并给长上下文腾出显存。三个理由可用。需要补清的是比较层次：INT4 是存储格式，AWQ 是量化方法，反量化与矩阵乘走哪条内核决定实际收益。单机最长上下文的读数缺测量条件。 |
| [Q5 · 10:07–12:56](../transcripts/interview-nvidia-recording-01.local-indexed.md#l044) | 还在面哪些方向？芯片和框架之间做哪层？继续做框架与来 NVIDIA 做这类工作，更想选什么？ | 你说明接触的机会以芯片公司的框架开发为主，工作是软件中间层，对直接做模型研发的团队接触少。你说框架有技术延续性，也希望在 NVIDIA 接触更完整的 LLM 生态。回答给出了真实取舍。对这个岗位，最有说服力的补充是一个“框架经验怎样帮我设计系统级测试”的例子。其他公司的名称、轮次均仅为自述。 |
| [Q6 · 12:56–14:07](../transcripts/interview-nvidia-recording-01.local-indexed.md#l055) | 请用英文自我介绍。 | 英文段覆盖应用统计背景、AI 芯片公司的框架工作、模型适配、精度/稳定性/性能排查，以及与算子团队、云团队和客户协作。几个英文专名在识别中变形，不能据此判断语法或发音。下一次可用一个你能量化或复现的测试案例替代一串职责名词。 |
| [Q7 · 14:07–16:05](../transcripts/interview-nvidia-recording-01.local-indexed.md#l060) | 刚才的题感觉如何、是否独立完成？最后那道 *get movie title(s)* 为什么没拿到分？ | 你确认独立完成，提到时间压力、部分内容没有复习、HTTP 请求类题近期较生疏。也补充以前做数据开发时接触过 REST API。关于分数，证据只到面试官说该题未得分，录像不含原题约束、提交源码或评测反馈。复盘应补 API 客户端练习，而不猜哪一行导致失分。 |
| [Q8 · 16:05–17:35](../transcripts/interview-nvidia-recording-01.local-indexed.md#l069) | 做过后端服务或平台吗？例如用 Python/FastAPI 起服务暴露接口。工程经验主要在哪里？ | 你说做过数据开发与数据质量检查，用 API 和开发服务是不同经历；快速搭出此类应用后端没有直接经验，主要积累仍在框架与模型适配。回答的经验边界明确。若能带出一个实际跑过、可复测的小服务，会更容易进入后续系统设计讨论。 |
| [Q9 · 17:35–22:02](../transcripts/interview-nvidia-recording-01.local-indexed.md#l076) | 以“介绍一下上海”为例，从接到请求到用户收到第一个字，走一遍完整流程。 | 你讲了 API server、chat template、tokenizer、采样参数、进程间通信、调度器的 token/KV 资源、worker/model runner、chunked prefill、采样与 token ID 回传。链路较完整。JSON schema 是可选分支；普通短请求可能一次就装入预算。建议收尾时补 detokenization 和对客户端的流式输出，明确“首 token”和“首个可见字”的区别。 |
| [Q10 · 22:02–25:41](../transcripts/interview-nvidia-recording-01.local-indexed.md#l095) | Prefill 与 decode 可以怎样一起运行或分离？ | 你从机械过程答起，描述 P 侧 KV 延迟释放、D 侧准备缓冲区、push/pull、完成通知、消费前等待，以及可能的布局调整或 host/device 拷贝。这些是有内容的实现点。首 token 在哪一侧采样、是否用 RDMA、怎样做布局转换，都取决于实现，不宜给所有部署套同一路径。 |
| [Q11 · 25:41–28:42](../transcripts/interview-nvidia-recording-01.local-indexed.md#l109) | 面试官把问题收窄到用户视角：部署时选 P/D 分离还是混部？ | 你先考虑放下模型的资源，再说明两侧排队、KV 搬运与干扰对时延的影响。对交互输出流畅度，分离可能改善高分位 ITL；离线文档场景可以先测混部的资源利用率。你也明确建议靠测试判断。继续补的是同硬件预算下测哪些指标，以及首 token 在哪一侧返回。 |
| [Q12 · 28:42–31:28](../transcripts/interview-nvidia-recording-01.local-indexed.md#l121) | 有无做过上层 Agent？算子优化 Agent 如何工作，和工程师本地 coding agent 加一个 Skill 有什么区别？ | 你谈到将历史算子库与同事经验提供给模型，在自研编译环境的容器里运行单测和 profiler，使模型按反馈继续优化，适用对象是较简单的算子或扩展。面试官指出本地 agent 加 Skill 也能做，你认可现有能力的封装形态。没有证据表明它已经提供团队级托管服务。 |
| [Q13 · 31:28–38:21](../transcripts/interview-nvidia-recording-01.local-indexed.md#l133) | 假设知识与工具都具备，怎样把批量算子优化做成工程系统，让人专注探索性工作？ | 你先交代没有整套落地经验，提出知识仓库、容器或沙箱、代码编写、编译、测试、profile、反馈迭代和最终交付。面试官两次要求先给整体框架。讨论 Git 还是数据库占了较长一段，触发、任务调度、任务状态、终止条件、验收和升级给人的规则没有串成入口到交付的过程。这是本场最值得用一张图重新回答的题目。 |
| [Q14 · 38:21–40:22](../transcripts/interview-nvidia-recording-01.local-indexed.md#l162) | 同样的显存怎么放下更多 token？ | 你从权重、激活和缓存分解预算，提出权重量化、KV 低精度、冷请求卸载，以及增加并行机器。前三项可以在固定设备预算内比较；增加机器属于扩容方案，应说明它改变了总资源。可再给一条“节约了多少设备字节，会多花多少传输时间”的测量口径。 |
| [Q15 · 40:22–42:55](../transcripts/interview-nvidia-recording-01.local-indexed.md#l170) | 普通注意力的历史越长，为什么显存会上涨？估算一条请求需哪些参数？ | 你说到每个历史 token 存 K/V、层数、KV head 数、K/V 维度、GQA/MQA、BF16 字节数与低精度 scale/group size，最后乘请求的 token 数。关键项大多已经在口述里。把维度写成一个式子，再代一次带单位的例子，听者就不用自己拼乘数。 |
| [Q16 · 42:55–44:16](../transcripts/interview-nvidia-recording-01.local-indexed.md#l180) | 调试时偶发一次乱码，如何定位？ | 你以 NaN/Inf 为经验假设，先找首个异常 token/step，再逐层、逐算子对照 tensor，说明要限制转储量。这条定位顺序值得保留。开始前可先看 token ID 是否已经分歧：若 IDs 一致，优先查解码与传输显示；若分歧，再追 logits、采样、缓存和算子。 |
| [Q17 · 44:16–48:24](../transcripts/interview-nvidia-recording-01.local-indexed.md#l186) | 你反问哪些需求值得做成整套 Agent，为什么个人 Skill 不够。 | 对方讲到大 Skill 的 token 成本、固定步骤可写成代码、定时或工程事件触发、云端独立运行，最后由人 review。你复述为垂直化、托管化的工具并确认理解。面试官还说目标是让同样的人做更多有意义的事。前面“十人、两人”的例子应当作设计情境，不是招聘或缩编承诺。 |

## 如果重答 Q13，先走完一个任务

下面是一种**复盘后的示范**，不是现场逐字稿，也不代表你已经建设过这套系统。

> 我会先挑一个有参考实现和固定输入集的算子，把任务定义成“在指定硬件上，正确性过关，并且延迟优于当前基线”。一次提交或夜间定时任务生成工单，写明源码版本、输入形状、设备和预算。worker 领到任务后先在固定镜像里复跑基线，再让模型提出一个候选改动。编译、精度对照和计时由脚本执行，模型只根据日志和 profile 决定下一次改什么。若候选更快且通过回归，系统保留补丁、复现命令和测量报告；若预算用尽、反复失败或收益不稳定，就把最佳版本和失败原因交给工程师。先跑通一个算子，再加队列、配额和并发。

这个示范用到了你已经讲出的容器、单测和 profiler，也吸收了反问时听到的真实需求。第一次演示只需一张任务状态图和三条结果：通过、性能回退、超时。向面试官解释重跑能否复用同一输入、谁触发、结果到哪里看、什么情况下人接手。知识库存放方式一句交代即可。有变更时可以增量更新记录或索引，“更新数据库就必须整体重写”需要具体设计才成立。

## 技术回答里可以直接拿来用的两处计算与选择

**KV cache。** 普通同结构注意力、K/V 同维度和同 dtype 时，单请求近似 `T × L × 2 × H_kv × head_dim × bytes_per_element`。举例取 4096 个 token、32 层、8 个 KV heads、head dim 128、BF16，得到 **512 MiB**。这是练习例子，未含量化元数据、分块尾部或跨卡分片。KDA/MLA 混合模型需按实际存储的状态另算。[计算与适用条件](../analysis/interview-nvidia-recording-01.technical-audit.md)

**部署选择。** 可以先答：“给我固定 GPU 数、输入/输出长度分布、请求到达率和延迟目标。对交互流量，我会比较混部与分离的 p99 ITL、p99 TTFT 和满足目标的请求数；对离线作业，更看整批完成时间和 tokens/s。KV 迁移和双队列也有代价，所以不会预设哪种一定赢。”这是对你原有回答的重排。若再追实现，就回到你现场已讲出的缓存保活和完成信号。[原答 L099–L119](../transcripts/interview-nvidia-recording-01.local-indexed.md#l099)

## 下次面试前，准备三份能演示的材料

| 优先级 | 材料 | 完成标准 |
| --- | --- | --- |
| P0 | 一个可重复运行的算子优化任务 | 一个固定输入与参考实现、一个基线、一个候选。能一键或按事件启动，分别输出数值误差、性能统计、版本信息和日志。人为引入一次错误、一次性能回退，展示系统如何拒收并向人报告。把这个演示压到 90 秒。 |
| P0 | 一个小 API 练习和一组测试 | 用本地模拟电影数据写一个客户端，覆盖分页、空结果、超时和错误状态。再用 FastAPI 暴露查询结果，分别解释“调用已有 API”和“对外提供可测服务”。这是针对题型的练习，接口与排序规则以自拟契约为准。 |
| P1 | 一页推理框架证据卡 | 一面画首 token 的 6 步路径，并标出结构化输出和 chunked prefill 的触发条件；另一面列混合状态池布局、AWQ 的硬件/质量条件、普通 KV 的字节算例和 P/D 部署的选型指标。对自研项目用 trace、配置或测试说明个人改动与效果，缺测的数据标待补。 |

英文自介可以围绕与岗位相关的一句话收束。供练习的写法是 *I adapt language models to our accelerator and debug accuracy, stability, and performance issues. I want to turn those debugging cases into repeatable tests for inference services.* 这是根据本场经历和你表达的工作意愿写出的练习句；下次可接一个自己确实做过的例子。

## 回听与证据边界

- 最优先回听 Q13 面试官对设计题的两次澄清，以及 Q17 对工作流的回答。另备英文自介、激活参数、API 笔试、P/D 选型、KV 估算片段。8 段剪辑在 `daily-work` 本地保存，归档中的时间索引可直接对应原视频。[本地片段索引](/root/workspace/learning/daily-work/work/managed/interview-video-analysis/derived/nvidia-20261206-review-clips/clip-index.json)
- 公司/岗位线索来自文件名与现场对话。没有笔试提交内容、正式岗位量表、实机 profile 或可对照的人工作品，不对招聘结果、人格、英语分数作推断。
- 本版采用本机 SenseVoiceSmall 与 Paraformer 的全音轨识别及重点窗口复查；英语段另用 Whisper-base.en 复核部分词句。两套全片模型共享切点，也可能共同听错。ZenMux 两条路线的首次请求均遭当前订阅密钥拒绝（HTTP 403），没有云端正文参与本版判断。[逐项对照](../analysis/interview-nvidia-recording-01.asr-comparison.md) · [技术核查](../analysis/interview-nvidia-recording-01.technical-audit.md)
