# StoryMem

> StoryMem（全称：StoryMem: Multi-shot Long Video Storytelling with Memory）

## 基本信息

- **name**: StoryMem（全称：StoryMem: Multi-shot Long Video Storytelling with Memory）
- **org**:
  南洋理工大学 S-Lab（NTU S-Lab）+ 字节跳动智能创作（Intelligent Creation, ByteDance）。作者：Kaiwen Zhang（NTU S-Lab / 字节跳动智能创作，一作）、Liming Jiang、Angtian Wang、Jacob Zhiyuan Fang、Tiancheng Zhi、Qing Yan、Hao Kang、Xin Lu（均为字节跳动智能创作）、Xingang Pan（NTU S-Lab，通讯）
- **release_date**: 2025年12月22日（arXiv v1 提交）；代码与 LoRA 权重、ST-Bench 已随官方仓库发布
- **links**:
  论文：https://arxiv.org/abs/2512.19539 ；项目页：https://kevin-thu.github.io/StoryMem/ ；官方代码：https://github.com/Kevin-thu/StoryMem ；ST-Bench 位于仓库 ./story 子目录；LoRA 权重与基座模型经 HuggingFace 分发；HuggingFace 论文页：https://huggingface.co/papers/2512.19539

## 技术范式

- **paradigm**:
  记忆增强的迭代式镜头合成（自回归但非 token 级因果流式）。核心主张是把长视频叙事重构为『以显式视觉记忆为条件的迭代镜头合成』，从而把任意预训练的单镜头视频扩散模型改造成多镜头讲故事模型——不需要重训基座、不需要改架构，只用 LoRA 微调即可。这是该工作最具工程价值的定位：一条低成本的『单镜头模型 → 多镜头模型』通用改造路径，与 ShotStream/CausalCine 的重型因果架构改造形成明显对比
- **architecture_highlights**:
  关键在于『不改架构、只改条件』的记忆注入方式。（1）Memory-to-Video（M2V）设计：维护一个紧凑且动态更新的历史关键帧库（keyframe bank）；生成新镜头时，把选中的记忆帧经 3D VAE 编码为 latent，与零填充帧编码得到的 latent 沿时间维拼接，再用二值 mask 标注哪些区域是『已给定的记忆』、哪些是『待生成的内容』。（2）Negative RoPE Shift：给记忆帧分配负的时间索引 {-f_m·S, …, -S}（S=5 表示时间间隔偏移量），从而在位置编码层面自然地把记忆帧表达为『先前发生的事件』，而非当前镜头的相邻帧——这是让模型区分『记忆参考』与『运动连续』的关键技巧。（3）仅 LoRA 微调（rank-128，全线性层，约 +0.7B 参数），基座冻结，因此该方案可迁移到其他单镜头扩散模型上。（4）三种条件模式：M2V（纯记忆到视频）、MI2V（记忆 + 首帧图像，用于把上一镜头末帧作为新镜头首帧实现平滑过渡）、MM2V（记忆 + 运动帧）。（5）自定义故事应用：可通过给定参考图作为记忆种子实现主体定制

## 记忆与一致性机制

- **memory_mechanism**:
  显式视觉关键帧记忆库（explicit keyframe bank）——2026 年记忆路线中『语义筛选的显式图像级记忆』代表，与 CausalCine 的 KV-cache 检索、ShotStream 的双缓存 latent、Memento 的双查询特征库形成方法论对照。记忆条目是筛选出的历史关键帧图像（而非 KV 张量），因此可解释、可检视、可人工干预。构建流程分两步筛选：① 语义选择——对所有帧计算 CLIP embedding，首帧固定入库，后续帧在与库内已有帧的余弦相似度低于自适应阈值（起始 0.9）时才被加入，从而只保留信息增量大的『不同』画面，避免冗余；② 美学过滤——用 HPSv3 奖励模型打分，阈值 3.0，剔除模糊/构图崩坏的帧，防止低质量记忆被写回并污染后续生成（这是自回归误差累积的主要入口，作者对此做了针对性防御）。注入方式为 latent 拼接 + 二值 mask + 负 RoPE 偏移。作者明确指出该记忆是纯视觉的、不带文本元数据，这直接导致了多角色场景下的检索歧义（见 limitations）
- **memory_budget**:
  有界，采用 memory-sink + 滑动窗口的混合策略。早期关键帧被固定为长期锚点（long-term anchor，memory sink 大小 3 帧），近期关键帧构成短期窗口；每个镜头最多贡献 3 个关键帧；开源实现的默认记忆窗口为 10 个镜头。训练时记忆长度在 1–10 帧之间随机采样，使模型对不同记忆预算鲁棒。因此显存与算力随镜头数增长后趋于平稳（记忆帧数封顶），而非无限增长的 KV。该『长期锚点 + 短期窗口』的组合是针对『既要记住开头设定、又要跟上最近发展』的显式设计
