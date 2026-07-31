# Seedance 2.0

> Seedance 2.0 (including the Seedance 2.0 Fast / 2.0 mini / 2.0 4K variants)

## Basic Information

- **name**: Seedance 2.0 (including the Seedance 2.0 Fast / 2.0 mini / 2.0 4K variants)
- **org**:
  ByteDance Seed team; on the product side carried by Jimeng (China) / Dreamina (overseas) / Doubao / CapCut, with the API provided via Volcengine Ark and BytePlus
- **release_date**:
  2026-02. Detailed timeline: 2026-02-07 limited closed beta; around 2026-02-10 official rollout on Jimeng/Doubao in China, going viral; the official English blog "Seedance 2.0 Official Launch" is dated 2026-02-12; the technical report was submitted to arXiv on 2026-04-15 (2604.14148). Sources: seed.bytedance.com official blog, TMTPost tmtpost.com/7876646.html, Science and Technology Daily stdaily.com report dated 2026-02-12, arXiv 2604.14148
- **venue_type**:
  Closed-source commercial product + official technical report (arXiv 2604.14148 "Seedance 2.0: Advancing Video Generation for World Complexity", 200+ authors, released 2026-04). Delivered as consumer apps (Jimeng/Dreamina/Doubao/CapCut) + cloud API (Volcengine Ark doubao-seedance-2.0 series) + third-party hosting (fal.ai / Replicate / WaveSpeed etc.)
- **links**:
  Official model page https://seed.bytedance.com/seedance2_0 ; official launch blog https://seed.bytedance.com/en/blog/official-launch-of-seedance-2-0 ; technical report https://arxiv.org/abs/2604.14148 (PDF https://arxiv.org/pdf/2604.14148); Seed model overview https://seed.bytedance.com/en/models ; Volcengine Ark docs https://docs.volcengine.com/docs/82379/1544106 ; fal.ai model cards https://fal.ai/models/bytedance/seedance-2.0/reference-to-video and https://fal.ai/seedance-2.0 ; Replicate https://replicate.com/bytedance/seedance-2.0 ; Dreamina official https://dreamina.capcut.com/seedance/seedance-2-0-4k ; Wikipedia https://en.wikipedia.org/wiki/Seedance_2.0

## Technical Paradigm

- **paradigm**:
  End-to-end native multimodal joint generation (a single model produces visuals and sound in one forward pass), not an "LLM planner + per-shot generator calls" agent pipeline. Officially described as a "unified multi-modal audio-video joint generation architecture", feeding all four modalities — text, image, audio, video — into the same model as in-context conditions; multi-shot narration is handled implicitly by the model without an external shot orchestrator. Sources: arXiv 2604.14148 abstract, seed.bytedance.com official blog
- **base_model_and_license**:
  Fully closed source — no weights, no code, no open license. A proprietary base (the Seedance line evolved 1.0 → 1.5 Pro → 2.0), not built on open models such as Wan/LTX. Access only via apps and cloud API; outputs carry an invisible official watermark, and inputs/outputs are filtered for photorealistic real-person face references and copyrighted IP content. Sources: arXiv 2604.14148, seed.bytedance.com, Volcengine Ark docs

## Core Multi-Shot Capabilities

- **per_shot_control**:
  Between "one global prompt" and "structured script", leaning toward a structured natural-language script. The officially recommended paradigm: a single natural-language prompt sectioned by time ranges (0–3 s / 3–6 s / …), each section expanded along the formula "subject + action details + scene environment + lighting and tone + camera movement + visual style + image quality + constraints", with the @ syntax binding each reference asset to a specific shot and purpose. Per-shot control is thus achievable, but expressed through one structured text rather than an API-level shot-array field. The official docs also support a "text storyboard script" directly as reference input (mentioned in technical-report commentary). At the API layer (fal/Replicate), only a single prompt string plus a reference asset list is exposed — no per-shot structured fields. Sources: official prompting guide, qiaomu.ai technical report analysis, fal.ai / replicate.com model cards
