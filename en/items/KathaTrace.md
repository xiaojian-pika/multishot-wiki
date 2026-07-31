# KathaTrace

> KathaTrace (full title: KathaTrace: Diagnosing Semantic Trajectory Collapse in Generated Visual Narratives); companion benchmark dataset KathaBench-25K, companion repair method Semantic Compass

## Basic Information

- **name**:
  KathaTrace (full title: KathaTrace: Diagnosing Semantic Trajectory Collapse in Generated Visual Narratives); companion benchmark dataset KathaBench-25K, companion repair method Semantic Compass
- **org**:
  Ramaiah Institute of Technology (Bangalore, India) + The Ohio State University (USA). Authors: Jamuna S. Murthy (Ramaiah Institute of Technology), Amin Karimi Monsefi, Rajiv Ramnath (both Ohio State University)
- **release_date**: July 1, 2026 (arXiv v1 submission)

## Technical Paradigm

- **paradigm**:
  Evaluation protocol / benchmark dataset, not a generation method. Positioned as a generator-agnostic "image-only recoverability protocol": it never inspects the generator's internals, using only the generated image sequence to test whether the source story's transition semantics can still be recovered. It additionally proposes Semantic Compass, an inference-time "post-generation reranking + bridge-scene repair" post-processing scheme, to demonstrate that the diagnostic signal is actionable. Important scope note: KathaTrace evaluates **image sequences / storyboards (storyboards, comics, film pre-visualization)**, not video shot sequences — there is no temporal video generation involved; it belongs to story visualization rather than multi-shot video generation, though its STG metric concept transfers directly to transition evaluation in multi-shot video
- **base_model_and_license**:
  Contains no generative base model itself. On the evaluation side it uses a VLM judge ensemble: Gemini 2.5 Flash + Qwen2.5-VL-7B/3B + SmolVLM2-2.2B/500M; the generators under evaluation include StoryDiffusion, StoryGPT-V, DreamStory, Story-Iter, ViSTA, LogiStory, GPT-4o + GPT-image-1, plus the authors' own Gemma-ST + FLUX pipeline. The dataset is released under CC BY 4.0; the corpus itself deliberately uses rights-compatible classical narratives, a key design choice for avoiding copyright issues
- **architecture_highlights**:
  The core methodology comprises four components: (1) **Three-evidence conditional contrast design** — for the same transition, questions are posed under three evidence conditions: text-only (source text only), image-only (generated images only), and text+image; the gap between conditions isolates "how much semantics was lost during visualization" — the cornerstone of the entire protocol; (2) **The STG metric** — Semantic Trajectory Gap is defined as STG = R_text − R_image, where R_text is the text recoverability of the source story and R_image is the recoverability from the generated images; low STG means good semantic preservation, high STG signals "semantic trajectory collapse"; it is further decomposed per dimension as STG_k = R_text^k − R_image^k; (3) **Ambiguity filtering + contrastive variants** — transitions whose answers cannot be determined from the source text itself are removed first (to avoid counting data noise as generator failure), then 10,000 contrastive semantic variants verify that the QA cannot be guessed from common sense; (4) **The Semantic Compass repair loop** — storyboard reranking using the diagnostic scores, with objective X̂* = argmax[λ_r·R_image^val(X̂) + λ_t·C_trans(X̂,τ) − λ_p·P_copy(X̂)], where R_image is recoverability, C_trans is transition fit, and P_copy is a plagiarism/copy penalty term; supplemented by transition-aware bridge-scene insertion

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  Not applicable (this work is an evaluation benchmark, not a generative model, and contains no memory module). From the evaluation perspective, however, KathaTrace measures precisely "whether the generation system preserves the semantic chain across scenes" — the downstream observable of exactly what memory mechanisms aim to solve. Unlike EntityBench, which asks whether cross-shot **entity identity** is remembered, KathaTrace asks whether cross-scene **event causality/emotion/consequence** is remembered — two complementary evaluation axes: the former checks "is this still the same person", the latter checks "why does this scene follow from the previous one". For narrative scenarios like short dramas, the latter is the failure mode closer to audience comprehension
- **scene_style_consistency**:
  The central counter-thesis of this work: visual consistency ≠ semantic recoverability. The paper repeatedly stresses that "visual coherence does not guarantee that source-story transition meaning remains recoverable" — StoryDiffusion, the kind of method celebrated for style/scene consistency, is precisely the worst on STG (34.8), showing that single-mindedly optimizing visual and stylistic coherence may flatten the visual differences that narrative progression requires, making every panel look like the same image. This finding carries a direct warning for multi-shot video generation: simply driving up DINO/CLIP consistency scores may correlate negatively with narrative readability
