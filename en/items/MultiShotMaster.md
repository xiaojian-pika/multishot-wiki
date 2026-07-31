# MultiShotMaster

> MultiShotMaster (full title: MultiShotMaster: A Controllable Multi-Shot Video Generation Framework)

## Basic Information

- **name**: MultiShotMaster (full title: MultiShotMaster: A Controllable Multi-Shot Video Generation Framework)
- **org**:
  Kuaishou Kling Team + Dalian University of Technology + The Chinese University of Hong Kong (CUHK). Authors: Qinghe Wang, Baolu Li, Huchuan Lu, Xu Jia (Dalian University of Technology); Xiaoyu Shi, Quande Liu, Xintao Wang, Pengfei Wan, Kun Gai (Kuaishou Kling Team); Weikang Bian (CUHK)
- **release_date**: December 2, 2025 (arXiv v1 submission); code, model weights, and training scripts officially open-sourced in February 2026
- **venue_type**: CVPR 2026 (accepted); preprint arXiv:2512.03041 [cs.CV]; also won first prize in the AAAI CVM 2026 main track
- **links**:
  Paper: https://arxiv.org/abs/2512.03041 ; Code: https://github.com/KlingAIResearch/MultiShotMaster ; Weights: HuggingFace (under the KlingAI Research organization, in both 1.3B and 14B variants); the related open-source datasets CI-VID and Cine250K are also hosted on HuggingFace

## Technical Paradigm

- **paradigm**:
  End-to-end (a unified model jointly generating all shots in a single pass) bidirectional-diffusion multi-shot generation. It does not follow the autoregressive/streaming route and includes no LLM script-planning agent; the core idea is to extend a pretrained single-shot T2V model into a multi-shot model via RoPE modifications, layered with reference-image injection for subject/scene customization. It can be categorized as a hybrid of "end-to-end + positional-encoding modification + reference conditioning"
- **base_model_and_license**:
  The experiments in the paper use an in-house pretrained single-shot T2V model of about 1B parameters at 384×672 resolution (the authors explicitly note this backbone is weaker than the Wan series). As promised in the paper's "future work," the open-source release is instead built on Wan2.1-T2V, offered in two variants — 1.3B (480p) and 14B (480p/720p) — with code based on the DiffSynth-Studio framework. Licensed under Apache 2.0, with weights fully released (including training checkpoints) and commercial use permitted
- **architecture_highlights**:
  Both key changes relative to the backbone land on RoPE, with no additional adapter networks introduced (unlike the reference-injection branches of VACE/Phantom): (1) Multi-Shot Narrative RoPE: the latents of all shots are concatenated in order and still pass through full-sequence attention, but a phase offset is applied to the temporal RoPE of the i-th shot, Qi=RoPE((t+i·φ)·f, h·f, w·f)⊙Q̃i, with default φ=0.5. The phase jump creates a RoPE discontinuity at shot transitions, letting the model recognize shot boundaries while preserving a globally monotonically increasing temporal order to maintain narrative sequencing; because inter-shot positions depend only on i·φ, the number of shots and per-shot frame counts can be freely reconfigured at inference time. (2) Spatiotemporal Position-Aware RoPE: reference-image tokens and grounding signals (bounding-box trajectories) are encoded into the positional space, enabling spatiotemporal localization control of subjects. (3) On the VAE side: each shot is encoded separately and then concatenated; when a single shot exceeds 77 frames, sliding-window VAE encoding is used to maintain alignment. (4) During training, the temporal attention, cross-attention, and FFN layers are fine-tuned. (5) Attention masking: full attention is preserved among video tokens for global consistency, but each shot is restricted to attending only to its own reference tokens. (6) On the text side: text embeddings are replicated per shot and aligned with that shot's frame count for shot-level cross-attention

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  No explicit memory mechanism — no entity memory bank, no KV-cache retrieval, no memory slots or gating. This is the "counterexample / control group" of the 2026 memory-augmented route: MultiShotMaster belongs to the "full-context full-attention" school, where the video tokens of all shots are placed in a single attention window and jointly denoised at once. Cross-shot consistency is carried implicitly entirely by full attention plus the relative positional relationships of Narrative RoPE, further constrained by attention masks limiting the visibility of reference tokens. The advantage is no retrieval error and no memory-write degradation; the cost is that the number of shots is bounded by the sequence length a single forward pass can hold, so it cannot extrapolate shot counts to the minute scale the way ShotStream/CausalCine/Memento can
- **memory_budget**:
  Unbounded and growing quadratically with shot count. Because it uses full-sequence full attention, memory and compute scale roughly as O(N²) (N being the total token count across all shots), so increasing the number of shots or duration directly raises the peak memory of a single forward pass. The training limit is 5 shots / 308 frames; the README explicitly notes that longer sequences require users to implement sequence parallelism themselves. There is no fixed-slot or bounded-cache budget design