- **character_consistency**:
  以记忆条件生成为唯一主干：语义关键帧选择保证角色的代表性外观画面进入记忆库，memory sink 把最早出现的角色定妆画面固定为长期锚点，生成新镜头时这些帧经 latent 拼接进入模型可见范围，模型据此保持人物身份、外貌与服装。项目页示例显示角色的身份、外观与服装可跨不同场景与镜头保持一致。定量上 ST-Bench 跨镜头一致性总分 0.5065，相对 HoloCine 的 0.4628 提升约 9.4%；用户研究中在多数维度上被一致偏好。作者建议的实用增强手段是在每个镜头 prompt 中写明角色描述以辅助消歧。局限很明确：纯视觉记忆无文本元数据，多角色复杂场景下模型可能从记忆中取错上下文（作者列为首要局限）。后续工作 Memento 报告在同类指标上超过 StoryMem（镜头间一致性 0.7338 vs 0.6606，用户研究 57.3% 胜率），并将『纯视觉记忆的检索歧义』作为其双查询机制的改进出发点
- **scene_style_consistency**:
  由同一个全局记忆库承担，未单设机制。记忆库捕获此前镜头的风格线索（stylistic cues），使跨镜头的视觉语义、色调与场景布局保持统一；美学过滤（HPSv3 阈值 3.0）额外保证进入记忆的画面质量稳定，防止风格随退化帧漂移。ST-Bench 覆盖从写实到童话、从古代到现代的多种风格，作者以此论证风格保持的泛化性。美学质量得分 0.6133，为一致性达标方法中最优

## 多镜头核心能力

- **shot_boundary_mechanism**:
  镜头边界由生成流程本身天然划定——每个镜头是一次独立的扩散采样，不存在需要在单条序列内标记切点的问题（区别于 MultiShotMaster/ShotStream 的 RoPE 相位跳变与 ShotAdapter 的 boundary token）。转场类型由用户在故事脚本中通过 scene-cut 指示符声明：① 硬切——直接开启新的 M2V 生成；② 平滑衔接——用 MI2V 模式把上一镜头末帧作为新镜头首帧，实现连续过渡。记忆帧则通过 Negative RoPE Shift 被明确编码为『过去事件』而非相邻帧，避免模型把记忆误当作应当运动延续的上文。该设计的代价是转场平滑度依赖 MI2V，作者承认相邻镜头运动速度差异大时衔接仍不自然
- **per_shot_control**:
  结构化故事脚本，逐镜头独立 prompt。每个镜头一段 1–4 句的文本描述，强调角色外观、简单动作、场景布局与情绪氛围；ST-Bench 中每个故事含 8–12 条镜头级 prompt。脚本中另可声明 scene-cut 指示符（硬切/平滑衔接）。由于是逐镜头迭代生成，用户理论上可在生成过程中边看边写下一镜头 prompt，但论文未把交互式追加作为卖点
- **camera_control_granularity**:
  文本描述级（轻量 camera guidance）。镜头 prompt 中可写景别（特写/中景/远景）与简单的相机运动描述，但无镜头类型标签体系、无相机参数、无 6-DoF 轨迹，作者明确指出相机控制仍是 prompt-based 而非参数化/结构化的
- **streaming_interactive**:
  离线迭代（逐镜头串行生成），非帧级流式。每个镜头需完整跑一次扩散采样后才产出，无法 on-the-fly 逐帧出画，也不具备 ShotStream/CausalCine 那种 16 FPS 的实时交互能力。但因为是镜头级迭代且历史以关键帧库形式保留，重新生成某个镜头或续接新镜头都不需要重算此前镜头，具备『镜头粒度的增量交互』特性
- **audio_video_joint**: 否。纯视频生成，论文完全未涉及音频生成或跨镜头音频连续性

## 叙事规划

- **script_decomposition**:
  支持故事级输入但不含自动分镜规划器。系统输入是已分解好的故事脚本（story script）——由若干条镜头级文本描述加 scene-cut 指示符构成；故事到分镜的分解需由用户或外部 LLM 完成。ST-Bench 的 30 个故事脚本即为该格式的示例集，可作为脚本编写规范参考。框架另『自然支持』定制化故事生成应用（以参考图为记忆种子做主体定制）
- **narrative_semantics_preservation**:
  未做专门评估或优化。ST-Bench 的三类指标（美学质量、prompt 遵循度、跨镜头一致性）全部落在视觉与文本对齐层面，不含转场的因果/情绪/后果等语义可读性维度，未采用 KathaTrace 的 STG 类指标。补充了用户研究作为主观质量的佐证，但同样未针对叙事语义设维度

## 评测

