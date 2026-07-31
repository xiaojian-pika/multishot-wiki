# Memento

> Memento（全称：Memento: Reconstruct to Remember for Consistent Long Video Generation）

## 基本信息

- **name**: Memento（全称：Memento: Reconstruct to Remember for Consistent Long Video Generation）
- **org**:
  百度文心（Baidu ERNIE Team）+ 厦门大学（Xiamen University）。作者：Xuan Wei（厦门大学，百度实习期间完成）、Longbin Ji、Guan Wang、Xiangrui Liu、Zhenyu Zhang、Shuohuan Wang、Yu Sun（百度文心团队）、Qingqi Hong（厦门大学，通讯作者）
- **release_date**: 2026年6月12日（arXiv v1 提交）；代码、训练脚本与模型权重已随官方仓库开源
- **links**:
  论文：https://arxiv.org/abs/2606.14667 ；HTML 全文：https://arxiv.org/html/2606.14667v1 ；官方代码：https://github.com/ernie-research/Memento ；项目页（含演示视频）：https://ernie-research.github.io/Memento/ ；权重：HuggingFace model hub（ERNIE Research 组织）；HuggingFace 论文页：https://huggingface.co/papers/2606.14667

## 技术范式

- **paradigm**:
  记忆增强的自回归镜头级生成，核心创新在训练目标而非架构。论文的方法论主张是把主体保持重新表述为『显式的身份接地（identity grounding）问题』——判据是：一个真正保存了主体的记忆库，应当能够仅凭记忆本身重建出该主体。据此把『下一镜头生成』与『基于记忆的主体重建』联合优化，用重建任务反向监督记忆库的信息质量。这是与 ShotStream（架构侧双缓存）、CausalCine（架构侧 KV 检索）、StoryMem（架构侧关键帧注入）最本质的分野：Memento 在同样的检索式记忆之上，额外加了一个可验证记忆有效性的辅助训练目标
- **base_model_and_license**:
  基座为 Wan2.2（14B），采用双 DiT 结构（low-noise 与 high-noise 两个模型，噪声边界 t=0.9）。改动方式为 LoRA + KeyframeQuery 权重，基座主体冻结。开源许可证 Apache 2.0，模型权重、推理代码与训练代码均已发布于 GitHub（ernie-research/Memento）与 HuggingFace。论文本身采用 CC BY 4.0 许可。训练数据（2033 条视频序列 / 2 万片段）未公开
- **architecture_highlights**:
  三处关键设计。（1）双查询记忆检索（dual-query）：两组可学习 query 并行独立工作——story query 以全局叙事 caption 为条件，负责从记忆库中检索身份相关的主体证据（长上下文）；shot query 以当前镜头 caption 为条件，负责挑选用于连贯衔接的短上下文关键帧。两条打分路径各自 top-K 选取，从而在机制上把『我要记住这个人长什么样』与『我要接上刚才发生了什么』彻底解耦——这正是 StoryMem 纯视觉单一记忆在多角色场景下检索出错的根因所在。（2）主体重建分支（Text-and-Memory-to-Image）：训练时强制模型仅用记忆库 + 全局故事 caption 重建目标主体外观，不给任何直接视觉输入；该任务与下一镜头生成联合优化，使记忆库被显式约束为『足以还原身份』的表征，而非仅仅是压缩过的视觉上下文。（3）记忆库构建：固定长度，由上一轮记忆库与最近一个镜头的 VAE 编码特征拼接形成候选集，再由双查询打分 top-K 选出新的记忆库。（4）生成模式切换：场景内用帧到帧条件（frame-to-frame conditioning）保持连续，跨场景转换则依赖文本 prompt 与更新后的记忆，场景变化显式触发模式切换

## 记忆与一致性机制

- **memory_mechanism**:
  双查询（dual-query）检索式记忆库 + 重建自监督，是 2026 年记忆路线中『用辅助任务验证记忆质量』的代表。记忆载体为 VAE 编码的视觉特征（介于 StoryMem 的显式关键帧图像与 CausalCine 的 KV 张量之间）。检索机制的关键是两条独立通路：story query（条件于全局叙事 caption）取长程身份证据，shot query（条件于当前镜头 caption）取短程衔接线索，二者分别打分后合并 top-K 构成新记忆库。区别于同类方法的核心增量在于记忆的『可验证性』——通过 Text-and-Memory-to-Image 重建任务，强制记忆库必须携带足以还原主体外观的信息，否则重建损失无法下降；这把记忆从『被动缓存』变成了『主动接地的身份表征』。文本侧配套设计同样重要：captioning 管线强制使用固定的、无代词的主体命名，使同一角色在全局 caption 与各镜头 caption 中拥有一致的文本锚点，从而让 story query 能可靠地按名索引——这正好补上了 StoryMem『纯视觉记忆无文本元数据』的缺口
