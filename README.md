# Multi-Shot Video Generation — Research Wiki

A verified survey of 26 systems in multi-shot / multi-scene video generation (Dec 2023 – Jul 2026). Every headline claim re-checked against primary sources (arXiv full text, official docs, repositories).

## Contents

| Path | Description |
|---|---|
| [index.md](index.md) | 中文索引：26 条目分 7 类目录 + 8 个横向对比页入口 |
| [playbook.md](playbook.md) | 核心总结：范式迁移、技术路线选型、评测方法论警告、数据管线可借鉴点 |
| [items/](items/) | 26 个条目页（27 字段/条，中文） |
| [topics/](topics/) | 8 个按字段分类的横向对比页（中文） |
| [en/](en/index.md) | Full English translation (index, playbook, items, topics) |
| [slides_memory/](slides_memory/memory-solutions-deck.md) | Figure-guided slide deck on memory solutions (Marp markdown + HTML), with original paper figures in [slides_memory/figures/](slides_memory/figures/MANIFEST.md) |

## Key findings (TL;DR)

1. **Paradigm shift (2023 → 2026):** from "LLM planning + independent per-shot generation + post-hoc alignment" to **one model + explicit memory / KV context with autoregressive shot synthesis**.
2. **Three memory families** — none (full attention), bounded cache, explicit bank — and the choice fixes each system's scaling law.
3. **Evaluation warnings:** DINOv2 cosine similarity is blind to cross-shot identity decay (use validated LLM judges, κ = 0.93); visual coherence does not imply narrative coherence (semantic trajectory collapse).
4. **Verification matters:** fewer than half of the field's "open-source" claims survive checkpoint-level checks.

## Note on figures

Figures under `slides_memory/figures/` are reproduced from the original arXiv papers for research/educational presentation, with per-figure attribution in [MANIFEST.md](slides_memory/figures/MANIFEST.md). If this repository is made public, please review the licensing of individual figures before redistribution.

---

*Generated with a multi-agent deep-research pipeline; survey date 2026-07-30.*
