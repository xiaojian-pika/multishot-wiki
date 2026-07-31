# CineDance

> CineDance: Towards Next-Generation Multi-Shot Long-Form Cinematic Audio-Video Generation, including the CineDance-1M dataset and the CineBench evaluation suite

## Basic Information

- **name**:
  CineDance: Towards Next-Generation Multi-Shot Long-Form Cinematic Audio-Video Generation, including the CineDance-1M dataset and the CineBench evaluation suite
- **org**:
  Shanghai Jiao Tong University (Yuheng Chen, Teng Hu, Yuji Wang, Lizhuang Ma) + University of Electronic Science and Technology of China (Qingdong He) + Zhejiang University (Zhucun Xue, Jiangning Zhang — project lead) + The University of Tokyo (Qianyu Zhou) + Nanyang Technological University (Jason Li, Dacheng Tao). A joint effort across research institutions in China, Japan, and Singapore.
- **release_date**: June 2026 (arXiv 2606.09639, v1 2026-06-08, v2 2026-06-11); the first batch of CineDance-1M was released 2026-07-22
- **venue_type**: arXiv preprint; no formal conference/journal acceptance found
- **links**:
  Paper https://arxiv.org/abs/2606.09639 ; project page https://aliothchen.github.io/projects/CineDance/ ; code https://github.com/AliothChen/CineDance ; dataset https://huggingface.co/datasets/CineDance/CineDance_01

## Technical Paradigm

- **paradigm**:
  End-to-end (data-driven route) + hierarchical structured caption conditioning. The work's central claim is that "the fidelity and structural diversity of training data fundamentally determine a video generation model's capabilities," so its contributions center on the dataset (CineDance-1M) and evaluation (CineBench); on the model side it merely adapts LTX-2.3 as a "robust open baseline" to validate data effectiveness, proposing no new memory module or attention mechanism. This clearly separates it from contemporaneous works centered on mechanism innovation such as UnityShots and Memento.
- **architecture_highlights**:
  Changes relative to LTX-2.3 concentrate on training strategy rather than network architecture. (1) Modality-aware latent denoising: the video loss L_v and audio loss L_a are weighted by learnable coefficients λ_v and λ_a, letting the two streams adaptively balance per modality during joint denoising. (2) Dual-Axis Reference Curriculum (DARC) — the paper's only methodological addition: early in training the model is given reference frames as a "visual scaffold" to reduce the difficulty of multi-shot organization, then the scaffold is progressively withdrawn along two axes, concretely via three techniques: visual-scaffold noising (progressively noising the reference frames), temporal-index randomization (shuffling the reference frames' temporal indices), and reference-token dropout (randomly dropping reference tokens). The end result is a model that can run inference under pure text conditioning (T2AV) without any reference frames. (3) Data curriculum: Stage 1 trains on 10–12 second / 2–3 shot windows, Stage 2 extends to about 30 seconds / 8 shots. (4) On the input side, a hierarchical prompt format with anchor tokens is used (see the memory-mechanism field for details).

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  No explicit memory module — this is CineDance's position on the 2026 memory-mechanism taxonomy axis: it belongs to the branch that "solves consistency via data and symbolic binding rather than neural memory." Cross-shot consistency is carried by two things together: (1) symbolic-level anchor-token binding — a global character table and scene table (e.g., <char1>, <scene1>) are established at the head of the prompt, and each shot's description then explicitly references these anchors, forming a rigid binding between global definitions and shot-level references; (2) model-level full-sequence joint denoising — the entire multi-shot sequence is denoised together in a single latent, with cross-shot information flowing directly through attention rather than via memory slots or KV retrieval. No LTM/STM slots, no KV-cache retrieval, no memory reconstruction loss.
- **memory_budget**:
  No standalone notion of a memory budget. Because it uses full-sequence joint denoising, VRAM and compute costs are determined directly by the total latent length within the window, growing with duration/shot count (attention cost roughly quadratic); the paper explicitly states that processing a complete long video in one pass is "intractable," so long sequences must rely on windowed inference. This means CineDance's scalability ceiling is bounded by window size — in sharp contrast to UnityShots' O(1) fixed slots: the latter extrapolates to 99 shots, whereas CineDance's evaluation tops out at 60 seconds / 10–20 shots.
