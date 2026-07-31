# CineDance

> CineDance：面向下一代多镜头长篇电影化音视频生成（CineDance: Towards Next-Generation Multi-Shot Long-Form Cinematic Audio-Video Generation），含 CineDance-1M 数据集与 CineBench 评测

## 基本信息

- **name**:
  CineDance：面向下一代多镜头长篇电影化音视频生成（CineDance: Towards Next-Generation Multi-Shot Long-Form Cinematic Audio-Video Generation），含 CineDance-1M 数据集与 CineBench 评测
- **org**:
  上海交通大学（Yuheng Chen、Teng Hu、Yuji Wang、Lizhuang Ma）+ 电子科技大学（Qingdong He）+ 浙江大学（Zhucun Xue、Jiangning Zhang，项目负责人）+ 东京大学（Qianyu Zhou）+ 南洋理工大学（Jason Li、Dacheng Tao）。中日新三国研究机构联合工作。
- **release_date**: 2026年6月（arXiv 2606.09639，v1 2026-06-08，v2 2026-06-11）；CineDance-1M 数据集第一批于 2026-07-22 开放
- **venue_type**: arXiv 预印本，未见正式会议/期刊接收信息
- **links**:
  论文 https://arxiv.org/abs/2606.09639 ；项目页 https://aliothchen.github.io/projects/CineDance/ ；代码 https://github.com/AliothChen/CineDance ；数据集 https://huggingface.co/datasets/CineDance/CineDance_01

## 技术范式

- **paradigm**:
  端到端（数据驱动路线）+ 分层结构化 caption 条件。该工作的核心主张是“训练数据的保真度与结构多样性从根本上决定视频生成模型的能力”，因此贡献重心在数据集（CineDance-1M）与评测（CineBench），模型侧只是把 LTX-2.3 适配为一个“稳健的开放基线”来验证数据有效性，并未提出新的记忆模块或注意力机制。这与 UnityShots、Memento 等以机制创新为核心的同期工作路线明显不同。
- **architecture_highlights**:
  相对 LTX-2.3 的改动集中在训练策略而非网络结构。①modality-aware latent denoising：视频损失 L_v 与音频损失 L_a 以可学习系数 λ_v、λ_a 加权，使双流在联合去噪中按模态自适应平衡。②Dual-Axis Reference Curriculum（DARC，双轴参考课程）——本文唯一的方法论新增：训练早期给模型提供参考帧作为“视觉脚手架”降低多镜头组织难度，随后沿两条轴渐进撤除该脚手架，具体通过三种手段实现：visual-scaffold noising（对参考帧逐步加噪）、temporal-index randomization（打乱参考帧的时间索引）、reference-token dropout（随机丢弃参考 token）。最终使模型可在纯文本条件（T2AV）下推理而无需任何参考帧。③数据课程：Stage 1 训练 10–12 秒 / 2–3 镜头窗口，Stage 2 扩展到约 30 秒 / 8 镜头。④输入侧采用 anchor token 的分层 prompt 格式（详见记忆机制字段）。

## 记忆与一致性机制

- **memory_mechanism**:
  无显式记忆模块——这是 CineDance 在 2026 年记忆机制分类轴上的位置：它属于“靠数据与符号绑定而非神经记忆解决一致性”的一支。跨镜头一致性由两件事共同承担：①符号层的 anchor token 绑定，即在 prompt 开头建立全局角色表与场景表（如 <char1>、<scene1>），随后每个镜头的描述显式引用这些 anchor，形成全局定义与镜头级引用之间的刚性绑定；②模型层的全序列联合去噪，即整段多镜头序列在同一个 latent 中一起被去噪，跨镜头信息通过注意力直接流动，而非通过记忆槽或 KV 检索传递。没有 LTM/STM 槽、没有 KV-cache 检索、没有记忆重建损失。
- **memory_budget**:
  无独立的记忆预算概念。由于采用全序列联合去噪，显存与算力开销直接由窗口内的总 latent 长度决定，随时长/镜头数增长而增长（注意力开销近似二次）；论文明确指出对完整长视频做一次性处理是“intractable”（不可行的），因此长序列必须依赖窗口化推理（windowed inference）。这意味着 CineDance 的可扩展性上限受限于窗口大小，与 UnityShots 的 O(1) 固定槽位形成鲜明对比——后者可外推到 99 镜头，而 CineDance 的评测上限止于 60 秒 / 10–20 镜头。
