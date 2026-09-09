# Sources, verification, and scope / 来源、核验与范围

[English](README.md) · [中文](README.zh-CN.md) · [Results](RESULTS.md)

Review date / 核验日期：2026-09-09.

## Scope

The initial catalog contains **21 benchmarks or separately documented versions**, grouped by what is evaluated, plus **2 evaluation platforms**. It focuses on persistent conversational memory, personalization, trajectory-derived knowledge, incremental learning, memory-guided execution, reliability, and memory retrieval.

The catalog is selective. Ordinary long-context benchmarks such as RULER and generic task environments such as ALFWorld can be components of memory evaluations without themselves constituting a controlled long-term-memory benchmark. We mention their use through the benchmarks that define a memory protocol. This avoids counting every long-context or agent benchmark as a new memory dataset.

分类是本项目的分析框架，不代表各论文采用相同术语；一个基准可以覆盖多个方向。版本单独列出是为了避免混用数据与分数，并不表示这些版本相互独立。

## Evidence hierarchy

1. Original papers, preferably fixed arXiv versions or archival proceedings, for numerical results and experimental definitions.
2. Author-controlled repositories, dataset cards, and project pages for implementation, availability, and updated results.
3. Official public platform run records, with an exact run identifier and retrieval date.

Search snippets, third-party Awesome lists, social posts, and our earlier local notes were discovery aids only. They are not the supporting evidence for numerical entries. Links and paper/result locators appear next to each claim in the catalog and ledger.

论文报告、作者自报、平台公开运行均不等于独立复现。记忆系统开发者发布自己的基准或平台时，结果仍可收录，但需要披露关系，不能称为独立第三方测评。

## Verification artifacts

- [GitHub source revisions](evidence/github-sources.json): resolved repository names, default branches and commits checked during this review. These commits describe the inspected repositories, **not necessarily the historical code evaluated in a paper**.
- [Selected AMB records](evidence/amb-selected-runs.json): exact records behind R13, with source URL and date; its SHA-256 digest is recorded in the GitHub-source manifest. This is a snapshot of a public summary, not per-question predictions or a reproducibility certificate.
- [Link-check report](evidence/link-check.json): mechanical URL availability and local-link checks. An HTTP 200 response is not a content or scientific-validity check. Remote fragment anchors are not validated by this report.

No upstream paper PDFs, benchmark datasets, private trajectories, model credentials, or unrelated workspace files are redistributed in this project. Facts and summaries remain linked to their original sources.

## Numerical provenance

