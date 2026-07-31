# HoloCine

> HoloCine（全称：HoloCine: Holistic Generation of Cinematic Multi-Shot Long Video Narratives，电影化多镜头长视频叙事的整体式生成）

## 基本信息

- **name**:
  HoloCine（全称：HoloCine: Holistic Generation of Cinematic Multi-Shot Long Video Narratives，电影化多镜头长视频叙事的整体式生成）
- **org**: 香港科技大学（HKUST）主导，联合蚂蚁集团（Ant Group）、浙江大学（ZJU）、香港中文大学（CUHK）、南洋理工大学（NTU）。第一作者孟艺豪（Yihao Meng，HKUST）
- **release_date**: 2025年10月（arXiv 2510.20822，2025-10-23 提交）；2026年被CVPR录用为Highlight并陆续开源权重
- **venue_type**:
  CVPR 2026 Highlight（官方仓库标题明确标注 [CVPR 2026 Highlight]）。最初以arXiv预印本形式发布，是本调研中少数「顶会Highlight + 权重完整开源」的多镜头工作
- **links**:
  arXiv 摘要页：https://arxiv.org/abs/2510.20822 ；HTML 全文：https://arxiv.org/html/2510.20822 ；PDF：https://arxiv.org/pdf/2510.20822 ；代码仓库：https://github.com/yihao-meng/HoloCine ；项目主页：https://holo-cine.github.io/ ；模型权重：https://huggingface.co/hlwang06/HoloCine ；HuggingFace 论文页：https://huggingface.co/papers/2510.20822 ；alphaXiv 解读：https://www.alphaxiv.org/overview/2510.20822v1

## 技术范式

- **paradigm**:
  端到端整体式生成（holistic generation）。核心主张与自回归/分段拼接路线针锋相对：整个场景的所有镜头在一次前向过程中被整体生成，从第一个镜头到最后一个镜头全局一致，作者称之为弥合「叙事鸿沟（narrative gap）」——即从「片段合成（clip synthesis）」向「自动化电影制作（automated filmmaking）」的范式转变。技术上属于扩展上下文的统一模型路线（与LCT同宗），但通过稀疏注意力设计把可行规模推到了分钟级、13镜头，是2025年端到端奠基工作中完成度最高的一个
- **base_model_and_license**:
  基座为阿里 Wan2.2 T2V-A14B（14B参数DiT视频扩散模型，MoE双专家high-noise/low-noise结构），论文另有5B变体的消融实验。开源情况优异：代码与权重均已发布，HuggingFace 提供 HoloCine-14B-full（全注意力版）与 HoloCine-14B-sparse（稀疏跨镜头注意力版）两个版本，每版含 high_noise 与 low_noise 两个checkpoint文件；运行时还需从Wan官方仓库下载T5文本编码器与VAE。许可为 CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享），代码明确限定学术研究用途，即不可商用——这是使用前必须注意的关键约束。README中列出的开发计划包括：首帧输入支持、关键帧输入、音频版本、更小的5B模型，以及更长时长的 HoloCine-14B-full-l / sparse-l 变体（尚未发布）
- **architecture_highlights**:
  相对Wan2.2基座的两处核心改动，一处解决控制、一处解决效率：（1）窗口交叉注意力（Window Cross-Attention）——约束每个镜头的query token只能注意到全局prompt embedding加上它自己对应的那条逐镜头prompt，而不是整段拼接文本。这直接实现了文本条件的镜头级定位（localization），论文指出这也是产生「锐利、时序对齐的镜头转场（sharp, temporally-aligned shot transitions）」的关键——因为文本条件在边界处发生突变，画面自然随之硬切；（2）稀疏跨镜头自注意力（Sparse Inter-Shot Self-Attention）——镜头内部保持稠密全注意力以确保运动连贯，镜头之间则只通过摘要token（summary tokens，取各镜头的首帧表示）通信。复杂度由 O(L²) 降至约 O(Ns × (L_shot² + L_shot · Ns · S))，其中Ns为镜头数、S为摘要token数，正是这一降维使分钟级整体生成在算力上可行。这套「镜头内稠密、镜头间稀疏摘要」的设计，是对LCT「全镜头全注意力」方案的直接效率改进

## 记忆与一致性机制

- **memory_mechanism**:
  无独立的显式记忆模块，但稀疏跨镜头自注意力中的摘要token（summary tokens）在功能上扮演了「压缩记忆」的角色——每个镜头被压缩为其首帧表示，跨镜头信息交换全部经由这些摘要token完成。这本质上是一种结构化的、与生成过程同步计算的隐式记忆，而非可检索、可衰减的外部记忆库（区别于Echo-Forcing的KV重组、FilmWeaver的双缓存、Memento的双查询记忆）。论文报告的一个重要涌现现象是「对角色与场景的持久记忆（persistent memory for characters and scenes）」——这种记忆能力是从整体式训练中自然涌现的，而非被显式设计。由于是一次性整体生成而非自回归续接，不存在KV-cache的读写与淘汰问题
