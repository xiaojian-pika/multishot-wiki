# ShotAdapter

> ShotAdapter (full title: ShotAdapter: Text-to-Multi-Shot Video Generation with Diffusion Models)

## Basic Information

- **name**:
  ShotAdapter (full title: ShotAdapter: Text-to-Multi-Shot Video Generation with Diffusion Models)
- **org**:
  Joint work between Adobe (Adobe Research) and the University of Illinois Urbana-Champaign (UIUC). Authors: Ozgur Kara (first author, UIUC, intern at Adobe), Krishna Kumar Singh (Adobe), Feng Liu (Adobe), Duygu Ceylan (Adobe), James M. Rehg (UIUC), Tobias Hinz (Adobe)
- **release_date**: May 2025 (arXiv 2505.07652, submitted 2025-05-12); CVPR 2025 was held in Nashville in June 2025
- **venue_type**: Accepted at CVPR 2025 (Poster). Included in the CVPR 2025 open-access proceedings
- **links**:
  arXiv abstract page: https://arxiv.org/abs/2505.07652 ; HTML full text: https://arxiv.org/html/2505.07652v1 ; CVPR 2025 open-access version: https://openaccess.thecvf.com/content/CVPR2025/html/Kara_ShotAdapter_Text-to-Multi-Shot_Video_Generation_with_Diffusion_Models_CVPR_2025_paper.html ; CVPR virtual venue page: https://cvpr.thecvf.com/virtual/2025/poster/32487 ; project page: https://shotadapter.github.io/ ; author homepage: https://karaozgur.com/publications/ . The project page provides no code repository or dataset download links

## Technical Paradigm

- **paradigm**:
  End-to-end + lightweight adaptation (adapter-style fine-tuning). The core claim: with only a small architectural extension and a few thousand steps of lightweight fine-tuning on a pre-trained single-shot text-to-video diffusion model, per-shot controllable multi-shot generation is achieved, and the entire multi-shot video is generated in one pass as "a single video with full attention over all frames," rather than generated in segments and stitched. Compared with LCT's "extended context window with full post-training," it is lighter; compared with the later memory-augmented autoregressive route, it lacks arbitrary-length capability
- **architecture_highlights**:
  The modifications to the base T2V model are extremely lightweight—only two, with fine-tuning cost under 1% of total pre-training steps: (1) Transition token—a learnable embedding directly inspired by the [EOS] end-of-sequence token in NLP; to generate an n-shot video, the token is repeated n-1 times and appended to the end of the input visual-token and text-token sequences, from which the model learns at which frame positions shot cuts should occur; (2) Local attention masking—a carefully designed attention mask constrains three kinds of interaction: transition tokens attend only to frames at transition positions (so their influence is localized and does not contaminate intra-shot content); visual tokens and text tokens maintain self-attention; each text token attends only to the visual tokens of its corresponding shot (this is exactly the key to per-shot independent prompt control). Apart from this, the backbone is completely unchanged. The entire multi-shot video maintains full attention across all frames of all shots, which is the direct source of character and background consistency

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  No explicit memory mechanism. Consistency relies entirely on the structural fact of "generating the entire video in one pass with full attention"—all frames of all shots reside in a single attention window, so there is no historical information to pass across windows, and hence no need for (or existence of) KV-cache retrieval, memory slots, or compression mechanisms. This is the typical form of the 2025 end-to-end foundational works: sidestepping the memory problem by "making the window large enough to cover everything," at the cost of the total length being hard-locked at 128 frames. It is not comparable along the same dimension as the 2026 memory-school methods
- **memory_budget**:
  Not applicable / unbounded but hard-truncated. Since generation is one-pass full attention, attention complexity grows quadratically with total frame count, and memory demand grows with shots × shot duration; in practice this is capped by fixing the total length at 128 frames, so adding shots can only be traded off by compressing each shot's duration rather than increasing the total budget. This constitutes a "zero-sum trade-off between shot count and per-shot duration," and is the method's most fundamental scalability bottleneck
