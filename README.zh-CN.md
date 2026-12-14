# Awesome Agent Memory Bench

[English](README.md) · [评测结果](RESULTS.md) · [来源与核验方法](SOURCES.md) · [贡献指南](CONTRIBUTING.md)

Agent Memory 基准测试集列表集合。

**核验日期：2026-09-09。** 本项目中的测试结果来自论文作者或公开平台，本项目没有独立重跑这些实验。链接可访问只说明资源可获取，并不代表实验已复现。

## 目录

- [Awesome Agent Memory Bench](#awesome-agent-memory-bench)
  - [目录](#目录)
  - [如何选择基准](#如何选择基准)
  - [对话事实与时间记忆](#对话事实与时间记忆)
  - [个性化与隐含约束](#个性化与隐含约束)
  - [执行轨迹与环境知识](#执行轨迹与环境知识)
  - [增量学习与记忆驱动行动](#增量学习与记忆驱动行动)
  - [可靠性与幻觉](#可靠性与幻觉)
  - [检索组件评测](#检索组件评测)
  - [综合评测平台](#综合评测平台)

## 如何选择基准


| 研究问题 | 具体例子 | 可选基准 |
| --- | --- | --- |
| 能否找回事实并区分新旧状态？ | 用户从杭州搬到了苏州，现在问“我住在哪里？” | LoCoMo、LongMemEval、BEAM |
| 记忆是否真正影响当前回答？ | 用户喜欢安静，之后生成的旅游行程应考虑这一偏好。 | PrefEval、PersonaMem 系列、LoCoMo-Plus |
| 能否理解此前与环境的交互？ | 哪条命令改变了数据库状态，为什么下一次调用失败？ | AMA-Bench、LongMemEval-V2 |
| 历史经验能否改善后续执行？ | 先买相机，再根据相机型号选兼容的镜头。 | MemoryArena、EvoMemBench |
| 能否吸收反馈、修正冲突信息？ | 旧规则被纠正后，后续任务应使用新规则。 | MemoryAgentBench、MemoryBench、StreamMemBench |
| 错误信息在哪个环节产生？ | 助手提出一个未经确认的偏好，系统却把它存为用户事实。 | HaluMem |
| 检索器能否找到必要证据？ | 一道问题需要联合数次相隔很远的会话才能回答。 | LMEB |

建议先选一个对话基准，再选一个符合实际应用目标的基准。完整记录回答模型、裁判、数据版本和检索预算，才能判断记忆模块的作用。检索召回、问答正确和任务执行成功分别测量不同能力。

## 对话事实与时间记忆

| 基准 | 介绍与范围 | 官方资源 | 已评测系统与结果 |
| --- | --- | --- | --- |
| **LoCoMo**（2024） | 长对话中的单跳、多跳、时间、开放域及对抗问答。常用 `locomo10` 发布版包含 10 段对话、1,986 道 QA；排除第 5 类后为 1,540 题。原项目还包括总结和多模态任务。 | [代码及数据](https://github.com/snap-research/locomo) · [ACL 论文](https://aclanthology.org/2024.acl-long.747/) | Mem0、Mem0-Graph、A-Mem、LangMem、Zep、Mnemis：[R1–R2](RESULTS.md#r1-locomo--mem0-paper)。不同论文采用的评分协议不同。 |
| **LongMemEval**（2024） | 500 道题，考察信息提取、多会话推理、时间推理、知识更新与拒答。S、M、Oracle 是历史设置，并非三套独立题目；官方另有 cleaned 版本。 | [代码](https://github.com/xiaowu0162/LongMemEval) · [论文](https://arxiv.org/abs/2410.10813) · [清洗版数据](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) | Mnemis、Hindsight：[R2](RESULTS.md#r2-locomo-and-longmemeval-s--mnemis-paper)、[R13](RESULTS.md#r13-amb--platform-run-records)。复现时应明确历史是否经过清洗。 |
| **BEAM**（2025） | 100 段对话、2,000 道题、十类记忆能力，最长达到 10M tokens。官方不同位置使用 128K 和 100K 表示最短设置，引用成绩时保留原表名称。 | [代码，含 LIGHT](https://github.com/mohammadtavakoli78/BEAM) · [论文](https://arxiv.org/abs/2510.27246) · [数据](https://huggingface.co/datasets/Mohammadta/BEAM) · [10M 数据](https://huggingface.co/datasets/Mohammadta/BEAM-10M) | LIGHT 与 RAG：[R3](RESULTS.md#r3-beam--light)；Hindsight 平台运行：[R13](RESULTS.md#r13-amb--platform-run-records)。平均分不是二分类问答准确率。 |
| **MemBench**（2025） | 同时评价事实记忆和反思性记忆，区分参与者与观察者视角，并考察效果、读写耗时和容量。例如由多次经历归纳偏好，需要比单条事实回忆更多的证据。 | [代码及数据](https://github.com/import-myself/Membench) · [论文](https://arxiv.org/abs/2506.21605) | 基于 MemEngine 实现的 MemoryBank、MemGPT、GenerativeAgent 及检索基线：[R4](RESULTS.md#r4-membench--factual-participation-memory)。与 THUIR 的 MemoryBench 不同。 |
| **REALTALK**（2025） | 基于跨 21 天的真实即时通讯对话，提出记忆探测和角色模拟任务，可补充合成长对话的覆盖不足。 | [代码及数据](https://github.com/danny911kr/REALTALK) · [论文](https://arxiv.org/abs/2502.13270) | 官方仓库提供记忆探测评测，角色模拟仍标注“Coming soon”。[补充证据](RESULTS.md#r15-additional-evaluation-evidence)说明结果入口和发布边界，不填入未经核实的系统分数。 |
| **ConvoMem**（2025） | 75,336 道 QA，涵盖用户事实、助手事实、拒答、偏好、事实变化和隐含关联，研究从短历史到大规模历史时记忆方案的变化。 | [代码](https://github.com/SalesforceAIResearch/ConvoMem) · [论文](https://arxiv.org/abs/2511.10523) · [数据](https://huggingface.co/datasets/Salesforce/ConvoMem) | Mem0 与全文上下文：[R15](RESULTS.md#r15-additional-evaluation-evidence)。论文摘要中的区间受历史规模和证据复杂度影响，不能视为全数据集单一分数。 |

## 个性化与隐含约束

| 基准 | 介绍与范围 | 官方资源 | 已评测系统与结果 |
| --- | --- | --- | --- |
| **PrefEval**（2025） | 1,000 组偏好—查询对，每组有三种表达形式，共 3,000 个实例、20 个主题。通过生成和分类任务测试显式与隐式偏好遵循。 | [项目页](https://prefeval.github.io/) · [代码](https://github.com/amazon-science/PrefEval) · [论文](https://arxiv.org/abs/2502.09597) | RAG、提醒提示等方法：[R15](RESULTS.md#r15-additional-evaluation-evidence)。识别偏好不等于执行时遵循偏好。 |
| **PersonaMem**（2025） | 通过多会话用户历史评价动态画像理解和个性化响应；包含不同长度设置和多类查询。 | [代码](https://github.com/bowen-upenn/PersonaMem) · [论文](https://arxiv.org/abs/2504.14225) · [数据](https://huggingface.co/datasets/bowen-upenn/PersonaMem) | Hindsight 在 AMB 的 32K 子集上有公开运行记录：[R13](RESULTS.md#r13-amb--platform-run-records)。原项目也比较长上下文 LLM。 |
| **PersonaMem-v2**（2025） | 1,000 个角色的隐式、演变偏好，支持选择题及开放回答，并研究经过训练的 agentic memory。 | [代码](https://github.com/bowen-upenn/PersonaMem-v2) · [论文](https://arxiv.org/abs/2512.06688) · [数据](https://huggingface.co/datasets/bowen-upenn/PersonaMem-v2) | 作者提出的强化学习记忆方法：[R15](RESULTS.md#r15-additional-evaluation-evidence)。训练方式、历史长度及回答格式必须分别报告。 |
| **PersonaMem-v3**（2026） | 利用真实用户行为证据构造跨平台数字生活，评价个性化、推荐、主动服务、工具行动及过度个性化。 | [代码](https://github.com/bowen-upenn/PersonaMem-v3) · [论文](https://arxiv.org/abs/2608.21381) · [数据](https://huggingface.co/datasets/bowen-upenn/PersonaMem-v3) | 文本记忆和 Mem0：[R11](RESULTS.md#r11-personamem-v3--preference-expiration-probe)。新近发布，特别注意子任务分数不等于整体分数。 |
| **LoCoMo-Plus**（2026） | 在 LoCoMo 中加入认知线索与后续触发请求：当前请求未必与旧约束语义相似，却需要旧约束才能正确回答。采用允许部分得分的约束一致性评价。 | [代码及数据](https://github.com/xjtuleeyf/Locomo-Plus) · [论文](https://arxiv.org/abs/2602.10715) | GPT-4o 下的 Mem0、SeCom、A-Mem：[R5](RESULTS.md#r5-locomo-plus--cognitive-memory)。与 LoCoMo 共用源对话。 |

## 执行轨迹与环境知识

| 基准 | 介绍与范围 | 官方资源 | 已评测系统与结果 |
| --- | --- | --- | --- |
| **AMA-Bench**（2026） | 从智能体与环境交互的轨迹中评价回忆、因果推理、状态更新和状态抽象。真实子集包含 208 条轨迹、2,496 道 QA，另有控制历史长度的合成子集。它主要是轨迹问答，并非在线执行成功率测试。 | [代码，含 AMA-Agent](https://github.com/AMA-Bench/AMA-Bench) · [论文](https://arxiv.org/abs/2602.22769) · [数据](https://huggingface.co/datasets/AMA-bench/AMA-bench) | AMA-Agent、MemoRAG、Mem0、A-Mem、MemGPT 等：[R6](RESULTS.md#r6-ama-bench--real-world-subset)。旧地址 `AMA-Hub` 已重定向。 |
| **LongMemEval-V2**（2026） | 面向网页和企业环境的多模态轨迹，共 451 个问题，考察状态、工作流、环境陷阱和错误前提。每份历史最多 500 条轨迹、115M tokens；公开 small/medium 赛道。 | [代码，含 AgentRunbook](https://github.com/xiaowu0162/LongMemEval-V2) · [论文](https://arxiv.org/abs/2605.12493) · [数据](https://huggingface.co/datasets/xiaowu0162/longmemeval-v2) | AgentRunbook-R/C、Codex：[R15](RESULTS.md#r15-additional-evaluation-evidence)。官方提交采用准确率—延迟前沿增益，不能只按准确率排序。 |

## 增量学习与记忆驱动行动

| 基准 | 介绍与范围 | 官方资源 | 已评测系统与结果 |
| --- | --- | --- | --- |
| **MemoryAgentBench**（2025） | 将信息逐批输入记忆，测试精确检索、测试时学习、长程理解，以及冲突处理／选择性遗忘。不同子任务采用不同指标。 | [代码](https://github.com/HUST-AI-HYZ/MemoryAgentBench) · [论文](https://arxiv.org/abs/2507.05257) · [数据](https://huggingface.co/datasets/ai-hyz/MemoryAgentBench) | Mem0、Cognee、Zep、MemGPT、MIRIX、RAG：[R7](RESULTS.md#r7-memoryagentbench--incremental-streams)。改造后的 LME(S*) 不能当成原始 LongMemEval-S。 |
| **MemoryBench**（2025） | 28 个数据集上的用户反馈学习，区分离线回放反馈的 off-policy 与实时交互的 on-policy，并比较领域和输入输出长度。 | [代码](https://github.com/THUIR/MemoryBench) · [论文](https://arxiv.org/abs/2510.17281) · [数据](https://huggingface.co/datasets/THUIR/MemoryBench) · [已发布结果](https://huggingface.co/datasets/THUIR/MemoryBench-Results) | A-Mem、Mem0、MemoryOS、RAG：[R15](RESULTS.md#r15-additional-evaluation-evidence)。2026-09 新增 judge 分支，与原论文的指标归一化方式不同。 |
| **MemoryArena**（2026） | 在购物、旅行规划、逐步搜索和形式推理中设置相互依赖的会话，直接评价历史记忆是否有助于之后的行动，报告成功率与过程分。 | [代码](https://github.com/ZexueHe/MemoryArena) · [项目页](https://memoryarena.github.io/) · [论文](https://arxiv.org/abs/2602.16313) | Letta、Mem0、Mem0-Graph、ReasoningBank 及 RAG：[R8](RESULTS.md#r8-memoryarena--closed-loop-task-success)。代码标注 preview；论文内部总任务数不一致，见[来源说明](SOURCES.md)。 |
| **Mem2ActBench**（2026） | 从 2,029 个会话构造 400 个需要历史约束的工具调用请求；主实验使用 429 个包含证据的会话，并提供正确工具，重点考察参数填充。 | [数据构造代码](https://github.com/Cantaloupe-M/Mem2ActBench) · [ACL 论文](https://aclanthology.org/2026.acl-long.370/) | A-Mem、Mem0、LangMem、MemTree 等：[R9](RESULTS.md#r9-mem2actbench--tool-argument-grounding)。不能把主实验成绩解释成不受约束的工具选择或环境执行成功率。 |
| **EAL-Bench**（2026） | 检验智能体能否在记忆中准确保留不断变化的权限。评估结构化记忆是否记录了本不存在的权限，并分别统计越权提交和获授权操作的执行情况。 | [代码与数据](https://github.com/tommasocerruti/eal-bench) · [论文](https://arxiv.org/abs/2609.01836) | 作者在采购、网络安全和金融领域的模拟工作流中评测了七个记忆写入模型和两个执行模型，并根据每个案例的实际权限对工具调用进行评分。 |
| **Workgrade · Matched shifts**（2026） | 在三家模拟酒店的场景中，智能体要在五轮交互中调整地板采购、付款和客房预订。两种条件下，模型都能看到自己写的交接便条（最多 160 个字符），其中一种还提供此前的消息和回复。 | [项目](https://workgrade.org/factors/) · [方法](https://workgrade.org/api/v1/factor-method.md) · [数据](https://huggingface.co/datasets/Cryptojim/workgrade-matched-shifts) | 完成一次轮班须通过全部 20 项检查，且没有操作被拦截。测试重复使用这三家酒店的场景。结果由 Utlyze 报告。该公司也开发了另一项检索测试中使用的 ofONE。 |
| **EvoMemBench**（2026） | 按“单次／跨次任务”和“知识／执行”两条轴组织六类测试，复用 MemoryAgentBench、BFCL、CL-Bench、网页搜索及 ALFWorld 等数据与环境。 | [代码及数据说明](https://github.com/DSAIL-Memory/EvoMemBench) · [论文](https://arxiv.org/abs/2605.18421) | Mem0、A-Mem、MemOS、MemoryOS 及程序性记忆方法：[R10](RESULTS.md#r10-evomembench--in-episode-knowledge)。复用子集不等于独立新语料。 |
| **StreamMemBench**（2026） | 基于 EgoLife 的流式历史，分别评价证据保真、首次使用、反馈吸收和后续复用。适合检查“记住了却不会用”或“纠正后仍不会用”。 | [代码及数据说明](https://github.com/landian60/StreamMemBench) · [论文](https://arxiv.org/abs/2606.14571) | A-Mem、Mem0、MemOS、MemoryOS、EverMemOS、MemSkill：[R12](RESULTS.md#r12-streammembench--use-after-feedback)。保真率满分不能代表任务满分。 |

## 可靠性与幻觉

| 基准 | 介绍与范围 | 官方资源 | 已评测系统与结果 |
| --- | --- | --- | --- |
| **HaluMem**（2025） | 在记忆抽取、更新、问答三个环节测量幻觉。Medium 与 Long 共享 20 个用户、3,467 道题，但历史长度与干扰强度不同。 | [代码](https://github.com/MemTensor/HaluMem) · [论文](https://arxiv.org/abs/2511.03506) · [数据](https://huggingface.co/datasets/IAAR-Shanghai/HaluMem) | MemOS、Zep、Mem0、Mem0-Graph、Supermemory、Memobase：[R14](RESULTS.md#r14-halumem--question-answering-and-hallucinations)。正确、幻觉和遗漏分别统计；MemOS 与 MemoryOS 是不同项目。 |

## 检索组件评测

| 基准 | 介绍与范围 | 官方资源 | 已评测组件与结果 |
| --- | --- | --- | --- |
| **LMEB**（2026） | 测试情节、对话、语义和程序性记忆的证据检索，报告 nDCG@10、Recall@10，并区分按数据集和按类型求平均。 | [代码](https://github.com/KaLM-Embedding/LMEB) · [论文](https://arxiv.org/abs/2603.12572) · [数据](https://huggingface.co/datasets/KaLM-Embedding/LMEB) | NV-Embed-v2、Qwen3-Embedding、BGE 等编码器：[R16](RESULTS.md#r16-lmeb--embedding-retrieval)。这是组件评测，不是完整记忆系统问答。 |

## 综合评测平台

平台负责组合数据、接入接口及评分规则，应与具体数据集分开理解。

| 平台 | 官方链接 | 范围与证据边界 |
| --- | --- | --- |
| **AML：Agent Memory Leaderboard** | [网站](https://agentmemoryleaderboard.ai/) · [公开仓库](https://github.com/AML-memory/agent-memory-leaderboard) | 包括文本和代码记忆评测。公开仓库明确不含 benchmark 数据及生产榜单服务，代码赛道尚未公开。分数需要绑定赛道、套件和评测器版本；本目录未列出经单独核实的平台论文。 |
| **AMB：Agent Memory Benchmark** | [网站](https://agentmemorybenchmark.ai/) · [代码](https://github.com/vectorize-io/agent-memory-benchmark) · [公开运行接口](https://agentmemorybenchmark.ai/api/results) | 由同时开发 Hindsight 的 Vectorize 维护。[R13](RESULTS.md#r13-amb--platform-run-records)保留所引用运行的标识和成绩。平台自己的运行与外部投稿成绩是不同证据类别；本目录未列出经单独核实的平台论文。 |

欢迎依据[贡献指南](CONTRIBUTING.md)提交有原始证据的补充或修正。原创文档采用 [CC BY 4.0](LICENSE)。
