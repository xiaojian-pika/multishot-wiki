# StoryMem

> StoryMem (full title: StoryMem: Multi-shot Long Video Storytelling with Memory)

## Basic Information

- **name**: StoryMem (full title: StoryMem: Multi-shot Long Video Storytelling with Memory)
- **org**:
  S-Lab, Nanyang Technological University (NTU S-Lab) + Intelligent Creation, ByteDance. Authors: Kaiwen Zhang (NTU S-Lab / ByteDance Intelligent Creation, first author), Liming Jiang, Angtian Wang, Jacob Zhiyuan Fang, Tiancheng Zhi, Qing Yan, Hao Kang, Xin Lu (all ByteDance Intelligent Creation), Xingang Pan (NTU S-Lab, corresponding)
- **release_date**: December 22, 2025 (arXiv v1 submission); code, LoRA weights, and ST-Bench released with the official repository
- **links**:
  Paper: https://arxiv.org/abs/2512.19539 ; Project page: https://kevin-thu.github.io/StoryMem/ ; Official code: https://github.com/Kevin-thu/StoryMem ; ST-Bench lives in the repository's ./story subdirectory; LoRA weights and base models distributed via HuggingFace; HuggingFace paper page: https://huggingface.co/papers/2512.19539

## Technical Paradigm

- **paradigm**:
  Memory-augmented iterative shot synthesis (autoregressive but not token-level causal streaming). The core claim is to recast long-video storytelling as "iterative shot synthesis conditioned on explicit visual memory," thereby converting any pretrained single-shot video diffusion model into a multi-shot storytelling model — no backbone retraining, no architecture changes, just LoRA fine-tuning. This is the work's most engineering-valuable positioning: a low-cost, general "single-shot model → multi-shot model" retrofit path, in sharp contrast to the heavyweight causal-architecture overhauls of ShotStream/CausalCine
- **architecture_highlights**:
  The key is a memory-injection scheme that "changes the conditioning, not the architecture." (1) Memory-to-Video (M2V) design: a compact, dynamically updated bank of historical keyframes (keyframe bank) is maintained; when generating a new shot, the selected memory frames are encoded by the 3D VAE into latents, concatenated along the temporal dimension with latents encoded from zero-padded frames, and a binary mask marks which regions are "given memory" versus "content to generate." (2) Negative RoPE Shift: memory frames are assigned negative temporal indices {-f_m·S, …, -S} (S=5 being the temporal-gap offset), so at the positional-encoding level the memory frames are naturally expressed as "events that happened earlier" rather than adjacent frames of the current shot — the key trick for letting the model distinguish "memory reference" from "motion continuity." (3) LoRA-only fine-tuning (rank-128, all linear layers, about +0.7B parameters) with the backbone frozen, so the scheme is transferable to other single-shot diffusion models. (4) Three conditioning modes: M2V (pure memory-to-video), MI2V (memory + first-frame image, used to make the previous shot's last frame the new shot's first frame for smooth transitions), and MM2V (memory + motion frames). (5) Customized story application: subject customization is possible by seeding the memory with given reference images

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  An explicit visual keyframe bank — the representative of "semantically filtered explicit image-level memory" within the 2026 memory route, forming a methodological contrast with CausalCine's KV-cache retrieval, ShotStream's dual-cache latents, and Memento's dual-query feature bank. Memory entries are selected historical keyframe images (not KV tensors), hence interpretable, inspectable, and open to manual intervention. Construction is a two-step filter: (1) semantic selection — CLIP embeddings are computed for all frames; the first frame is always admitted, and subsequent frames are added only when their cosine similarity to frames already in the bank falls below an adaptive threshold (starting at 0.9), so only informative "different" images are kept, avoiding redundancy; (2) aesthetic filtering — the HPSv3 reward model scores frames with a threshold of 3.0, culling blurry or compositionally broken frames to prevent low-quality memories from being written back and contaminating subsequent generation (the main entry point for autoregressive error accumulation, against which the authors mount a targeted defense). Injection is via latent concatenation + binary mask + negative RoPE shift. The authors explicitly note this memory is purely visual, carrying no text metadata, which directly leads to retrieval ambiguity in multi-character scenes (see limitations)
- **memory_budget**:
  Bounded, using a hybrid memory-sink + sliding-window strategy. Early keyframes are pinned as long-term anchors (memory sink size 3 frames), while recent keyframes form a short-term window; each shot contributes at most 3 keyframes; the open-source implementation's default memory window is 10 shots. During training the memory length is randomly sampled between 1–10 frames, making the model robust to different memory budgets. Hence memory and compute plateau as shot count grows (memory frame count is capped) rather than growing without bound like KV. The "long-term anchor + short-term window" combination is an explicit design for "remembering the opening setup while keeping up with recent developments"
