# Multi-Shot / Multi-Scene Video Generation — Wiki

**26** entries in total (survey date 2026-07-30). Each entry has its own page (covering all survey fields), plus cross-comparison pages organized by field. ⚠️ indicates partially uncertain information.

## Synthesis

- [Core Summary & Technical Evolution Playbook](playbook.md) — paradigm shift, comparison of six technical routes, evaluation-methodology warnings, and takeaways for the short-drama data pipeline

## Cross-Comparison Pages

- [Basic Info](topics/basic-info.md) — name, organization, release date, venue/type, links
- [Technical Paradigm](topics/paradigm-architecture.md) — technical paradigm, base model & license, architecture highlights
- [Memory & Consistency Mechanisms](topics/memory-consistency.md) — memory mechanism, memory budget, character/scene consistency, recurrence-distance robustness
- [Multi-Shot Core Capabilities](topics/multishot-core.md) — shot boundary mechanism, per-shot control, camera control granularity, max shots/duration, streaming interaction, joint audio-video
- [Narrative Planning](topics/narrative-planning.md) — script-to-shot decomposition, transition semantics preservation
- [Training Data](topics/training-data.md) — scale/source/annotation method/downloadability of multi-shot training data
- [Evaluation](topics/evaluation.md) — benchmarks used and key results
- [Deployment](topics/deployment.md) — inference cost, availability status, known limitations

## Entry Directory

### I. End-to-End Multi-Shot: The Memory Route (Dominant 2026 Paradigm)

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 1 | [MultiShotMaster](items/MultiShotMaster.md) | Kuaishou Kling | 2025-12-02 | CVPR 2026 | End-to-end (a unified model jointly generates all shots in one pass) bidirectional diffusion multi-shot generation |
| 2 | [ShotStream](items/ShotStream.md) | CUHK MMLab + Kuaishou Kling | 2026-03-26 | ECCV 2026 | Memory-augmented causal autoregressive + streaming interaction |
| 3 | [CausalCine](items/CausalCine.md) | HKUST | 2026-05-12 | arXiv preprint arXiv:2605.1…⚠️ | Memory-augmented causal autoregressive + fully interactive streaming |
| 4 | [StoryMem](items/StoryMem.md) | NTU S-Lab | 2025-12-22 | arXiv preprint arXiv:2512.1…⚠️ | Memory-augmented iterative shot synthesis |
| 5 | [Memento](items/Memento.md) | Baidu ERNIE | 2026-06-12 | arXiv preprint arXiv:2606.1…⚠️ | Memory-augmented autoregressive shot-level generation; core innovation lies in the training objective rather than the architecture |
| 6 | [Echo-Forcing](items/Echo_Forcing.md) | Institute of Computing Technology, Chinese Academy of Sciences — State Key Lab of AI Safety… | 2026-05 | arXiv preprint | Memory-augmented autoregressive + training-free |
| 7 | [FilmWeaver](items/FilmWeaver.md) | Kling Team, Kuaishou Technology | 2025-12 | Officially accepted at AAAI-2026, included in the P… | Memory-augmented autoregressive |

### II. End-to-End Multi-Shot: Early Foundational Work

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 8 | [Long Context Tuning](items/Long_Context_Tuning_LCT.md) | CUHK | 2025-03 | Officially accepted at ICCV 2025 | End-to-end (unified model) |
| 9 | [ShotAdapter](items/ShotAdapter.md) | Adobe | 2025-05 | Officially accepted at CVPR 2025 | End-to-end + lightweight adapter |
| 10 | [HoloCine](items/HoloCine.md) | HKUST | 2025-10 | CVPR 2026 Highlight | End-to-end holistic generation |

### III. Storyboard / Cinematic-Language Control Route

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 11 | [ShotVerse](items/ShotVerse.md) | MMLab@HKUST + Tencent … | 2026-03 | arXiv preprint⚠️ | Hybrid paradigm — plan-then-control |
| 12 | [ShotDirector](items/ShotDirector.md) | Fudan University + Shanghai AI Laboratory | 2025-12 | arXiv preprint⚠️ | End-to-end single-model generation — generates the multi-shot sequence in a single DiT in one pass, … |
| 13 | [Auteur](items/Auteur.md) | Koç University | 2026-06 | arXiv preprint⚠️ | Modular pipeline: LLM planning + downstream generator decoding |

### IV. Agent / LLM Planning Route

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 14 | [ViMax](items/ViMax.md) | HKU Data Intelligence Lab | 2026-06 | arXiv preprint⚠️ | agent |
| 15 | [FilmAgent / MovieAgent](items/FilmAgent_MovieAgent.md) | ⚠️ | FilmAgent: 2025-01… | ⚠️ | LLM planning + multi-agent |
| 16 | [Camera Artist](items/Camera_Artist.md) | Communication University of China⚠️ | 2026-04 | arXiv preprint⚠️ | agent |

### V. Multi-Shot Joint Audio-Video Generation

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 17 | [UnityShots](items/UnityShots.md) | HKUST | 2026-06 | ⚠️ | End-to-end + memory-augmented autoregressive |
| 18 | [CineDance](items/CineDance.md) | Shanghai Jiao Tong University | 2026-06 | arXiv preprint; no formal conference/journal acceptance found… | End-to-end (data-driven route) + hierarchical structured caption conditioning |
| 19 | [MAVIN](items/MAVIN.md) | Peking University | 2026-06 | ECCV 2026 Oral | Hybrid paradigm: the front end is multi-agent LLM script planning |

### VI. Benchmarks & Datasets

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 20 | [EntityBench + EntityMem](items/EntityBench_EntityMem.md) | Rice University | 2026-05 | arXiv preprint | Dual positioning: primarily a benchmark |
| 21 | [KathaTrace](items/KathaTrace.md) | Ramaiah Institute of Tec… | 2026-07-01 | ⚠️ | Evaluation protocol / benchmark dataset, not a generation method |
| 22 | [Multi-Shot Open Dataset Cluster](items/Multishot_Open_Datasets.md) | **CI-VID**: Beijing Academy of Artificial Intelligence (BAAI) | **MovieBench** 2… | ⚠️ | All are "datasets / benchmarks" rather than generation methods, but they serve different technical paradigms, … |

### VII. Commercial Products

| # | Name | Organization | Released | Venue/Type | Paradigm |
|---|------|------|------|-----------|------|
| 23 | [Kling 3.0 / Kling 3.0 Omni](items/Kling_3_0_Omni.md) | Kuaishou Technology⚠️ | 2026-02 | Closed-source commercial product | Hybrid paradigm of end-to-end native multimodal unified architecture + pre-generation reasoning/planning; closed-source… |
| 24 | [Seedance 2.0](items/Seedance_2_0.md) | ByteDance Seed Team | 2026-02 | Closed-source commercial product + official technical report | End-to-end native multimodal joint generation |
| 25 | [Veo 3.1 + Flow](items/Veo_3_1_Flow.md) | Google DeepMind | Veo 3.1 and Veo 3.… | Commercial product | End-to-end closed-source "text/image → video+audio" joint generation model, per-call… |
| 26 | [LTX-2.3](items/LTX_2_3.md) | Lightricks Ltd. | 2026-03-05 | Open-source product / foundation model | End-to-end single-forward-pass joint audio-video diffusion generation |
