# UnityShots

> UnityShots：基于记忆驱动与边界感知门控的多镜头音视频生成（UnityShots: Memory-Driven Multi-Shot Audio-Video Generation with Boundary-Aware Gating）

## 基本信息

- **name**:
  UnityShots：基于记忆驱动与边界感知门控的多镜头音视频生成（UnityShots: Memory-Driven Multi-Shot Audio-Video Generation with Boundary-Aware Gating）
- **org**: 香港科技大学（黄杰辉、褚孟、贾佳亚）+ 香港中文大学（张跃辰、夏斌）+ 快手科技 Kling 团队（王家豪、陶鑫、万鹏飞）+ 清华大学（何旭）+ 中山大学（唐振超）
- **release_date**: 2026年6月（arXiv 2606.21661，2026-06-19 提交）
- **links**:
  论文 https://arxiv.org/abs/2606.21661 ；代码与数据 https://github.com/JIA-Lab-research/UnityShots ；项目页 https://jackailab.github.io/Projects/UnityShots

## 技术范式

- **paradigm**:
  端到端 + 记忆增强自回归。以固定容量的双视频记忆槽承载跨镜头上下文，逐镜头自回归地在统一音视频扩散骨干上合成，配套一个 agent 系统负责上层分镜与后处理。属于 2026 年“统一模型 + 显式记忆”主导范式，但记忆形式选择了固定槽位门控而非 KV-cache 检索。
- **base_model_and_license**:
  基座为 LTX-2.3——22B 双流扩散 Transformer，原生支持音视频联合去噪（单次前向同时产出画面与声音）。论文本体以 CC BY 4.0 发布；代码仓库标注 CC BY-NC 4.0，明确限定“仅限学术与非商业研究”，参考身份与生成媒体仅供演示。截至 2026-07，仓库只有 README 与 assets，checkpoint、训练代码与 agent 系统标注为“即将发布”，因此严格说属于“已公开基准、权重未放出”状态，与 outline 中“已开源”的描述有出入。
- **architecture_highlights**:
  相对 LTX-2.3 的关键改动集中在四处。①双记忆槽：长期记忆槽 LTM 固定 2 个 latent 帧，锚定整段序列的开场镜头，用规则式系数更新且更新系数有非零下界（保证锚点永远不会被完全擦除）；短期记忆槽 STM 固定 4 个 latent 帧，保存紧邻前一镜头的尾部，由一个可学习 MLP 门控更新。两槽在每次去噪前更新。②边界条件门控：b_N = τ_N · (α·s_vis + β·s_aud + γ·s_beat)，把视觉切点概率、音频 RMS 能量变化与节拍跟踪信号融合成一个边界分数，再产出 g_ltm 与 g_stm 两个门控系数驱动记忆槽更新。③切点类型先验：把转场离散化为 {first, continue, hard} 三类，赋值 {0, 0.4, 1.0}，经 AdaLN 注入网络，并作为门控的上界包络——continue 类镜头即使视觉检测器误报也不会过度重置 LTM 锚点。④Strata-RoPE：把视频的时间位置编码带划分为三个互不重叠的位置区间，分别分配给 LTM、STM 与当前镜头，避免记忆 token 与当前内容在位置空间上混淆。此外为说话人身份引入固定 reference token，在每个镜头都注入，而不维护滑动音频记忆库。

## 记忆与一致性机制

- **memory_mechanism**:
  双槽门控（dual-slot gated memory），是 2026 年记忆机制分类轴上与“KV-cache 检索”“双缓存”“免训练 KV 重组”并列的一支。具体为：LTM 槽（2 latent 帧）锚定开场镜头，承担全局身份与基调；STM 槽（4 latent 帧）保存前一镜头尾部，承担相邻镜头的运动与光影衔接；两槽由边界条件门控在每个镜头开始前分别更新，更新强度由视觉/音频/节拍三路信号与切点类型先验共同决定。消融实验显示 LTM-only 与 STM-only 配置均显著劣于双槽，二者角色互补不可替代。记忆内容是 latent 帧而非文本或 embedding，属于“显式视觉记忆”而非检索式记忆。