- **recurrence_distance_robustness**:
  Evaluation targets adjacent scene pairs (adjacent transitions), so the main evaluation span is 1 transition and long gaps are not measured directly. But the paper performs a stratified analysis using "long-range transitions" and explicitly identifies them as a failure hotspot: split by narrative type, action-driven stories score STG=18.4 with a 3% ambiguity rate (the best), while symbolic/metaphorical stories score STG=35.2 with a 22% ambiguity rate (the worst); the authors list "symbolic, ironic, and long-range transition recovery" among unsolved problems, because such semantics are "indirect, highly contrastive, or dependent on events separated by multiple scenes". A reasonable reading: the more scenes a semantic chain spans, the more sharply recovery decays — the semantic-side mirror of the sharp entity-consistency decay with recurrence distance reported by EntityBench

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Not applicable on the generation side (no shot-boundary generation mechanism). On the evaluation side, a "boundary" is defined as the **transition** between two adjacent panels of a storyboard: every story is decomposed into a fixed 5 structured scenes, producing 4 adjacent transitions — 5,000 stories × 4 = 20,000 transitions in the full corpus. Each transition stores a source-side sextuple (a_t, c_t, i_t, e_t, o_t, m_t) covering visible action, causality, intention, emotional shift, consequence, and moral target. The diagnostic can localize failures by transition type — i.e., pinpoint which class of transition semantics gets lost during visualization — an output of greater engineering value than an aggregate score. On the repair side, the mechanism is bridge-scene insertion: inserting a transitional panel at a semantically broken transition; the paper explicitly notes that **non-semantic extra frames yield only marginal gains — only transition-aware targeted insertion significantly reduces STG**
- **per_shot_control**:
  Structured script input: every story is normalized into 5 structured scenes, each with a scene description, and adjacent scenes carry transition annotations. This "story → fixed-length structured scene sequence" normalization is exactly what makes the dataset comparable. On the generation side, each evaluated method consumes these scene descriptions through its own interface (per-scene prompts)
- **camera_control_granularity**: None. This work evaluates static-image storyboard generation and involves no camera motion, shot scale, or trajectory control whatsoever
- **max_shots_duration**:
  Each story has a fixed 5 scenes / 4 transitions, with no notion of duration (static image sequences). Data scale ceiling: 25,000 scenes, 20,000 transitions. Splits: 3,500 training stories / 750 validation / 500 public test / 250 hidden test (the hidden test set is reserved for overfitting-resistant leaderboard evaluation)
- **streaming_interactive**: Offline batch evaluation. Storyboards are fully generated first, then diagnosed via QA; Semantic Compass's reranking and bridge repair are likewise offline post-generation processing — there is no streaming or interactive incremental-input mode
- **audio_video_joint**: None. Pure text + static image modalities; no audio and no video involved

## Narrative Planning

- **script_decomposition**:
  Supports full story-level input, a notable advantage over most video benchmarks: the input is a complete classical narrative text (an entire fable/story), automatically decomposed by the pipeline into 5 structured scenes + 4 transitions, with the sextuple of source-side semantic fields (action/causality/intention/emotion/consequence/moral) extracted for each transition. Recoverability questions, their gold answers, and accepted-answer sets are generated together. Decomposition results undergo human verification covering source-scene faithfulness, scene ordering, transition validity, QA answerability, accepted-answer coverage, ambiguity flagging, moral-target consistency, and contrastive-variant validity, with human agreement Fleiss κ = 0.845
- **narrative_semantics_preservation**:
  This is the entire core contribution of the work, and its unique position in the whole multi-shot research landscape. Six scoring dimensions K_QA = {action, causal, emotional, consequence, temporal, moral}: action visibility, causal recovery, emotional-state shift, outcome/consequence recovery, event-order recovery, and moral semantic target. Compared with existing benchmarks that only measure visual consistency, KathaTrace is the first work to quantify "whether a transition's causality, emotion, and consequence can still be read out" into a single comparable metric (STG), and further proves the metric is actionable — reranking and bridge repair driven by it genuinely lower STG. Implication for multi-shot video generation: STG-style metrics should be reported alongside DINO/CLIP consistency metrics, because the two can produce opposite rankings

## Evaluation

