# KathaTrace

> KathaTrace（全称：KathaTrace: Diagnosing Semantic Trajectory Collapse in Generated Visual Narratives）；配套基准数据集 KathaBench-25K，配套修复方法 Semantic Compass

## 基本信息

- **name**:
  KathaTrace（全称：KathaTrace: Diagnosing Semantic Trajectory Collapse in Generated Visual Narratives）；配套基准数据集 KathaBench-25K，配套修复方法 Semantic Compass
- **org**:
  Ramaiah Institute of Technology（印度班加罗尔）+ The Ohio State University（美国俄亥俄州立大学）。作者：Jamuna S. Murthy（Ramaiah Institute of Technology）、Amin Karimi Monsefi、Rajiv Ramnath（均为 Ohio State University）
- **release_date**: 2026年7月1日（arXiv v1 提交）

## 技术范式

- **paradigm**:
  评测协议 / 基准数据集，非生成方法。定位为 generator-agnostic（与生成器无关）的『图像可恢复性协议』（image-only recoverability protocol）：不看生成器内部结构，只用生成出的图像序列反推源故事的转场语义是否还能被恢复。此外配套提出 Semantic Compass，属于推理期的『重排序 + 桥接场景修复』（post-generation reranking + bridge-scene repair）后处理方案，用以证明诊断信号是可行动的（actionable）。重要范围说明：KathaTrace 评测的是**图像序列/故事板（storyboard、漫画、影视前期视觉预演）**，而非视频镜头序列——它没有时间维度上的视频生成，属于 story visualization 而非 multi-shot video generation，但其 STG 指标思想可直接迁移到多镜头视频的转场评测
- **base_model_and_license**:
  本身不含生成基座模型。评测端使用 VLM 裁判集成：Gemini 2.5 Flash + Qwen2.5-VL-7B/3B + SmolVLM2-2.2B/500M；被评测的生成器包括 StoryDiffusion、StoryGPT-V、DreamStory、Story-Iter、ViSTA、LogiStory、GPT-4o + GPT-image-1，以及作者自建的 Gemma-ST + FLUX 流水线。数据集按 CC BY 4.0 发布；语料本身选用无版权风险的古典叙事文本（rights-compatible classical narratives），这是其规避版权问题的关键设计
- **architecture_highlights**:
  核心方法学包含四个组件：（1）**三证据条件对照设计**——对同一个转场分别在 text-only（只给源文本）、image-only（只给生成图像）、text+image 三种证据条件下提问，用条件间的落差分离出『视觉化过程中丢失了多少语义』，这是整个协议的基石；（2）**STG 指标**——Semantic Trajectory Gap 定义为 STG = R_text − R_image，其中 R_text 为源故事的文本可恢复性、R_image 为生成图像的可恢复性；STG 低表示语义保持好，STG 高表示发生『语义轨迹坍缩』；并按维度分解为 STG_k = R_text^k − R_image^k；（3）**歧义过滤（ambiguity filtering）+ 对比变体（contrastive variants）**——先剔除源文本本身就无法确定答案的转场（避免把数据噪声算成生成器失败），再用 10,000 条对比语义变体验证 QA 不能靠常识猜中；（4）**Semantic Compass 修复环**——用诊断分数做故事板重排序，目标函数为 X̂* = argmax[λ_r·R_image^val(X̂) + λ_t·C_trans(X̂,τ) − λ_p·P_copy(X̂)]，其中 R_image 为可恢复性、C_trans 为转场契合度、P_copy 为抄袭/复制惩罚项；再辅以『转场感知的桥接场景插入』（transition-aware bridge-scene insertion）

## 记忆与一致性机制

- **memory_mechanism**:
  不适用（本工作为评测基准，非生成模型，不含记忆模块）。但从评测视角看，KathaTrace 恰恰是在测量『生成系统是否把跨场景的语义链条保留下来』——这正是记忆机制想解决的问题的下游可观测量。与 EntityBench 关注跨镜头**实体身份**是否记住不同，KathaTrace 关注跨场景**事件因果/情绪/后果**是否记住，二者构成互补的两条评测轴：前者查『人还是不是同一个人』，后者查『这一幕为什么会接着上一幕发生』。对短剧等叙事场景而言，后者是更贴近观众理解的失败模式
- **scene_style_consistency**:
  本工作提出的核心反命题：视觉一致性 ≠ 语义可恢复性。论文反复强调『visual coherence does not guarantee that source-story transition meaning remains recoverable』——StoryDiffusion 这类以风格/场景一致性见长的方法，恰恰是 STG 最差的（34.8），说明一味优化视觉与风格连贯反而可能把叙事推进所需的视觉差异抹平，让每一格看起来都像同一张图。这一发现对多镜头视频生成有直接警示：单纯堆高 DINO/CLIP 一致性分数可能与叙事可读性负相关