- **memory_budget**:
  严格有界，这是该工作最核心的工程卖点。LTM = 2 个 latent 帧（25fps 原生帧率下约 0.5 秒），STM = 4 个 latent 帧（约 1 秒），总记忆开销为常数 O(1)，与已生成镜头数完全无关。相比之下，早期基于关键帧库的方法记忆随序列线性增长、注意力开销随之二次增长；UnityShots 的总算力随镜头数线性增长而非二次，显存占用则基本持平。论文明确指出其不存在“memory grows linearly with the sequence”的问题。这也是它敢在基准里放到 99 个镜头的直接原因。
- **character_consistency**:
  视觉身份靠 LTM 槽锚定开场镜头：规则式门控保证“无论逐帧检测器报告什么，锚点都不会被完全擦除”，从而在长序列中提供一个恒定的身份参照系；STM 槽负责相邻镜头的平滑过渡，二者缺一不可（消融已验证）。说话人音色靠固定 reference token：从参考音频 A^ref 提取后在每个镜头都注入，不维护滑动音频记忆窗口；参考音频取 6–12 秒，且内容刻意与镜头内对白不同，以防止声学内容泄漏到生成结果；训练时以 p=0.1 概率随机丢弃参考音频，使模型保留纯文本条件下的回退能力。此外 I2V/R2V 模式下还可传入参考肖像作为额外身份条件。实测角色一致性 Char 4.54，略低于闭源 Kling 的 4.75，但优于所有开源基线。
- **scene_style_consistency**:
  场景与风格一致性由同一套双槽机制承载，没有单独的风格模块：LTM 保存开场镜头的整体色调、光照与环境基调，STM 保存前一镜头尾部的具体背景内容，切点类型先验作为上界包络防止 continue 类镜头误重置背景。跨镜头视觉一致性用 TSIM 指标度量，UnityShots 0.392 优于 LTX-2 的 0.370。背景音乐被显式排除在联合生成之外，视为“对成片事后对齐的外部音轨”，因此听觉风格连续性由外部音轨保证而非模型。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  boundary-conditioned gate（边界条件门控），是该工作命名中的核心机制。边界分数融合三路异构信号：视觉侧用 TransNetV2 输出的切点概率 s_vis；声学侧用音频 RMS 能量变化分数 s_aud；节奏侧用 beat tracker 的节拍强度，离散编码为 {0.25, 0.5, 1.0} 作为 s_beat。三者按 b_N = τ_N · (α·s_vis + β·s_aud + γ·s_beat) 加权融合后，产出 g_ltm 与 g_stm 两个门控系数，在双流 DiT 对当前镜头去噪之前更新两个记忆槽。切点类型的离散先验 {first, continue, hard}（对应 {0, 0.4, 1.0}）经 AdaLN 注入，充当门控的上界包络：continue 类镜头即使视觉检测器误触发也不会过度重置 LTM 锚点。推理时用户可直接调节 τ_N 来控制“下一个切点在多大程度上重置记忆”，从而获得对转场强度的显式、连续可调的控制——这是相对 boundary token 类离散机制的一个明显增益。音频侧参与边界判定（而不仅是视觉）是该机制区别于纯视觉多镜头方法的关键。
- **per_shot_control**:
  逐镜头 prompt。输入形式为“逐镜头 caption 序列 + 参考图 + 参考音频”，并支持三条件范式的混合训练与推理：I2V（图生视频，训练采样概率 p=0.5）、T2V（文生视频，p=0.3）、R2V（参考驱动，p=0.2）。除文本外，每镜还可指定切点类型标签与 τ_N 转场强度，构成“文本 + 转场语义”的双通道逐镜控制。
