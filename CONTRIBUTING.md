# Contributing / 贡献指南

Thank you for helping keep the catalog accurate. 请优先补充原始证据，而不是只提交宣传数字。

## Add a benchmark

Provide its canonical name, category, official project link, paper link if available, data access, task definition, metric, and important limitations. Distinguish a new dataset from a new version, adapter, platform, or reuse of an existing corpus. Update both [English](README.md) and [Chinese](README.zh-CN.md) entries.

## Add a result

Include:

- Benchmark revision, split, question/task count, and exclusions.
- Memory system link and evaluated version or commit if available.
- Writer, reader/action model, embeddings/reranker, and judge versions.
- Memory visibility, feedback access, retrieval/context budgets, and reset rules.
- Metric, unit, aggregation, uncertainty if reported, and exact score.
- Primary source URL, paper version and table/figure/section or run identifier.
- Evidence label: paper, author report, platform run, or independent reproduction.
- Whether the reporting organization also develops the system.

Mark unavailable metadata `NR`. Do not infer model versions from current repository defaults. Label partial subsets and retrieval-only scores. A paper comparison that imports earlier numbers must not be described as a uniform rerun.

## Correct a claim

Identify the exact entry, show the conflicting source, and explain the proposed correction. Keep protocol changes separate from numerical typos. Results from a new judge or dataset revision should generally become a new record.

## Before submitting

Check local Markdown links, table formatting, resource availability, and numerical transcription against the original source. Keep contributions limited to public summaries, links, and appropriately licensed factual extracts. Do not upload credentials, private data, or entire third-party datasets or papers.

贡献默认遵循本项目文档的 CC BY 4.0 许可；引用的上游材料仍按上游许可处理。
