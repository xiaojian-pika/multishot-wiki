# Echo-Forcing

> Echo-Forcing (full title: Echo-Forcing: A Scene Memory Framework for Interactive Long Video Generation)

## Basic Information

- **name**:
  Echo-Forcing (full title: Echo-Forcing: A Scene Memory Framework for Interactive Long Video Generation)
- **org**:
  Institute of Computing Technology, Chinese Academy of Sciences — State Key Laboratory of AI Safety (lead, Beijing); collaborating institutions include ETH Zürich, China University of Mining and Technology, City College of New York, and Xiamen Institute of Data Intelligence. First author Mingqiang Wu; corresponding/senior authors include Chuanguang Yang, Yongjun Xu, Libo Huang, Zhulin An, among others
- **release_date**: May 2026 (arXiv 2605.16003, submitted 2026-05-15)
- **venue_type**: arXiv preprint (cs.CV). As of July 2026, no formal conference/journal acceptance found; a preprint that has not yet passed peer review
- **links**:
  Paper: https://arxiv.org/abs/2605.16003 ; PDF: https://arxiv.org/pdf/2605.16003 ; Code: https://github.com/mingqiangWu/Echo-Forcing ; HuggingFace paper page: https://huggingface.co/papers/2605.16003 . No standalone project page found

## Technical Paradigm

- **paradigm**:
  Memory-augmented autoregression + a training-free inference-time optimization layer, with streaming-interactive properties as well. It is not a standalone generative model but a KV-cache management strategy mounted on top of existing chunk-wise autoregressive video diffusion models — an inference-side memory-augmentation route within the "hybrid" category
- **base_model_and_license**:
  Contains no trainable parameters itself and releases no model weights. Experiments mount it on two classes of backbones: (1) chunk-wise Self-Forcing — as an unfine-tuned training-free baseline; (2) LongLive — as an already fine-tuned baseline; both are causal autoregressive video diffusion models distilled from the Wan2.1 line. The code is open-sourced on GitHub; the arXiv page is marked CC BY 4.0 (relatively permissive; commercial use allowed with attribution). Practical usability is subject to the licenses of the underlying backbone models
- **architecture_highlights**:
  It changes no network weights or structure of the backbone and only reorganizes how historical KV states are arranged, centered on three mechanisms: (1) Hierarchical Temporal Memory — the historical KV that a single cache policy used to handle uniformly is explicitly decoupled, in relative-RoPE coordinates, into three functionally distinct slot types: stable anchors (carrying long-term identity/scene priors), compressed history (carrying mid-term context), and a recent window (carrying short-term motion continuity); (2) Scene Recall Frames — historical scenes are compressed into spatially structured KV representations (rather than simply discarded or uniformly downsampled), so scenes from tens of seconds earlier can still be recalled; (3) Difference-aware Memory Decay — conflicting tokens are adaptively forgotten according to the semantic difference between new and old scenes, preventing stale backgrounds from contaminating new scenes and speeding up response to new prompts. The authors' diagnosis of the problem: the bottleneck of existing training-free long-video methods is the "functional entanglement of historical KV states" — stable anchors and recent dynamics are handled by the same cache policy, so stale-background contamination, delayed response to new prompts, and long-range memory loss all occur simultaneously

## Memory and Consistency Mechanisms

- **memory_mechanism**:
  Training-free KV restructuring — the representative of the "no training, pure inference-time cache surgery" branch of the 2026 memory school. Concretely: the historical KV cache accumulated during autoregressive generation is split by function into a three-level hierarchy, each level assigned positional coordinates under relative RoPE; scene-level history is not discarded but compressed into spatially structured KV representations stored in recall slots; meanwhile, the semantic difference between new and old scenes serves as the signal for adaptive forgetting. Compared with methods that must train a memory retriever (e.g., CausalCine's content-aware retrieval, Memento's dual-query memory), it requires no gradient updates at all and can be directly stacked onto any chunk-wise autoregressive video diffusion model; compared with plain sliding-window/anchor-frame methods, it adds the two extra dimensions of "recallability" and "decayability"
- **memory_budget**:
  Bounded fixed budget — one of the work's core selling points. Default configuration: 12 rolling anchor frames + 3 compressed history frames + 3 recent-window frames, with a local attention window span of 21 frames. Because slot counts are fixed and history is compressed into fixed-length representations rather than an ever-growing KV sequence, memory footprint and per-step compute stay essentially constant as generation length/shot count grows (O(1) rather than O(n)) — precisely why it can still sustain 15.71 FPS at 120-second generation
- **scene_style_consistency**:
  Scene/background consistency is maintained jointly by the anchor level and the compressed-history level of the hierarchical memory; style coherence comes from the backbone model itself rather than extra constraints. The key differentiating design is Difference-aware Memory Decay: when the scene described by a new prompt differs greatly from the old scene in the cache, conflicting tokens are adaptively forgotten in proportion to the difference — directly targeting the "outdated background contamination" failure mode. On VBench-Long, both background consistency and subject consistency are evaluation dimensions; in the 120-second setting, imaging quality improves from 70.48 to 72.83 and motion smoothness reaches the best score of 99.05

