# ShotStream

> ShotStream (full title: ShotStream: Streaming Multi-Shot Video Generation for Interactive Storytelling)

## Basic Information

- **name**: ShotStream (full title: ShotStream: Streaming Multi-Shot Video Generation for Interactive Storytelling)
- **org**:
  MMLab, The Chinese University of Hong Kong + Kuaishou Kling Team + CPII under InnoHK. Authors: Yawen Luo, Xiaoyu Shi, Junhao Zhuang, Yutian Chen, Quande Liu, Xintao Wang, Pengfei Wan, Tianfan Xue
- **release_date**: March 26, 2026 (arXiv v1 submission); training and inference code plus model weights released on March 27, 2026
- **venue_type**: ECCV 2026 (accepted); preprint arXiv:2603.25746 [cs.CV]
- **links**:
  Paper: https://arxiv.org/abs/2603.25746 ; Code: https://github.com/KlingAIResearch/ShotStream ; Project page: https://luo0207.github.io/ShotStream/ ; Weights: https://huggingface.co/KlingTeam/ShotStream ; HuggingFace paper page: https://huggingface.co/papers/2603.25746

## Technical Paradigm

- **paradigm**:
  Memory-augmented causal autoregression + streaming interaction. It reformulates multi-shot video generation as "next-shot generation conditioned on historical context": a bidirectional T2V model is first fine-tuned into a bidirectional next-shot teacher model, then converted into a causal student via Distribution Matching Distillation (DMD), enabling chunk-by-chunk causal streaming output. Users can dynamically steer the narrative during generation via streaming prompts, making it a genuinely streaming-interactive paradigm (a division of routes with the same team's offline-batch MultiShotMaster)
- **architecture_highlights**:
  The core is a two-stage "bidirectional teacher → causal student" distillation pipeline, plus dual-cache memory and a RoPE-discontinuity boundary signal. (1) Multi-shot adaptation: only the DiT's 3D self-attention layers are fine-tuned, turning Wan2.1-T2V-1.3B into a next-shot generator conditioned on historical shots; hierarchical prompts (a global narrative caption + shot-level captions) are injected separately. (2) Dual-cache memory: a global context cache stores sparse historical conditioning frames to maintain inter-shot consistency, while a local context cache stores frames already generated within the current shot to maintain intra-shot continuity; both jointly serve as visible context in causal attention. (3) RoPE discontinuity indicator: the temporal rotation angle of the t-th latent in the k-th shot is Θt=φt+kθ, where θ is the phase jump at shot boundaries, used to distinguish the two contexts of "intra-shot continuation" and "cross-shot cut." (4) Dynamic frame sampling: frames are sampled proportionally from each historical shot at ⌊f_context/S_hist⌋ into the global cache, so the memory budget does not grow with shot count. (5) Three-stage distillation: first train a 50-step bidirectional teacher; then initialize the causal student with 5K ODE trajectory pairs; finally two-stage DMD — Stage 1 uses ground-truth history (intra-shot self-forcing), Stage 2 switches to self-generated history (inter-shot self-forcing) — to close the train-inference distribution gap and suppress error accumulation

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  Dual-cache memory, the representative implementation of "fixed-slot bounded KV cache" within the 2026 memory-augmented route. The two caches have a clear division of labor: (1) Global Context Cache — holds conditioning frames sparsely sampled from all historical shots, responsible for inter-shot subject and scene consistency; (2) Local Context Cache — holds frames just generated within the current shot, responsible for intra-shot motion and appearance continuity. Both are sliding/sampled caches with a fixed number of chunks; the write policy is dynamic frame sampling at ⌊f_context/S_hist⌋ (the more historical shots there are, the fewer frames each contributes, keeping the total constant). Compared with CausalCine's Content-Aware Memory Routing (CAMR), ShotStream uses "uniform sparse sampling" rather than content-relevance top-k retrieval; compared with StoryMem's explicit keyframe bank, ShotStream's memory is implicit latent/KV context rather than semantically filtered keyframes. In addition, shot-level captions are bound to their corresponding historical visual content at write time, forming image-text-aligned memory entries
- **memory_budget**:
  Bounded, fixed slots. The actual configuration is 2 chunks for the global cache and 7 chunks for the local cache, with each chunk = 3 latent frames, for a constant context budget of 27 latent frames in total. Because of the dynamic-sampling write policy ⌊f_context/S_hist⌋, as shot count increases each historical shot contributes proportionally fewer frames while total cache size stays constant — so memory and per-step compute stay roughly constant with shot count (O(1)), which is precisely the prerequisite for its 16 FPS real-time streaming and theoretically unlimited extrapolation. The cost is that long-range information gets compressed by sparse sampling, so entity details at very long distances can be lost
- **character_consistency**:
  Four stacked mechanisms: (1) the global context cache provides cross-shot historical visual evidence and is the primary carrier of identity preservation; (2) dynamic frame sampling ⌊f_context/S_hist⌋ guarantees every historical shot keeps representative frames in the global cache, avoiding remembering only recent shots; (3) shot-level captions are bound to their corresponding historical visual content at injection, establishing correspondence between text descriptions and visual memory and reducing identity mix-ups in multi-character scenes; (4) two-stage progressive distillation — Stage 2's inter-shot self-forcing trains the student model on autoregressive rollouts over self-generated history, directly suppressing the error accumulation behind identity drift. Quantitatively, inter-shot semantic consistency (DINOv2) is 0.819, the highest among compared methods. Note that identity preservation relies on no reference-image injection or identity LoRA — it is purely context-memory based
- **scene_style_consistency**:
  Shares the same dual-cache mechanism as character consistency, with no separate design. The global narrative caption unifies style and scene tone; the sparse historical frames in the global cache provide visual anchors for background and color palette; the local cache keeps the background continuous within a shot. In evaluation, intra-shot subject/background consistency (DINO/CLIP) reaches 0.825 (intra-shot subject) and inter-shot semantic consistency 0.819, both the best among compared methods. The RoPE phase jump lets the model distinguish between "should keep the background" and "should switch scenes"

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  RoPE discontinuity indicator — a shot-level phase jump applied to the temporal rotary positional encoding: for the t-th latent of the k-th shot, the temporal rotation angle is Θt=φt+kθ, where θ is the phase offset at shot boundaries. This discontinuity acts as an explicit signal telling the model "this is a hard cut, not continuous motion," thereby distinguishing intra-shot continuation from cross-shot switching. It belongs to the same technical family (positional-encoding phase jump) as the same team's Multi-Shot Narrative RoPE in MultiShotMaster; the difference is that ShotStream applies it incrementally in a causal autoregressive chunk stream rather than laying it out over the full sequence at once. It uses no learnable boundary token (unlike ShotAdapter) and no transition latents. The evaluation includes a dedicated Shot Cut Accuracy metric for cut-point control precision
- **per_shot_control**:
  Hierarchical prompts: a global caption describes the overall narrative arc, while shot-level captions describe each shot's specific action and content. The key differentiator is support for streaming prompts — users can dynamically append/modify prompts for subsequent shots during generation to direct the ongoing narrative, rather than having to supply the full script up front. Shot-level captions are bound to their corresponding historical visual content at injection
- **camera_control_granularity**:
  Text-description level. Shot-level captions can include shot scale and camera-movement descriptions, but there is no independent shot-type label taxonomy, no 6-DoF camera-trajectory input, and no trajectory alignment or planning-control decoupling mechanism (in contrast to the ShotVerse/Auteur line). The paper's focus is the streaming causal architecture and memory mechanism; camera control is not among its contributions
- **streaming_interactive**:
  Fully interactive streaming — the work's core selling point. The causal architecture supports chunk-by-chunk on-the-fly frame output, at 16 FPS on a single GPU with sub-second latency; users can dynamically steer the subsequent narrative via streaming prompts during generation, and already-generated historical shots need no recomputation (history is retained and reused as bounded KV/latent caches). This is the most essential divergence from MultiShotMaster (offline batch), and it shares the same interaction paradigm as CausalCine
- **audio_video_joint**: No. Pure video generation; the paper does not cover audio, dialogue, or sound-effect generation, and has no cross-shot audio continuity design

## Narrative Planning

- **script_decomposition**:
  No LLM script-planning agent. The input is hierarchical text (global narrative caption + per-shot captions); story-to-storyboard decomposition is done by the user or an external model. In streaming mode users can write the next shot's prompt as they watch, effectively handing storyboard decisions back to the human interactively. Evaluation prompts were synthesized by Gemini 2.5 Pro, and the hierarchical annotations of the training data were also produced by an automatic pipeline
- **narrative_semantics_preservation**:
  No dedicated evaluation or optimization. Metrics focus on the visual side (intra-/inter-shot consistency, Shot Cut Accuracy, text alignment, aesthetic quality) and do not cover the semantic legibility of transitions — causality, emotion, consequence — nor use STG-style metrics like KathaTrace's. The global caption describing the narrative arc serves as an implicit narrative constraint, but without corresponding quantitative validation

## Evaluation

- **eval_benchmark_used**:
  A self-built evaluation set; public benchmarks such as EntityBench/CineBench/MovieBench/MuSS/VBench were not used. The set is 100 multi-shot prompts synthesized by Gemini 2.5 Pro. Five metric categories: intra-shot consistency (DINO/CLIP subject and background consistency), inter-shot consistency (DINOv2 semantic consistency), transition control (Shot Cut Accuracy), text alignment, and aesthetic quality. Comparison baselines are Mask2DiT, EchoShot, and CineTrans
- **key_results**:
  On the self-built 100-prompt evaluation set, ShotStream leads the baselines (Mask2DiT / EchoShot / CineTrans) across the board on consistency metrics: intra-shot subject consistency 0.825 and inter-shot semantic consistency 0.819, both the highest. The efficiency-side conclusion is even more striking: 16 FPS with sub-second latency on a single NVIDIA H200, while quality "matches or exceeds slower bidirectional models" — i.e., compressing the bidirectional model into a ~4-step causal student loses no consistency. A caveat for horizontal comparison: the later CausalCine (arXiv 2605.12496) lists ShotStream as one of the autoregressive baselines it surpasses on its own benchmark, reporting subject consistency 0.9717 and inter-shot consistency 0.9529, but the two use different evaluation sets and metric protocols, so the numbers are not directly comparable

## Deployment Information

- **product_status**:
  Open-sourced and usable. Full training code, inference code, and checkpoints were released on March 27, 2026, hosted on GitHub (KlingAIResearch/ShotStream) and HuggingFace (KlingTeam/ShotStream), with single-node and multi-node distributed training supported; environment is conda + CUDA 12.4, based on Wan2.1-T2V-1.3B. The authors state this is a reference implementation and note that the open-source prompts exhibit a distribution shift relative to the original training stage (i.e., reproduced results may fall short of the paper). It is a research open-source project, not a commercial product
- **limitations**:
  The authors explicitly acknowledge: (1) visual artifacts in complex scenes, attributed to limited backbone capacity — the 1.3B base is small, and the authors believe scaling up would help; (2) generation speed still has room for acceleration, with sparse attention or attention-sink mechanisms as suggested directions; (3) the open-source prompts have a distribution shift from the original training distribution, so reproduction may underperform the paper. Other inferable limitations: training reaches only 5 shots / 250 frames, with no data on stability of very long rollouts; the fixed 2-chunk global cache budget dilutes per-shot evidence when there are many shots; no audio; no parametric camera control; no reference-image-injected subject customization (missing that dimension compared to MultiShotMaster); training data entirely unreleased; the error accumulation inherent to causal autoregression is mitigated by two-stage self-forcing but not eliminated

## Other Information

- **uncertain_notes**: base_model_and_license: the specific open-source license terms of the code repository are not clearly stated on accessible pages; Apache 2.0 is a guess by reference to the same team's other projects
  recurrence_distance_robustness: the paper reports no recurrence-distance decay curve; 5–6 shots is a project-page demo value rather than a substantiated capability ceiling
  max_shots_duration: the paper sets no explicit inference-extrapolation limit, and there is no public data on the quality-collapse point of very long rollouts
  inference_cost: training GPU count and total duration are undisclosed; 16 FPS on a single H200 is the figure explicitly reported in the paper
  training_data: the collection source, cleaning, and annotation pipeline details of the 320K internal samples are undisclosed, and the data is not released
  reference_conditioning_modalities: the paper mentions no reference conditioning input; the "not supported" judgment is an inference from the absence of any such description in the full text

## ⚠️ Uncertain fields

- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*Source: [`results/ShotStream.json`](../../../results/ShotStream.json)*