- **camera_control_granularity**:
  文本描述景别与运镜为主，另加转场类型标签（first/continue/hard）作为镜头间关系的离散控制。无 6-DoF 相机轨迹、无相机内外参、无轨迹对齐与规划解耦机制，在相机控制粒度轴上属于较粗的一档——该工作的技术投入集中在记忆与音视频边界，而非摄影语言。
- **streaming_interactive**:
  离线批量 + 逐镜头自回归迭代。未宣称实时流式输出，也未提供运行中追加 prompt 而不重算历史镜头的交互能力（该能力属 ShotStream、CausalCine 一类工作的主张）。不过其 O(1) 记忆结构与逐镜头自回归形式在原理上是流式友好的，作者在未来工作中提到用 agent 系统做“逐镜头帧级迭代修复”，方向偏向后处理而非在线交互。
- **audio_video_joint**:
  是，原生联合生成，这是该工作归入 av_joint 品类的原因。基座 LTX-2.3 的双流 DiT 在单次前向中对“带噪的音视频联合 latent”做共享双流注意力去噪，画面与声音同步产出而非级联。跨镜头音频连续性的处理方式有三点：①每个镜头都注入同一个固定的说话人 reference token，保证音色跨镜头稳定，且刻意不维护滑动音频记忆窗口（作者认为滑动窗口会带入前镜头的具体语音内容造成泄漏）；②参考音频与镜头对白内容刻意不同，切断声学内容的串扰；③背景音乐被排除在联合生成之外，视为“对成片事后对齐的外部音轨”，因此配乐连续性不由模型负责。训练数据的音频标注用 WhisperX 做转写与说话人分离、DEMUCS 做音轨分离。音频侧评测用 CLAP（音频-文本相似度）与 AudioBox aesthetics（AES-A），UnityShots 分别取得 0.170 与 7.30 领先。作者在局限中承认多说话人同时出现的场景会退化。

## 叙事规划

- **narrative_semantics_preservation**:
  有叙事层面的评测维度但无专门的语义转场指标。基准中的 Narrative Coherence（NC）与 Story consistency 两项由 Gemini 与人类评分者打分，覆盖“故事是否讲得通”这一层；此外切点类型先验（first/continue/hard）在建模层面区分了“连续动作的接续”与“硬切”，可视为对转场语义的粗粒度显式建模。但没有 KathaTrace 式的语义轨迹坍缩（STG）指标，也未按因果、情绪、后果等维度拆解转场的语义可读性，因此无法回答“视觉连贯但叙事语义是否消失”这一问题。

## 训练数据

- **training_data**:
  总计 146k 条标注片段，由两部分构成：116k 条电影片段（用 TransNetV2 做镜头切分）+ 30k 条 MV 片段（用 beat tracker 按节拍切分，并附带节拍强度标签——这正是边界门控中 s_beat 信号的监督来源）。片源刻意不披露（作者明确表示“do not disclose source titles”），数据本身不公开，但整条标注工具链是公开可复现的，共 7 个阶段：①镜头切分（TransNetV2）；②字幕处理（对 20% 的样本擦除烧录字幕，以匹配下游有/无字幕的分布，避免模型总是生成字幕）；③音频处理（WhisperX 做转写与说话人分离，DEMUCS 做人声/伴奏等音轨分离）；④多模态 captioning（Qwen3-VL 产出实体边界框，Gemini3-Pro 融合为叙事性描述）；⑤角色锚定（抽取身份肖像，把说话人 ID 与画面角色关联起来）；⑥按层级优先级合并各路标注；⑦质量过滤（黑帧门控、基于内容指纹的去重）。对短剧数据管线有直接参考价值的细节：字幕按比例擦除以匹配分布、MV 用节拍而非视觉切点做切分并保留节拍强度标签、说话人-角色的显式关联、以及“边界信号本身作为可监督标签”的思路。

## 评测