- **character_consistency**:
  生成侧：在 prompt 中建立全局角色表，每个角色分配一个 <char_k> anchor token，逐镜头描述通过引用该 token 指明“本镜出现的是哪个角色”，模型在训练中学会把同一 anchor 映射到一致的外观；训练策略上由 DARC 的参考脚手架在早期提供视觉锚点，后期撤除以避免推理期依赖。数据侧：用 ArcFace 做跨镜头人脸身份聚类来校验 <char_k> 标注的正确性；用 Qwen3-Omni 以窗口化方式把 ASR 转写的语音片段绑定到具体角色，报告绑定准确率 95.4%，从而保证“谁在说话”的标注可靠。评测侧：CineBench 的 Identity Continuity 指标基于 ArcFace 角色聚类度量跨镜头身份保持。作者承认在部分失败案例中跨镜头身份漂移仍然存在（论文 Figure 9），人类评分者也把角色身份不一致列为残留问题。
- **scene_style_consistency**:
  与角色对称的做法：prompt 中建立全局场景表，每个场景分配 <scene_k> anchor token，镜头 block 内以 scene anchor 指明本镜所处场景；数据侧用 DINOv2 余弦相似度约束同一 scene anchor 下各镜头的视觉一致性，作为标注质量的校验；评测侧 CineBench 设 Scene Continuity 指标（DINOv2 相似度）。风格一致性没有独立机制，依靠全局 prompt 的统一描述与训练数据本身的电影感分布（最低 1080p、含原生音频的影视素材）。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  分为数据侧与生成侧两层。数据侧（这是本文的重点）：先用 TransNetV2 检测原子镜头边界，再由 MLLM（Qwen3.5-27B）以“基于状态的镜头分组”把原子镜头自底向上组织成叙事序列，分组规则由电影理论指导，显式建模多机位连贯、交叉剪辑（cross-cutting）、因果动作与蒙太奇模式四类镜头组织模式；消融显示该自底向上分组策略相对“直接让 LLM 解析时间戳”的做法达到 88.4% F1，且小于 20 秒的碎片序列仅占 3.1%。生成侧：没有 boundary token 或边界门控这类显式机制，镜头数与切点位置由结构化 prompt 的 shot block 隐式指定，靠训练数据学到的先验来兑现；CineBench 因此专门设置 Shot Structure Response 维度，用镜头数一致性与 IoU 时序重叠度来检验模型是否真的按 prompt 切了正确数量与位置的镜头——这一评测维度本身就是对“隐式边界机制是否可靠”的直接质疑与量化。
- **per_shot_control**:
  结构化脚本，粒度细且格式高度可适配。完整 prompt 结构为：全局角色表（<char1>、<char2>…）+ 全局场景表（<scene1>…）+ 若干镜头 block，每个 block 包含 scene anchor（本镜所在场景）、camera descriptor（镜头语言描述）、视觉描述、音频描述、以及带说话人归属的对白片段。作者强调 anchor-based 的分层格式使 prompt 形式“highly adaptable”——用户可只写全局表加简略镜头描述，也可写满每个字段。
- **camera_control_granularity**:
  文本描述景别与运镜（shot block 内的 camera descriptor 字段），无相机内外参、无 6-DoF 轨迹、无轨迹对齐或规划-控制解耦。在相机控制粒度轴上属最粗的一档，该工作的投入方向是数据规模与叙事结构，不涉及摄影语言的精确控制。
- **streaming_interactive**: 离线批量生成。长序列采用窗口化推理（windowed inference），因为作者明确指出对完整长视频做一次性全序列处理不可行。不支持流式输出，不支持运行中追加 prompt 而不重算历史镜头。
- **audio_video_joint**:
  是，原生联合生成，这是其归入 av_joint 品类的原因。基座 LTX-2.3 的非对称双流架构（13B 视频 + 3B 音频 + 3B 交叉注意力）在同一去噪过程中同时产出画面与声音，采用 modality-aware latent denoising，视频损失与音频损失以可学习系数 λ_v、λ_a 加权。音频内容包含带说话人归属的对白、音效与环境声。跨镜头音频连续性的处理方式：靠 <char_k> anchor token 把“角色-声音”绑定关系贯穿全序列，加上全序列联合去噪使音频上下文在镜头间自然流动；没有独立的音色记忆槽或 reference token 机制（对比 UnityShots 的固定说话人 reference token）。数据侧的音频标注链路是该工作的亮点之一：说话人分离 + ASR 抽取 + 用 Qwen3-Omni 做任务分解式的角色绑定，通过把复杂任务拆解来抑制 MLLM 幻觉，绑定准确率 95.4%。CineBench 设有独立的 Audio Quality 与 AV Sync 维度。