- **memory_budget**:
  有界，固定长度记忆库。每轮更新时把上一轮记忆库与最近镜头的 VAE 特征拼接为候选集，再由双查询路径 top-K 选取，总容量恒定不变。因此显存与单步算力不随镜头数或故事长度增长（O(1)），这是其能演示 5 分钟级生成的前提。相较 StoryMem 的『memory sink 3 帧 + 每镜头 3 帧 + 10 镜头滑窗』的启发式规则，Memento 的记忆内容由学习到的 query 决定而非固定规则筛选，理论上对『哪些帧值得记住』的判断更自适应；代价是记忆条目不再是可人工检视的关键帧图像
- **character_consistency**:
  该工作的唯一核心目标，四条机制协同：（1）双查询中的 story query 专门负责按全局叙事检索身份相关证据，与短程衔接线索解耦，避免最近帧淹没远期身份信息；（2）主体重建监督（Text-and-Memory-to-Image）——训练时要求仅凭记忆 + 故事 caption 还原主体外观，把身份保持转为可优化的显式目标，这是相对所有同类方法的方法论增量；（3）captioning 管线强制固定、无代词的主体命名，在全局与镜头级 caption 中保持一致的角色文本锚点，使文本条件的检索可按名精确定位（直接针对 StoryMem 的多角色歧义缺陷）；（4）跨场景时依赖更新后的记忆而非视觉延续。定量上相对 StoryMem：镜头间一致性 0.7338 vs 0.6606、镜头内 0.8578 vs 0.8448、场景间 0.7268 vs 0.6732；用户研究在跨镜头一致性维度取得 57.3% 胜率。不依赖参考图注入或身份 LoRA
- **scene_style_consistency**:
  由同一记忆库与文本条件承担，未单设机制。评测设有独立的背景一致性（background consistency）与场景间一致性（inter-scene consistency）指标，后者达 0.7268（StoryMem 0.6732），是三项一致性指标中提升幅度最大的一项——说明双查询记忆对『跨场景后再回到旧场景』的保持有实质收益。场景切换由文本 prompt 与生成模式切换显式控制，而非让模型自行判断

## 多镜头核心能力

- **shot_boundary_mechanism**:
  镜头级自回归生成，边界由生成流程天然划定（每个镜头一次独立采样），不需在单条序列内标记切点，因此无 boundary token、无 RoPE 相位跳变、无转场 latent（区别于 MultiShotMaster/ShotStream 的位置编码路线）。真正的机制在于两级区分：场景内（within-scene）使用帧到帧条件保持视觉连续；跨场景（across-scene）转换则切断视觉延续，改由文本 prompt 与更新后的记忆驱动——场景变化会显式触发生成模式切换。开源实现中由故事 JSON 脚本里的 camera cut 指示符声明切点
- **per_shot_control**:
  结构化 JSON 故事脚本，逐镜头独立 prompt。脚本定义多场景叙事，含逐镜头描述、用于身份一致性的角色外观说明（character appearance specifications）、以及 camera cut 指示符。文本层级为『全局故事 caption + 镜头级 caption』两层，且两层中的主体命名强制统一（固定、无代词），这既是训练数据标注规范也是推理时的输入规范——对使用者而言，写 prompt 时给角色起固定名字是发挥其记忆检索能力的前提
- **camera_control_granularity**:
  文本描述级。故事脚本支持 camera cut 指示符（声明切/不切），镜头描述中可写景别与运镜，但无镜头类型标签体系、无相机参数、无 6-DoF 轨迹，也无轨迹对齐或规划-控制解耦。相机控制非该工作的贡献维度
- **streaming_interactive**:
  离线迭代（逐镜头串行自回归），非帧级流式。每个镜头需完整跑一次扩散采样（40 步 UniPC）后才产出，无 on-the-fly 出帧能力，不具备 ShotStream/CausalCine 那种 16 FPS 实时交互。但镜头级自回归 + 有界记忆库的结构使续接新镜头无需重算历史，具备镜头粒度的增量生成特性。定位与 StoryMem 一致，属『离线但可增量』而非『实时交互』
- **audio_video_joint**: 否。纯视觉系统，论文未涉及音频、对白或音效生成，亦无跨镜头音频连续性设计

## 叙事规划

- **script_decomposition**:
  支持故事级输入但不含自动分镜规划器。输入为 JSON 格式的多场景故事脚本（逐镜头描述 + 角色外观规格 + camera cut 标记），故事到分镜的分解需由用户或外部 LLM 完成。训练数据侧则有完整的三阶段自动 captioning 管线负责从长视频反向生成该结构（见 training_data）