- **eval_benchmark_used**:
  The self-built KathaBench-25K; existing benchmarks such as VBench / MovieBench / EntityBench are not used. Core metrics: R_text (text recoverability), R_image (image recoverability), **STG = R_text − R_image** (the primary metric), the six-dimension decomposition STG_k, moral-target recoverability, ambiguity rate (used to stratify by narrative difficulty rather than being buried in the aggregate), actionability, plus human 5-point subjective ratings. **Judge reliability**: on a 400-story human-gold subset, the VLM judge ensemble (Gemini 2.5 Flash + Qwen2.5-VL-7B/3B + SmolVLM2-2.2B/500M) reaches 77.1% agreement with humans, Spearman ρ = 0.74, expected calibration error ECE = 0.081, and Cohen's κ = 0.77; on the data-annotation side, human agreement is Fleiss κ = 0.845. The judge calibration is more solid than in most comparable benchmarks
- **key_results**:
  **Main conclusion: every generator tested exhibits significant semantic trajectory collapse, with mean STG of 23.5±1.3, and the visually most consistent method is not necessarily the semantically best.** Per method (image recoverability / STG / moral-target recoverability / human score): StoryDiffusion 39.8 / **34.8** (worst) / 28.4 / 3.21; StoryGPT-V 44.6 / 32.3 / 33.7 / 3.46; ViSTA 43.7 / 32.2 / 32.4 / 3.44; Story-Iter 46.1 / 29.7 / 35.8 / 3.51; DreamStory 47.2 / 29.2 / 36.9 / 3.58; LogiStory 49.4 / 28.4 / 39.8 / 3.64; GPT-4o + GPT-image-1 52.4 / 25.2 / 41.7 / 3.73 (the closed-source commercial combo beats all specialized methods); **Gemma-ST + Semantic Compass 55.8 / 21.4 / 39.1 / 3.91 (best)**. All controllable methods' STG scores cluster tightly within 28.4–34.8, indicating a paradigm-level shared deficiency rather than an implementation-specific issue. **Repair effectiveness**: the Gemma-ST + FLUX baseline scores STG=35.2; improving planning alone brings it down to 24.0 (−11.2 points); adding Semantic Compass further reduces it from 28.4 to 21.4±1.3 on the held-out set. **Human upper bound**: human-made storyboards score STG^human = 15.8±2.7, so even the best automatic method is still about 5.6 points from human level. **Difficulty stratification**: action-driven STG=18.4 / 3% ambiguity rate; symbolic/metaphorical STG=35.2 / 22% ambiguity rate

## Deployment Information

- **limitations**:
  Explicitly acknowledged by the authors: (1) **Symbolic, ironic, and long-range transition recovery remain unsolved** — such semantics are "indirect, highly contrastive, or dependent on events separated by multiple scenes"; symbolic stories reach STG as high as 35.2 with a 22% ambiguity rate; the authors' approach is to explicitly fence off the hard cases via the ambiguity rate rather than bury them in the aggregate — methodologically honest, but also a statement of capability limits. Further inferable limitations: (2) **Domain limited to static-image storyboards, not video** — no temporal continuity, no motion, no shot language; transferring directly to multi-shot video evaluation would require redesigning R_image's sampling (a keyframe-extraction strategy is undefined); (3) **Corpus limited to classical fables/folk tales** (Kathasaritsagara, Aesop, Panchatantra) — such narratives are structurally regular with explicit morals, distributionally far from the multi-thread, ellipsis-heavy narration of modern short dramas/film, so generalization is questionable; (4) the **fixed 5-scenes-per-story** normalization ensures comparability but mismatches real storyboard length distributions; (5) **VLM judges introduce bias** — despite κ=0.77 calibration, the ensemble includes Gemini 2.5 Flash, so there is potential cross-model preference contamination when judging closed-source generators such as GPT-4o+GPT-image-1; the paper performs no ablation for this; (6) STG is a difference metric, so the ceiling of R_text itself affects its interpretability

## Other Information

- **uncertain_notes**: venue_type: as of 2026-07-30, only the arXiv preprint is visible; no conference/journal acceptance status found
  links: the paper body gives no direct GitHub / HuggingFace links, only the project homepage jamunasmurthy.github.io/kathatrace/; whether data and code are actually online is unverified
  memory_budget: Appendix G.8 mentions evaluation cost but no concrete figures were captured
  character_consistency: this benchmark does not directly evaluate character appearance consistency; no corresponding numbers
  inference_cost: the paper does not disclose concrete API fees / GPU hours
  product_status: whether the dataset and leaderboard are actually open is unconfirmed
  training_data: dataset download channels and actual availability unconfirmed (only the CC BY 4.0 statement and project homepage)
  reference_conditioning_modalities: not applicable to this work; only the three evidence conditions on the evaluation side offer an analogy

## ⚠️ Uncertain fields

- venue_type
- links
- memory_budget
- character_consistency
- inference_cost
- product_status
- training_data
- reference_conditioning_modalities

---
*Source: [`results/KathaTrace.json`](../../../results/KathaTrace.json)*
