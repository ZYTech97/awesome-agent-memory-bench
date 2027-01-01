# Awesome Agent Memory Bench

[简体中文](README.zh-CN.md) · [Reported results](RESULTS.md) · [Evidence and methodology](SOURCES.md) · [Contributing](CONTRIBUTING.md)

A list of benchmarks for agent memory.

**Last reviewed: 2026-09-09.** Results are reported by the cited authors or platforms; this project has not independently rerun them. A working link establishes availability, not experimental reproducibility.

## Contents

- [Awesome Agent Memory Bench](#awesome-agent-memory-bench)
  - [Contents](#contents)
  - [Choosing a benchmark](#choosing-a-benchmark)
  - [Conversation, facts, and temporal memory](#conversation-facts-and-temporal-memory)
  - [Personalization and implicit constraints](#personalization-and-implicit-constraints)
  - [Agent trajectories and environment knowledge](#agent-trajectories-and-environment-knowledge)
  - [Incremental learning and memory-guided action](#incremental-learning-and-memory-guided-action)
  - [Reliability and hallucinations](#reliability-and-hallucinations)
  - [Retrieval components](#retrieval-components)
  - [Evaluation platforms](#evaluation-platforms)

## Choosing a benchmark

The categories describe the main evaluation target; a benchmark may cover several capabilities. Examples below are illustrative, not quotations from test data.

| Research question | Example | Starting points |
| --- | --- | --- |
| Can the assistant recover facts and distinguish old from current information? | “I moved from Hangzhou to Suzhou.” → Where do I live now? | LoCoMo, LongMemEval, BEAM |
| Does memory change the answer appropriately? | A user prefers quiet places; a later itinerary should respect that preference. | PrefEval, PersonaMem series, LoCoMo-Plus |
| Can an agent understand its past interaction with an environment? | Which command changed a database state, and why did the next call fail? | AMA-Bench, LongMemEval-V2 |
| Does experience improve later execution? | Remember the camera bought earlier when choosing a compatible lens. | MemoryArena, EvoMemBench |
| Can memory learn from feedback and revise conflicting facts? | An earlier rule is corrected; later tasks must use the correction. | MemoryAgentBench, MemoryBench, StreamMemBench |
| Where does false information enter the pipeline? | The assistant suggests an unconfirmed preference and subsequently stores it as fact. | HaluMem |
| Does the retriever find the required evidence? | Several distant turns jointly support one query. | LMEB |

For a useful first evaluation, combine a conversation benchmark with a benchmark matching the intended application. Keep the answer model, evaluator, data version, and retrieval budget explicit. QA accuracy, retrieval recall, and task success answer different questions.

## Conversation, facts, and temporal memory

| Benchmark | What it measures and scope | Official resources | Evaluated systems / evidence |
| --- | --- | --- | --- |
| **LoCoMo** (2024) | Long conversations with single-hop, multi-hop, temporal, open-domain, and adversarial QA. The commonly used `locomo10` release has 10 conversations and 1,986 QA pairs; excluding category 5 leaves 1,540. The original project also includes summarization and multimodal tasks. | [Code/data](https://github.com/snap-research/locomo) · [ACL paper](https://aclanthology.org/2024.acl-long.747/) | Mem0, Mem0-Graph, A-Mem, LangMem, Zep, Mnemis: [results R1–R2](RESULTS.md#r1-locomo--mem0-paper). Protocols differ across papers. |
| **LongMemEval** (2024) | 500 questions testing extraction, multi-session reasoning, temporal reasoning, updates, and abstention. S, M, and Oracle are history settings, not independent sets of questions. A cleaned release is available. | [Code](https://github.com/xiaowu0162/LongMemEval) · [Paper](https://arxiv.org/abs/2410.10813) · [Cleaned data](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) | Mnemis and Hindsight: [R2](RESULTS.md#r2-locomo-and-longmemeval-s--mnemis-paper), [R13](RESULTS.md#r13-amb--platform-run-records). Identify original versus cleaned histories. |
| **BEAM** (2025) | Ten memory abilities over 100 conversations and 2,000 questions, with histories extending to 10M tokens. The source uses both 128K and 100K labels for its shortest setting; preserve the label of the actual result table. | [Code, including LIGHT](https://github.com/mohammadtavakoli78/BEAM) · [Paper](https://arxiv.org/abs/2510.27246) · [Data](https://huggingface.co/datasets/Mohammadta/BEAM) · [10M data](https://huggingface.co/datasets/Mohammadta/BEAM-10M) | LIGHT versus RAG: [R3](RESULTS.md#r3-beam--light). Hindsight platform runs: [R13](RESULTS.md#r13-amb--platform-run-records). The mean score is not binary QA accuracy. |
| **MemBench** (2025) | Factual and reflective memory, participation and observation perspectives, and effectiveness, latency, and capacity. Useful for testing whether summaries preserve evidence for higher-level inference. | [Code/data](https://github.com/import-myself/Membench) · [Paper](https://arxiv.org/abs/2506.21605) | MemoryBank, MemGPT, GenerativeAgent and retrieval baselines, implemented through MemEngine: [R4](RESULTS.md#r4-membench--factual-participation-memory). Distinct from THUIR MemoryBench. |
| **REALTALK** (2025) | Authentic messaging-app conversations spanning 21 days; memory probing and persona simulation. Complements synthetic conversational histories. | [Code/data](https://github.com/danny911kr/REALTALK) · [Paper](https://arxiv.org/abs/2502.13270) | The official repository implements memory-probing evaluation and still labels persona simulation “Coming soon.” See [additional evidence](RESULTS.md#r15-additional-evaluation-evidence); no unverified system score is inserted. |
| **ConvoMem** (2025) | 75,336 QA pairs across user facts, assistant facts, abstention, preferences, changing facts, and implicit connections. Studies the transition from small histories to larger retrieval workloads. | [Code](https://github.com/SalesforceAIResearch/ConvoMem) · [Paper](https://arxiv.org/abs/2511.10523) · [Data](https://huggingface.co/datasets/Salesforce/ConvoMem) | Mem0 versus full context: [R15](RESULTS.md#r15-additional-evaluation-evidence). Headline ranges depend on history size and evidence complexity. |

## Personalization and implicit constraints

| Benchmark | What it measures and scope | Official resources | Evaluated systems / evidence |
| --- | --- | --- | --- |
| **PrefEval** (2025) | 1,000 preference–query pairs in three forms, yielding 3,000 instances across 20 topics. Tests explicit and implicit preference following through generation and classification. | [Project](https://prefeval.github.io/) · [Code](https://github.com/amazon-science/PrefEval) · [Paper](https://arxiv.org/abs/2502.09597) | RAG, reminder prompting, and other strategies: [R15](RESULTS.md#r15-additional-evaluation-evidence). A preference-recognition score does not establish successful personalization in action. |
| **PersonaMem** (2025) | Dynamic user profiles and personalized responses across multi-session histories; length-specific settings and several query types. | [Code](https://github.com/bowen-upenn/PersonaMem) · [Paper](https://arxiv.org/abs/2504.14225) · [Data](https://huggingface.co/datasets/bowen-upenn/PersonaMem) | Hindsight on the AMB 32K subset: [R13](RESULTS.md#r13-amb--platform-run-records). The original project also evaluates long-context LLMs. |
| **PersonaMem-v2** (2025) | Implicit and evolving preferences for 1,000 personas. Includes multiple-choice and open-ended evaluation, and a trained agentic-memory approach. | [Code](https://github.com/bowen-upenn/PersonaMem-v2) · [Paper](https://arxiv.org/abs/2512.06688) · [Data](https://huggingface.co/datasets/bowen-upenn/PersonaMem-v2) | Author-proposed RL agentic memory: [R15](RESULTS.md#r15-additional-evaluation-evidence). Separate training regime, context length, and response format. |
| **PersonaMem-v3** (2026) | Cross-platform user understanding, recommendation, agentic tasks, proactive assistance, and inappropriate personalization. Builds user worlds from real-world engagement evidence. | [Code](https://github.com/bowen-upenn/PersonaMem-v3) · [Paper](https://arxiv.org/abs/2608.21381) · [Data](https://huggingface.co/datasets/bowen-upenn/PersonaMem-v3) | Textual memory and Mem0: [R11](RESULTS.md#r11-personamem-v3--preference-expiration-probe). New release; subtask scores are not overall scores. |
| **LoCoMo-Plus** (2026) | Adds cognitive cue–trigger pairs to LoCoMo: a later query may have little lexical overlap with an earlier constraint. Evaluates constraint consistency with partial credit. | [Code/data](https://github.com/xjtuleeyf/Locomo-Plus) · [Paper](https://arxiv.org/abs/2602.10715) | Mem0, SeCom, A-Mem under GPT-4o: [R5](RESULTS.md#r5-locomo-plus--cognitive-memory). Shares source dialogues with LoCoMo. |

## Agent trajectories and environment knowledge

| Benchmark | What it measures and scope | Official resources | Evaluated systems / evidence |
| --- | --- | --- | --- |
| **AMA-Bench** (2026) | Recall, causal inference, state updating, and state abstraction over agent–environment trajectories. Real-world subset: 208 trajectories, 2,496 QA; a separate synthetic suite controls horizon length. This is trajectory QA, not online task execution. | [Code, including AMA-Agent](https://github.com/AMA-Bench/AMA-Bench) · [Paper](https://arxiv.org/abs/2602.22769) · [Data](https://huggingface.co/datasets/AMA-bench/AMA-bench) | AMA-Agent, MemoRAG, Mem0, A-Mem, MemGPT and others: [R6](RESULTS.md#r6-ama-bench--real-world-subset). Old `AMA-Hub` links redirect to the current repository. |
| **LongMemEval-V2** (2026) | 451 questions over multimodal web/enterprise trajectories; tests state, workflows, local pitfalls, and incorrect premises. Up to 500 trajectories and 115M tokens per haystack; public small/medium tiers. | [Code, including AgentRunbook](https://github.com/xiaowu0162/LongMemEval-V2) · [Paper](https://arxiv.org/abs/2605.12493) · [Data](https://huggingface.co/datasets/xiaowu0162/longmemeval-v2) | AgentRunbook-R/C and Codex: [R15](RESULTS.md#r15-additional-evaluation-evidence). Official submissions score accuracy–latency frontier gain, not accuracy alone. |

## Incremental learning and memory-guided action

| Benchmark | What it measures and scope | Official resources | Evaluated systems / evidence |
| --- | --- | --- | --- |
| **MemoryAgentBench** (2025) | Incrementally ingested streams; accurate retrieval, test-time learning, long-range understanding, and conflict handling / selective forgetting. Different tasks use different metrics. | [Code](https://github.com/HUST-AI-HYZ/MemoryAgentBench) · [Paper](https://arxiv.org/abs/2507.05257) · [Data](https://huggingface.co/datasets/ai-hyz/MemoryAgentBench) | Mem0, Cognee, Zep, MemGPT, MIRIX and RAG: [R7](RESULTS.md#r7-memoryagentbench--incremental-streams). Its modified LME(S*) is not the original LongMemEval-S. |
| **MemoryBench** (2025) | Learning from simulated user feedback across 28 datasets. Distinguishes off-policy replay and on-policy interaction, domains, and input/output lengths. | [Code](https://github.com/THUIR/MemoryBench) · [Paper](https://arxiv.org/abs/2510.17281) · [Data](https://huggingface.co/datasets/THUIR/MemoryBench) · [Released results](https://huggingface.co/datasets/THUIR/MemoryBench-Results) | A-Mem, Mem0, MemoryOS and RAG: [R15](RESULTS.md#r15-additional-evaluation-evidence). The 2026-09 judge-based branch differs from the original metric aggregation. |
| **MemoryArena** (2026) | Interdependent sessions in shopping, travel planning, progressive web search, and formal reasoning. Measures whether memory supports later actions, using success and process scores. | [Code](https://github.com/ZexueHe/MemoryArena) · [Project](https://memoryarena.github.io/) · [Paper](https://arxiv.org/abs/2602.16313) | Letta, Mem0, Mem0-Graph, ReasoningBank and RAG: [R8](RESULTS.md#r8-memoryarena--closed-loop-task-success). Repository is labeled a preview; paper contains inconsistent total task counts, documented in [SOURCES](SOURCES.md). |
| **Mem2ActBench** (2026) | Memory-grounded tool arguments: 400 queries constructed from 2,029 sessions. Main experiments use 429 evidence-containing sessions and supply the gold tool. | [Construction code](https://github.com/Cantaloupe-M/Mem2ActBench) · [ACL paper](https://aclanthology.org/2026.acl-long.370/) | A-Mem, Mem0, LangMem, MemTree and others: [R9](RESULTS.md#r9-mem2actbench--tool-argument-grounding). Do not present main results as unrestricted tool selection or real environment success. |
| **EAL-Bench** (2026) | Tests whether agents preserve changing permissions in memory. Measures false authority in typed memory and unauthorized tool submissions alongside authorized use. | [Code and data](https://github.com/tommasocerruti/eal-bench) · [Paper](https://arxiv.org/abs/2609.01836) | The authors evaluate seven memory writers and two executors in synthetic procurement, cybersecurity, and finance workflows. Tool submissions are scored against case-specific permissions. |
| **Bellhaven Parcels** (2027) | Tests whether new couriers act on inherited records after a bridge reopens without notice. Compares the share of eligible parcels first routed over the bridge with outdated versus empty records, paired by town. | [Preprint](https://jdong-bot.github.io/research-papers/outdated-records/) · [Data and analysis](https://huggingface.co/datasets/jdongbot/courier-agent-memory) | The author tested Claude Haiku 5.5 in 16 simulated towns. Three towns account for most of the difference. The release supports reanalysis of aggregate counts and excludes the simulator and raw logs. |
| **EvoMemBench** (2026) | Two axes: within/across episodes and knowledge/execution. Six task suites draw on MemoryAgentBench, BFCL, CL-Bench, web search and ALFWorld. | [Code/data instructions](https://github.com/DSAIL-Memory/EvoMemBench) · [Paper](https://arxiv.org/abs/2605.18421) | Mem0, A-Mem, MemOS, MemoryOS and procedural memories: [R10](RESULTS.md#r10-evomembench--in-episode-knowledge). Subsets reuse existing benchmarks and are not independent new corpora. |
| **StreamMemBench** (2026) | Streaming histories derived from EgoLife; separately measures evidence preservation, initial use, feedback incorporation, and later reuse. | [Code/data instructions](https://github.com/landian60/StreamMemBench) · [Paper](https://arxiv.org/abs/2606.14571) | A-Mem, Mem0, MemOS, MemoryOS, EverMemOS, MemSkill: [R12](RESULTS.md#r12-streammembench--use-after-feedback). Perfect retention can coexist with poor task performance. |

## Reliability and hallucinations

| Benchmark | What it measures and scope | Official resources | Evaluated systems / evidence |
| --- | --- | --- | --- |
| **HaluMem** (2025) | Operation-level hallucinations in extraction, updating, and QA. Medium/Long share 20 users and 3,467 QA pairs but differ in context length and interference. | [Code](https://github.com/MemTensor/HaluMem) · [Paper](https://arxiv.org/abs/2511.03506) · [Data](https://huggingface.co/datasets/IAAR-Shanghai/HaluMem) | MemOS, Zep, Mem0, Mem0-Graph, Supermemory, Memobase: [R14](RESULTS.md#r14-halumem--question-answering-and-hallucinations). Distinguish correctness, hallucinations, and omissions; MemOS and MemoryOS are different systems. |

## Retrieval components

| Benchmark | What it measures and scope | Official resources | Evaluated components / evidence |
| --- | --- | --- | --- |
| **LMEB** (2026) | Evidence retrieval across episodic, dialogue, semantic, and procedural memory. Reports nDCG@10 and Recall@10; both dataset- and type-averaged scores are available. | [Code](https://github.com/KaLM-Embedding/LMEB) · [Paper](https://arxiv.org/abs/2603.12572) · [Data](https://huggingface.co/datasets/KaLM-Embedding/LMEB) | NV-Embed-v2, Qwen3-Embedding, BGE and other encoders: [R16](RESULTS.md#r16-lmeb--embedding-retrieval). Component evaluation, not end-to-end memory-system QA. |

## Evaluation platforms

Platforms package datasets, adapters, and evaluation rules. They are separate from the datasets above.

| Platform | Resources | Scope and evidence boundary |
| --- | --- | --- |
| **AML — Agent Memory Leaderboard** | [Website](https://agentmemoryleaderboard.ai/) · [Public repository](https://github.com/AML-memory/agent-memory-leaderboard) | Textual and coding memory evaluation. The public repository explicitly does **not** contain benchmark data or the production leaderboard service; the coding track is unreleased. Public scores must be tied to track and suite/pipeline version. No separately verified standalone platform paper is listed here. |
| **AMB — Agent Memory Benchmark** | [Website](https://agentmemorybenchmark.ai/) · [Code](https://github.com/vectorize-io/agent-memory-benchmark) · [Public run API](https://agentmemorybenchmark.ai/api/results) | Maintained by Vectorize, which also develops Hindsight. [R13](RESULTS.md#r13-amb--platform-run-records) preserves selected run identifiers and scores. Local platform runs and externally reported results are different evidence categories. No separately verified standalone platform paper is listed here. |

Contributions with primary evidence are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). Original documentation is licensed under [CC BY 4.0](LICENSE).
