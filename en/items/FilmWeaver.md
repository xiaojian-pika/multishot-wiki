# FilmWeaver

> FilmWeaver (full title: FilmWeaver: Weaving Consistent Multi-Shot Videos with Cache-Guided Autoregressive Diffusion)

## Basic Information

- **name**:
  FilmWeaver (full title: FilmWeaver: Weaving Consistent Multi-Shot Videos with Cache-Guided Autoregressive Diffusion)
- **org**:
  A collaboration between the Kling Team at Kuaishou Technology and Tsinghua University (Shenzhen International Graduate School). Authors include Xiangyang Luo, Qingyu Li, Xiaokun Liu, Wenyu Qin, Miao Yang, Meng Wang, Pengfei Wan, Di Zhang, and Kun Gai, with Shao-Lun Huang of Tsinghua University as corresponding author. Note: the original outline note was marked "to be verified"; this research round confirmed the work genuinely exists and has been formally accepted at AAAI-2026, with institutional affiliation Kuaishou Kling + Tsinghua
- **release_date**: December 2025 (arXiv 2512.11274, submitted 2025-12-12); formally published in the 2026 AAAI conference proceedings
- **venue_type**:
  Formally accepted AAAI-2026 paper, published in Proceedings of the AAAI Conference on Artificial Intelligence, 40(9): 7689–7697. Not a mere preprint; it has passed peer review

## Technical Paradigm

- **paradigm**:
  Memory-augmented autoregression (cache-guided autoregressive diffusion). It adopts an autoregressive diffusion paradigm for arbitrary-length video generation and explicitly decouples the "consistency" problem into two sub-problems — inter-shot consistency and intra-shot coherence — each handled by one of two cache levels. It is one of the early representatives of the dominant 2026 paradigm "unified model + explicit memory/KV context for autoregressive shot synthesis" (chronologically earlier than ShotStream, CausalCine, etc.)
- **architecture_highlights**:
  The key changes relative to the HunyuanVideo backbone are concentrated in a dual-level cache mechanism on the inference/conditioning side rather than a backbone rebuild: (1) generation is restructured as chunk-wise autoregression — the autoregressive block size is fixed at 6 latents (corresponding to 24 frames at 24 FPS), rolling block by block to support arbitrary length; (2) a Shot Cache is introduced — it stores keyframes of previous shots and retrieves against the current prompt via CLIP similarity, taking the Top-K (K=3) keyframes as cross-shot identity conditioning; (3) a Temporal Cache is introduced — a sliding window holding the conditioning frames immediately preceding within the current shot, with hierarchical compression: the most recent frames uncompressed, earlier frames compressed up to 32×; (4) "cache-mode switching" replaces explicit boundary tokens for expressing shot transitions. These designs reduce attention complexity from the full-sequence O(n²) to about 42% (in the 21-latent generation setting) and keep memory usage constant

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  Dual-level cache explicit memory, the archetypal member of the "dual cache" category in the field definitions. The two levels have a clear division of labor: the Shot Cache handles cross-shot character and scene identity — its contents are keyframes of historical shots, retrieved Top-3 by CLIP text-image similarity against the current prompt, making it "retrieval-style keyframe memory"; the Temporal Cache handles intra-shot motion continuity — a sliding window with hierarchical compression holding the current shot's most recent conditioning frames. This separation of "long-term identity via retrieval, short-term motion via sliding window" belongs to the same design lineage as the later Memento dual-query memory and ShotStream global+local dual cache; FilmWeaver is the chronologically earlier one
- **memory_budget**:
  Bounded fixed budget. The Shot Cache retrieves only a fixed Top-K=3 keyframes for conditioning each time; the Temporal Cache is a fixed-length sliding window with hierarchical compression up to 32× on earlier frames, so context length does not grow without bound with shot count. The paper explicitly claims a "constant and modest VRAM footprint," and in the 21-latent generation setting the compute is about 42% of a full-sequence attention scheme. This means the curve of memory/compute versus shot count is flat, at the cost of lossy compression of historical information
- **character_consistency**:
  The core means of cross-shot character consistency is the Shot Cache's retrieval-based keyframe conditioning: before generating each new shot, CLIP similarity is computed between the current shot's text prompt and the keyframes of historical shots, and the 3 most similar keyframes are injected into attention as visual conditioning, letting the new shot "look at" the character's earlier appearance while drawing. This is content-adaptive selective look-back rather than indiscriminately stuffing all history into context, and differs from schemes relying on external face-ID encoders. The framework also supports multi-concept injection as a downstream task, i.e., actively specifying multiple subject concepts to participate in generation. Quantitatively, character consistency reaches 74.61%, beating the best baseline's 73.34%; Character Alignment is 23.07 versus the best baseline's 22.16