- **memory_budget**:
  有界但与总规模强绑定，且不可在推理时外推。稀疏注意力把复杂度从 O(L²) 降到约 O(Ns × (L_shot² + L_shot · Ns · S))，即镜头内平方、镜头间近线性，这使得镜头数增长的代价远小于全注意力方案。但整体式生成意味着所有镜头必须同时驻留显存，总预算由训练时设定的最大帧数封顶（发布权重默认241帧/约15秒，论文训练覆盖到60秒/13镜头），无法像自回归方案那样以恒定显存无限延展。开源仓库明确提示显存不足时可降至81帧（约5秒）
- **character_consistency**:
  跨镜头角色一致性由三方面共同支撑：（1）结构上——整体式一次性生成使所有镜头同处一个生成过程，配合稀疏跨镜头自注意力的摘要token通道，角色外观信息在镜头间持续传播；（2）数据上——40万条来自电影与电视剧的真实多镜头样本提供了强监督，真实影视素材天然满足同场景同角色；（3）涌现层面——论文强调模型展现出「对角色与场景的持久记忆」这一涌现能力，未经专门优化。定量结果：镜头间一致性（Inter-shot Consistency）0.7509，优于最佳基线 StoryDiffusion+Wan2.2 的 0.7364；镜头内主体一致性（Intra-shot Consistency, Subject）0.9448，优于最佳基线 IC-LoRA+Wan2.2 的 0.9421。注意提升幅度不大（约1~2个百分点），HoloCine真正的碾压性优势在转场控制而非一致性
- **scene_style_consistency**:
  与角色一致性共用同一机制——整体式生成 + 摘要token跨镜头通信 + 影视素材训练数据，论文将其表述为「对角色与场景的持久记忆」，二者是同一涌现能力的两面。分层prompt结构中的全局场景描述（global prompt）通过窗口交叉注意力被每个镜头共享，为整场戏的场景设定与视觉风格提供统一锚点，这是场景/风格一致性的显式来源。镜头间一致性指标 0.7509 同时覆盖了角色与场景两个层面

## 多镜头核心能力

- **shot_boundary_mechanism**:
  文本层面的 [shot cut] 分隔标记 + 窗口交叉注意力共同实现，是「boundary token」路线的成熟形态。prompt采用分层格式：全局场景描述在前，随后是各镜头的独立prompt，镜头之间用 [shot cut] 标记显式分隔。真正让边界生效的是窗口交叉注意力——每个镜头的query只能看到全局prompt加自己那段prompt，文本条件在边界处发生突变，从而产生论文所称的「锐利、时序对齐的镜头转场」。这一设计的最大收益体现在定量指标上：转场控制（Transition Control）达到 0.9837，而最强基线 CineTrans 仅 0.5370，接近一倍的差距——说明纯靠注意力窗口化就能获得远超此前方法的切镜精度。论文另定义了 Shot Cut Accuracy 指标，用指数惩罚形式同时衡量切镜数量的准确性与时间位置的精确度
- **per_shot_control**:
  分层结构化prompt：全局场景描述（global prompt，设定整场戏的人物、环境、风格）+ 逐镜头prompt（per-shot prompt，描述各镜头具体内容），以 [shot cut] 标记分隔。这一格式沿袭并规范化了LCT提出的「全局+逐镜头」分层标注传统，并成为后续多镜头工作的事实标准。用户可精确控制镜头数量与每个镜头的内容；镜头时长通过各镜头分配的帧数控制。论文将这种能力称为「精确的导演式控制（precise directorial control）」
- **max_shots_duration**:
  训练见过的上限与开源权重的可用上限存在明显落差，这是实际使用时最需注意的一点：论文训练与评测覆盖最多13个镜头、最长60秒视频、训练分辨率480×832，数据构建时按5秒/15秒/60秒三档目标时长组织样本；但已发布的开源权重（HoloCine-14B-full / sparse）默认只支持241帧（约15秒），显存不足时可降至81帧（约5秒），对应论文中的5秒与15秒两档。支持60秒的长时长变体 HoloCine-14B-full-l 与 sparse-l 在README中被列为「计划中但尚未发布」。因此论文能力上限（13镜头/60秒）与当前可复现上限（约15秒）之间有约4倍差距；超过训练见过的13镜头/60秒则无外推能力（整体式生成的结构性限制）
- **streaming_interactive**:
  离线批量，且是本调研中最典型的离线整体式方案。全部镜头必须在生成前一次性给定prompt，一次前向整体生成，不支持流式产出、不支持运行中追加prompt、不支持在已生成内容上续接新镜头（任何修改都需要重算整段）。这正是「整体式（holistic）」范式与2026年自回归/流式路线（ShotStream、CausalCine、Echo-Forcing）的根本取舍：牺牲交互性与任意长度，换取全局一致性与转场精度

## 叙事规划