- **eval_benchmark_used**:
  自建并开源 ST-Bench（Story Telling Benchmark），为该工作的公开贡献之一，位于官方仓库 ./story 子目录。规模：30 个故事脚本，每个 8–12 条镜头级 prompt，共 300 条视频 prompt；风格覆盖写实到童话、古代到现代等多样设定。指标三类：① 美学质量——LAION aesthetic predictor；② prompt 遵循度——ViCLIP（分全局分数与单镜头分数）；③ 跨镜头一致性——镜头对之间的 ViCLIP 相似度，另设 Top-10 Consistency（取最相关的 10 组镜头对）。另配用户研究。未使用 EntityBench/CineBench/MovieBench/MuSS/VBench 等外部基准
- **key_results**:
  ST-Bench 上（表 1）核心结论是跨镜头一致性显著领先而不牺牲画质：跨镜头一致性总分 0.5065 vs HoloCine 0.4628，相对提升约 9.4%；美学质量 0.6133，为一致性达标方法中最优；全局 prompt 遵循度 0.2289。用户研究显示 StoryMem 在多数维度上被一致地偏好于所有基线。方法论层面更重要的结论是：仅用 rank-128 LoRA（+0.7B 参数）微调冻结的 Wan2.2-I2V-A14B，就能把单镜头模型改造成分钟级多镜头讲故事模型，无需重训基座或改架构。横向参照（口径不同，不可直接比较）：后续的 Memento（arXiv 2606.14667）以 StoryMem 为主要对比对象，报告镜头间一致性 0.7338 vs 0.6606、镜头内 0.8578 vs 0.8448、场景间 0.7268 vs 0.6732，用户研究跨镜头一致性 57.3% 胜率——说明 StoryMem 已成为该子方向的事实基线

## 落地信息

- **product_status**:
  已开源可用。官方仓库 https://github.com/Kevin-thu/StoryMem 提供推理代码、StoryMem LoRA 权重（HuggingFace 分发，基座 Wan2.2 T2V/I2V 需另行下载）与 ST-Bench 评测集（./story 子目录）。环境要求 Python 3.11 + PyTorch + Flash Attention。支持 M2V / MI2V / MM2V 三种条件模式，记忆窗口默认 10 个镜头且可调，支持可选的硬切标记，输出分辨率最高 832×480。社区已出现若干 fork（yash2code/storymem、xuqi12345/StoryMem）。截至 2026 年 7 月仍为 arXiv 预印本，未见会议录用；属研究开源项目，非商业产品
- **limitations**:
  作者明确承认两点：（1）多角色歧义——复杂多角色场景下模型可能从记忆中检索到错误上下文，根因是纯视觉记忆缺乏文本元数据（记忆条目只是图像，没有『这是谁』的标注），无法把角色身份与画面精确绑定；作者给出的缓解手段是在每个镜头 prompt 中提供更明确的角色描述。这一缺陷正是后续 Memento 双查询记忆机制的改进出发点。（2）转场平滑度——相邻两个 MI2V 衔接的镜头若运动速度差异显著，过渡仍显不自然；作者提出的未来方向是让相邻镜头重叠更多帧。可推断的其他局限：非实时（逐镜头串行扩散，无流式能力）；分辨率仅到 832×480；无音频；相机控制仅 prompt 级、无参数化手段；超出默认 10 镜头记忆窗口的长程一致性缺乏训练期监督；40 万训练数据未公开；ST-Bench 的一致性指标基于 ViCLIP 相似度，对身份保持的判别力弱于 DINOv2 类特征（后续工作改用后者）；自回归写回机制虽有 HPSv3 美学过滤防御，仍难完全避免退化帧进入记忆

## 其他信息

- **uncertain_notes**: venue_type: 截至 2026 年 7 月仅见 arXiv 预印本，是否已投稿或录用于某会议无公开信息
  base_model_and_license: 官方仓库未见明确的开源许可证标注；LoRA 权重与代码确认已发布
  recurrence_distance_robustness: 论文未报告按复现间隔分层的一致性衰减数据；结论基于 memory sink + 10 镜头滑窗的结构参数推断
  max_shots_duration: 『分钟级』为论文定位表述而非验证过的硬上限；超出默认 10 镜头记忆窗口后的质量表现无公开数据
  inference_cost: 论文与仓库均未报告任何推理墙钟时间、吞吐、FPS 或显存数据；训练 GPU 数量与时长亦未披露
  training_data: 40 万条训练数据的具体来源数据集名称、版权许可未披露且无发布计划；仅 ST-Bench 已公开
  reference_conditioning_modalities: 外部参考图的数量上限未明示；定制化故事生成的具体接口细节论文着墨很少

## ⚠️ 未确定字段

- venue_type
- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*来源: [`results/StoryMem.json`](../../results/StoryMem.json)*