- **recurrence_distance_robustness**:
  评测的是相邻场景对（adjacent transitions），主评测跨度为 1 个转场，因此不直接测量长间隔复现。但论文用『长程转场（long-range transitions）』做了分层分析并明确指出这是失败重灾区：按叙事类型切分，动作驱动型故事 STG=18.4、歧义率 3%（最好），而象征/隐喻型故事 STG=35.2、歧义率 22%（最差）；作者在局限性中把『symbolic, ironic, and long-range transition recovery』并列为未解决问题，原因是这类语义『间接、对比性强，或依赖跨多个场景分隔的事件』。可读作：语义链条跨越的场景数越多，恢复率衰减越剧烈——与 EntityBench 报告的实体一致性随复现距离急剧衰减是同一现象的语义侧镜像

## 多镜头核心能力

- **shot_boundary_mechanism**:
  不适用于生成侧（无镜头边界生成机制）。评测侧的『边界』定义为故事板中相邻两格图像之间的**转场（transition）**：每个故事固定分解为 5 个结构化场景，产生 4 个相邻转场，全库 5,000 故事 × 4 = 20,000 个转场。每个转场在源侧存储六元组 (a_t, c_t, i_t, e_t, o_t, m_t)，分别对应可见动作（visible action）、因果（causality）、意图（intention）、情绪变化（emotional shift）、后果（consequence）、道德/寓意目标（moral target）。诊断可按转场类型定位失败（localize failures by transition type），即能指出是哪一类转场语义在视觉化时被丢掉——这是相比整体分数更有工程价值的输出。修复侧的机制是『桥接场景插入』：在语义断裂的转场处插入一格过渡画面；论文明确指出**非语义的额外帧只带来微小收益，只有转场感知的定向插入才能显著降低 STG**
- **per_shot_control**:
  结构化脚本输入：每个故事被规范化分解为 5 个结构化场景（structured scenes），每个场景带有场景描述，相邻场景间带转场标注。这一『故事 → 定长结构化场景序列』的规范化正是数据集可比性的来源。生成端各被测方法按自身接口消费这些场景描述（逐场景 prompt）
- **camera_control_granularity**: 无。本工作为静态图像故事板生成的评测，完全不涉及相机运动、景别或轨迹控制
- **max_shots_duration**:
  每个故事固定 5 个场景 / 4 个转场，无时长概念（静态图像序列）。数据规模上限：25,000 个场景、20,000 个转场。数据划分为训练 3,500 故事 / 验证 750 / 公开测试 500 / 隐藏测试 250（保留隐藏测试集用于防过拟合的排行榜评测）
- **streaming_interactive**: 离线批量评测。全量生成故事板后再做 QA 式诊断；Semantic Compass 的重排序与桥接修复亦为生成后的离线后处理，不存在流式或交互式追加输入的模式
- **audio_video_joint**: 无。纯文本 + 静态图像模态，不涉及音频，也不涉及视频

## 叙事规划

- **script_decomposition**:
  支持完整的故事级输入，这是其相对多数视频基准的显著优势：输入是完整的古典叙事文本（整篇寓言/故事），由管线自动分解为 5 个结构化场景 + 4 个转场，并为每个转场抽取六元组源侧语义字段（动作/因果/意图/情绪/后果/寓意）。可恢复性问题（recoverability questions）与其标准答案、可接受答案集（accepted-answer sets）一并生成。分解结果经人工校验，校验项覆盖源场景忠实度、场景顺序、转场有效性、QA 可答性、可接受答案覆盖度、歧义标记、寓意目标一致性与对比变体有效性，人工一致性 Fleiss κ = 0.845
- **narrative_semantics_preservation**:
  这正是本工作的全部核心贡献，也是其在整个多镜头调研谱系中的独特位置。六个评分维度 K_QA = {action, causal, emotional, consequence, temporal, moral}：动作可见性、因果恢复、情绪状态变化、结果/后果恢复、事件时序恢复、寓意语义目标。相比只做视觉一致性的既有基准，KathaTrace 是首个把『转场的因果、情绪、后果是否还能被读出来』量化为单一可比指标（STG）的工作，并进一步证明该指标可行动——用它做重排序与桥接修复能真实降低 STG。对多镜头视频生成的启示：应当把 STG 类指标与 DINO/CLIP 一致性指标并列上报，因为二者可能给出相反的排序

## 评测

