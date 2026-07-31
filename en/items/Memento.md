# Memento

> Memento (full title: Memento: Reconstruct to Remember for Consistent Long Video Generation)

## Basic Information

- **name**: Memento (full title: Memento: Reconstruct to Remember for Consistent Long Video Generation)
- **org**:
  Baidu ERNIE Team + Xiamen University. Authors: Xuan Wei (Xiamen University, work done during a Baidu internship), Longbin Ji, Guan Wang, Xiangrui Liu, Zhenyu Zhang, Shuohuan Wang, Yu Sun (Baidu ERNIE Team), Qingqi Hong (Xiamen University, corresponding author)
- **release_date**: June 12, 2026 (arXiv v1 submission); code, training scripts, and model weights open-sourced with the official repository
- **links**:
  Paper: https://arxiv.org/abs/2606.14667 ; HTML full text: https://arxiv.org/html/2606.14667v1 ; Official code: https://github.com/ernie-research/Memento ; Project page (with demo videos): https://ernie-research.github.io/Memento/ ; Weights: HuggingFace model hub (ERNIE Research organization); HuggingFace paper page: https://huggingface.co/papers/2606.14667

## Technical Paradigm

- **paradigm**:
  Memory-augmented autoregressive shot-level generation, with the core innovation in the training objective rather than the architecture. The paper's methodological claim is to reformulate subject preservation as an "explicit identity grounding problem" — the criterion being: a memory bank that truly preserves a subject should be able to reconstruct that subject from the memory alone. Accordingly, "next-shot generation" and "memory-based subject reconstruction" are jointly optimized, with the reconstruction task supervising the informational quality of the memory bank in reverse. This is the most essential divergence from ShotStream (architecture-side dual cache), CausalCine (architecture-side KV retrieval), and StoryMem (architecture-side keyframe injection): on top of similar retrieval-style memory, Memento adds an auxiliary training objective that can verify memory validity
- **base_model_and_license**:
  The backbone is Wan2.2 (14B), using a dual-DiT structure (low-noise and high-noise models with noise boundary t=0.9). Modifications are LoRA + KeyframeQuery weights, with the backbone body frozen. Open-source license is Apache 2.0; model weights, inference code, and training code are all released on GitHub (ernie-research/Memento) and HuggingFace. The paper itself is licensed under CC BY 4.0. The training data (2,033 video sequences / 20K clips) is not released
- **architecture_highlights**:
  Three key designs. (1) Dual-query memory retrieval: two sets of learnable queries operate independently in parallel — the story query, conditioned on the global narrative caption, retrieves identity-relevant subject evidence from the memory bank (long context); the shot query, conditioned on the current shot caption, picks keyframes for coherent continuation (short context). Each scoring path does its own top-K selection, mechanically decoupling "I need to remember what this person looks like" from "I need to pick up what just happened" — precisely the root cause of retrieval errors in StoryMem's purely visual single memory in multi-character scenes. (2) Subject reconstruction branch (Text-and-Memory-to-Image): during training, the model is forced to reconstruct the target subject's appearance using only the memory bank + the global story caption, with no direct visual input; this task is jointly optimized with next-shot generation, explicitly constraining the memory bank to be a representation "sufficient to recover identity" rather than merely compressed visual context. (3) Memory-bank construction: fixed length; the candidate set is formed by concatenating the previous round's memory bank with the VAE-encoded features of the most recent shot, from which the dual queries score and select the top-K as the new bank. (4) Generation-mode switching: within a scene, frame-to-frame conditioning maintains continuity; across scene transitions, generation relies on the text prompt and the updated memory, with scene changes explicitly triggering a mode switch

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  A dual-query retrieval memory bank + reconstruction self-supervision — the representative of "validating memory quality via an auxiliary task" within the 2026 memory route. The memory medium is VAE-encoded visual features (sitting between StoryMem's explicit keyframe images and CausalCine's KV tensors). The retrieval mechanism's key is two independent pathways: the story query (conditioned on the global narrative caption) fetches long-range identity evidence, and the shot query (conditioned on the current shot caption) fetches short-range continuation cues; each is scored separately, and the merged top-K forms the new memory bank. The core increment over peer methods is the "verifiability" of memory — via the Text-and-Memory-to-Image reconstruction task, the memory bank is forced to carry information sufficient to recover the subject's appearance, or the reconstruction loss cannot decrease; this turns memory from a "passive cache" into an "actively grounded identity representation." The accompanying text-side design matters just as much: the captioning pipeline enforces fixed, pronoun-free subject naming, so a given character has a consistent textual anchor across the global caption and every shot caption, letting the story query reliably index by name — exactly filling the gap of StoryMem's "purely visual memory with no text metadata"
- **memory_budget**:
  Bounded, fixed-length memory bank. At each update, the previous bank and the most recent shot's VAE features are concatenated into a candidate set, from which the dual-query paths select the top-K, keeping total capacity constant. Memory and per-step compute therefore do not grow with shot count or story length (O(1)), the prerequisite for its 5-minute-scale generation demos. Compared with StoryMem's heuristic rules ("memory sink of 3 frames + 3 frames per shot + 10-shot sliding window"), Memento's memory content is decided by learned queries rather than fixed filtering rules, in principle more adaptive about "which frames deserve remembering"; the cost is that memory entries are no longer keyframe images a human can inspect