## Core Multi-Shot Capabilities

- **shot_boundary_mechanism**:
  Shot/scene switching is realized by two coexisting mechanisms — explicit control tokens and automatic routing — a "user-annotatable transition-control token + cache-policy switching" paradigm: (1) explicit control tokens — the user annotates transition type and duration in the prompt: smooth transition written as [10s], hard cut as [10s#], scene recall as [10s@]; (2) automatic scene-switch and routing — similarity between adjacent prompts is computed from text-encoder features, and exceeding a configurable threshold automatically triggers a scene-switch decision and the corresponding cache-policy switch. Both essentially change the read/write rules of the three memory levels at boundaries (e.g., heavily decaying old-scene tokens at a hard cut, activating the relevant scene recall frames on recall), rather than inserting transition latents or introducing new learnable tokens (since the whole method is training-free)
- **per_shot_control**:
  Per-shot prompts with explicit duration annotation. The user drives generation with a sequence of "prompt + [duration and transition-type marker]" and can append the next segment at any time during generation. Compared with training-free long-video methods that accept only a single global prompt (exactly the limitation of prior work the authors criticize), Echo-Forcing treats prompt switching itself as a first-class design citizen. Structured scripts / JSON shot tables are not supported as input
- **streaming_interactive**:
  Fully interactive mode — the work's flagship scenario. It supports dynamically switching/appending prompts while generation is running, with no recomputation of history (history has been consolidated into the fixed-length KV memory structure). The paper explicitly lists "prompt switching, old-scene forgetting, and historical-scene recall in interactive settings" as three needs that existing training-free methods handle poorly and that this work specifically targets, and builds separate evaluation subsets for the three interaction modes (smooth transition, hard cut, long-range scene recall)
- **audio_video_joint**: No. Purely visual generation, producing no dialogue, music, or sound effects, and not involving cross-shot audio continuity. This places it in a different lane from the multi-shot audio-video joint generation category emerging in 2026 (e.g., UnityShots)

## Narrative Planning

- **script_decomposition**: No story-level input, and no automatic story-to-storyboard decomposition. The user must supply the per-segment prompt sequence themselves and manually annotate transition types and durations; the method itself contains no LLM planner or storyboard-generation module. To accept story-level input, an additional planning module would have to be chained upstream
- **narrative_semantics_preservation**:
  Partially addressed but insufficient. The authors do single out transition quality for evaluation — building separate evaluation subsets for the three interaction modes of smooth transition, hard cut, and scene recall, with text consistency as the core metric measuring whether new semantics are correctly reflected after a transition. This goes beyond "pure visual consistency" and touches the semantic legibility of transitions. But the evaluation stops at "whether the post-transition frames match the new prompt description," without assessing causal relations, emotional progression, or action consequences the way KathaTrace's STG does

## Evaluation

- **eval_benchmark_used**:
  The main benchmark is VBench-Long, with evaluation dimensions covering aesthetic quality, background consistency, imaging quality, subject consistency, motion smoothness, temporal flickering, and dynamic degree. Additionally, self-built interactive evaluation subsets measure text consistency under the three modes of smooth transition, hard cut, and scene recall. Multi-shot-specific benchmarks such as EntityBench / CineBench / MovieBench / MuSS were not used
- **key_results**:
  Long-video generation: best aesthetic quality, imaging quality, and temporal flickering in both the 60-second and 120-second settings while maintaining a competitive 15.71 FPS throughput. In the 60-second setting: aesthetic quality 61.69, imaging quality 72.09, temporal flickering 98.28; in the 120-second setting, imaging quality rises from 70.48 to 72.83 and motion smoothness reaches the best score of 99.05. Interactive generation: the clearest gain is in text consistency — scene recall improves from 29.47 to 32.58 with no fine-tuning whatsoever; stacked as a plugin on the already fine-tuned LongLive (LongLive+Ours), smooth transition, hard cut, and scene recall gain a further 2.39, 3.68, and 4.02 points respectively. The overall conclusion: as a training-free plugin, it simultaneously improves both an unfine-tuned baseline (Self-Forcing) and a fine-tuned baseline (LongLive) on the two axes of long duration and interactivity

## Deployment Information

- **product_status**:
  Purely academic open-source code; https://github.com/mingqiangWu/Echo-Forcing is available, with paper and code released under CC BY 4.0. No model weights are released (none are needed); no productized form, no API, no online demo. Using it requires preparing a backbone model such as Self-Forcing or LongLive yourself

## ⚠️ Uncertain fields

- character_consistency
- recurrence_distance_robustness
- camera_control_granularity
- max_shots_duration
- training_data
- inference_cost
- limitations
- reference_conditioning_modalities

---
*Source: [`results/Echo_Forcing.json`](../../../results/Echo_Forcing.json)*