- **streaming_interactive**:
  Offline batch generation — neither streaming nor interactive. After one submission (text + reference assets), the full 4–15-second audio-video clip is rendered and returned in one shot; prompts cannot be appended mid-run, and there is no per-shot incremental output or any "don't recompute past shots" capability. Interactivity lives in the post-generation editing loop rather than the generation process: video editing, video extension/continuation, and first/last-frame driving are supported as secondary operations, with users approaching long-form content through iterative "generate—select—extend/edit" rounds. The API side is async task submission + polling. Fast / mini variants reduce latency and cost but remain within the batch paradigm. Sources: fal.ai / replicate.com model cards, Volcengine Ark docs, arXiv 2604.14148
- **audio_video_joint**:
  Yes — native joint generation, and the model's single most central selling point. Key points: (1) Audio and video are produced synchronously in the same forward pass, sharing one semantic space; the official line is "not silent video first, dubbed later" — dialogue, sound effects, and background music are synchronized with the visuals from the start. (2) Output is dual-channel (binaural stereo) audio with multi-track content — background music, ambient effects, and character dialogue/narration can coexist. (3) Supports precise lip sync in 8+ languages (third-party claim; officially it ranks first in all 17 audio subcategories, with English at 4.17 and Chinese dialogue at 3.92, leading Kling 3.0 by up to 0.83). (4) Audio can be steered via an @Audio1 reference to specify music style, or @Video1 to specify narration timbre; audio output can also be disabled for silent video. (5) Cross-shot audio continuity: because the entire 15 seconds is jointly generated in a single forward pass, music and ambience are naturally continuous across shot cuts with no stitching or alignment needed — though the official materials give no dedicated metric for cross-shot audio continuity. (6) SeedVideoBench-2.0 audio-related scores: audio quality 3.63, audio-visual sync 3.75 (leading the runner-up by 0.65), audio prompt adherence 3.56; audio-quality satisfaction rate 62.05% (competitors <10%), with competitor audio scores generally <2.9. Known failures: occasional audio distortion/noise floor, and lip-sync errors in multi-speaker dialogue scenes. Sources: seed.bytedance.com official blog, arXiv 2604.14148 and qiaomu.ai's detailed analysis, replicate.com model card

## Narrative Planning

