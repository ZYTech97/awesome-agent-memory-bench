# Reported evaluation results / 已公开评测结果

[English catalog](README.md) · [中文目录](README.zh-CN.md) · [Evidence policy / 来源规范](SOURCES.md)

Reviewed / 核验日期：**2026-09-09**. These are selected, source-verified extracts, not independent reproductions or a cross-benchmark ranking. 本文核验的是公开报告内容，没有独立复现实验，也不将不同基准拼成总榜。

Evidence labels / 证据标签：**P** = paper-reported / 论文报告；**A** = author repository or research update / 作者仓库或研究更新；**L** = public platform run / 平台运行记录。A source may evaluate its own system and competitors; none of these labels implies an independent audit. `NR` means not reported or not established in the cited extract, never zero.

Scores preserve the source metric and scale. Percentages derived from a 0–1 field are explicitly labeled. Source-defined averages are not recomputed; missing settings are disclosed. Every named memory system is linked, but a present-day repository does not pin the historical evaluated implementation.

## R1. LoCoMo — Mem0 paper

**P · [Mem0 paper v1, Table 2 and §§2–3](https://arxiv.org/html/2504.19413v1).** GPT-4o-mini for Mem0 operations; adversarial category excluded. Metric: overall LLM-as-a-Judge score, not token F1. The exact post-filter question count is not established here. Values after ± are preserved from the paper without relabeling them as confidence intervals.

| System / 系统 | Overall judge score / 总体裁判分 | Total latency p95 / 完整回答 p95 秒 |
| --- | ---: | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 66.88 ± 0.15% | 1.440 |
| [Mem0-Graph](https://github.com/mem0ai/mem0) | 68.44 ± 0.17% | 2.590 |
| [A-Mem](https://github.com/agiresearch/A-mem) | 48.38 ± 0.15% | 4.374 |
| [LangMem](https://github.com/langchain-ai/langmem) | 58.10 ± 0.21% | 60.40 |
| [Zep](https://www.getzep.com/) | 65.99 ± 0.16% | 2.926 |
| Full-context baseline / 全文上下文 | 72.90 ± 0.19% | 17.117 |

Mem0 authors reported this comparison. Zep is the service evaluated there; the [Graphiti repository](https://github.com/getzep/graphiti) is not an interchangeable evaluated version. These results do not establish a current product ranking. 上述为 Mem0 作者报告，不能直接映射为今天各产品版本的排名。

## R2. LoCoMo and LongMemEval-S — Mnemis paper

**P · [Mnemis v2, Tables 1–2 and §3.1](https://arxiv.org/html/2602.15313v2).** System: [Mnemis](https://github.com/microsoft/Mnemis). Judge: GPT-4.1-mini. LoCoMo: 1,540 questions, category 5 excluded; LongMemEval-S: 500 questions. Metric: binary LLM-judged correctness, displayed on a 0–100 scale.

| Reader / 回答模型 | Setting / 设置 | LoCoMo | LongMemEval-S |
| --- | --- | ---: | ---: |
| GPT-4o-mini | Mnemis, default k=10 | 89.8 | 87.2 |
| GPT-4.1-mini | Mnemis, default k=10 | 93.3 | 91.6 |
| GPT-4.1-mini | Mnemis, k=30 | 93.9 | NR |

The default budget is 10 episodes, 20 entities, and 20 edges. §3.1 says other memory baselines are taken from their reported results; this ledger therefore does not turn that table into a controlled rerun of all competitors. 93.9 and 91.6 do **not** share the same k setting. 默认配置与 k=30 配置应分别比较；对照论文中的外部系统成绩也不能视为全部重新运行。

## R3. BEAM — LIGHT

**P · [BEAM v2, Table 1 and §4.1](https://arxiv.org/html/2510.27246v2).** [LIGHT implementation](https://github.com/mohammadtavakoli78/BEAM). Reader: GPT-4.1-nano. Metric: source table's average across memory abilities, in its original 0–1 scale; not binary QA accuracy.

| History label in table / 原表长度标签 | Vanilla | RAG | LIGHT |
| --- | ---: | ---: | ---: |
| 100K | 0.239 | 0.309 | 0.345 |
| 500K | 0.194 | 0.314 | 0.335 |
| 1M | 0.191 | 0.302 | 0.336 |
| 10M | 0.109 | 0.218 | 0.226 |

RAG retrieves five documents. LIGHT also uses Qwen2.5-32B-AWQ and GPT-4.1-nano for memory processing; specifying only the reader would hide that cost. The 10M vanilla baseline truncates history to the supported window. 原论文混用 128K/100K 标签，本表保留结果表的 100K；LIGHT 并非只有一个模型调用。

## R4. MemBench — factual participation memory

**P · [MemBench v1, Table 3 and §4.1](https://arxiv.org/html/2506.21605v1).** Qwen2.5-7B backbone; multilingual-e5-small retrieval; mechanisms reimplemented in [MemEngine](https://github.com/nuster1128/MemEngine). Factual, participation setting only; accuracy in 0–1. These are not results over every MemBench subset.

| Mechanism / 机制 | 10K | 100K |
| --- | ---: | ---: |
| RetrievalMemory, benchmark implementation | 0.692 | 0.833 |
| [Generative Agents](https://github.com/joonspk-research/generative_agents) | 0.478 | 0.455 |
| [MemoryBank](https://github.com/zhongwanjun/MemoryBank-SiliconFriend) | 0.442 | 0.456 |
| [MemGPT / Letta](https://github.com/letta-ai/letta) | 0.455 | 0.411 |

Original system links identify the methods; the experiment uses MemEngine implementations. 这里应复现论文实现，而不是假设安装各项目当前版本就会得到相同结果。

## R5. LoCoMo-Plus — cognitive memory

**P · [LoCoMo-Plus v1, Table 1 and §6.1](https://arxiv.org/html/2602.10715v1).** GPT-4o memory-system rows. Metric: source-reported cognitive/constraint-consistency score, on a 0–100 scale with partial credit; not the original LoCoMo F1.

| System / 系统 | LoCoMo-Plus |
| --- | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 15.80 |
| [SeCom](https://github.com/microsoft/SeCom) | 14.90 |
| [A-Mem](https://github.com/agiresearch/A-mem) | 17.20 |

The paper separately reports factual LoCoMo averages; those columns are not the score above. 原表含事实与认知两部分，不能把事实平均分当作 LoCoMo-Plus 成绩。

## R6. AMA-Bench — real-world subset

**P · [AMA-Bench v1, Table 5 and §6.1](https://arxiv.org/html/2602.22769v1).** Qwen3-32B backbone, real-world 2,496-QA subset. The source reports Accuracy (F1); only the **accuracy** value is transcribed below, in its original 0–1 scale.

| System / 系统 | Average accuracy / 原表平均准确率 |
| --- | ---: |
| [AMA-Agent](https://github.com/AMA-Bench/AMA-Bench) | 0.5722 |
| [MemoRAG](https://github.com/qhjqhj00/MemoRAG) | 0.4606 |
| [HippoRAG2](https://github.com/OSU-NLP-Group/HippoRAG) | 0.4480 |
| [MemoryBank](https://github.com/zhongwanjun/MemoryBank-SiliconFriend) | 0.3397 |
| [MemGPT / Letta](https://github.com/letta-ai/letta) | 0.3304 |
| [GraphRAG](https://github.com/microsoft/graphrag) | 0.3258 |
| [A-Mem](https://github.com/agiresearch/A-mem) | 0.3186 |
| [Mem0](https://github.com/mem0ai/mem0) | 0.2104 |

Embeddings/configurations differ by method; see Appendix B. AMA-Agent uses top-5 initial node retrieval. This table excludes the synthetic suite. The separate GPT-5.2 full-context result is not a matched-backbone memory-system comparison. 此处 0.5722 即 57.22%，不是 F1；也不能与另一底座的全文模型直接比较算法优劣。

## R7. MemoryAgentBench — incremental streams

**P · [MemoryAgentBench v3, Table 3 and §4.1](https://arxiv.org/html/2507.05257v3).** GPT-4o-mini unless otherwise specified. Numbers below retain the paper's 0–100 scale. AR, TTL, LRU and SF use heterogeneous task metrics; “Overall” is the paper's composite, not an accuracy percentage.

| System / 系统 | EventQA | AR avg. | TTL avg. | LRU avg. | SF avg. | Overall composite |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 37.5 | 32.6 | 21.2 | 20.7 | 10.0 | 21.1 |
| [Cognee](https://github.com/topoteretes/cognee) | 26.8 | 28.3 | 22.8 | 16.0 | 15.5 | 20.6 |
| [Zep](https://www.getzep.com/) | 42.5 | 37.5 | 37.5 | 16.2 | 5.0 | 24.0 |
| [MemGPT / Letta](https://github.com/letta-ai/letta) | 26.2 | 34.3 | 40.8 | 22.4 | 15.5 | 28.3 |
| [MIRIX](https://github.com/Mirix-AI/MIRIX) | 29.8 | 47.5 | 24.1 | 25.4 | 8.0 | 26.2 |
| [HippoRAG-v2](https://github.com/OSU-NLP-Group/HippoRAG) | 67.6 | 65.1 | 35.8 | 36.2 | 29.5 | 41.6 |

Chunk sizes vary: Mem0/Cognee/Zep/MIRIX use 4,096-token chunks throughout; other methods use task-dependent sizes. 统一底座并不意味着切块、检索预算也完全一致。

## R8. MemoryArena — closed-loop task success

**P · [MemoryArena v1, Table 3](https://arxiv.org/html/2602.16313v1).** Task agent is `gpt-5.1-mini`, preserving the paper's exact model label. Metric: **All Task Avg SR**, original 0–1 scale; not process score or QA accuracy. Exact provider snapshot behind that model label is not independently established here.

| Memory / 记忆方法 | All Task Avg SR |
| --- | ---: |
| [Letta](https://github.com/letta-ai/letta) | 0.15 |
| [Mem0](https://github.com/mem0ai/mem0) | 0.14 |
| [Mem0-Graph](https://github.com/mem0ai/mem0) | 0.12 |
| [ReasoningBank, benchmark implementation](https://github.com/ZexueHe/MemoryArena/tree/main/memory) | 0.12 |
| Text-Embedding-3-Small, benchmark RAG | 0.23 |
| [MemoRAG](https://github.com/qhjqhj00/MemoRAG) | 0.19 |
| [GraphRAG](https://github.com/microsoft/graphrag) | 0.17 |

Table 2 totals 736 task groups, while Table 1 states 766. We retain this discrepancy rather than silently choosing a corpus-wide denominator. 各环境成功率与过程分应分别查看；本表直接摘录作者的平均成功率。

## R9. Mem2ActBench — tool-argument grounding

**P · [ACL paper, Table 3 and §4.1](https://aclanthology.org/2026.acl-long.370.pdf).** Qwen2.5-72B-Instruct, BGE-m3, temperature 0.0; 400 queries with 429 evidence-containing sessions selected for the experiments. **Gold tools are provided.** Primary metric below is parameter F1 (%).

| System / 系统 | Parameter F1 (%) | Source TA (%) |
| --- | ---: | ---: |
| [A-Mem](https://github.com/agiresearch/A-mem) | 35.93 | 93.25 |
| [Mem0](https://github.com/mem0ai/mem0) | 28.95 | 96.75 |
| [LangMem](https://github.com/langchain-ai/langmem) | 24.01 | 96.25 |
| [Generative Agents](https://github.com/joonspk-research/generative_agents) | 22.38 | 95.50 |

**Source ambiguity:** §4.1 defines TA as the correct tool with all parameters matching exactly, yet the reported TA values are much higher than parameter F1; §4.2 describes remaining errors as semantic rather than structural. The construction repository does not establish the exact evaluated scorer here. TA is therefore retained strictly as **source-reported TA**, not independently validated exact-call success. This unresolved definition/measurement issue matters for reproduction.

**原文歧义：** TA 的文字定义要求工具及全部参数匹配，但原表 TA 远高于参数 F1，正文又从结构／语义错误角度解释。这里保留原值并标注歧义，不把它改写为已经核验的完整工具调用成功率。

## R10. EvoMemBench — in-episode knowledge

**P · [EvoMemBench v1, Table 3 and §5.1](https://arxiv.org/html/2605.18421v1).** Memory methods use DeepSeek-V3.2. InEp-Know subset; answer accuracy (%). FC-MH/SH = multi-/single-hop FactConsolidation. These are not cross-episode execution scores.

| System / 系统 | EventQA | LME(S*) | FC-MH | FC-SH |
| --- | ---: | ---: | ---: | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 79.20 | 52.00 | 7.00 | 49.00 |
| [A-Mem](https://github.com/agiresearch/A-mem) | 91.20 | 51.00 | 5.00 | 35.00 |
| [MemOS](https://github.com/MemTensor/MemOS) | 90.40 | 41.33 | 3.00 | 35.00 |
| [MemoryOS](https://github.com/BAI-LAB/MemoryOS) | 84.80 | 38.67 | 2.00 | 30.00 |

Even where source datasets overlap with MemoryAgentBench, R7 and R10 use different backbones and protocols. EventQA 数值不能跨这两个表直接判定某系统版本提高了多少。

## R11. PersonaMem-v3 — preference-expiration probe

**P · [PersonaMem-v3 v1, §4.3](https://arxiv.org/html/2608.21381v1).** GPT-5.5 configurations, as labeled by the source. The task is tracking preference changes / short-term preference expiration, **not overall benchmark accuracy**.

| Mode / 模式 | Probe score (%) ↑ | Outdated-stance rate (%) ↓ |
| --- | ---: | ---: |
| [Textual Memory, author implementation](https://github.com/bowen-upenn/PersonaMem-v3) | 79.9 | 25.7 |
| [Mem0 with RAG](https://github.com/mem0ai/mem0) | 56.9 | 51.4 |

These two metrics are not complements and should not be forced to sum to 100. A memory can retrieve a relevant fact that is no longer current. 两项指标不是互补关系，不能将“过期立场率”改写成整体错误率。

## R12. StreamMemBench — use after feedback

**P · [StreamMemBench v2, Table 2 and §4.1](https://arxiv.org/html/2606.14571v2).** Gemini-3-Flash configuration. Top-k=10 return budget, BAAI/bge-m3 for vector paths, three judge runs per anchor with majority voting. Values are pass rates (%).

| System / 系统 | Initial evidence use / 首次证据使用 IEU ↑ | Follow-up reuse / 后续复用 FUR ↑ |
| --- | ---: | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 25.94 | 27.95 |
| [EverMemOS](https://github.com/EverMind-AI/EverMemOS) | 21.98 | 44.03 |
| [A-Mem](https://github.com/agiresearch/A-mem) | 30.03 | 56.04 |
| [MemOS](https://github.com/MemTensor/MemOS) | 3.96 | 5.97 |
| [MemoryOS](https://github.com/BAI-LAB/MemoryOS) | 35.94 | 53.96 |
| [MemSkill](https://github.com/ViktorAxelsen/MemSkill) | 13.96 | 27.95 |

The paper separately reports Fidelity and feedback incorporation. A-Mem/MemoryOS retain raw text, inflating Fidelity; do not call their Fidelity=100 a perfect assistance score. 上表选择的是任务使用指标，并未把保留原文获得的保真率满分当作任务成功。

## R13. AMB — platform run records

**L · [Public API](https://agentmemorybenchmark.ai/api/results), retrieved 2026-09-09.** System: [Hindsight](https://github.com/vectorize-io/hindsight). The platform is maintained by Hindsight's developer Vectorize; these are not independent third-party reproductions. Selected raw records are retained in [the snapshot](evidence/amb-selected-runs.json).

| Dataset / split | Mode | Questions | API accuracy × 100 | Exact API run path |
| --- | --- | ---: | ---: | --- |
| LoCoMo / locomo10 | rag | 1,540 | 92.01 | `outputs/locomo/locomo-hindsight/rag/locomo10.json` |
| LongMemEval / s | rag | 500 | 94.60 | `outputs/longmemeval/hindsight/rag/s.json` |
| PersonaMem / 32k | rag | 589 | 86.59 | `outputs/personamem/hindsight/rag/32k.json` |
| BEAM / 100k | rag | 400 | 86.18 | `outputs/beam/hindsight/rag/100k.json` |
| BEAM / 500k | rag | 700 | 80.09 | `outputs/beam/hindsight/rag/500k.json` |
| BEAM / 1m | rag | 700 | 79.13 | `outputs/beam/hindsight/rag/1m.json` |
| BEAM / 10m | single-query | 200 | 64.08 | `outputs/beam/hindsight/single-query/10m.json` |

The API summary does not identify writer/reader/judge versions for these rows, so they remain **NR** here. BEAM's `accuracy` field includes partial-credit scoring and is not `correct / total_queries`; its evaluation is not interchangeable with R3. The 10M row also uses a different mode. No global SOTA claim follows from these records.

平台摘要缺少上述运行的写入、回答与裁判模型版本，不能据此认定与论文实验可比。尤其不能因为字段叫 `accuracy`，就把 BEAM 值理解成完全答对题目的比例。

## R14. HaluMem — question answering and hallucinations

**A · [Official README, Main Evaluation Results](https://github.com/MemTensor/HaluMem/blob/718f16ff0c83413b1c86fa83fc13cc1a639871f9/README.md).** Fixed source commit. The table below uses only the **Question Answering** C/H columns, not extraction accuracy. C = correct rate; H = hallucination rate. Values are percentages; omission is another category. System-specific model/service versions are not established by this table alone.

| System / 系统 | Medium C ↑ | Medium H ↓ | Long C ↑ | Long H ↓ |
| --- | ---: | ---: | ---: | ---: |
| [MemOS](https://github.com/MemTensor/MemOS) | 67.23 | 15.17 | 64.44 | 16.61 |
| [Zep](https://www.getzep.com/) | 55.47 | 21.92 | 50.19 | 22.51 |
| [Mem0-Graph](https://github.com/mem0ai/mem0) | 54.66 | 19.28 | 32.44 | 21.82 |
| [Mem0](https://github.com/mem0ai/mem0) | 53.02 | 19.17 | 28.11 | 17.29 |
| [Supermemory](https://github.com/supermemoryai/supermemory) | 54.07 | 22.24 | 53.77 | 22.21 |
| [Memobase](https://github.com/memodb-io/memobase) | 35.33 | 29.97 | 33.60 | 29.46 |

Benchmark authors also develop MemOS. Missing Zep extraction metrics reflect API limitations, not zero extraction quality. Long/Medium share questions and users and should not be counted as independent user samples. 作者同时开发 MemOS；以上是作者评测而非本项目独立测评。

## R15. Additional evaluation evidence

Some official results are multidimensional plots or versioned artifacts. We link the original result instead of estimating values from a chart or inventing a single overall score. 不能可靠抄录的图中数值不做目测估计；以下给出已核实的结果内容及原始入口。

| Benchmark | System / approach and source | Verified finding or numerical extract / 已核实结果与边界 |
| --- | --- | --- |
| REALTALK | [Official memory-probing implementation](https://github.com/danny911kr/REALTALK) · [paper](https://arxiv.org/abs/2502.13270) | Lexical F1 and model-judged evaluation are provided. This catalog has not established a standalone memory-product score from this source. 官方支持探测评分，未据此编造外部产品成绩。 |
| ConvoMem | [Mem0](https://github.com/mem0ai/mem0) · [paper abstract](https://arxiv.org/abs/2511.10523) | **P:** On challenging multi-message cases with histories under 150 interactions, the authors report full-context accuracy of 70–82% versus Mem0 30–45%. These are ranges across settings, not matched single-run overall scores. |
| PrefEval | [Official RAG/reminder implementations](https://github.com/amazon-science/PrefEval) · [project results](https://prefeval.github.io/) | **A/P:** Reminder and RAG are strong strategies in the reported comparisons; zero-shot preference following falls below 10% after 10 turns for most evaluated models. This is not a named memory-system leaderboard. |
| PersonaMem-v2 | [Author RL agentic-memory implementation](https://github.com/bowen-upenn/PersonaMem-v2) · [v1, §4.3.1 and Figure 6](https://arxiv.org/html/2512.06688v1) | **P:** Trained Qwen3-4B agentic memory: **55.2% MCQ**, **60.7% open-ended**, with a capped 2,048-token memory over 32K history. Open-ended judging uses three GPT-5-Chat instances. These are trained-model results, not an untrained plug-in memory comparison. |
| MemoryBench | [A-Mem](https://github.com/agiresearch/A-mem), [MemoryOS](https://github.com/BAI-LAB/MemoryOS), [Mem0](https://github.com/mem0ai/mem0) · [v1, Table 9](https://arxiv.org/html/2510.17281v1) · [released result files](https://huggingface.co/datasets/THUIR/MemoryBench-Results) | **P:** Qwen3-8B, off-policy, the suite's LoCoMo task: A-Mem F1 **0.4355**, MemoryOS **0.4515**, Mem0 **not reported**; Embed-M **0.5349**. This is a subset/task result, not overall MemoryBench accuracy or R1's judge score. |
| LongMemEval-V2 | [AgentRunbook-C V2 implementation](https://github.com/xiaowu0162/LongMemEval-V2) · [author update](https://xiaowu0162.github.io/longmemeval-v2/agentrunbook-c-v2/) | **A:** LME-V2-Small, GPT-5.6 Luna, **without the subsequent online-learning variant**, medium effort: V2 **66.52% / 24.72 s**, V1 **68.29% / 62.71 s**, Codex **64.97% / 98.88 s**. The latency is online memory-query latency, not total construction-plus-answer cost. |

The catalog's LongMemEval-V2 paper experiments use a fixed Qwen3.5-9B reader and different controller settings. The linked author's later update is a separate experiment; “medium effort” must not be confused with the benchmark's **Medium dataset tier**. 后续研究更新、推理档位、数据规模赛道必须分别记录。

## R16. LMEB — embedding retrieval

**P · [LMEB v1, Table 2 and §3.2](https://arxiv.org/html/2603.12572v1).** `w/o inst.` setting; **Mean (Dataset)** columns, reported on a 0–100 scale. These are encoders, not complete agent-memory systems. The paper's Recall@10 is **capped recall**: its denominator is min(10, number of relevant items), not always the full number of relevant items.

| Encoder / 编码器 | nDCG@10 ↑ | Recall@10 ↑ |
| --- | ---: | ---: |
| [NV-Embed-v2](https://huggingface.co/nvidia/NV-Embed-v2) | 59.78 | 71.49 |
| [Qwen3-Embedding-8B](https://huggingface.co/Qwen/Qwen3-Embedding-8B) | 54.63 | 67.39 |
| [BGE-M3 dense](https://huggingface.co/BAAI/bge-m3) | 56.83 | 68.27 |

Do not substitute Mean (Type) or instruction-enabled results. 同一个模型也会因是否提供指令、平均方式不同而得到不同分数。此处 Recall@10 的分母有上限，不能直接与使用全部相关证据作为分母的召回率比较，更不能当成问答准确率。
