---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section { font-family: Helvetica, Arial, sans-serif; font-size: 22px; }
  section h1 { color: #1F4E79; }
  section h2 { color: #1F4E79; }
  img { max-height: 400px; }
  figcaption, .src { font-size: 14px; color: #777; }
  table { font-size: 17px; }
---

<!-- _class: lead -->

# Memory Solutions for Multi-Shot Video Generation

### How 2026 systems keep a face a face across dozens of cuts

A figure-guided tour of every memory design in the field
Survey basis: 26 verified systems (Dec 2023 – Jul 2026) · Figures reproduced from the original papers (cited per slide)

2026-07-31

---

## Agenda

1. **The problem** — why multi-shot generation needs memory at all
2. **Family A — No memory**: full attention (LCT, HoloCine, MultiShotMaster)
3. **Family B — Bounded caches**: dual cache, hybrid cache, KV retrieval, training-free (ShotStream, FilmWeaver, CausalCine, Echo-Forcing)
4. **Family C — Explicit banks**: keyframe bank, trained memory, verified entities (StoryMem, Memento, EntityMem)
5. **Special case** — two-slot audio-video memory (UnityShots)
6. **Head-to-head comparison** and design checklist

> One-line thesis: *the memory design a system chooses fixes its scaling law — shot ceiling, VRAM curve, and auditability all follow from it.*

---

## The problem: characters leave and come back

Real stories force models to remember far back. EntityBench measured how far: in its hard tier, a substantial share of entities reappear after **more than 10 intervening shots** — some after 48.

![Reappearance gap CCDF](figures/entitybench_fig5_reappearance_gap_ccdf.png)

*CCDF of per-entity maximum reappearance gap, by difficulty tier. Source: EntityBench, arXiv:2605.15199, Fig. 5.*

This is exactly a memory problem. When shot 40 needs the protagonist from shot 2, the model must still hold — somewhere, in some form — what that person looks like. The three families in this deck differ in **where** that information lives (attention context, a bounded cache, or an explicit bank), **how it is retrieved** when needed, and **how it is forgotten** when space runs out.

**Without any of this, identity fidelity collapses with the gap: 0.765 (gap 1–2) → 0.420 (gap 11–20) for HoloCine, LLM-judged.**

---

## What "no memory" quietly gets you — and what it costs

Even pure full-attention models show *emergent* memory: character, scene, and object permanence appear when all shots share one context. Nothing is stored explicitly — the "memory" is simply that every past token is still visible to attention.

![HoloCine emergent memory](figures/holocine_fig6_emergent_memory.png)

*Emergent character / scene / object permanence in holistic generation. Source: HoloCine, arXiv:2510.20822, Fig. 6 (low-res in HTML build).*

The cost: attention is **O(N²) in total tokens across shots**. Going from 5 shots to 50 is roughly a 100× attention bill. That single fact is the reason Families B and C exist: they all try to keep the *effect* of "everything is visible" while paying for only a small, fixed slice of it.

---

<!-- _class: lead -->

# Family A · No memory
## Full attention over all shots

Consistency **by construction** — every shot sees every other shot.
Ceiling: 5–13 shots. Best per-shot quality in the field.

---

## A1 · LCT: one context window over the whole scene

**The memory *is* the context window.** LCT (ICCV 2025) takes a single-shot video DiT and stretches its attention span from one shot to a whole scene. There is no separate storage: every text token and every video token of every shot sits in one long sequence, and self-attention runs across all of it.

![LCT architecture](figures/lct_fig3_architecture.png)

*Long-context MMDiT block + interleaved 3D RoPE. Source: LCT, arXiv:2503.10589, Fig. 3.*

**How the mechanism works:**
- **One joint sequence.** All shots' tokens are concatenated. When the model denoises shot 5, its attention can directly look at the latents of shots 1–4 — identity information is *read on demand* from raw history, never summarized.
- **Interleaved 3D RoPE tells shots apart.** Each shot gets its own (height, width, time) coordinate block in the position encoding. This is what stops the model from blending shots into one continuous take: positions say "this token belongs to shot 3, that one to shot 4."
- **Per-shot independent noise levels** let the same context serve multiple modes — generate all shots at once, or hold earlier shots clean (as condition) while denoising only the newest one. The clean shots then act like a read-only memory.
- **Why it hits a wall:** nothing is ever discarded, so cost grows quadratically with total length. The paper's own observation — full-history conditioning is effective but redundant — is the founding insight of Family B: most history tokens contribute nothing to the current shot.

Context: 9 shots trained, ~20 shots / 3 min by extrapolation. Fully closed (internal 3B model).

---

## A2 · HoloCine: making full attention affordable

HoloCine (CVPR 2026 Highlight) keeps the Family-A philosophy — all shots in one pass — but attacks the O(N²) bill with two structural tricks. The result is a full minute, 13 shots, generated holistically.

![HoloCine architecture](figures/holocine_fig2_architecture.png)

*Window Cross-Attention + Sparse Inter-shot Self-Attention. Source: HoloCine, arXiv:2510.20822, Fig. 2.*

**How the mechanism works:**
- **Window cross-attention scopes the text.** Each shot's video tokens only cross-attend to *their own* shot caption plus one global scene caption. Shot 7 never reads shot 3's caption — this saves compute and keeps per-shot prompts from bleeding into each other.
- **Sparse inter-shot self-attention compresses the visual exchange.** Within a shot, attention stays dense (full quality). *Between* shots, each shot is represented by a small set of **summary KV tokens** — a learned digest of "who's here, what the place looks like." Other shots attend to these digests instead of to every frame.
- **Read this as proto-memory:** the summary tokens are effectively a per-shot memory entry, computed on the fly inside attention. HoloCine sits exactly on the boundary between "no memory" and "bounded cache" — the digest exists, but it's never persisted or managed; it's recomputed each pass.
- **Failure mode worth knowing:** state changes don't stick. Pour water into a glass, cut, and the glass renders empty again — the summaries carry appearance, not the *consequences of actions*.

Weights released (Wan2.2 base) but CC BY-NC, 15 s variant only.

---

## A3 · MultiShotMaster: routing memory with masks and positions

The open full-attention baseline (Apache 2.0, weights + code + data pipeline). Its interesting move: consistency is controlled not by a store, but by **who is allowed to attend to whom**.

![MultiShotMaster overview](figures/multishotmaster_fig2_overview.png)

*Multi-Shot Narrative RoPE + multi-shot / multi-reference attention mask over 3D-VAE latents. Source: MultiShotMaster, arXiv:2512.03041, Fig. 2.*

**How the mechanism works:**
- **Everything in one sequence, again** — multiple shots plus *reference images* (a character photo, a background plate) are all encoded into latents and concatenated.
- **Narrative RoPE indexes the story.** A dedicated position channel numbers the shots, so the model knows narrative order separately from within-shot space-time positions. Duration and shot count become controllable by editing the position layout — you literally allocate position blocks per shot.
- **The attention mask is the memory policy.** A designed mask decides which information flows where: every shot may read the reference images (identity is *broadcast* from references to all shots), shots may read each other for coherence, but references never read noisy shot latents back (protecting them from contamination). Swap the mask and you swap the behavior — subject-driven, background-driven, or free generation.
- **Take-away:** in Family A, "memory design" degenerates into *mask design* — a static, interpretable routing table instead of a dynamic store. Simple and controllable, but the O(N²) bill still caps it at **5 shots / 308 frames**.

---

<!-- _class: lead -->

# Family B · Bounded caches
## Fixed-budget memory → constant cost per shot

The 2026 default. Four variants, one idea:
**keep a little, forget the rest, never grow.**

---

## B1 · ShotStream: the dual cache (global + local)

The cleanest statement of the bounded-cache idea — and it streams at **16 FPS on one H200**. ShotStream (ECCV 2026) generates causally, shot after shot, holding exactly two small caches.

![ShotStream dual cache](figures/shotstream_fig4_causal_dualcache.png)

*Causal student with Global Cache + Local Cache and the corresponding attention mask. Source: ShotStream, arXiv:2603.25746, Fig. 4.*

**How the memory works:**
- **Global Cache — the story's constants.** A fixed set of *conditional frames*, sparsely sampled from all preceding shots. This is where cross-shot identity lives: whichever shot you're on, these frames are always attendable. Because sampling is sparse and the budget fixed, adding more history never grows the cache — new shots compete for the same slots.
- **Local Cache — the current motion.** Recent frames of the shot being generated. This carries intra-shot continuity (motion, lighting) and is naturally flushed when a new shot starts.
- **The attention mask wires it together:** each new chunk of frames attends to (a) the global cache, (b) the local cache, (c) its own prompt — and nothing else. Total visible context stays around **27 latent frames** whether you're on shot 3 or shot 300.
- **Why this enables streaming:** per-step cost is constant, so generation runs faster than playback. The user can type the next shot's prompt while the current one renders — story generation becomes interactive rather than batch.
- **What's traded away:** anything not sampled into the global cache is gone. A detail that mattered but never made it into a cached frame cannot be recovered later.

---

## B2 · FilmWeaver: hybrid cache — explicit for identity, implicit for motion

FilmWeaver (AAAI 2026, Kling + Tsinghua) splits the memory by *what kind of information* it holds, and gives each kind its own cache with its own retention rule.

![FilmWeaver framework](figures/filmweaver_fig2_framework.png)

*Shot Cache (keyframe retrieval from past shots) + Temporal Cache (recent frames). Source: FilmWeaver, arXiv:2512.11274, Fig. 2.*

**How the memory works:**
- **Shot Cache — long-term concepts, retrieved not accumulated.** For every *new* shot, the current prompt is used as a query to search past shots' keyframes; only the **top-3 most relevant keyframes** (CLIP similarity) are loaded into the cache. A shot about "the detective's office" pulls office keyframes and *rejects* the beach scene from shot 2 — irrelevant history is filtered at read time, not stored forever.
- **Temporal Cache — short-term motion.** A sliding window over the immediately preceding frames, aggressively compressed (up to **32×**) as frames age: the newest frames are kept nearly raw, older ones survive only as coarse summaries. Smoothness needs high detail only near the present.
- **Two clocks, two decay laws.** The Shot Cache is refreshed per shot by relevance; the Temporal Cache decays continuously by recency. Identity information and motion information age at different speeds — this is the core insight the single-cache designs miss.

---

## B2 · FilmWeaver's bonus insight: memory as a mode switch

Because the two caches are independent, turning them on/off *is* the product surface — one model, four behaviors, no retraining:

![FilmWeaver cache modes](figures/filmweaver_fig3_cache_modes.png)

*No Cache = plain T2V · Temporal only = shot extension · Shot only = new shot with concept injection · Full = multi-shot generation. Source: FilmWeaver, arXiv:2512.11274, Fig. 3.*

- **No Cache** → the model is just a text-to-video generator (first shot).
- **Temporal only** → the shot keeps going: same scene, extended motion, no concept lookup needed.
- **Shot only** → a *cut*: new camera setup, but characters/places injected from retrieved keyframes.
- **Full** → the general multi-shot case: continuity **and** long-term concepts simultaneously.

> Design lesson: a well-factored memory doesn't just fix consistency — it becomes the API. "What kind of transition do you want" maps one-to-one onto "which caches are on."

---

## B3 · CausalCine: memory inside the KV cache

CausalCine goes fully implicit: there is no memory module at all. The **attention KV cache itself** — the states every transformer already produces — is treated as the memory, and made searchable.

![CausalCine overview](figures/causalcine_fig2_overview.png)

*(b) per-shot cross-attention routing; (c) Content-Aware Memory Routing: top-k KV retrieval via content descriptors + block-relative RoPE re-anchoring. Source: CausalCine, arXiv:2605.12496, Fig. 2.*

**How the memory works:**
- **Everything generated so far leaves KV states behind.** Instead of discarding or blindly windowing them, CausalCine keeps them as a searchable pool.
- **Content-Aware Memory Routing = retrieval inside attention.** Each historical frame gets a compact *content descriptor*. When generating the current chunk, the model compares what it's making against these descriptors and pulls in only the **top-k most relevant** historical KV frames. Relevance, not recency, decides what is remembered — the protagonist's close-up from shot 2 can outcompete a recent empty corridor.
- **Block-relative RoPE re-anchors retrieved memories.** A frame retrieved from far in the past carries a position index the model never saw in training. Re-anchoring rewrites its position *relative to the current block*, so a 200-frame-old memory looks, positionally, like recent context. This is the trick that keeps long rollouts stable.
- **Per-shot cross-attention routing** binds each chunk to *its* shot prompt only — so you can inject a brand-new prompt mid-rollout ("now cut to the rooftop") and history is untouched: the "online director" behavior.
- **The trade:** fully differentiable and zero extra machinery, but *unauditable* — no human can open the KV pool and check what it remembered. Realtime needs 8×H200 at 14B.

---

## B4 · Echo-Forcing: bounded memory without any training

Training-free: Echo-Forcing takes an existing autoregressive video model and **restructures its KV state at inference time** into three cooperating memory modules. Proof that the memory abstraction is architectural — you can impose it from outside.

![Echo-Forcing overview](figures/echoforcing_fig2_overview.png)

*Hierarchical Temporal Memory · Scene Recall Frames · Difference-Aware Memory Decay, across a shot transition. Source: Echo-Forcing, arXiv:2605.16003, Fig. 2.*

**How the memory works:**
- **Hierarchical Temporal Memory — compress the past in phases.** Recent frames stay raw; as content drifts (measured online, "drift-gated"), older spans are compressed into fewer tokens, keeping only the top-k most informative ones. The past gets coarser the further back it is — like human memory.
- **Scene Recall Frames — a pool for *returning*.** Representative frames of each scene are kept in a recall pool. When the story cuts back to an earlier location, the mechanism selects from this pool by similarity and re-injects those frames — this is what lets a training-free system handle "meanwhile, back at the office."
- **Difference-Aware Memory Decay — forget only what changed.** See next slide.
- **Budget:** 12 anchor + 3 compressed-history + 3 recent frames, inside a 21-frame local window; 15.7 FPS on one H100. Transition type is user-controlled with lightweight tokens (smooth / hard cut / recall).

---

## B4 · Echo-Forcing: forgetting is a first-class operation

The most explicit treatment of *decay* in the field. Instead of one global forgetting rate, Echo-Forcing computes **where** the new scene differs from memory, and decays only there:

![Echo-Forcing decay](figures/echoforcing_fig4b_memory_decay.png)

*Difference maps between old memory and the new scene → position-wise adaptive decay-rate heatmaps; different profiles for smooth transitions vs. hard cuts. Source: Echo-Forcing, arXiv:2605.16003, Fig. 4(b).*

- Regions that changed (a character walked out, lighting shifted) decay **fast** — stale content there would fight the new scene.
- Regions that stayed stable (the room's layout, a seated character) decay **slowly** — they keep anchoring consistency.
- The decay profile differs by transition type: a smooth pan preserves most of memory; a hard cut wipes aggressively except for recalled anchors.

> Every bounded cache implicitly decides what to forget. Echo-Forcing decides it *per position, per transition type* — and needed no training to do so.

---

<!-- _class: lead -->

# Family C · Explicit banks
## Memory you can open and look at

Keyframes or entities in a visible store —
auditable, gateable, and cheap to retrofit.

---

## C1 · StoryMem: a keyframe bank on a frozen model

StoryMem's memory is the most literal in the field: **a folder of pictures.** Keyframes from previously generated shots form a bank; each new shot is generated *conditioned on* that bank. The base model stays frozen — only a rank-128 LoRA (+0.7B) teaches it to read memory.

![StoryMem overview](figures/storymem_fig2_overview.png)

*Keyframe memory bank → 3D-VAE encoding → fused with noisy latents under a negative RoPE shift; bank updated by semantic keyframe selection + aesthetic filtering. Source: StoryMem, arXiv:2512.19539, Fig. 2.*

**How the memory works:**
- **Read path:** the bank's keyframes are VAE-encoded and concatenated with the noisy latents of the shot being generated, with a binary mask marking "this is memory, don't denoise it." A **negative RoPE shift** places memory tokens at positions *before* the video — the model perceives them as clean past context it should stay consistent with.
- **Write path is gated twice.** After a shot is generated: (1) **semantic selection** picks the few frames that best represent new content — a new character, a new location — rather than storing everything; (2) an **aesthetic filter (HPSv3)** rejects blurry or off-model frames. A bad frame never enters the bank, so one glitch cannot poison every later shot. Drift is stopped at the door.
- **Auditability is the point:** you can open the bank mid-generation, see exactly what the model remembers, delete a wrong memory, or insert a reference image by hand. None of the Family-B designs allows this.
- **Bonus:** since memory is explicit images, the bank can be *seeded* — drop in character sheets before generation and you get subject-driven storytelling for free.

---

## C2 · Memento: train the memory, don't just store into it

Memento asks the question the other banks skip: *does the memory actually contain identity, or just vibes?* Its answer is architectural **and** objective-level: separate what is stored, and verify the store by making the model reconstruct from it.

![Memento overview](figures/memento_fig2_overview.png)

*Left: split self-/cross-attention over recon / memory / target token groups. Right: Dual-Path Disentangled Memory Bank updated via story- and shot-level learnable queries. Source: Memento, arXiv:2606.14667, Fig. 2.*

**How the memory works:**
- **Dual-path, disentangled by timescale.** Two sets of learnable queries interrogate the history: **story-level queries** extract slow-changing subject evidence (faces, costumes, places) into one path; **shot-level queries** extract fast-changing cues (pose, motion) into another. The two paths are kept apart so that motion turbulence can't overwrite identity.
- **Split attention keeps roles clean.** Tokens are grouped into *reconstruction / memory / target*; attention is masked so each group interacts only as intended — memory informs the target, the target can't corrupt memory.
- **Reconstruction as verification.** Alongside generating the next shot, the model must **rebuild the subject from the memory path alone**. If the stored representation is too vague to reproduce the face, that failure is visible — the memory is forced to be *about identity*, not just about generic scene statistics.
- **The write is continuous:** after each shot, the queries re-attend over new content and update the bank — a learned, compact, self-checking summary rather than raw frames.

Fully open (Apache 2.0, Baidu ERNIE + XMU).

---

## C3 · EntityMem: verify the references before generating

EntityMem inverts the pipeline: instead of accumulating memory *while* generating, it **builds the memory first, checks it, then generates against it.**

![EntityBench overview](figures/entitybench_fig1_overview.png)

*The surrounding evaluation suite: 3 pillars, 51 metrics, with a fidelity gate. Source: EntityBench, arXiv:2605.15199, Fig. 1.*

**How the memory works:**
- **Pre-flight entity bank.** Before any video is generated, every entity in the script (each character, key object, location) gets a canonical visual reference generated and **verified** — checked for fidelity to its description. Wrong-looking references are regenerated until they pass. The bank is therefore *trusted by construction*.
- **Every recurrence conditions on the bank.** When the protagonist reappears in shot 27, generation is conditioned on the same verified reference used in shot 2 — identity does not have to survive a 25-shot journey through lossy context; it is re-injected fresh each time from the fixed anchor.
- **Why this beats accumulation for long gaps:** accumulated memories degrade with every hop (each shot re-encodes the last). A fixed verified anchor has zero degradation by design — the recurrence gap becomes irrelevant.
- **Measured effect:** intra-face fidelity effect size **Cohen's d = +2.33** (n = 139) — the largest verified consistency gain in the survey. The same paper supplies the metric warning: DINOv2 similarity is flat across gaps; use validated LLM judges (κ = 0.93).

---

## Special case · UnityShots: two slots, one gate, sound included

Audio-video multi-shot with the simplest possible bounded memory: **two slots and a gate** — and the memory is shared by picture *and* sound.

![UnityShots architecture](figures/unityshots_fig2_architecture.png)

*Dual-stream memory bank (LTM from shots 1…N−2, STM from shot N−1) into a video-audio DiT; boundary-conditioned gating; Strata-RoPE. Source: UnityShots, arXiv:2606.21661, Fig. 2.*

**How the memory works:**
- **Long-term slot (LTM) — the anchor.** Holds content from the *early* shots (1…N−2), dominated by shot 1: who the characters are, what the place looks like, what the music bed is. Updated by a conservative **rule-based gate** — it changes rarely, which is precisely why shot 40 still matches shot 1. An anchor that updated eagerly would drift along with the errors.
- **Short-term slot (STM) — the momentum.** Holds the tail of the immediately previous shot: motion direction, lighting state, the last spoken syllable. Refreshed at every cut by a **learned gate** conditioned on the boundary — the model itself decides how much of the previous shot should flow across this particular cut (a match cut carries more; a scene change carries less).
- **Both slots are fixed-size,** so memory cost is O(1) per shot regardless of story length — this is what lets 3–9 shots of training extrapolate to a 99-shot benchmark.
- **Strata-RoPE separates the streams:** depth-stratified position bands keep memory tokens, video tokens, and audio tokens in distinct positional "layers," so the DiT can attend across them without confusing memory for present content.
- Caveat verified: repo currently ships README only; weights "coming soon"; CC BY-NC.

---

## Does the anchor actually work? The decay curves say yes

![UnityShots identity decay](figures/unityshots_fig8_identity_decay.png)

*Identity retention over shot index: baselines decay monotonically; the LTM-anchored model recovers and holds a +0.11 lead by shot 8. Source: UnityShots, arXiv:2606.21661, Fig. 8.*

The mechanism-level reading: baselines carry identity through a *chain* of shots — each hop re-encodes and slightly corrupts it, so retention falls monotonically. The LTM-anchored model re-reads identity from a **fixed early anchor** at every shot, so after an initial dip it *recovers* and plateaus.

Cross-reference with EntityBench: identity decays with recurrence distance for **every** accumulation-style method. The two designs that resist it — UnityShots' LTM and EntityMem's verified bank — share one property: **identity is re-injected from a fixed anchor, not relayed through the chain.**

---

## Head-to-head: every memory design at a glance

| System | Family | Memory substrate | What is stored | Retrieval | Forgetting | Open? |
|---|---|---|---|---|---|---|
| LCT | A | attention context | all raw tokens | attention itself | never (O(N²)) | ✗ closed |
| HoloCine | A | summary KV tokens | per-shot digests | sparse attention | recomputed per pass | weights, **NC only** |
| MultiShotMaster | A | refs in context + mask | raw refs + shots | mask-routed attention | never (≤5 shots) | ✓ Apache 2.0 |
| ShotStream | B | global + local cache | sparse cond. frames | always attendable | slot competition | code + weights |
| FilmWeaver | B | Shot + Temporal cache | top-3 keyframes / window | CLIP retrieval per shot | relevance + 32× recency compression | ✗ no code |
| CausalCine | B | searchable KV pool | all KV states | top-k content routing | implicit (rank by relevance) | ✗ |
| Echo-Forcing | B | restructured KV (12+3+3) | anchors + compressed phases | similarity recall pool | position-wise adaptive decay | code (CC BY 4.0) |
| StoryMem | C | keyframe bank | selected clean keyframes | conditioned every shot | gated writes (HPSv3) | ✓ LoRA weights |
| Memento | C | dual-path learned bank | subject vs motion queries | memory cross-attention | query overwrite, paths isolated | ✓ Apache 2.0 |
| EntityMem | C | verified entity refs | canonical per-entity images | re-injected per recurrence | never (fixed anchors) | ✓ code + data |
| UnityShots | special | LT + ST slots (A/V) | anchor + previous tail | both slots, every shot | gated per boundary | README only |

---

## Design checklist: choosing a memory for your system

**1. Pick the family first — it fixes your scaling law.**
Quality-first, ≤5 shots → Family A. Long/streaming stories → Family B. Auditability, cheap retrofit, or editable memory → Family C.

**2. Decide what gets *in*.**
Ungated memory inherits every bad frame. Gate writes (aesthetic score), retrieve selectively (CLIP / content descriptors), or verify references up front.

**3. Decide how it *forgets*.**
Fixed slots (UnityShots), sliding compression (FilmWeaver), or position-wise decay (Echo-Forcing). Forgetting is a design surface, not a bug.

**4. Anchor, don't relay.**
The two designs that resist long-gap decay (UnityShots LTM, EntityMem) re-inject identity from a fixed anchor instead of relaying it shot-to-shot. Chains corrupt; anchors don't.

**5. Make the memory provably about identity.**
Best verified gains came from verification: reconstruction loss (Memento), verified references (EntityMem, d = +2.33) — not from a bigger store.

**6. Measure with LLM judges, not embedding cosine.**
DINOv2 is flat while identity collapses 0.765 → 0.420. κ = 0.93 LLM judges see it.

---

## Sources

All figures reproduced from the original arXiv HTML renderings for research presentation purposes, credited per slide. Full manifest: [`figures/MANIFEST.md`](figures/MANIFEST.md).

- LCT — arXiv:2503.10589 (ICCV 2025) · HoloCine — arXiv:2510.20822 (CVPR 2026 Highlight) · MultiShotMaster — arXiv:2512.03041 (CVPR 2026)
- ShotStream — arXiv:2603.25746 (ECCV 2026) · FilmWeaver — arXiv:2512.11274 (AAAI 2026) · CausalCine — arXiv:2605.12496 · Echo-Forcing — arXiv:2605.16003
- StoryMem — arXiv:2512.19539 · Memento — arXiv:2606.14667 · EntityBench/EntityMem — arXiv:2605.15199 · UnityShots — arXiv:2606.21661

Survey wiki (26 systems, EN/CN): repository root — comparison tables in `topics/memory-consistency.md` / `en/topics/memory-consistency.md`.