| Ledger | Primary numerical source | Exact locator / 定位 |
| --- | --- | --- |
| R1 | [Mem0, arXiv:2504.19413v1](https://arxiv.org/html/2504.19413v1) | Table 2; §§2–3 for models, exclusions and metric |
| R2 | [Mnemis, arXiv:2602.15313v2](https://arxiv.org/html/2602.15313v2) | Tables 1–2; §3.1 for reused baselines and retrieval budgets |
| R3 | [BEAM, arXiv:2510.27246v2](https://arxiv.org/html/2510.27246v2) | Table 1, GPT-4.1-nano Average rows; §4.1 |
| R4 | [MemBench, arXiv:2506.21605v1](https://arxiv.org/html/2506.21605v1) | Table 3, factual Participation-Accuracy; §4.1 |
| R5 | [LoCoMo-Plus, arXiv:2602.10715v1](https://arxiv.org/html/2602.10715v1) | Table 1, LoCoMo-Plus column, GPT-4o memory systems |
| R6 | [AMA-Bench, arXiv:2602.22769v1](https://arxiv.org/html/2602.22769v1) | Table 5, Average accuracy outside parentheses; §6.1 and Appendix B |
| R7 | [MemoryAgentBench, arXiv:2507.05257v3](https://arxiv.org/html/2507.05257v3) | Table 3; §§3–4 for task metrics and chunk sizes |
| R8 | [MemoryArena, arXiv:2602.16313v1](https://arxiv.org/html/2602.16313v1) | Table 3, All Task Avg SR; Tables 1–2 for count discrepancy |
| R9 | [Mem2ActBench, ACL 2026](https://aclanthology.org/2026.acl-long.370.pdf) | Table 3, Qwen2.5-72B-Instruct; §4.1, printed pp. 8177–8179 |
| R10 | [EvoMemBench, arXiv:2605.18421v1](https://arxiv.org/html/2605.18421v1) | Table 3, InEp-Know; §5.1 for DeepSeek-V3.2 |
| R11 | [PersonaMem-v3, arXiv:2608.21381v1](https://arxiv.org/html/2608.21381v1) | §4.3, preference-expiration probe; §4.1 for model modes |
| R12 | [StreamMemBench, arXiv:2606.14571v2](https://arxiv.org/html/2606.14571v2) | Table 2, Gemini-3-Flash IEU/FUR columns; §4.1 |
| R13 | [AMB public API](https://agentmemorybenchmark.ai/api/results) | Exact `path` fields listed in R13 and preserved in the snapshot |
| R14 | [HaluMem README at fixed commit](https://github.com/MemTensor/HaluMem/blob/718f16ff0c83413b1c86fa83fc13cc1a639871f9/README.md) | Main Evaluation Results → Medium/Long → Question Answering C/H |
| R15 | Sources linked in each row | ConvoMem abstract; PrefEval project results; PersonaMem-v2 Figure 6; MemoryBench Table 9; AgentRunbook-C V2 update |
| R16 | [LMEB, arXiv:2603.12572v1](https://arxiv.org/html/2603.12572v1) | Table 2, `w/o inst.`, Mean (Dataset), not Mean (Type) |

## Issues found during the review

| Issue | Evidence | Treatment in this project |
| --- | --- | --- |
| LoCoMo initial and current releases differ | [Official README](https://github.com/snap-research/locomo) says the initial release had 50 conversations, later reduced to a selected subset. | Use `locomo10` explicitly; do not silently combine its counts with older releases. |
| LongMemEval has cleaned histories | [Official README](https://github.com/xiaowu0162/LongMemEval) announces a September 2025 cleanup. | Require a revision when comparing results; do not infer a dataset revision solely from “S.” |
| BEAM shortest length labels differ | [Paper](https://arxiv.org/html/2510.27246v2) describes 128K but labels the main table 100K. | Preserve result-table labels and flag the inconsistency. |
| Mnemis quotes other systems' results | [§3.1](https://arxiv.org/html/2602.15313v2) explicitly describes using reported baseline performance. | R2 extracts Mnemis's own configurations; does not claim all competitors were rerun. |
| AMA repository has moved | [Old URL](https://github.com/AMA-Bench/AMA-Hub) resolves to [AMA-Bench](https://github.com/AMA-Bench/AMA-Bench). | Use the canonical destination. |
| MemoryArena totals differ internally | [Table 1](https://arxiv.org/html/2602.16313v1) states 766; Table 2 components sum to 736. | Disclose the discrepancy; avoid a definitive total in the main catalog. |
| Mem2ActBench provides the gold tool and has a TA interpretation issue | [§4.1 and Table 3](https://aclanthology.org/2026.acl-long.370.pdf). | Emphasize parameter F1; retain TA only with an explicit unresolved-definition note. |
| MemoryBench changed evaluation options | [Official repository](https://github.com/THUIR/MemoryBench) announces an LLM-judge branch on 2026-09-07. | Separate original raw/normalized metrics from new judge-based scores. |
| Retrieval recall is not end-to-end QA accuracy | [LMEB](https://arxiv.org/html/2603.12572v1) evaluates embedding retrieval; [LongMemEval](https://github.com/xiaowu0162/LongMemEval) has distinct retrieval and QA scoring. | Label encoders separately from memory systems; do not mix Recall@k with QA accuracy. |
| AMB BEAM score is not binary correctness | [API](https://agentmemorybenchmark.ai/api/results): one selected row has `correct=367`, `total_queries=400`, `accuracy≈0.86182`, which differs from 367/400. | Preserve API score as reported, explain partial credit, and retain raw fields. |
| AML public code is not the complete benchmark data | [Official README](https://github.com/AML-memory/agent-memory-leaderboard) explicitly excludes benchmark data and describes an unreleased coding track. | Do not describe AML as a fully downloadable dataset or a fully reproducible public service. |

对上述问题的处理并非替原作者修订论文。文档保留可查的原值、原指标与歧义；尚未确定的细节写明 NR，不用推测填补。

## Updating this catalog

Add a new result as a new, dated evidence record rather than overwriting an older protocol. Prefer paper versions and commit-pinned result files. A system record should identify the dataset subset, memory version, writer/reader/judge, retrieval budget, metric, aggregation, and result artifact. Missing fields must remain visible.

Rows in R15 deliberately link multidimensional or partially documented results when a faithful scalar cannot be established. This is a documented coverage limit, not evidence that those systems were never evaluated.
