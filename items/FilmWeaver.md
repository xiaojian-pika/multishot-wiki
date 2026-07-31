# FilmWeaver

> FilmWeaver（全称：FilmWeaver: Weaving Consistent Multi-Shot Videos with Cache-Guided Autoregressive Diffusion，缓存引导的自回归扩散多镜头一致视频生成）

## 基本信息

- **name**:
  FilmWeaver（全称：FilmWeaver: Weaving Consistent Multi-Shot Videos with Cache-Guided Autoregressive Diffusion，缓存引导的自回归扩散多镜头一致视频生成）
- **org**:
  快手科技 Kling 团队（Kling Team, Kuaishou Technology）与清华大学（深圳国际研究生院）联合。作者包括罗祥阳、李清宇、刘晓坤、秦文宇、杨淼、王猛、万鹏飞、张迪、盖坤，通讯作者为清华大学黄绍伦（Shao-Lun Huang）。注：outline原note标注「待验证」，本次调研已确认该工作真实存在且已被AAAI-2026正式录用，机构归属为快手Kling+清华
- **release_date**: 2025年12月（arXiv 2512.11274，2025-12-12 提交）；正式发表于2026年AAAI会议论文集
- **venue_type**:
  AAAI-2026 正式录用论文，已收入 Proceedings of the AAAI Conference on Artificial Intelligence, 40(9): 7689–7697。非纯预印本，已过同行评议

## 技术范式

- **paradigm**:
  记忆增强自回归（cache-guided autoregressive diffusion）。采用自回归扩散范式实现任意长度视频生成，并把「一致性」问题显式解耦为镜头间一致性（inter-shot consistency）与镜头内连贯性（intra-shot coherence）两个子问题，分别由两级cache承担。属于2026年主导范式「统一模型+显式记忆/KV上下文的自回归镜头合成」的早期代表之一（时间上早于ShotStream、CausalCine等）
- **architecture_highlights**:
  相对HunyuanVideo基座的关键改动集中在推理/条件化侧的双级缓存机制，而非骨干网络重构：（1）把生成过程改造为分块自回归——固定自回归块大小为6个latent（对应24 FPS下的24帧），逐块滚动生成从而支持任意长度；（2）引入 Shot Cache（镜头缓存）——存储此前各镜头的关键帧，用CLIP相似度对当前prompt做检索，取Top-K（K=3）关键帧作为跨镜头身份条件；（3）引入 Temporal Cache（时序缓存）——滑动窗口保存当前镜头紧邻过去的条件帧，并做分层压缩，最近帧不压缩、较早帧最高压缩至32倍；（4）以「缓存模式切换」代替显式边界token来表达镜头切换。上述设计把注意力复杂度从全序列的 O(n²) 降到约42%（21-latent生成设定下），并使显存占用保持恒定

## 记忆与一致性机制

- **memory_mechanism**:
  双缓存（dual-level cache）显式记忆，是fields定义中「双缓存」这一类的典型代表。两级分工明确：Shot Cache 负责跨镜头的角色与场景身份，其内容是历史镜头的关键帧，通过CLIP文本-图像相似度按当前prompt检索Top-3，属于「检索式关键帧记忆」；Temporal Cache 负责镜头内的运动连续性，是一个带分层压缩的滑动窗口，保存当前镜头最近的条件帧。这种「长期身份走检索、短期运动走滑窗」的分离思路，与后来的Memento双查询记忆、ShotStream global+local双缓存属于同一设计谱系，FilmWeaver在时间上更早
- **memory_budget**:
  有界固定预算。Shot Cache 每次只检索固定的Top-K=3个关键帧参与条件化，Temporal Cache 是定长滑动窗口且对较早帧施加最高32倍的分层压缩，因此上下文长度不随镜头数无限增长。论文明确宣称「constant and modest VRAM footprint（恒定且适度的显存占用）」，且在21-latent生成设定下计算量约为全序列注意力方案的42%。这意味着显存/算力随镜头数增长的曲线是平的，代价是历史信息被有损压缩
- **character_consistency**:
  跨镜头角色一致性的核心手段是 Shot Cache 的关键帧检索式条件化：每生成一个新镜头，先用当前镜头的文本prompt与历史各镜头关键帧计算CLIP相似度，取相似度最高的3个关键帧注入注意力作为视觉条件，从而让新镜头「看着」角色此前的样貌来画。这是一种内容自适应的选择性回看，而不是无差别地把全部历史都塞进上下文，也不同于依赖外部人脸ID编码器的方案。此外框架支持多概念注入（multi-concept injection）这一下游任务，即可以主动指定多个主体概念参与生成。定量上，角色一致性达到74.61%，优于最佳基线的73.34%；角色对齐（Character Alignment）23.07 对最佳基线22.16