- **eval_benchmark_used**:
  自建基准 KathaBench-25K，未使用既有的 VBench / MovieBench / EntityBench 等。核心指标：R_text（文本可恢复性）、R_image（图像可恢复性）、**STG = R_text − R_image**（主指标）、六维度分解 STG_k、moral-target recoverability（寓意目标恢复率）、ambiguity rate（歧义率，用于按叙事难度分层而非藏进总分）、actionability（诊断可行动性）、以及人工 5 分制主观评分。**裁判可靠性**：VLM 裁判集成（Gemini 2.5 Flash + Qwen2.5-VL-7B/3B + SmolVLM2-2.2B/500M）在 400 故事的 human-gold 子集上，与人工一致率 77.1%、Spearman ρ = 0.74、期望校准误差 ECE = 0.081、Cohen's κ = 0.77；数据标注端人工一致性 Fleiss κ = 0.845。裁判校准做得比多数同类基准扎实
- **key_results**:
  **主结论：所有受测生成器都存在显著的语义轨迹坍缩，平均 STG 达 23.5±1.3，且视觉一致性最好的方法未必语义最好。** 各方法（图像可恢复性 / STG / 寓意目标恢复率 / 人工评分）：StoryDiffusion 39.8 / **34.8**（最差）/ 28.4 / 3.21；StoryGPT-V 44.6 / 32.3 / 33.7 / 3.46；ViSTA 43.7 / 32.2 / 32.4 / 3.44；Story-Iter 46.1 / 29.7 / 35.8 / 3.51；DreamStory 47.2 / 29.2 / 36.9 / 3.58；LogiStory 49.4 / 28.4 / 39.8 / 3.64；GPT-4o + GPT-image-1 52.4 / 25.2 / 41.7 / 3.73（闭源商业组合领先所有专用方法）；**Gemma-ST + Semantic Compass 55.8 / 21.4 / 39.1 / 3.91（最佳）**。所有可控方法的 STG 密集聚集在 28.4–34.8 区间，说明这是范式级共性缺陷而非个别实现问题。**修复有效性**：Gemma-ST + FLUX 基线 STG=35.2，仅改进规划即降至 24.0（−11.2 点）；叠加 Semantic Compass 后在留出集上从 28.4 进一步降至 21.4±1.3。**人类上界**：人工生成故事板 STG^human = 15.8±2.7，说明即便最好的自动方法距人类仍有约 5.6 点差距。**难度分层**：动作驱动型 STG=18.4/歧义率 3%，象征隐喻型 STG=35.2/歧义率 22%

## 落地信息

- **limitations**:
  作者明确承认：（1）**象征、反讽与长程转场恢复仍是未解难题**——这类语义『间接、对比性强，或依赖跨多个场景分隔的事件』，象征型故事 STG 高达 35.2、歧义率 22%；作者的处理方式是用歧义率把难点显式圈出来而非藏进总分，这本身是方法论上的诚实做法但也意味着能力边界。可进一步推断的局限：（2）**域限于静态图像故事板，非视频**——无时间连续性、无运动、无镜头语言，直接迁移到多镜头视频评测需重新设计 R_image 的采样方式（关键帧抽取策略未定义）；（3）**语料限于古典寓言/民间故事**（故事海、伊索、五卷书）——这类叙事结构规整、寓意明确，与现代短剧/影视的多线索、留白式叙事分布差异大，泛化性存疑；（4）**每故事固定 5 场景**的规范化虽保证可比性，但与真实故事板长度分布不符；（5）**VLM 裁判引入偏差**——虽有 κ=0.77 的校准，但裁判集成中含 Gemini 2.5 Flash，评测 GPT-4o+GPT-image-1 等闭源生成器时存在跨模型偏好的潜在污染，论文未做该项消融；（6）STG 是差值指标，R_text 本身的天花板会影响其解释性

## 其他信息

- **uncertain_notes**: venue_type: 截至 2026-07-30 仅见 arXiv 预印本，未查到会议/期刊录用状态
  links: 论文正文未给出 GitHub / HuggingFace 直链，仅有项目主页 jamunasmurthy.github.io/kathatrace/，数据代码实际上线状态未验证
  memory_budget: 附录 G.8 提及评测成本但未抓取到具体数字
  character_consistency: 本基准不直接评测角色外观一致性，无对应数值
  inference_cost: 论文未公开具体 API 费用 / GPU 小时
  product_status: 数据集与排行榜是否已实际开放未确认
  training_data: 数据集下载渠道与实际可用性未确认（仅有 CC BY 4.0 声明与项目主页）
  reference_conditioning_modalities: 该字段在本工作中不适用，仅有评测侧的三种证据条件可类比

## ⚠️ 未确定字段

- venue_type
- links
- memory_budget
- character_consistency
- inference_cost
- product_status
- training_data
- reference_conditioning_modalities

---
*来源: [`results/KathaTrace.json`](../../results/KathaTrace.json)*