- **script_decomposition**:
  不支持故事级输入的自动分解。模型接受的是已写好的分层prompt（全局描述 + 各镜头描述 + [shot cut] 分隔），不含LLM规划器或脚本到分镜的自动转换模块。实践中通常需要用户或上游LLM先把故事拆成这种分层格式。仓库计划中的首帧输入、关键帧输入功能属于视觉条件扩展而非脚本分解
- **narrative_semantics_preservation**:
  未做，且这恰是论文自述的核心失效模式所在。评测指标（转场控制、镜头间一致性、镜头内一致性、Shot Cut Accuracy）全部属于视觉一致性与切镜精度层面，未评估因果关系、情绪递进或动作后果。论文明确承认模型「无法渲染动作改变物体状态后的逻辑后果（fails to render logical consequences when actions alter object states）」，典型例子是：前一镜头把水倒进杯子，后一镜头却重新生成了一个空杯子——即模型优先保证视觉一致性（杯子长得一样）而牺牲了因果推理（杯子里应该有水了）。这一失效模式精准印证了fields中「转场语义可读性 vs 纯视觉一致性」这一区分的必要性，也是KathaTrace的STG类叙事语义评测所针对的问题

## 评测

- **eval_benchmark_used**:
  自建评测协议与指标，未使用VBench/EntityBench/CineBench/MovieBench等公开基准。核心指标三类：转场控制（Transition Control）、镜头间一致性（Inter-shot Consistency）、镜头内一致性（Intra-shot Consistency，分主体与背景）；另定义 Shot Cut Accuracy，以指数惩罚形式同时衡量切镜数量准确性与时间位置精确度。对比基线包括 CineTrans、StoryDiffusion+Wan2.2、IC-LoRA+Wan2.2 等（即把此前的一致性方法嫁接到同一Wan2.2基座上做公平对比，这一基线设计较为严谨）。另有14B与5B基座的消融实验
- **key_results**:
  关键数字与对比：转场控制 0.9837，最强基线 CineTrans 仅 0.5370——近一倍的碾压式领先，这是HoloCine最突出的贡献，说明窗口交叉注意力对切镜控制极为有效；镜头间一致性 0.7509 对 StoryDiffusion+Wan2.2 的 0.7364；镜头内主体一致性 0.9448 对 IC-LoRA+Wan2.2 的 0.9421。可见一致性指标的领先幅度很小（1~2个百分点），HoloCine的真正突破在于「在保持同等一致性的前提下，把切镜控制精度提升到实用水平，并把整体式生成推到分钟级/13镜头规模」。此外论文强调两项涌现能力：对角色与场景的持久记忆、以及从片段合成向自动化电影制作的范式跃迁。训练算力：128张 NVIDIA H800 GPU，使用FSDP全分片数据并行与上下文并行（Context Parallelism）管理显存——这是分钟级整体式生成的算力门槛，也说明该路线复现成本极高

## 落地信息

- **product_status**:
  学术开源，是本调研中开源完成度最高的多镜头工作之一。CVPR 2026 Highlight 论文；代码 https://github.com/yihao-meng/HoloCine 可用；模型权重已在 HuggingFace 发布（hlwang06/HoloCine，含 HoloCine-14B-full 与 HoloCine-14B-sparse 两个版本、各含high_noise与low_noise两个checkpoint）；需配套下载 Wan2.2-T2V-A14B 的T5编码器与VAE。许可 CC BY-NC-SA 4.0，明确限定学术研究用途、不可商用——这是短剧等商业场景落地的硬性障碍。开发路线图包括：首帧输入、关键帧输入、音频版本、5B小模型、更长时长的 full-l / sparse-l 变体。无官方在线Demo或API，也无商业产品形态
- **limitations**:
  论文明确自述的核心局限：（1）无法渲染动作改变物体状态后的逻辑后果——模型优先保证视觉一致性而牺牲因果推理，典型例子是把水倒进杯子后，下一镜头仍生成空杯子。这是叙事层面而非视觉层面的失败，也是该工作最诚实且最有价值的失效分析。可推断与实测的补充局限：（2）离线整体式生成，不支持流式、交互续接或运行中追加prompt，任何修改需重算整段；（3）总规模被训练设定硬性封顶（13镜头/60秒），无外推能力，且开源权重当前只支持约15秒，与论文能力有约4倍落差；（4）显存与算力开销大——训练需128张H800，推理需高端单卡，稀疏注意力虽降低了复杂度但整体式生成仍要求全部镜头同时驻留显存；（5）许可为CC BY-NC-SA 4.0，禁止商用；（6）一致性指标相对基线的领先幅度较小（1~2个百分点），主要优势集中在转场控制单一维度；（7）无音频（在研）、无6-DoF相机控制、无故事级输入自动分解、无叙事语义评测；（8）训练数据来自电影电视剧但未公开，第三方难以完整复现数据流水线

## ⚠️ 未确定字段

- recurrence_distance_robustness
- camera_control_granularity
- audio_video_joint
- training_data
- inference_cost
- reference_conditioning_modalities

---
*来源: [`results/HoloCine.json`](../../results/HoloCine.json)*