- **character_consistency**:
  Generation side: a global character table is established in the prompt, each character is assigned a <char_k> anchor token, and per-shot descriptions reference that token to indicate "which character appears in this shot"; the model learns during training to map the same anchor to a consistent appearance. On training strategy, DARC's reference scaffold provides visual anchors early on and is withdrawn later to avoid inference-time dependence. Data side: ArcFace cross-shot face identity clustering is used to verify the correctness of <char_k> annotations; Qwen3-Omni binds ASR-transcribed speech segments to specific characters in a windowed fashion, with a reported binding accuracy of 95.4%, ensuring reliable "who is speaking" annotations. Evaluation side: CineBench's Identity Continuity metric measures cross-shot identity preservation via ArcFace character clustering. The authors admit cross-shot identity drift still occurs in some failure cases (paper Figure 9), and human raters also flagged character-identity inconsistency as a residual problem.
- **scene_style_consistency**:
  A symmetric counterpart of the character approach: a global scene table is established in the prompt, each scene is assigned a <scene_k> anchor token, and each shot block indicates its scene via the scene anchor; on the data side, DINOv2 cosine similarity constrains visual consistency across shots sharing a scene anchor, serving as an annotation-quality check; on the evaluation side, CineBench has a Scene Continuity metric (DINOv2 similarity). Style consistency has no dedicated mechanism, relying on unified global-prompt descriptions and the cinematic distribution of the training data itself (film/TV footage at 1080p minimum with native audio).

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Split into a data-side layer and a generation-side layer. Data side (the paper's focus): TransNetV2 first detects atomic shot boundaries, then an MLLM (Qwen3.5-27B) organizes the atomic shots bottom-up into narrative sequences via "state-based shot grouping," with grouping rules guided by film theory that explicitly model four shot-organization patterns: multi-camera continuity, cross-cutting, causal action, and montage. Ablation shows this bottom-up grouping strategy achieves 88.4% F1 versus "having the LLM parse timestamps directly," with fragment sequences under 20 seconds accounting for only 3.1%. Generation side: no explicit mechanism like boundary tokens or boundary gating — the shot count and cut positions are implicitly specified by the structured prompt's shot blocks and honored via priors learned from the training data; CineBench therefore includes a dedicated Shot Structure Response dimension, using shot-count agreement and IoU temporal overlap to check whether the model actually cut the right number of shots at the right positions — an evaluation dimension that is itself a direct interrogation and quantification of whether the implicit boundary mechanism is reliable.
- **per_shot_control**:
  Structured script, fine-grained and highly adaptable in format. The full prompt structure is: global character table (<char1>, <char2>, ...) + global scene table (<scene1>, ...) + a number of shot blocks, each containing a scene anchor (the shot's scene), a camera descriptor (shot-language description), a visual description, an audio description, and dialogue segments with speaker attribution. The authors emphasize that the anchor-based hierarchical format makes the prompt "highly adaptable" — a user can write just the global tables plus brief shot descriptions, or fill in every field.
- **camera_control_granularity**:
  Text-described shot size and camera movement (the camera descriptor field inside each shot block), with no camera intrinsics/extrinsics, no 6-DoF trajectories, no trajectory alignment or planning-control decoupling. On the camera-control-granularity axis it sits in the coarsest tier; the work's investment goes into data scale and narrative structure, not precise control of cinematographic language.
- **streaming_interactive**: Offline batch generation. Long sequences use windowed inference, since the authors explicitly state that one-pass full-sequence processing of a complete long video is intractable. No streaming output, no appending prompts mid-run without recomputing prior shots.
- **audio_video_joint**:
  Yes — native joint generation, which is why it falls into the av_joint category. The base LTX-2.3's asymmetric dual-stream architecture (13B video + 3B audio + 3B cross-attention) produces picture and sound simultaneously within a single denoising process, using modality-aware latent denoising with the video and audio losses weighted by learnable coefficients λ_v and λ_a. Audio content includes speaker-attributed dialogue, sound effects, and ambience. Cross-shot audio continuity is handled by carrying the "character-voice" binding through the whole sequence via the <char_k> anchor tokens, plus full-sequence joint denoising that lets audio context flow naturally between shots; there is no separate timbre memory slot or reference-token mechanism (contrast UnityShots' fixed speaker reference token). The data-side audio annotation chain is one of the work's highlights: speaker diarization + ASR extraction + task-decomposed character binding with Qwen3-Omni, suppressing MLLM hallucination by breaking the complex task apart, with a binding accuracy of 95.4%. CineBench includes independent Audio Quality and AV Sync dimensions.

## Narrative Planning

- **script_decomposition**:
  Supports pure-text (T2AV) story-level input; the very purpose of the DARC curriculum is to wean the model off the reference-frame scaffold and achieve pure-text-conditioned inference. The real decomposition work happens at data-construction time rather than inference time: film-theory-guided narrative parsing groups the TransNetV2-segmented atomic shots bottom-up into narratively structured sequences according to film theory (multi-camera continuity, cross-cutting, causal action, montage), so the training data itself carries the prior of "how a story decomposes into shots." At inference, users must supply the hierarchical structured prompt themselves; the paper provides no agent or LLM front-end that generates this structured prompt automatically from a one-line story (contrast MAVIN's three-stage multi-agent script pipeline).
- **narrative_semantics_preservation**:
  There is a Narrative Continuity evaluation dimension, but its substance is visual-level continuity (Identity Continuity via ArcFace, Scene Continuity via DINOv2) rather than narrative semantics; there is also a Shot Structure Response dimension checking structural correctness of the shot layout. CineBench thus measures "is it visually coherent and structurally correct," not "are transitions readable in terms of causality, emotion, and consequence" — no KathaTrace-style semantic trajectory collapse (STG) metric. However, the film-theory-guided grouping at data-construction time (causal action, montage patterns) injects narrative-semantic priors at the training-data level, which is the work's indirect contribution to semantic preservation.

## Evaluation

- **eval_benchmark_used**:
  Self-built CineBench. Scale: 1,000 test cases, stratified along three dimensions: theme/style, duration and shot-count tiers, and difficulty. Six evaluation dimensions: (1) video quality — Aesthetic Quality, Imaging Quality (MUSIQ), Motion Smoothness (AMT); (2) audio quality — AudioBox-Aesthetics metrics + speech intelligibility (Whisper WER/CER); (3) AV sync — lip-sync Sync-C/Sync-D + ImageBind cross-modal alignment; (4) prompt alignment — shot-level ViCLIP + video-level VideoScore-v1.1 + audio-side ImageBind A-Score; (5) narrative continuity — Identity Continuity (ArcFace character clustering) + Scene Continuity (DINOv2 similarity); (6) shot structure response — shot-count agreement + IoU-based temporal overlap. Human calibration: 10 independent raters on a 5-point Likert scale, with inter-rater agreement analysis. Baselines include Wan2.2-T2V-A14B, CineTrans, HoloCine, vanilla LTX-2.3, and closed-source Veo, Kling, etc.

## Deployment Information

- **product_status**:
  Research preprint + a dataset released in batches. The paper and project page are out; the GitHub repository AliothChen/CineDance currently contains only a README and a staged release roadmap, explicitly listing items to come: curation pipeline code, inference suite and code, model checkpoints, training code, and the CineDance-1M dataset (gated access). Actual progress: the first batch of CineDance-1M (about one quarter) was released on Hugging Face on 2026-07-22; no standalone release link found for CineBench's 1,000 evaluation cases. License terms are not stated. So at present only part of the dataset is usable, and the model and evaluation code are not yet reproducible — continued tracking needed.
- **limitations**:
  Acknowledged by the authors: (1) with direct T2AV training, the model's organization of multi-shot structure is "unstable and inefficient" and must be mitigated by reference scaffolding, which introduces a training-time dependency — the entire DARC design exists to dismantle that dependency, a patch rather than a cure; (2) existing base models' capabilities "fragment" when extended to long-form content, and full-sequence processing of complete videos is intractable, forcing windowed inference — a hard scalability constraint; (3) the automatic narrative-continuity metrics depend on annotation quality, and annotation errors directly contaminate evaluation; (4) cross-shot identity drift persists in some failure cases (Figure 9), and human raters still flag character-identity inconsistency and transition failures as residual problems. Not listed by the authors but worth noting: the lack of a persistent memory mechanism limits long-range recurrence ability; training tops out at 8 shots while evaluation goes to 20, with degradation in the extrapolation regime not separately quantified; no precise camera control; and with the license and full data not yet open, the conclusions cannot be independently reproduced.

## ⚠️ Uncertain fields

- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- training_data
- key_results
- inference_cost
- reference_conditioning_modalities

---
*Source: [`results/CineDance.json`](../../../results/CineDance.json)*