- **character_consistency**:
  Cross-shot character consistency is achieved entirely structurally: the whole multi-shot video is generated in one pass as a single video with full attention across all frames of all shots, so the same character's appearance information is naturally shared in attention, with no explicit ID constraints, reference-image injection, or identity encoders. On the data side, this prior is reinforced through training-set construction—YOLO for person detection and DINOv2 identity-embedding similarity filtering keep only samples where the person across shots is genuinely the same, with 38% of multi-shot videos filtered out for failing the consistency requirement. Quantitative evaluation uses DINOv2 embedding similarity to measure Identity Consistency (IC): in the 2-shot same-background setting, ShotAdapter scores 78.67 versus the "Shots by Reference" upper bound of 81.74 (real shots selected by reference), showing it is quite close to the consistency level of real data. A major limitation to note: because the data filtering heavily depends on person detection, the method works only for human foreground subjects; non-human subjects (animals, objects, anthropomorphic characters) are out of scope
- **scene_style_consistency**:
  Likewise implicitly guaranteed by the full-attention structure, with no dedicated module. Quantitatively measured by Background Consistency (BC): in the 2-shot same-background setting, ShotAdapter scores 76.44, versus baselines Random Shots 72.97, Similar Shots 88.85, and Shots by Reference 84.46—i.e., it does not surpass the real-shot baselines selected by similarity on background consistency, which is expected (real same-scene footage is naturally background-consistent). The method supports both "same background" and "different background" settings, i.e., users can specify the character performing different actions in the same scene, or moving across different scenes
- **recurrence_distance_robustness**:
  This dimension is largely inapplicable to ShotAdapter—the total length is capped at 128 frames, main evaluation focuses on 2–4 shots with at most 8 shots tested, and all shots reside within a single full-attention window, so the question of "whether an entity can recur after being pushed out of context" does not arise. The real constraint is error accumulation from increasing the shot count itself: the paper explicitly reports error accumulation at 3–4 shots, with performance degrading as shots increase. Thus the upper bound of reliably workable shot separation is about 3 shots apart (corresponding to the 4-shot setting), limited by this rather than by a memory mechanism

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Transition token + local attention masking—the work's most distinctive contribution and the pioneering implementation of the "boundary token" technical route. Concretely: the transition token is a learnable embedding (analogous to NLP's [EOS]); for an n-shot video it is repeated n-1 times and appended to the input sequence; the accompanying local attention mask forces the token to interact only with frames at the cut positions, strictly localizing its influence. Users can thereby precisely control the number of shots and each shot's start/end frame positions and duration. Quantitative control precision: up to 8 shots tested, with Mean Shot Duration Error of 0.83–2.00 frames—i.e., in a 128-frame video, the actual cut position deviates from the specified position by less than 2 frames, a rather high control precision. This mechanism was later inherited and developed by HoloCine's [shot cut] marker, ShotDirector, and other works
- **per_shot_control**:
  Shot-specific prompting, with simultaneous control over three dimensions: number of shots, per-shot duration, and per-shot content. The implementation rests on the local-attention-mask rule that "each text token interacts only with the visual tokens of its corresponding shot," so prompts for different shots do not interfere. Structured script-form input is not supported, nor is automatic expansion from a single global prompt into multiple shots
- **max_shots_duration**:
  The gap between two upper bounds is the method's core constraint: the hard cap on total duration is 128 frames (inherited from the base T2V model's generation capability, at 192×320 resolution), which cannot be exceeded via autoregressive extrapolation—this is the essential difference from arbitrary-length methods like LCT and FilmWeaver. On shot count, the main evaluation focuses on 2–4 shots; up to 8 shots were tested with cut-position precision still within 0.83–2.00 frames of error; but the paper explicitly notes error accumulation already at 3–4 shots, with quality declining as shots increase. Hence the reliable operating range is 2–4 shots; 8 shots is a verification cap for control precision rather than a quality cap. A 128-frame total budget means only 16 frames per shot at 8 shots, of limited practicality