- **scene_style_consistency**:
  Scene/background consistency shares the same pathway as character consistency — the historical keyframes retrieved by the Shot Cache carry both background and subject information; the paper explicitly states the cache serves to "maintain character and scene identity." Style coherence is guaranteed mainly by the HunyuanVideo backbone and unified group captions (group-level annotation; see training_data). Quantitatively, Overall Consistency is 75.12%, beating the best baseline's 72.47%

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  No learnable boundary tokens; shot boundaries are instead expressed through explicit cache-mode switching, with four modes: No Cache (for a completely fresh opening) → Temporal Only (temporal cache only, for intra-shot continuation) → Shot Only (shot cache only, for cutting to a new shot while preserving subject/scene identity) → Full Cache. At a shot switch, the Temporal Cache is severed (discarding the current shot's motion history, producing a visual hard cut) while the Shot Cache is retained/activated (preserving identity); for intra-shot continuation the opposite applies. This approach of "defining boundaries by toggling cache read/write rules" is a different technical route from ShotAdapter's transition token and HoloCine's [shot cut] marker; its advantage is that boundary positions and shot durations can be freely specified by the user at inference time without the model needing to learn them
- **per_shot_control**:
  Per-shot prompts. The user provides an independent text description for each shot and can engage in multi-round interaction during generation (the paper emphasizes "flexible, multi-round user interaction"), appending shots step by step. Shot duration and shot count are managed by the user through the number of autoregressive blocks and the timing of cache-mode switches — precisely what the outline note's "shot duration/count management" refers to. Structured script/form input is not supported
- **audio_video_joint**: No. Purely visual generation; it does not jointly generate dialogue/music/sound effects and does not address cross-shot audio continuity

## Narrative Planning

- **script_decomposition**: No story-level input or automatic storyboard decomposition. The framework accepts an already-decomposed sequence of per-shot prompts and contains no LLM planner. Starting from story-level text requires chaining a storyboard-planning module upstream yourself. The 20 narrative scenarios used in evaluation were hand-constructed by the authors
- **narrative_semantics_preservation**:
  Not addressed. All evaluation metrics sit at the level of visual consistency and text alignment (character consistency, overall consistency, Inception Score, character alignment); there is no evaluation or optimization of transition semantic legibility, causal relations, emotional progression, or action consequences. This is the work's clear blank spot relative to the KathaTrace-style narrative-semantics evaluation route

## Evaluation

- **eval_benchmark_used**:
  A self-built evaluation set, not a public benchmark: 20 narrative scenarios, 5 shots per scenario. Metrics include Character Consistency, Overall Consistency, Inception Score, and Character Alignment. Comparison baselines are VideoStudio, StoryDiffusion, and IC-LoRA. Public benchmarks such as VBench, EntityBench, CineBench, MovieBench, and MuSS were not used — the main weakness in the comparability of its evaluation
- **key_results**:
  On the self-built 20-scenario × 5-shot evaluation set it comprehensively outperforms all three baselines (VideoStudio / StoryDiffusion / IC-LoRA): Character Consistency 74.61% vs the best baseline's 73.34%; Overall Consistency 75.12% vs 72.47%; Inception Score 8.57 vs 8.30; Character Alignment 23.07 vs 22.16. On efficiency, in the 21-latent generation setting the computational complexity drops from full-sequence attention's O(n²) to about 42%, with constant memory usage. Overall, the improvement margins are modest (consistency metrics leading by 1–3 percentage points); the main contribution is trading constant cost for arbitrary-length capability rather than an order-of-magnitude breakthrough in consistency

## Deployment Information

- **limitations**:
  Self-stated and inferable limitations: (1) training depends on high-quality multi-shot datasets, which are inherently scarce and costly to build — the main barrier to adoption; (2) the Shot Cache's effectiveness depends heavily on keyframe retrieval quality — once CLIP text-image similarity retrieval picks the wrong keyframes (e.g., abstract prompt descriptions, or visually similar historical shots), cross-shot consistency fails, and the fixed Top-K=3 budget can easily miss truly relevant frames when there are many historical shots; (3) the autoregressive block size is fixed at 6 latents (24 frames at 24 FPS), lacking flexibility — shot durations can only be integer multiples of that granularity; (4) the Temporal Cache compresses earlier frames up to 32× lossily, so details in long shots may be lost; (5) the evaluation scale is limited (only 20 scenarios × 5 shots, no public benchmarks), and extrapolation quality beyond 5 shots is unverified; (6) no camera control, no audio, no story-level input, no narrative-semantics evaluation

## ⚠️ Uncertain fields

- links
- base_model_and_license
- recurrence_distance_robustness
- camera_control_granularity
- max_shots_duration
- streaming_interactive
- training_data
- inference_cost
- product_status
- reference_conditioning_modalities

---
*Source: [`results/FilmWeaver.json`](../../../results/FilmWeaver.json)*