- **character_consistency**:
  Memory-conditioned generation is the sole backbone: semantic keyframe selection ensures representative appearance images of characters enter the memory bank; the memory sink pins each character's earliest defining image as a long-term anchor; when generating a new shot these frames enter the model's visible range via latent concatenation, and the model uses them to preserve identity, appearance, and costume. Project-page examples show character identity, appearance, and clothing held consistent across different scenes and shots. Quantitatively, the ST-Bench overall cross-shot consistency score is 0.5065, about a 9.4% improvement over HoloCine's 0.4628; in the user study it is consistently preferred on most dimensions. The authors' suggested practical enhancement is to spell out character descriptions in each shot prompt to aid disambiguation. The limitation is clear: purely visual memory with no text metadata means the model may fetch the wrong context from memory in complex multi-character scenes (listed by the authors as the primary limitation). The follow-up work Memento reports surpassing StoryMem on comparable metrics (inter-shot consistency 0.7338 vs 0.6606, 57.3% user-study win rate) and takes "retrieval ambiguity of purely visual memory" as the starting point for its dual-query mechanism
- **scene_style_consistency**:
  Carried by the same global memory bank, with no separate mechanism. The bank captures stylistic cues from previous shots, keeping visual semantics, tone, and scene layout unified across shots; aesthetic filtering (HPSv3 threshold 3.0) additionally keeps the quality of admitted images stable, preventing style drift via degraded frames. ST-Bench spans diverse styles from photorealistic to fairy-tale and from ancient to modern, which the authors use to argue for the generalization of style preservation. The aesthetic-quality score is 0.6133, the best among methods with adequate consistency

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Shot boundaries arise naturally from the generation procedure itself — each shot is an independent diffusion sampling run, so there is no need to mark cut points within a single sequence (unlike the RoPE phase jumps of MultiShotMaster/ShotStream or ShotAdapter's boundary token). Transition types are declared by the user via scene-cut indicators in the story script: (1) hard cut — simply start a new M2V generation; (2) smooth continuation — use MI2V mode with the previous shot's last frame as the new shot's first frame for a continuous transition. Memory frames are explicitly encoded as "past events" rather than adjacent frames via the Negative RoPE Shift, preventing the model from treating memory as context whose motion should continue. The cost of this design is that transition smoothness depends on MI2V; the authors admit that when adjacent shots differ greatly in motion speed, the junction still looks unnatural
- **per_shot_control**:
  A structured story script with independent per-shot prompts. Each shot gets a 1–4 sentence text description emphasizing character appearance, simple actions, scene layout, and mood; each ST-Bench story contains 8–12 shot-level prompts. The script can additionally declare scene-cut indicators (hard cut / smooth continuation). Because generation is shot-by-shot iterative, users could in principle write the next shot's prompt while watching, though the paper does not market interactive appending as a feature
- **camera_control_granularity**:
  Text-description level (lightweight camera guidance). Shot prompts can include shot scale (close-up/medium/long) and simple camera-movement descriptions, but there is no shot-type label taxonomy, no camera parameters, and no 6-DoF trajectories; the authors explicitly note camera control remains prompt-based rather than parametric/structured
- **streaming_interactive**:
  Offline iterative (shot-by-shot serial generation), not frame-level streaming. Each shot requires a full diffusion sampling run before output; there is no on-the-fly per-frame emission and none of the 16 FPS real-time interactivity of ShotStream/CausalCine. However, because iteration is at shot granularity and history is retained as a keyframe bank, regenerating a shot or appending a new one requires no recomputation of earlier shots — an "incremental interactivity at shot granularity" property
- **audio_video_joint**: No. Pure video generation; the paper does not address audio generation or cross-shot audio continuity at all

## Narrative Planning

- **script_decomposition**:
  Supports story-level input but contains no automatic storyboard planner. The system input is an already-decomposed story script — a set of shot-level text descriptions plus scene-cut indicators; story-to-storyboard decomposition must be done by the user or an external LLM. ST-Bench's 30 story scripts serve as an example set of this format and as a script-writing reference. The framework additionally "naturally supports" customized story generation (subject customization by seeding the memory with reference images)
- **narrative_semantics_preservation**:
  No dedicated evaluation or optimization. ST-Bench's three metric categories (aesthetic quality, prompt adherence, cross-shot consistency) all sit at the visual and text-alignment level, with no dimensions for the semantic legibility of transitions — causality, emotion, consequence — and no STG-style metrics like KathaTrace's. A user study supplements subjective quality, but likewise sets no narrative-semantics dimension

## Evaluation

- **eval_benchmark_used**:
  Self-built and open-sourced ST-Bench (Story Telling Benchmark), one of the work's public contributions, located in the official repository's ./story subdirectory. Scale: 30 story scripts, each with 8–12 shot-level prompts, 300 video prompts in total; styles span photorealistic to fairy-tale and ancient to modern settings. Three metric categories: (1) aesthetic quality — LAION aesthetic predictor; (2) prompt adherence — ViCLIP (split into global and per-shot scores); (3) cross-shot consistency — ViCLIP similarity between shot pairs, plus Top-10 Consistency (over the 10 most related shot pairs). A user study is also included. External benchmarks such as EntityBench/CineBench/MovieBench/MuSS/VBench were not used
- **key_results**:
  On ST-Bench (Table 1), the core conclusion is a significant lead in cross-shot consistency without sacrificing visual quality: overall cross-shot consistency 0.5065 vs HoloCine's 0.4628, a relative improvement of about 9.4%; aesthetic quality 0.6133, the best among methods with adequate consistency; global prompt adherence 0.2289. The user study shows StoryMem consistently preferred over all baselines on most dimensions. The more important methodological takeaway: fine-tuning frozen Wan2.2-I2V-A14B with just a rank-128 LoRA (+0.7B parameters) suffices to turn a single-shot model into a minute-scale multi-shot storytelling model, with no backbone retraining or architecture changes. Horizontal reference (different protocols, not directly comparable): the follow-up Memento (arXiv 2606.14667) uses StoryMem as its main comparison target, reporting inter-shot consistency 0.7338 vs 0.6606, intra-shot 0.8578 vs 0.8448, inter-scene 0.7268 vs 0.6732, and a 57.3% user-study win rate on cross-shot consistency — indicating StoryMem has become the de facto baseline of this subfield

## Deployment Information

- **product_status**:
  Open-sourced and usable. The official repository https://github.com/Kevin-thu/StoryMem provides inference code, StoryMem LoRA weights (distributed via HuggingFace; the Wan2.2 T2V/I2V base must be downloaded separately), and the ST-Bench evaluation set (./story subdirectory). Environment: Python 3.11 + PyTorch + Flash Attention. Supports the three conditioning modes M2V / MI2V / MM2V, a default (adjustable) memory window of 10 shots, optional hard-cut markers, and output resolution up to 832×480. Several community forks exist (yash2code/storymem, xuqi12345/StoryMem). As of July 2026 it remains an arXiv preprint with no known venue acceptance; it is a research open-source project, not a commercial product
- **limitations**:
  The authors explicitly acknowledge two points: (1) multi-character ambiguity — in complex multi-character scenes the model may retrieve the wrong context from memory, rooted in purely visual memory lacking text metadata (memory entries are just images, with no "who this is" annotation), so character identity cannot be precisely bound to images; the authors' mitigation is to provide clearer character descriptions in each shot prompt. This flaw is exactly the starting point for the follow-up Memento's dual-query memory mechanism. (2) Transition smoothness — when two adjacent MI2V-joined shots differ significantly in motion speed, the transition still looks unnatural; the authors' proposed future direction is overlapping more frames between adjacent shots. Other inferable limitations: not real-time (shot-by-shot serial diffusion, no streaming); resolution only up to 832×480; no audio; camera control is prompt-level only with no parametric means; long-range consistency beyond the default 10-shot memory window lacks training-time supervision; the 400K training samples are unreleased; ST-Bench's consistency metric is based on ViCLIP similarity, which discriminates identity preservation less well than DINOv2-type features (later works switched to the latter); the autoregressive write-back mechanism, though defended by HPSv3 aesthetic filtering, still cannot fully prevent degraded frames from entering memory

## Other Information

- **uncertain_notes**: venue_type: as of July 2026 only the arXiv preprint is visible; whether it has been submitted to or accepted by any venue is publicly unknown
  base_model_and_license: no explicit open-source license found in the official repository; LoRA weights and code are confirmed released
  recurrence_distance_robustness: the paper reports no consistency-decay data stratified by recurrence gap; the conclusion is inferred from the structural parameters of the memory sink + 10-shot sliding window
  max_shots_duration: "minute-scale" is the paper's positioning statement rather than a validated hard limit; there is no public data on quality beyond the default 10-shot memory window
  inference_cost: neither the paper nor the repository reports any inference wall-clock time, throughput, FPS, or memory figures; training GPU count and duration are also undisclosed
  training_data: the specific source dataset names and copyright licensing of the 400K training samples are undisclosed with no release plan; only ST-Bench is public
  reference_conditioning_modalities: the upper limit on external reference images is not stated; the paper gives very little detail on the concrete interface of customized story generation

## ⚠️ Uncertain fields

- venue_type
- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*Source: [`results/StoryMem.json`](../../../results/StoryMem.json)*