- **streaming_interactive**: Offline batch. The entire multi-shot video is generated in one pass with full attention; no streaming output, no mid-run prompt appending, no continuing new shots on top of already-generated content. All shot prompts must be given at once before generation starts
- **audio_video_joint**: No. Purely visual generation, no audio generation capability, and cross-shot audio continuity is not involved

## Narrative Planning

- **script_decomposition**: Story-level input and automatic shot breakdown are not supported. Users must supply per-shot prompts and each shot's duration themselves; there is no LLM planner or script-decomposition module
- **narrative_semantics_preservation**: Not addressed. Evaluation metrics are identity consistency (DINOv2), background consistency, text alignment (ViCLIP), and human preference—all at the level of visual consistency and text alignment; there is no evaluation or optimization of narrative semantic readability such as causal relations across transitions, emotional progression, or action consequences

## Evaluation

- **eval_benchmark_used**:
  A self-built evaluation protocol; no public multi-shot benchmark was used (EntityBench/CineBench etc. did not yet exist at the time, and VBench was not adopted either). Three automatic metrics: Identity Consistency (DINOv2 embedding similarity), Background Consistency, and Text Alignment (ViCLIP); plus a shot-duration control-precision metric, Mean Shot Duration Error. Human evaluation: a user study with 75 participants conducted via the Prolific platform. Comparison baselines: Random Shots (randomly concatenated shots), Similar Shots (similar-shot concatenation), Shots by Reference (real shots selected by reference, serving as an upper-bound reference); the supplementary material further compares against multi-shot/long-video methods such as SEINE, MEVG, FreeNoise, and Gen-L-Video
- **key_results**:
  Core numbers in the 2-shot same-background setting: Identity Consistency IC 78.67 (versus the real-shot upper bound Shots by Reference 81.74—close to real-data level); Background Consistency BC 76.44 (versus Random Shots 72.97, Similar Shots 88.85, Shots by Reference 84.46). Shot control precision: up to 8 shots, with Mean Shot Duration Error of only 0.83–2.00 frames. User study: 77.19% of participants chose ShotAdapter over Random Shots. Training efficiency is the work's other highlight conclusion: only 5000 fine-tuning steps at batch size 128 (90% smaller than the pre-training batch)—less than 1% of total pre-training iterations—suffice to give a pre-trained single-shot T2V model multi-shot capability, which the paper calls "computationally lightweight." The authors also admit that image quality drops slightly relative to the base model due to the much smaller batch size

## Deployment Information

- **limitations**:
  Limitations explicitly stated in the paper: (1) restricted to human foreground subjects—because the data-construction pipeline depends on YOLO person detection and DINOv2 person-identity filtering, the method is ineffective for non-human subjects such as animals and objects, the most serious scope limitation; (2) total duration hard-capped at 128 frames, inherited from the base T2V model and not extendable by any means, making it hard to use for real narrative content production; (3) image quality slightly below the base model, attributed by the authors to the drastically reduced fine-tuning batch size; (4) performance degrades as shots increase—noticeable error accumulation already at 3–4 shots. Inferable additional limitations: (5) no memory mechanism, offline one-pass generation, no interactive continuation; (6) no camera control, no audio, no story-level input, no narrative-semantics evaluation; (7) neither code nor data is open-sourced, so the community cannot reproduce it; (8) the 128-frame total budget forms a zero-sum trade-off with shot count—about 16 frames per shot at 8 shots

## Other Information

- **reference_conditioning_modalities**: Accepts text conditions only—global/per-shot text prompts, plus the two structural control parameters of shot count and per-shot duration (specified via the number and positions of transition tokens). Reference images, reference videos, or character ID images are not supported as visual reference inputs, so the concept of a reference-count limit does not apply. Character consistency is maintained entirely implicitly by the model's internal full attention rather than anchored by external references

## ⚠️ Uncertain fields

- base_model_and_license
- camera_control_granularity
- training_data
- inference_cost
- product_status

---
*Source: [`results/ShotAdapter.json`](../../../results/ShotAdapter.json)*