- **character_consistency**:
  The work's single central goal, served by four cooperating mechanisms: (1) the story query in the dual-query design is dedicated to retrieving identity-relevant evidence by the global narrative, decoupled from short-range continuation cues, preventing recent frames from drowning out long-range identity information; (2) subject reconstruction supervision (Text-and-Memory-to-Image) — training requires recovering the subject's appearance from memory + story caption alone, turning identity preservation into an explicitly optimizable objective, the methodological increment over all peer methods; (3) the captioning pipeline enforces fixed, pronoun-free subject naming, keeping consistent character text anchors across global and shot-level captions so text-conditioned retrieval can locate precisely by name (directly targeting StoryMem's multi-character ambiguity flaw); (4) across scenes, generation relies on the updated memory rather than visual continuation. Quantitatively versus StoryMem: inter-shot consistency 0.7338 vs 0.6606, intra-shot 0.8578 vs 0.8448, inter-scene 0.7268 vs 0.6732; the user study achieves a 57.3% win rate on cross-shot consistency. No reliance on reference-image injection or identity LoRA
- **scene_style_consistency**:
  Carried by the same memory bank and text conditioning, with no separate mechanism. The evaluation has independent background-consistency and inter-scene-consistency metrics; the latter reaches 0.7268 (StoryMem 0.6732), the largest improvement among the three consistency metrics — indicating dual-query memory yields real gains for "returning to an old scene after crossing scenes." Scene switches are explicitly controlled by the text prompt and generation-mode switching rather than left to the model's own judgment

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Shot-level autoregressive generation with boundaries arising naturally from the generation procedure (each shot is one independent sampling run), so no cut points need marking within a single sequence — hence no boundary token, no RoPE phase jump, no transition latents (unlike the positional-encoding route of MultiShotMaster/ShotStream). The real mechanism is a two-level distinction: within-scene generation uses frame-to-frame conditioning to keep visual continuity; across-scene transitions sever visual continuation and are driven instead by the text prompt and the updated memory — a scene change explicitly triggers a generation-mode switch. In the open-source implementation, cut points are declared by camera-cut indicators in the story JSON script
- **per_shot_control**:
  A structured JSON story script with independent per-shot prompts. The script defines a multi-scene narrative, with per-shot descriptions, character appearance specifications for identity consistency, and camera-cut indicators. The text hierarchy is two levels — "global story caption + shot-level captions" — with subject naming enforced to be uniform (fixed, pronoun-free) across both levels; this is both the training-data annotation standard and the inference-time input convention. For users, giving characters fixed names when writing prompts is a prerequisite for the memory retrieval to work well
- **camera_control_granularity**:
  Text-description level. The story script supports camera-cut indicators (declaring cut / no cut), and shot descriptions may include shot scale and camera movement, but there is no shot-type label taxonomy, no camera parameters, no 6-DoF trajectories, and no trajectory alignment or planning-control decoupling. Camera control is not a contribution dimension of this work
- **streaming_interactive**:
  Offline iterative (shot-by-shot serial autoregression), not frame-level streaming. Each shot requires a full diffusion sampling run (40-step UniPC) before output, with no on-the-fly frame emission and none of the 16 FPS real-time interactivity of ShotStream/CausalCine. However, the shot-level autoregression + bounded memory bank structure means appending new shots requires no recomputation of history, giving incremental generation at shot granularity. Its positioning matches StoryMem: "offline but incremental" rather than "real-time interactive"
- **audio_video_joint**: No. A purely visual system; the paper does not address audio, dialogue, or sound-effect generation, nor any cross-shot audio continuity design

## Narrative Planning

- **script_decomposition**:
  Supports story-level input but contains no automatic storyboard planner. The input is a JSON-format multi-scene story script (per-shot descriptions + character appearance specs + camera-cut markers); story-to-storyboard decomposition must be done by the user or an external LLM. On the training-data side, a complete three-stage automatic captioning pipeline reverse-generates this structure from long videos (see training_data)
- **narrative_semantics_preservation**:
  No dedicated evaluation or optimization. All evaluation dimensions are visual and semantic-alignment ones (aesthetic quality, story-level/shot-level semantic consistency, background consistency, intra-shot/inter-shot/inter-scene subject consistency), with no narrative-semantics metrics for the causality/emotion/consequence of transitions and no STG-style methods like KathaTrace's. The story-level semantic-consistency metric measures alignment between the generated result and the global story description, not the narrative legibility of transitions themselves

## Evaluation

- **eval_benchmark_used**:
  A self-built evaluation protocol; public benchmarks such as EntityBench/CineBench/MovieBench/MuSS/VBench were not used, with StoryMem (and its ST-Bench-style protocol) as the main comparison target. Metrics cover: aesthetic quality, semantic consistency (story-level and shot-level), background consistency, and subject consistency (in three tiers: intra-shot / inter-shot / inter-scene). A user study is also included. The three-tier subject-consistency breakdown is a highlight of the evaluation design, allowing "short-range coherence" and "long-range identity preservation" to be measured separately
- **key_results**:
  Quantitative gains over the main baseline StoryMem: inter-shot consistency 0.7338 vs 0.6606 (+0.0732, the most significant long-range metric), intra-shot consistency 0.8578 vs 0.8448 (+0.0130), inter-scene consistency 0.7268 vs 0.6732 (+0.0536). The user study achieves a 57.3% win rate on cross-shot consistency. The authors claim SOTA in long-term subject consistency, cross-shot coherence, and visual quality. The readable trend is clear: improvement magnitude increases in the order "intra-shot < inter-scene < inter-shot," i.e., gains act mainly on the long range rather than short range, matching the design intent of dual-query decoupling + reconstruction supervision. Five-minute-scale generation demos are shown to argue scalability. Note the evaluation is a self-built protocol; absolute numbers are not directly comparable across papers like ShotStream/CausalCine

## Deployment Information

- **product_status**:
  Fully open-sourced and usable — among the most complete open-source releases in this batch of memory_e2e methods. The official repository https://github.com/ernie-research/Memento provides all three of model weights, inference code, and training code, under Apache 2.0 (commercial use permitted); weights hosted on HuggingFace (ERNIE Research). Project-page demo videos and a JSON story-script format spec are provided; the training-data format supports local files and Baidu BOS URLs. Recommended hardware: 8× A100 80GB. As of July 2026 it remains an arXiv preprint with no known venue acceptance; it is a research open-source project, not a commercial product
- **limitations**:
  The authors explicitly acknowledge two points: (1) error propagation — in autoregressive generation, if a quality-degraded shot is written into the memory bank, the error keeps propagating along the memory chain (notably, Memento has no explicit memory-write quality gate like StoryMem's HPSv3 aesthetic filtering; this defensive gap is a risk the authors themselves acknowledge); (2) physical plausibility limited by the video backbone — no explicit modeling of gravity, object permanence, or rigid-body dynamics, the same fundamental class of problem as CausalCine's admitted "lack of fine-grained physical continuity." Other inferable limitations: not real-time (40-step sampling, 8× A100, shot-by-shot serial — far less efficient than distilled methods); no audio; camera control text-level only; training data (2,033 sequences / 20K clips) unreleased; training sequences are only 30–65 seconds, so the 5-minute demo is a large extrapolation with the collapse point untested; the evaluation is a self-built protocol comparing mainly against the single baseline StoryMem, lacking cross-comparison with causal-streaming methods like ShotStream/CausalCine; information dilution of the fixed-length memory bank over very long stories is unquantified; the method depends on the fixed, pronoun-free naming convention in captions, so retrieval capability degrades if user prompts do not follow it

## Other Information

- **uncertain_notes**: venue_type: as of July 2026 only the arXiv preprint is visible; whether it has been submitted to or accepted by any venue is publicly unknown
  recurrence_distance_robustness: the paper gives no maximum reliably-recoverable shot gap and no decay curve stratified by recurrence distance; the conclusion is an indirect inference from the inter-scene metric and the 5-minute demo
  max_shots_duration: 5 minutes is a demo value rather than a validated capability ceiling; there is no public data on the quality-collapse point of longer generation
  inference_cost: no wall-clock time, throughput, FPS, or per-shot cost is reported; only the recommended 8× A100 80GB and 40-step UniPC sampling are known
  training_data: the specific footage sources, copyright licensing, and filtering criteria of the 2,033 sequences are undisclosed, and the data is not released
  reference_conditioning_modalities: the paper mentions no external reference image/video input; the "not supported" judgment is an inference from the absence of any such description in the full text and repository docs

## ⚠️ Uncertain fields

- venue_type
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*Source: [`results/Memento.json`](../../../results/Memento.json)*