- **narrative_semantics_preservation**:
  No dedicated evaluation of transition semantic readability (nothing like KathaTrace's STG causal/emotional/consequence consistency metrics exists). SeedVideoBench-2.0's evaluation axes are capability- and perception-oriented: multimodal reference generation, complex audio-visual instruction following, complex motion stability, professional cinematic language expression, audio-visual expressiveness, audio-visual fusion alignment, etc.; the closest to narrative are "editing rhythm" (4.21) and the "professional cinematic language expression" dimension — still essentially visual/auditory quality rather than narrative semantics. Verdict: Seedance 2.0 optimizes the visual and auditory coherence of transitions, and neither evaluates nor explicitly optimizes their causal/emotional readability. Sources: arXiv 2604.14148, qiaomu.ai report analysis, seed.bytedance.com

## Evaluation

- **eval_benchmark_used**:
  Primarily the self-built **SeedVideoBench-2.0** (an official internal benchmark, not open-sourced), supplemented by the third-party public arenas Artificial Analysis Video Arena and Arena.AI human-preference ELO. SeedVideoBench-2.0 structure: three task classes — T2V / I2V / R2V (reference-to-video) — each human-scored on a 5-point scale across 6 dimensions (motion quality, video prompt adherence, aesthetics, audio quality, audio-visual sync, audio prompt adherence), further split into 30 content categories and 17 audio categories; three rate metrics are also reported — usability rate (score ≥3), satisfaction rate (≥4), delight rate (=5). Public multi-shot benchmarks such as VBench, MovieBench, CineBench, EntityBench, and MuSS are not used, and no automatic metrics such as FVD are reported, so results are **not directly comparable** with academic methods, and the self-built benchmark carries self-evaluation bias risk. Sources: arXiv 2604.14148, seed.bytedance.com official model page, qiaomu.ai report analysis

## Deployment Information

- **limitations**:
  Limitations explicitly acknowledged in the official technical report: (1) detail stability, hyperrealism, and dynamic liveliness still need polish, with slight deformation artifacts; (2) insufficient motion plausibility in edge cases — group motion scores only 2.88 (a relative weakness); (3) high-frequency visual noise; (4) occasional audio distortion and noise floor; (5) lip-sync errors in multi-speaker dialogue scenes; (6) multi-subject consistency and text/subtitle rendering accuracy still have room to improve; (7) weak performance on complex editing tasks; (8) **video extension/continuation is the clearest shortcoming** — extension-task instruction adherence is only 1.93/3 (Veo 3.1: 2.78) and first-frame preservation 2.71/5 (Kling 3 Omni: 4.31), directly constraining the feasibility of splicing toward long-form content. Structural constraints: 4–15 seconds per generation, native 480p/720p only (4K requires the separate 2.0 4K variant); non-streaming, no mid-generation intervention; no 6-DoF camera trajectory interface; no cross-clip memory mechanism. Compliance constraints: photorealistic real-person faces banned as reference input, copyrighted IP filtered, invisible watermark embedded in outputs, overseas rollout hindered. Ecosystem constraints: fully closed source, architecture and training data irreproducible, self-built benchmark not cross-comparable. Sources: arXiv 2604.14148, qiaomu.ai item-by-item analysis, seed.bytedance.com official blog, Volcengine docs

## Other Information

- **uncertain_notes**: - Concrete architecture: the widely circulated third-party names "dual-branch diffusion Transformer (DB-DiT)", "spatio-temporal causal modeling (STCM)", "audio-video dual-tower" etc. do not appear in the official blog or the arXiv 2604.14148 text and may be third-party synthesis or fabrication
  - Officially only "the efficiency of a sparse architecture" is mentioned; whether it is MoE, its sparsity, parameter count, VAE structure, DiT depth, and the diffusion/flow-matching training objective are all undisclosed
  - Training data scale, sources, cleaning and annotation pipeline, and multi-shot paired-sample construction are entirely undisclosed; the "TikTok/Douyin data flywheel" is third-party speculation
  - Training compute scale (GPU count and training duration) undisclosed
  - Whether a cross-clip memory mechanism or identity embedding library exists is unknown; the overhead estimates under memory_budget are inferences from the architecture's form, not official confirmation
  - No official or third-party data exists on quantified entity recurrence after N shots (recurrence_distance_robustness)
  - The typical shot count within a single 15-second generation (estimated 3–6) is an empirical inference; no official shot-count ceiling is given
  - Third-party descriptions such as a "narrative optimization layer" or "automatic shot-splitting/transition-effect module" lack official corroboration
  - Whether an LLM is chained internally on the product side for prompt rewriting or storyboard expansion is undisclosed
  - Arena ELO figures conflict across sources: the technical report cites Arena.AI text-to-video 1450±15 / image-to-video 1449±11; Artificial Analysis Video Arena shows about 1269 (T2V without audio) and 1351 (I2V without audio) as of 2026-03, with one source recording 1271 at rank 2; on the 2026-06 with-audio T2V board it leads at 1219, while I2V at 1340 trails Gemini Omni Flash. The two leaderboards must not be mixed, and the latest rankings as of 2026-07-30 have not been individually verified
  - Exact release date: the official English blog says 2026-02-12, most Chinese media record 2026-02-10 (TMTPost says the beta opened 2026-02-07), and the arXiv abstract only says "released in China in early February 2026"
  - Inference latency, GPU throughput, the speedup factors of the Fast and mini variants and how they are achieved (distillation/step reduction) are undisclosed
  - The precise token consumption table for the Volcengine Ark API's resolution and duration tiers was not obtained (only the reported figure of ~308,800 tokens for 15 seconds)
  - Whether overseas Dreamina had fully restored Seedance 2.0 access as of 2026-07-30 is unconfirmed
  - The exact public launch date of Seedance 2.5 is conflicting (Wikipedia records 2026-08; third-party media record early to mid-late July 2026)
  - Of the claims by a third party (Alibaba Cloud developer community article/1724018) — "max 60 seconds, 2K resolution, 8+ language lip sync, 90% usability rate" — the 60 seconds and 2K directly conflict with the official 4–15 seconds / 480p–720p and have been judged misinformation; the lip-sync language count and usability figures are also unconfirmed officially

## ⚠️ Uncertain fields

- architecture_highlights
- memory_mechanism
- memory_budget
- character_consistency
- scene_style_consistency
- recurrence_distance_robustness
- shot_boundary_mechanism
- camera_control_granularity
- max_shots_duration
- script_decomposition
- training_data
- key_results
- inference_cost
- product_status

---
*Source: [`results/Seedance_2_0.json`](../../../results/Seedance_2_0.json)*