## 叙事规划

- **script_decomposition**:
  支持纯文本（T2AV）的故事级输入，DARC 课程的目的正是让模型摆脱参考帧脚手架、实现纯文本条件推理。真正的分解工作发生在数据构建阶段而非推理阶段：film-theory-guided narrative parsing 把 TransNetV2 切出的原子镜头按电影理论（多机位连贯、交叉剪辑、因果动作、蒙太奇）自底向上分组成有叙事结构的序列，从而让训练数据本身携带“故事如何被分解为镜头”的先验。推理时用户需自行提供分层结构化 prompt；论文未提供从一句话故事自动生成该结构化 prompt 的 agent 或 LLM 前端（对比 MAVIN 的三阶段多智能体脚本流水线）。
- **narrative_semantics_preservation**:
  有 Narrative Continuity 评测维度，但其内涵是视觉层面的连续性（Identity Continuity 用 ArcFace、Scene Continuity 用 DINOv2），而非叙事语义层面；另有 Shot Structure Response 维度检验镜头结构的结构性正确。因此 CineBench 度量的是“视觉上是否连贯、结构上是否对”，不度量“转场在因果、情绪、后果上是否可读”，没有 KathaTrace 式的语义轨迹坍缩（STG）指标。不过数据构建阶段的电影理论指导分组（因果动作、蒙太奇模式）在训练数据层面注入了叙事语义先验，这是该工作在语义保持上的间接贡献。

## 评测

- **eval_benchmark_used**:
  自建 CineBench。规模：1,000 条测试用例，按主题/风格、时长与镜头数档位、难度三个维度分层。六大评测维度：①视频质量——Aesthetic Quality、Imaging Quality（MUSIQ）、Motion Smoothness（AMT）；②音频质量——AudioBox-Aesthetics 指标 + 语音可懂度（Whisper 的 WER/CER）；③AV 同步——唇音同步 Sync-C/Sync-D + ImageBind 跨模态对齐；④prompt 对齐——镜头级 ViCLIP + 视频级 VideoScore-v1.1 + 音频侧 ImageBind A-Score；⑤叙事连续性——Identity Continuity（ArcFace 角色聚类）+ Scene Continuity（DINOv2 相似度）；⑥镜头结构响应——镜头数一致性 + 基于 IoU 的时序重叠度。人类校准：10 名独立评分者用 5 点 Likert 打分，并做评分者间一致性分析。对比基线包括 Wan2.2-T2V-A14B、CineTrans、HoloCine、原始 LTX-2.3 及闭源的 Veo、Kling 等。

## 落地信息

- **product_status**:
  研究预印本 + 分批开放的数据集。论文与项目页已发布；GitHub 仓库 AliothChen/CineDance 目前仅含 README 与分阶段发布路线图，明确列出待发布项：curation pipeline 代码、推理套件与代码、模型 checkpoint、训练代码、CineDance-1M 数据集（gated access）。实际进展：CineDance-1M 第一批（约四分之一）已于 2026-07-22 在 Hugging Face 开放；CineBench 的 1,000 条评测用例未见独立发布链接。许可条款未明示。因此当前可用的只有数据集的一部分，模型与评测代码尚不可复现，需持续跟踪。
- **limitations**:
  作者承认的：①直接做 T2AV 训练时，模型对多镜头结构的组织“不稳定且低效”，必须靠 reference scaffolding（参考脚手架）缓解，而这引入了训练期依赖——DARC 的整套设计正是为了拆掉这个依赖，属于打补丁而非根治；②现有基座模型扩展到长篇时能力呈“碎片化”，对完整视频做全序列处理不可行，必须窗口化推理，这是可扩展性的硬约束；③叙事连续性的自动指标依赖标注质量，标注错误会直接污染评测；④跨镜头身份漂移在部分失败案例中仍然存在（Figure 9），人类评分者仍标记出角色身份不一致与转场失败为残留问题。未被作者列出但值得注意的：无持久记忆机制导致长程复现能力受限；训练上限 8 镜头而评测到 20 镜头，外推区间退化未单独量化；无相机精确控制；许可与完整数据尚未开放，结论无法独立复现。

## ⚠️ 未确定字段

- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- training_data
- key_results
- inference_cost
- reference_conditioning_modalities

---
*来源: [`results/CineDance.json`](../../results/CineDance.json)*