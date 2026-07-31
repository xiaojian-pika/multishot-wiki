# Veo 3.1 + Flow

> Veo 3.1 + Flow (Google's video generation model Veo 3.1 and its companion AI filmmaking workbench Flow; including the Veo 3.1 Fast / Veo 3.1 Lite variants)

## Basic Information

- **name**: Veo 3.1 + Flow (Google's video generation model Veo 3.1 and its companion AI filmmaking workbench Flow; including the Veo 3.1 Fast / Veo 3.1 Lite variants)
- **org**: Google DeepMind (model) / Google Labs (Flow product)
- **release_date**:
  Veo 3.1 and Veo 3.1 Fast: launched 2025-10-15 as paid preview on the Gemini API / Google AI Studio / Vertex AI, entering the Gemini app and Flow the same day (sources: blog.google/innovation-and-ai/products/veo-updates-flow/, developers.googleblog Veo 3.1 announcement). Flow itself debuted 2025-05-20 at Google I/O 2025. Major update: the 2026-01-13 "Veo 3.1 Ingredients to Video" update (native 9:16 vertical, 1080p/4K upscaling, improved identity consistency; source: blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/). Veo 3.1 Lite: launched 2026-04-04 on Vertex AI (source: Google Cloud Blog).
- **venue_type**:
  Commercial product (closed-source model + hosted API + consumer web tool), not a paper. Delivered as: Gemini API / Vertex AI model endpoints, the Gemini app, and Google Flow (labs.google/flow)
- **links**:
  Official model page https://deepmind.google/models/veo/ ; Veo 3.1 launch blog https://blog.google/innovation-and-ai/products/veo-updates-flow/ ; 2026-01 update blog https://blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/ ; developer announcement https://developers.googleblog.com/introducing-veo-3-1-and-new-creative-capabilities-in-the-gemini-api/ ; Gemini API docs https://ai.google.dev/gemini-api/docs/veo ; pricing https://ai.google.dev/gemini-api/docs/pricing ; official prompting guide https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 ; Veo 3.1 Lite and upscaling https://cloud.google.com/blog/products/ai-machine-learning/veo-3-1-lite-and-a-new-veo-upscaling-capability-on-vertex-ai ; Flow product https://labs.google/flow ; Flow help (Scenebuilder/editing) https://support.google.com/flow/answer/16935718

## Technical Paradigm

- **paradigm**:
  End-to-end closed-source "text/image → video+audio" joint generation model; a single call produces one 4/6/8-second clip. Multi-shot capability comes from two layers: (1) model layer — officially supported "timestamp prompting" splits a single 8-second generation into multiple shots; (2) product layer — Flow chains multiple clips into scenes via Extend / Frames to Video / Jump to / Scenebuilder. It is neither memory-augmented autoregression nor an LLM-planned agent architecture; narrative planning is still done by humans (or Gemini assistance inside Flow).
- **base_model_and_license**:
  Fully closed source — no weights, no paper, no training details. Available only as a commercial API (Gemini API / Vertex AI) and products (Gemini app / Flow). Model IDs: veo-3.1-generate-preview, veo-3.1-fast-generate-preview, veo-3.1-lite-generate-preview (source: ai.google.dev/gemini-api/docs/veo). Output is governed by Google's Generative AI Use Policy, and all outputs carry an invisible SynthID watermark.

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  No publicly disclosed explicit long-range memory mechanism of any kind (no entity memory bank, no KV-cache retrieval, no memory slots). Cross-shot consistency relies entirely on four "short-range conditioning" tools: (1) Ingredients to Video — up to 3 reference images as persistent anchors for characters/objects/scenes/style, re-injected into every independent generation; (2) Extend — a new clip continues conditioned on the previous clip's "final second" (official developer blog wording: each new clip builds on "the final second of the previous clip"); (3) Frames to Video — interpolation given a first frame and a last frame; the last frame can be reused as the next shot's first frame, forming an artificial state-passing chain; (4) Flow's "Jump to" — officially described as "using Gemini to understand the end of the previous clip and generate the next clip in the sequence", the only cross-shot bridging with semantic understanding, but Quality-mode-only. Fundamentally, the model has no persistent internal state across shots; memory is a stateless "re-feed the conditions on every generation" pattern.
- **scene_style_consistency**:
  Likewise via the reference-image path: the official model page offers "Match your style" (style reference images) and scene references ("reference images of a scene, a character, or an object"). Extend naturally inherits the previous clip's background and lighting. The 2026-01 update explicitly mentions improved "background and object consistency". Flow's Scenebuilder lets clips within one project share an asset library (Ingredients) to maintain a unified art style. Limitation: across projects or long time gaps there is no persistent style anchor whatsoever — only manually re-feeding the same batch of reference images.

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Two layers with completely different mechanisms:
(1) Shot switching within a single generation — the official prompting guide provides "Workflow 3: Timestamp prompting", splitting an 8-second prompt into timestamped segments, each independently specifying shot scale/action/audio, e.g., "[00:00-00:02] Medium shot… [00:02-00:04] Reverse shot… [00:04-00:06] Tracking shot… [00:06-00:08] Wide, high-angle crane shot…"; Google claims one can "direct a complete, multi-shot sequence with precise cinematic pacing, all within a single generation". This is pure prompt-level soft control — no boundary token or transition-latent-style explicit structured mechanism, and cut points are not guaranteed to land exactly at the specified times.
(2) Cross-clip stitching — three product-level tools: Extend (each continuation adds about 7 seconds, conditioned on the previous clip's final 1 second — a "same-shot continuation" rather than a cut); Frames to Video (generates a transition between a given first and last image; Google says it can create "smooth, artful, and epic transitions", usable for meaningful cuts); and Flow's "Jump to" (explicitly jumps to a new shot/scene, with Gemini reading the previous clip's ending before generating the next clip; Quality mode only — third-party reports cite 100 credits/run for Quality, 20 credits/run for Fast). Finally, Scenebuilder sequences multiple clips, drag-trims heads/tails, previews, and exports one continuous video.
Note: Flow's official help explicitly states that extended clips can no longer use the insert / remove / camera editing modes.
- **per_shot_control**:
  Per-clip natural-language prompting (no structured script DSL). Three granularity levels: (a) one full prompt per generation controlling one clip; (b) within a clip, timestamped prompt segments can individually specify shot scale, action, dialogue, and sound effects for each sub-shot of the 8 seconds; (c) inside Flow, generated clips can be locally edited (insert objects, remove objects, camera adjustments), with a maximum editable clip length of 10 seconds and up to 3 rounds of context-preserving conversational refinement (source: support.google.com/flow/answer/16935718). Structured per-shot JSON shot lists are not supported as input.
- **camera_control_granularity**:
  Text-description level + product-level presets; no 6-DoF trajectories. The official prompting guide supplies a full cinematic vocabulary (shot scales medium/wide/close-up, angles high-angle/low-angle, moves tracking/crane/dolly/pan, reverse shots, etc.), and the model's adherence to these terms is one of its advertised strengths. Flow offers a "camera" editing mode to adjust camera position on generated clips (but not on extended clips). No numeric camera trajectories, focal length, or intrinsics/extrinsics input, and no mechanism decoupling trajectory alignment from planning.
- **streaming_interactive**:
  Offline batch + async long-task mode. The API side uses long-running operations: submit, then poll for results — non-streaming, no mid-run intervention. The product side (Flow) is interactive but not streaming: users generate clip by clip and edit clip by clip, with each generation a complete offline task; true streaming interaction ("append prompts mid-run without recomputing past shots") is unsupported. Flow's conversational editing (up to 3 context-preserving rounds) and the Gemini Omni Flash session-based editing introduced after I/O 2026 improve interactivity, but underneath it is still generation-from-scratch each time.

## Narrative Planning

- **script_decomposition**:
  No automatic "story → shot list" decomposition. The model itself does not accept story-level long text and split it into shots. Decomposition happens three ways: (1) manually — users write each clip's prompt themselves, or hand-write timestamped segment prompts within a single 8-second clip; (2) the Flow workflow — establish characters/scenes/style with Ingredients (asset library) inside a project, then generate shot by shot, advancing the narrative with Extend / Jump to, and finally sequencing, trimming, previewing, and exporting in Scenebuilder; (3) via an external LLM (e.g., Gemini) that splits a script into per-shot prompts fed one by one — common community practice but not an official built-in pipeline. Flow's "Jump to" is the closest thing to "automatic narrative bridging": Gemini understands the previous clip's ending before generating the next shot. Post-I/O 2026, Flow additionally supports "vibe coding" custom creative tools in-product and integrates Gemini Omni Flash for session-based editing.

## Evaluation

- **eval_benchmark_used**:
  Official: no public academic benchmarks used (no VBench / MovieBench / CineBench reported). The deepmind.google/models/veo page shows only human-preference side-by-side comparison charts against competitors (a footnote notes the comparisons used 8-second videos), with no published protocol, sample size, or rater count.
Third party: the Artificial Analysis Video Arena (blind pairwise ELO, split into text-to-video / image-to-video and further into with audio / without audio) is the de facto standard; CodeSOTA and other mirror leaderboards also exist. Community evaluations are mostly qualitative comparisons (vs Sora 2, Kling, Seedance). There are no benchmark results of any kind dedicated to "multi-shot consistency".

## Deployment Information

- **inference_cost**:
  Official Gemini API pricing (audio included, billed per second of output video, source ai.google.dev/gemini-api/docs/pricing): Veo 3.1 standard $0.40/s (720p and 1080p), $0.60/s (4k); Veo 3.1 Fast $0.10/s (720p), $0.12/s (1080p), $0.30/s (4k); Veo 3.1 Lite $0.05/s (720p), $0.08/s (1080p), no 4k support. For reference: Veo 3 standard $0.40/s, Veo 2 $0.35/s. The official developer blog also confirms "Veo 3.1 is the same price as Veo 3". Accordingly, one 8-second 1080p standard-tier clip costs about $3.2; extending to 148 seconds (720p, 20 extensions) at the standard tier costs about $59.
The Flow side bills in credits: third-party reports cite 100 credits per Quality-mode generation and 20 per Fast-mode generation; a Google AI Pro subscription includes about 1000 Flow credits, and non-subscribers get 50 free credits daily [uncertain — all third-party figures, not verified against Google's official help pages].
- **limitations**:
  1) The hard 8-second cap per generation is the most fundamental multi-shot constraint; the 4/6-second tiers additionally lack 1080p/4k and reference-image support. 2) The so-called 4K is an upscaling path, not native 4K diffusion (official wording: upscaling), and Extend is 720p-only throughout — i.e., "long video" and "high resolution" cannot be had together. 3) Extend total-duration cap is 148 seconds (7 s × 20 times); chained extension accumulates visual drift, and extended clips can no longer be edited with insert / remove / camera. 4) At most 3 reference images — insufficient for complex ensembles or multi-character long scripts; character consistency still drifts, and community tests (winterspeak et al.) note the required manual cherry-picking volume remains high, with artifacts and hallucinations under long prompts. 5) No long-range memory mechanism of any kind; cross-shot information survives only by manually re-feeding reference images, and entity recurrence across shot gaps has neither guarantees nor metrics. 6) Timestamp-prompt cut points are soft constraints — exact landing is not guaranteed, nor is execution of every listed shot. 7) Camera control is text-only; no numeric trajectories. 8) Fully closed source: no weights, no paper, no architecture or training-data disclosure — no self-hosting, no fine-tuning, no reproduction. 9) Mandatory SynthID watermarking, plus content-safety policies and person-generation restrictions. 10) Competitive standing has slipped: on the Artificial Analysis leaderboard it has been overtaken by several 2026 models, including Google's own Gemini Omni Flash. 11) Flow-side upload/editing limits are numerous (≤60 s, and >30 s requires trimming; single edit segment ≤10 s; conversational editing capped at 3 rounds).