- **scene_style_consistency**:
  场景/背景一致性与角色一致性共用同一条通路——Shot Cache 检索到的历史关键帧同时承载了背景与主体信息，论文明确表述该缓存用于「maintain character and scene identity（维持角色与场景身份）」。风格连贯性主要由HunyuanVideo基座与统一的group caption（组级标注，见training_data）保证。定量上整体一致性（Overall Consistency）75.12%，优于最佳基线的72.47%

## 多镜头核心能力

- **shot_boundary_mechanism**:
  不使用可学习的boundary token，而是通过显式的缓存模式切换（cache mode switching）来表达镜头边界，共四种模式：No Cache（无缓存，用于全新开场）→ Temporal Only（仅时序缓存，用于镜头内延续）→ Shot Only（仅镜头缓存，用于切到新镜头但保持主体/场景身份）→ Full Cache（全缓存）。镜头切换时切断Temporal Cache（丢弃当前镜头的运动历史，从而产生视觉上的硬切）同时保留/激活Shot Cache（从而保持身份），镜头内延续时则反之。这种「用cache读写规则的开关来定义边界」的做法，与ShotAdapter的transition token、HoloCine的[shot cut]标记属于不同技术路线，好处是边界位置与镜头时长可由用户在推理时自由指定而无需模型学习
- **per_shot_control**:
  逐镜头prompt。用户为每个镜头提供独立文本描述，并可在生成过程中进行多轮交互（论文强调「flexible, multi-round user interaction」），逐步续接镜头。镜头时长与镜头数量由用户通过控制自回归块数与缓存模式切换时机来管理，这正是outline note中「镜头时长/数量管理」的所指。不支持结构化脚本表单输入
- **audio_video_joint**: 否。纯视觉生成，不联合生成对白/音乐/音效，也不涉及跨镜头音频连续性处理

## 叙事规划

- **script_decomposition**: 不支持故事级输入与自动分镜分解。框架接受的是已经拆好的逐镜头prompt序列，不含LLM规划器。若需从故事级文本出发，需要在上游自行串接分镜规划模块。评测所用的20个叙事场景是作者手工构造的
- **narrative_semantics_preservation**:
  未做。评测指标全部是视觉一致性与文本对齐层面（角色一致性、整体一致性、Inception Score、角色对齐），没有针对转场语义可读性、因果关系、情绪递进、动作后果的评估或优化。这是该工作相对KathaTrace类叙事语义评测路线的明显空白

## 评测

- **eval_benchmark_used**:
  自建评测集，非公开基准：20个叙事场景、每场景5个镜头。指标包括角色一致性（Character Consistency）、整体一致性（Overall Consistency）、Inception Score、角色对齐（Character Alignment）。对比基线为 VideoStudio、StoryDiffusion、IC-LoRA。未使用 VBench、EntityBench、CineBench、MovieBench、MuSS 等公开基准，这是其评测可比性的主要弱点
- **key_results**:
  在自建的20场景×5镜头评测集上全面优于三个基线（VideoStudio / StoryDiffusion / IC-LoRA）：角色一致性 74.61% 对最佳基线 73.34%；整体一致性 75.12% 对最佳基线 72.47%；Inception Score 8.57 对 8.30；角色对齐 23.07 对 22.16。效率方面，21-latent生成设定下计算复杂度由全序列注意力的 O(n²) 降至约42%，显存占用恒定。整体看提升幅度偏小（一致性指标领先1~3个百分点），主要贡献在于用恒定成本换取任意长度能力，而非一致性的量级突破

## 落地信息

- **limitations**:
  论文自述与可推断的局限：（1）训练依赖高质量多镜头数据集，而此类数据本身稀缺，构建成本高，这是方法落地的主要门槛；（2）Shot Cache 的效果强依赖关键帧检索质量——CLIP文本-图像相似度检索一旦选错关键帧（例如prompt描述抽象、或多个历史镜头视觉相近），跨镜头一致性即失效，且Top-K=3的固定预算在历史镜头数量多时容易漏检真正相关的帧；（3）自回归块大小固定为6个latent（24 FPS下24帧），缺乏灵活性，镜头时长只能是该粒度的整数倍；（4）Temporal Cache 对较早帧做最高32倍压缩，属有损压缩，长镜头内的细节可能丢失；（5）评测规模有限（仅20场景×5镜头、未用公开基准），5镜头以上的外推质量无验证；（6）无相机控制、无音频、无故事级输入、无叙事语义评估

## ⚠️ 未确定字段

- links
- base_model_and_license
- recurrence_distance_robustness
- camera_control_granularity
- max_shots_duration
- streaming_interactive
- training_data
- inference_cost
- product_status
- reference_conditioning_modalities

---
*来源: [`results/FilmWeaver.json`](../../results/FilmWeaver.json)*