- **narrative_semantics_preservation**:
  未做专门评估或优化。评测维度全部为视觉与语义对齐类（美学质量、故事级/镜头级语义一致性、背景一致性、镜头内/镜头间/场景间主体一致性），不含转场的因果/情绪/后果等叙事语义可读性指标，未采用 KathaTrace 的 STG 类方法。story-level semantic consistency 指标衡量的是生成结果与全局故事描述的语义对齐，而非转场本身的叙事可读性

## 评测

- **eval_benchmark_used**:
  自建评测协议，未使用 EntityBench/CineBench/MovieBench/MuSS/VBench 等公共基准，主要对比对象为 StoryMem（及其 ST-Bench 风格的评测口径）。指标覆盖：美学质量、语义一致性（分故事级与镜头级）、背景一致性、主体一致性（细分镜头内 intra-shot / 镜头间 inter-shot / 场景间 inter-scene 三档）。另配用户研究。三档主体一致性的分层是其评测设计的亮点，使『短程连贯』与『长程身份保持』得以区分度量
- **key_results**:
  相对主要基线 StoryMem 的定量提升：镜头间一致性 0.7338 vs 0.6606（+0.0732，提升最显著的长程指标）、镜头内一致性 0.8578 vs 0.8448（+0.0130）、场景间一致性 0.7268 vs 0.6732（+0.0536）。用户研究在跨镜头一致性维度取得 57.3% 胜率。作者宣称在长期主体一致性、跨镜头连贯性与视觉质量三方面达到 SOTA。可读出的趋势很清晰：提升幅度按『镜头内 < 场景间 < 镜头间』递增，即改进主要作用于长程而非短程，与双查询解耦 + 重建监督的设计意图吻合。演示 5 分钟级生成以论证可扩展性。注意评测为自建口径，与 ShotStream/CausalCine 等论文的绝对数字不可直接横向比较

## 落地信息

- **product_status**:
  已完全开源可用，是本批 memory_e2e 方法中开源完整度最高的之一。官方仓库 https://github.com/ernie-research/Memento 提供模型权重、推理代码与训练代码三者齐全，Apache 2.0 许可可商用；权重托管于 HuggingFace（ERNIE Research）。提供项目页演示视频、JSON 故事脚本格式规范，训练数据格式支持本地文件与百度 BOS URL。推荐硬件 8× A100 80GB。截至 2026 年 7 月仍为 arXiv 预印本，未见会议录用；属研究开源项目，非商业产品
- **limitations**:
  作者明确承认两点：（1）误差传播——自回归生成中若质量退化的镜头被写入记忆库，错误会沿记忆链持续传播（值得注意的是，Memento 未像 StoryMem 那样设置 HPSv3 美学过滤这类显式的记忆写入质量闸门，这一防御缺口是其自认的风险点）；（2）物理合理性受限于视频基座——缺乏对重力、物体恒存性、刚体动力学的显式建模，这与 CausalCine 承认的『细粒度物理连续性缺失』是同一类根本性问题。可推断的其他局限：非实时（40 步采样、8× A100、逐镜头串行，效率远逊蒸馏类方法）；无音频；相机控制仅文本级；训练数据（2033 序列/2 万片段）未公开；训练序列仅 30–65 秒，5 分钟演示属大幅外推且崩溃点未测；评测为自建口径、主要与 StoryMem 单一基线对比，缺少与 ShotStream/CausalCine 等因果流式方法的横向比较；固定长度记忆库在极长故事下的信息稀释未量化；依赖 caption 中固定无代词命名的规范，若用户 prompt 不遵循该规范则检索能力会打折

## 其他信息

- **uncertain_notes**: venue_type: 截至 2026 年 7 月仅见 arXiv 预印本，是否已投稿或录用于某会议无公开信息
  recurrence_distance_robustness: 论文未给出可稳定复现的最大间隔镜头数，也无按复现距离分层的衰减曲线；结论基于 inter-scene 指标与 5 分钟演示的间接推断
  max_shots_duration: 5 分钟为演示值而非验证过的能力上限；更长生成的质量崩溃点无公开数据
  inference_cost: 未报告墙钟时间、吞吐、FPS 或单镜头耗时；仅知推荐 8× A100 80GB 与 40 步 UniPC 采样
  training_data: 2033 条序列的具体片源、版权许可与筛选标准未披露，数据不公开
  reference_conditioning_modalities: 论文未提及外部参考图/视频输入，判定为不支持系基于全文与仓库文档未见相关描述的推断

## ⚠️ 未确定字段

- venue_type
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*来源: [`results/Memento.json`](../../results/Memento.json)*