- **character_consistency**:
  Two complementary paths: (1) purely text-driven — the global caption describes subject appearance and the overall environment while per-shot captions cover only actions/backgrounds/camera movement, and full attention lets all shots share the same subject semantics (the paper calls this text-driven inter-shot consistency); (2) reference-image injection for customization — subject reference-image tokens are encoded into the sequence via Spatiotemporal Position-Aware RoPE, with attention masks restricting each shot to its own set of reference tokens to realize customized subjects; bounding-box trajectories can additionally be supplied as grounding signals to control the subject's spatiotemporal position and motion in the frame. In evaluation, subject consistency (DINOv2) is 0.493, slightly better than VACE's 0.475 and Phantom's 0.490. The limitation is that identity preservation depends on reference images plus full attention, and degradation across many shots was not quantitatively analyzed
- **scene_style_consistency**:
  The global caption uniformly describes scene and style; background customization follows a background-driven customized scene path — the training data uses OmniEraser to erase subjects and obtain clean background images, which are injected as background reference tokens so a specified scene can be reproduced across multiple shots. The evaluation includes a holistic semantic-consistency metric and a DINOv2-based scene consistency metric

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Uses a positional-encoding phase jump (RoPE phase shift) as the boundary signal, rather than a learnable boundary token (unlike ShotAdapter) or transition latents. Concretely, a phase offset of i·φ (default φ=0.5) is superimposed on the temporal RoPE of the i-th shot, producing a RoPE discontinuity at shot junctions that attention can perceive, while the monotonically increasing offset preserves the narrative ordering of shots. The direct payoff of this design is cut-point precision: Transition Deviation (the deviation between generated cut points and target frame counts) is only 1.41 frames, significantly better than CineTrans's 5.27 frames and EchoShot's 3.54 frames. A side benefit is that shot count/duration is freely configurable, since only the positional encoding — not the network structure — is modified
- **per_shot_control**:
  A structured two-level script: a global caption (subject appearance, overall scene, style) + per-shot captions (that shot's action, background, camera-movement description). Each shot's text embedding is aligned with its frame count for shot-level cross-attention, so the per-shot control granularity is a full independent prompt; per-shot frame counts are also individually specifiable
- **camera_control_granularity**:
  Text-description level only (shot scale and camera movement written in the per-shot caption), with no shot-type label taxonomy and no 6-DoF trajectories or trajectory-alignment mechanism. The paper lists this as an explicit limitation: when subject grounding control takes effect, the on-screen motion is a coupled result of camera and subject moving together; the authors cannot independently control camera pose and list this as future work
- **streaming_interactive**:
  Offline batch generation. All shots are produced jointly in a single denoising process; streaming output is not supported, nor is appending prompts mid-run — modifying any shot requires recomputing the entire sequence. This forms a clear division of routes with ShotStream (causal streaming), also from the Kling team
- **audio_video_joint**: No. Pure video generation; the paper does not touch audio, dialogue, or sound effects at all, and has no cross-shot audio continuity handling

## Narrative Planning

- **script_decomposition**:
  No story-level LLM planning or automatic shot breakdown. The system input is itself an already-decomposed structured script (global caption + per-shot captions + per-shot frame counts + optional reference images/bboxes); story-to-storyboard decomposition must be done by the user or an external LLM. On the training-data side, shot annotation is produced by an automatic pipeline (TransNetV2 segmentation + Gemini-2.5 hierarchical captioning)
- **narrative_semantics_preservation**:
  Partially addressed but not in depth. The evaluation includes a Narrative Coherence metric scored by Gemini-2.5 across 4 dimensions (an LLM subjective score), achieving 0.472 — actually slightly below the baseline CineTrans's 0.496. There is no targeted optimization of the causal/emotional/consequential semantics of transitions, nor any use of STG-style (semantic trajectory collapse) metrics like KathaTrace's; visual consistency and cut-point precision remain the primary optimization targets

## Evaluation

- **eval_benchmark_used**:
  A self-built evaluation set; public benchmarks such as EntityBench/CineBench/MovieBench/MuSS/VBench were not used. The set contains 100 multi-shot prompts + 90 reference-injection cases. Metrics fall into five categories: text alignment (ViCLIP similarity), inter-shot consistency (holistic semantic consistency + DINOv2-based subject/scene consistency), Transition Deviation (cut-point frame deviation, measuring controllability of shot count/duration), Narrative Coherence (Gemini-2.5 four-dimension scoring), and reference consistency plus grounding precision (bounding-box mIoU)
- **key_results**:
  Against the baselines CineTrans / EchoShot / VACE / Phantom: (1) cut-point control precision leads by a wide margin — Transition Deviation of 1.41 frames vs CineTrans's 5.27 and EchoShot's 3.54, the work's strongest quantitative advantage; (2) subject consistency 0.493 > VACE 0.475 and Phantom 0.490, a modest lead; (3) grounding mIoU of 0.594, a new capability (spatiotemporal localization control) that none of the baselines support; (4) Narrative Coherence 0.472, below CineTrans's 0.496, a clear weak point. The authors concede that overall visual quality is limited by the small ~1B / 384×672 backbone and lags behind open-source models in the Wan series

## Deployment Information

- **product_status**:
  Fully open-sourced and usable. Code, model weights, and training checkpoints were released in February 2026 under the Apache 2.0 license, offering Wan2.1-based 1.3B (480p) and 14B (480p/720p) variants, with single-GPU and multi-GPU inference plus distributed training support. Environment requirements: conda + Python 3.12, based on DiffSynth-Studio. It is a research open-source project, not a commercial product; on the Kuaishou side, the commercial embodiment is the Multi-Shot Storyboard mode in Kling 3.0
- **limitations**:
  The authors explicitly acknowledge two points: (1) insufficient backbone capacity — the experiments used an in-house ~1B-parameter model at 384×672 resolution, so generation quality trails current open-source models such as the Wan family; the authors list "re-implementing on Wan2.1/2.2" as future work; (2) coupled camera and subject motion — only subject motion can be explicitly controlled, camera position can only be influenced indirectly via text prompts, and when spatial grounding is applied the on-screen motion is a product of camera and object moving together with no way to decouple them, a key limitation for cinematic applications. Additional inferable limitations: full attention drives O(N²) memory; shot-count extrapolation is limited (training reaches only 5 shots / 308 frames); the narrative-coherence metric trails CineTrans; no audio; no 6-DoF camera control; training data not released

## Other Information

- **uncertain_notes**: recurrence_distance_robustness: the paper reports no recurrence-distance decay curve at all; the field value is an inference from the full-attention architecture
  reference_conditioning_modalities: the upper limit on the number of reference images is not stated in the paper or README
  max_shots_duration: the inference-time extrapolation ceiling is not quantified; there is no public data on quality beyond the training regime of 5 shots / 308 frames
  inference_cost: no inference wall-clock time, throughput, memory, or FPS figures are reported; training GPU model and total duration are also undisclosed
  training_data: there is a discrepancy between the paper's internal data (300K single-shot + 235K multi-shot) and the CI-VID/Cine250K datasets pointed to by the open-source README; the relationship between the two is not explained in official materials, and the internal data is not released

## ⚠️ Uncertain fields

- recurrence_distance_robustness
- reference_conditioning_modalities
- max_shots_duration
- inference_cost
- training_data

---
*Source: [`results/MultiShotMaster.json`](../../../results/MultiShotMaster.json)*
