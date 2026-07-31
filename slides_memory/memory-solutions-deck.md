---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section { font-family: Helvetica, Arial, sans-serif; font-size: 24px; }
  section h1 { color: #1F4E79; }
  section h2 { color: #1F4E79; }
  img { max-height: 420px; }
  figcaption, .src { font-size: 14px; color: #777; }
  table { font-size: 18px; }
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

**Without memory, identity fidelity collapses with that gap: 0.765 (gap 1–2) → 0.420 (gap 11–20) for HoloCine, LLM-judged.**

---

## What "no memory" quietly gets you — and what it costs

Even pure full-attention models show *emergent* memory: character, scene, and object permanence appear when all shots share one context.

![HoloCine emergent memory](figures/holocine_fig6_emergent_memory.png)

*Emergent character / scene / object permanence in holistic generation. Source: HoloCine, arXiv:2510.20822, Fig. 6 (low-res in HTML build).*

The cost: attention is **O(N²) in total tokens across shots**. That is the entire reason Families B and C exist.

---

<!-- _class: lead -->

# Family A · No memory
## Full attention over all shots

Consistency **by construction** — every shot sees every other shot.
Ceiling: 5–13 shots. Best per-shot quality in the field.

---

## A1 · LCT: one context window over the whole scene

The founding move (ICCV 2025): expand a single-shot DiT's context to scene level. Per-shot independent noise levels; **interleaved 3D RoPE** gives each shot its own coordinates.

![LCT architecture](figures/lct_fig3_architecture.png)

*Long-context MMDiT block + interleaved 3D RoPE. Source: LCT, arXiv:2503.10589, Fig. 3.*

- 9-shot context window, extrapolates to ~20 shots / 3 min
- The authors' own verdict — full history is "effective yet redundant" — became the agenda for every system that follows
- Closed: internal 3B model, no code or weights

---

## A2 · HoloCine: making full attention affordable

Holistic generation of a full minute (13 shots) — CVPR 2026 Highlight. Two tricks tame the O(N²) cost:

![HoloCine architecture](figures/holocine_fig2_architecture.png)

*Window Cross-Attention (each shot ↔ its own caption) + Sparse Inter-shot Self-Attention via per-shot summary KV tokens. Source: HoloCine, arXiv:2510.20822, Fig. 2.*

- **Window cross-attention**: each shot attends to its own caption plus one global caption
- **Sparse inter-shot self-attention**: shots exchange *summary tokens*, not full frames — a proto-memory inside a no-memory design
- Weights released (Wan2.2 base) but CC BY-NC, 15 s variant only

---

## A3 · MultiShotMaster: the open full-attention baseline

The system you can actually download (Apache 2.0, weights + training code + data pipeline). Control comes from **position encoding and masking**, not from a memory module:

![MultiShotMaster overview](figures/multishotmaster_fig2_overview.png)

*Multi-Shot Narrative RoPE + multi-shot / multi-reference attention mask over 3D-VAE latents. Source: MultiShotMaster, arXiv:2512.03041, Fig. 2.*

- Narrative RoPE indexes shots; the attention mask routes which shots/references may exchange information
- Variable shot count & duration, subject / motion / background control
- Hard ceiling: **5 shots / 308 frames** — architectural, not a data problem

---

<!-- _class: lead -->

# Family B · Bounded caches
## Fixed-budget memory → constant cost per shot

The 2026 default. Four variants, one idea:
**keep a little, forget the rest, never grow.**

---

## B1 · ShotStream: the dual cache (global + local)

The cleanest statement of the bounded-cache idea — and it streams at **16 FPS on one H200**.

![ShotStream dual cache](figures/shotstream_fig4_causal_dualcache.png)

*Causal student with dual-cache memory: Global Cache (conditional frames, cross-shot coherence) + Local Cache (target-shot frames, intra-shot continuity), plus the attention mask; trained by two-stage self-forcing distillation. Source: ShotStream, arXiv:2603.25746, Fig. 4.*

- Total budget: **27 latent frames** — cost per shot is flat forever
- Teacher–student: a bidirectional next-shot teacher (Fig. 3) distilled into the causal streaming student

---

## B2 · FilmWeaver: hybrid cache — explicit for identity, implicit for motion

AAAI 2026 (Kling + Tsinghua). Two caches with different jobs:

![FilmWeaver framework](figures/filmweaver_fig2_framework.png)

*Shot Cache: prompt-based keyframe retrieval from past shots (relevant kept, irrelevant rejected). Temporal Cache: previous frames for intra-shot coherence. Source: FilmWeaver, arXiv:2512.11274, Fig. 2.*

- **Shot Cache** = explicit, retrieved (CLIP top-3 keyframes) → long-term concepts
- **Temporal Cache** = implicit, sliding window (up to 32× compression) → motion
- The likely long-run shape of the field: hybrid by default

---

## B2 · FilmWeaver's bonus insight: memory as a mode switch

Turning the two caches on/off *is* the product surface — one model, four capabilities:

![FilmWeaver cache modes](figures/filmweaver_fig3_cache_modes.png)

*No Cache = plain T2V · Temporal only = shot extension · Shot only = new shot with concept injection · Full = multi-shot generation. Source: FilmWeaver, arXiv:2512.11274, Fig. 3.*

> Design lesson: a well-factored memory doesn't just fix consistency — it becomes the API.

---

## B3 · CausalCine: memory inside the KV cache

No separate memory module at all — memory *is* attention state, made retrievable:

![CausalCine overview](figures/causalcine_fig2_overview.png)

*(a) causal multi-shot training layout; (b) per-shot cross-attention routing; (c) Content-Aware Memory Routing: top-k retrieval of historical KV frames via content descriptors, re-anchored with block-relative RoPE. Source: CausalCine, arXiv:2605.12496, Fig. 2.*

- Fully differentiable; supports **re-prompting mid-rollout** without recomputing history ("online director")
- Block-relative RoPE keeps retrieved frames inside the trained position range
- Trade-off: unauditable — you cannot inspect what it remembered; realtime needs 8×H200 at 14B

---

## B4 · Echo-Forcing: bounded memory without any training

Training-free — restructures an existing model's KV state at inference into three memory modules:

![Echo-Forcing overview](figures/echoforcing_fig2_overview.png)

*Hierarchical Temporal Memory (query calibration + drift-gated compression, top-k token retention) · Scene Recall Frames (similarity-based recall pool) · Difference-Aware Memory Decay. Source: Echo-Forcing, arXiv:2605.16003, Fig. 2.*

- Budget: 12 anchor + 3 compressed-history + 3 recent frames; 15.7 FPS on H100
- Transition control tokens: smooth / hard-cut / recall
- Proof that the memory abstraction is *architectural*, not something you must train in

---

## B4 · Echo-Forcing: forgetting is a first-class operation

The most explicit treatment of *decay* in the field — forget fast where the scene changed, slowly where it didn't:

![Echo-Forcing decay](figures/echoforcing_fig4b_memory_decay.png)

*Position-wise adaptive decay-rate heatmaps: changed regions decay fast, stable regions persist — different profiles for smooth transitions vs. hard cuts. Source: Echo-Forcing, arXiv:2605.16003, Fig. 4(b).*

> Every bounded cache implicitly decides what to forget. Echo-Forcing decides it *per position, per transition type*.

---

<!-- _class: lead -->

# Family C · Explicit banks
## Memory you can open and look at

Keyframes or entities in a visible store —
auditable, gateable, and cheap to retrofit.

---

## C1 · StoryMem: a keyframe bank on a frozen model

Retrofit multi-shot onto a frozen single-shot DiT with just a **rank-128 LoRA (+0.7B)**:

![StoryMem overview](figures/storymem_fig2_overview.png)

*Keyframes from past shots → 3D-VAE encoded memory bank, fused with noisy latents under a negative RoPE shift; bank updated by semantic keyframe selection + aesthetic filtering. Source: StoryMem, arXiv:2512.19539, Fig. 2.*

- **Gated writes**: HPSv3 aesthetic filter — a blurry or off-model frame never enters the bank, so drift is stopped at the door
- Data implication: with explicit memory, *clustered single-shot clips* suffice for training — no native multi-shot footage needed

---

## C2 · Memento: train the memory, don't just store into it

The only system that changes the **training objective**. Two disentangled paths + a reconstruction loss:

![Memento overview](figures/memento_fig2_overview.png)

*Left: split self-/cross-attention over recon / memory / target token groups, trained with a reconstruction loss. Right: Dual-Path Disentangled Memory Bank — story-level and shot-level learnable queries update the bank via cross-attention. Source: Memento, arXiv:2606.14667, Fig. 2.*

- Joint loss: generate the next shot **and** rebuild the subject from memory alone — memory that can't reproduce the face is punished
- Long-context subject evidence kept separate from short-context motion cues
- Apache 2.0, weights + training code released (Baidu ERNIE + XMU)

---

## C3 · EntityMem: verify the references before generating

Flip the order: build a **verified visual reference per entity** first, then condition every recurrence on it.

![EntityBench overview](figures/entitybench_fig1_overview.png)

*The surrounding evaluation suite: 3 pillars, 51 metrics — intra-shot quality, per-entity prompt fidelity, cross-shot consistency (DINOv2 + LLM pairwise), with a fidelity gate. Source: EntityBench, arXiv:2605.15199, Fig. 1.*

- Result: intra-face fidelity effect size **Cohen's d = +2.33** (n = 139) — the largest verified consistency gain in the survey
- Same paper delivers the metric warning: DINOv2 similarity stays flat across recurrence gaps; use validated LLM judges (κ = 0.93)

---

## Special case · UnityShots: two slots, one gate, sound included

Audio-video multi-shot with the simplest possible bounded memory — and it works:

![UnityShots architecture](figures/unityshots_fig2_architecture.png)

*Dual-stream memory bank — long-term memory (shots 1…N−2) + short-term memory (shot N−1) — into a video-audio DiT; boundary-conditioned gating (learned for STM, rule-based for LTM) and depth-stratified Strata-RoPE. Source: UnityShots, arXiv:2606.21661, Fig. 2.*

- **LT slot** = identity & place (anchored near shot 1, rarely updated) · **ST slot** = motion & continuity (refreshed each cut)
- O(1) memory; trains on 3–9 shots, benchmarks at 99
- Caveat verified: repo currently ships README only; weights "coming soon"; CC BY-NC

---

## Does the anchor actually work? The decay curves say yes

![UnityShots identity decay](figures/unityshots_fig8_identity_decay.png)

*Identity retention over shot index: baselines decay monotonically; the LTM-anchored model recovers and holds a +0.11 lead by shot 8. Source: UnityShots, arXiv:2606.21661, Fig. 8.*

Cross-reference with EntityBench's finding — identity decays with recurrence distance for **every** method; anchored long-term memory is currently the best-known counterforce.

---

## Head-to-head: every memory design at a glance

| System | Family | Memory substrate | Budget | Throughput / cost | Open? |
|---|---|---|---|---|---|
| LCT | A · none | full attention | O(N²), 9-shot window | — | ✗ closed |
| HoloCine | A · none | sparse summary tokens | O(N²) reduced | 128×H800 trained | weights, **NC only** |
| MultiShotMaster | A · none | RoPE + attention mask | ≤5 shots / 308 frames | — | ✓ Apache 2.0 |
| ShotStream | B · cache | global + local dual cache | 27 latent frames | **16 FPS, 1×H200** | code + weights |
| FilmWeaver | B · cache | Shot Cache + Temporal Cache | top-3 keyframes + 32× window | — | ✗ no code |
| CausalCine | B · cache | KV cache + top-k routing | bounded via retrieval | 16 FPS, 8×H200 | ✗ |
| Echo-Forcing | B · cache | restructured KV, training-free | 12+3+3 frames | 15.7 FPS, H100 | code (CC BY 4.0) |
| StoryMem | C · bank | keyframe bank, HPSv3-gated | bank + LoRA r128 | — | ✓ LoRA weights |
| Memento | C · bank | dual-path trained bank | learned queries | — | ✓ Apache 2.0 |
| EntityMem | C · bank | verified entity references | per-entity refs | — | ✓ code + data |
| UnityShots | special | LT + ST slots, gated | 2 fixed slots (A/V) | — | README only |

---

## Design checklist: choosing a memory for your system

**1. Pick the family first — it fixes your scaling law.**
Quality-first, ≤5 shots → Family A. Long/streaming stories → Family B. Auditability, cheap retrofit, or editable memory → Family C.

**2. Decide what gets *in*.**
Ungated memory inherits every bad frame. Gate writes (aesthetic score), retrieve selectively (CLIP / content descriptors), or verify references up front.

**3. Decide how it *forgets*.**
Fixed slots (UnityShots), sliding compression (FilmWeaver), or position-wise decay (Echo-Forcing). Forgetting is a design surface, not a bug.

**4. Make the memory provably about identity.**
Best verified gains came from training/verification: reconstruction loss (Memento), verified references (EntityMem, d = +2.33) — not from a bigger store.

**5. Measure with LLM judges, not embedding cosine.**
DINOv2 is flat while identity collapses 0.765 → 0.420. κ = 0.93 LLM judges see it.

---

## Sources

All figures reproduced from the original arXiv HTML renderings for research presentation purposes, credited per slide. Full manifest: [`figures/MANIFEST.md`](figures/MANIFEST.md).

- LCT — arXiv:2503.10589 (ICCV 2025) · HoloCine — arXiv:2510.20822 (CVPR 2026 Highlight) · MultiShotMaster — arXiv:2512.03041 (CVPR 2026)
- ShotStream — arXiv:2603.25746 (ECCV 2026) · FilmWeaver — arXiv:2512.11274 (AAAI 2026) · CausalCine — arXiv:2605.12496 · Echo-Forcing — arXiv:2605.16003
- StoryMem — arXiv:2512.19539 · Memento — arXiv:2606.14667 · EntityBench/EntityMem — arXiv:2605.15199 · UnityShots — arXiv:2606.21661

Survey wiki (26 systems, EN/CN): `research_multishot_videogen/wiki/` — comparison tables in `topics/memory-consistency.md`.