- **eval_benchmark_used**:
  自建 UnityShotsBench，随论文一并发布（这部分确已公开）。规模为 200 条多文化多镜头序列，单条 3–99 个镜头；覆盖六个族裔区域（东亚 25%、西方 25%、南亚 15%、非洲 15%、拉美 10%、中东 10%）与 10 种以上语言，是该品类中少见的把文化/语言多样性作为设计维度的基准。每条样本提供参考肖像、6–12 秒参考音频、逐镜头首帧、逐镜头 caption 与转场类型标签，因此同时支持 I2V/T2V/R2V 三种条件模式的评测。核心指标：TA（文本-视频对齐）、NC（叙事连贯性）、Story（故事一致性）、Char（角色一致性）、TSIM（跨镜头视觉一致性）、AES-A（AudioBox 音频美学）、CLAP（音频-文本相似度），其中主观类指标由 Gemini 评估器与人类评分者双轨给出。未使用 EntityBench / CineBench / VBench 等外部基准。
- **key_results**:
  I2V 模式（Table 1）：文本-视频对齐 TA 20.62，优于 Kling 的 19.20 与 LTX-2 的 16.75；叙事连贯性 NC 4.38 对 Kling 4.25、LTX-2 3.53；故事一致性 4.25 对 Kling 4.15；跨镜头一致性 TSIM 0.392 对 LTX-2 0.370；音频侧 AES-A 7.30、CLAP 0.170 领先。唯一落后项是角色一致性 Char 4.54 对 Kling 4.75。T2V 模式：相对 HoloCine，NC +0.62、Story +0.61。R2V 模式：相对 DreamID-Omni 在 9 项指标中赢 8 项，最大差距为 NC +0.52、Story +0.48。长序列鲁棒性：在 6+ 镜头档，NC/Story/Char 三项在 Gemini 评估下均达 5.0 满分。人评：32 名参与者做成对比较，UnityShots 在身份一致性与整体质量上对所有开源基线获得多数偏好。总体结论是“首个端到端训练、在跨镜头连贯性指标上可与闭源系统正面竞争的多镜头音视频骨干”，但对闭源 Kling 的领先幅度较小（NC +0.13）且在角色一致性上仍落后。

## 落地信息

- **product_status**:
  研究预印本状态。论文、项目页与 200 条 UnityShotsBench 基准已发布；GitHub 仓库 JIA-Lab-research/UnityShots 目前仅含 README 与 assets 目录，README 明示“checkpoints、训练代码与 agent 系统即将发布，敬请关注”，路线图称模型 checkpoint、训练配方与 agent 系统将逐步开放。许可为 CC BY-NC 4.0，仅限学术非商业研究，参考身份与生成媒体仅供演示。因此截至 2026-07 尚不具备可复现或可落地条件，需持续跟踪权重发布进度。
- **limitations**:
  作者明确列出三点：①跨镜头的字幕渲染偶发不稳定（与训练时刻意擦除 20% 字幕的策略相关）；②在多个说话人同时出现或构图复杂的场景中出现视觉退化；③作者认为上述两点会随基座模型容量增长与配套 agent 系统成熟而改善。未被作者列出但值得注意的结构性局限：LTM 只锚定开场镜头，未在开场出现的实体缺乏长程锚点；背景音乐不参与联合生成，需事后对齐；无 6-DoF 相机控制；训练仅见过 3–9 镜头而推理外推至 99 镜头，外推区间的评测因 Gemini 打分饱和（5.0/5.0）而无法刻画真实崩溃点；角色一致性仍落后闭源 Kling；权重未发布导致结论无法独立复现。未来工作方向是用 agent 系统在首轮生成后做逐镜头帧级迭代修复，自动检测、定位并修正跨镜头视觉瑕疵。

## ⚠️ 未确定字段

- venue_type
- recurrence_distance_robustness
- max_shots_duration
- script_decomposition
- inference_cost
- reference_conditioning_modalities

---
*来源: [`results/UnityShots.json`](../../results/UnityShots.json)*