## Other Information

- **reference_conditioning_modalities**: Supports two condition classes — image references and video continuation; no audio reference. (1) **Ingredients to Video (reference-image-to-video): at most 3 reference images** (characters, objects, or scenes), an officially stated cap of 3; using reference images forces the generation to 8 seconds. (2) **Frames to Video (first/last frame)**: interpolated transitions between a given first and last frame, usable for controlled transitions. (3) **Extend (continuation)**: continues conditioned on the final 1 second of an existing video, +7 seconds per extension, at most 20 times, 148 seconds total cap — but **720p-only throughout**. (4) Flow's "Jump to" has Gemini read the semantic ending of the previous clip before cutting to a new shot — the only semantically aware cross-clip conditioning in the whole stack, Quality mode only. **No audio reference / voice cloning support**. Overall, Veo 3.1's reference conditioning is of the "short-range stateless" type — every generation must re-feed ≤3 reference images with no accumulating cross-shot memory channel, the fundamental constraint on its character-consistency ceiling.
- **uncertain_notes**: - Architecture details are entirely undisclosed: whether audio and video are generated by a single joint diffusion process, audio sample rate/channels, lip-sync latency figures — third-party claims lack official documentation
  - Training data scale, sources, whether YouTube data is used, and how multi-shot data is constructed and annotated — the Veo 3 Model Card PDF could not be parsed; only third-party accounts say Gemini models are used for annotation and filtering
  - Veo 3.1 Lite's exact capability boundary (whether it truly lacks 4K, video extension, and lip-sync-grade audio) appears only in third-party reports, not verified item by item in official docs
  - The Veo 3.1 ELO figures from Artificial Analysis and CodeSOTA conflict badly (about 1098 vs 1381) and could not be cross-aligned at the source sites; rankings shift quickly
  - Flow's credit pricing (Quality 100 credits / Fast 20 credits, AI Pro including 1000 credits, 50 free daily credits) is all third-party, unverified on Google's official help pages
  - The maximum clip count and total duration per Scenebuilder scene in Flow is not given on official help pages
  - Whether Flow has formally merged with Whisk / ImageFX into a unified workbench comes from third-party reports
  - No official or third-party quantitative data on entity recurrence stability after N-shot gaps
  - Actual cross-clip audio continuity (background-music beat, dialogue timbre) has no official statement or measured data
  - No official announcements on the GA timeline for the Veo 3.1 preview endpoints or Veo 3.1's retirement plan after Gemini Omni's launch
  - The evaluation protocol, sample size, and rater scale behind the official model page's human-preference charts are undisclosed

## ⚠️ Uncertain fields

- architecture_highlights
- memory_budget
- character_consistency
- recurrence_distance_robustness
- max_shots_duration
- audio_video_joint
- narrative_semantics_preservation
- training_data
- key_results
- product_status

---
*Source: [`results/Veo_3_1_Flow.json`](../../../results/Veo_3_1_Flow.json)*
