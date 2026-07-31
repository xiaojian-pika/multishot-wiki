# MAVIN

> MAVIN：带定制化叙事控制的多镜头音视频生成（MAVIN: Multi-Shot Audio-Visual Generation with Customized Narrative Control），含 MAVINSet 数据集

## 基本信息

- **name**:
  MAVIN：带定制化叙事控制的多镜头音视频生成（MAVIN: Multi-Shot Audio-Visual Generation with Customized Narrative Control），含 MAVINSet 数据集
- **org**: 北京大学（刘凯琪、翁书晨、施柏鑫，后两位为通讯作者）+ 快手科技 Kling 团队（王秋林、王鑫涛、万鹏飞、盖坤）+ 中国科学院自动化研究所 + 中山大学
- **release_date**: 2026年6月（arXiv 2606.29473，v1 2026-06-28 提交，v2 2026-07-13 修订）
- **venue_type**: ECCV 2026 Oral（项目页标注）；arXiv 预印本同步公开
- **links**:
  论文 https://arxiv.org/abs/2606.29473 ；项目页 https://liukqchoco.github.io/MAVIN/ （页面含 Code 入口，但截至 2026-07 为占位链接，未见实际代码仓库）

## 技术范式

- **paradigm**:
  混合范式：前端是多智能体 LLM 脚本规划（agent），后端是端到端联合音视频扩散生成。与 FilmAgent/MovieAgent 的纯 agent 路线不同，MAVIN 的 agent 只负责把自由文本转成分层结构化 caption，真正的多镜头组织、镜头切点与身份一致性全部由单一扩散模型在一次生成中完成；与 UnityShots 的记忆自回归路线也不同，MAVIN 不做逐镜头自回归，而是在一个 15 秒以内的序列中整体生成 1–6 个镜头。核心技术手段是注意力掩码（boundary-aware attention + identity-aware masking），而非记忆槽。
- **architecture_highlights**:
  相对 OVI 的关键改动有三块。①boundary-aware attention（边界感知注意力）：构造可见性路由矩阵 M ∈ {0,1}^{N×L}，其取值由各 caption 携带的时间边界动态计算，然后在注意力 softmax 中加上 log(M) 实现硬掩码——视频 token 可见全局 caption 加上落在其时间戳范围内的镜头级与角色级内容；音频 token 的角色级描述仅在指定对白区间内被激活。效果是把音频与视觉元素严格约束在各自的时间边界内渲染，从根本上解决了“该在第 3 秒切镜却在第 5 秒切”“该在这段说话的角色说错了时间”的时序错位问题。②分层 caption 的三级解耦（详见 per_shot_control）。③identity-aware propagation（身份感知传播）：参考图与参考音频经 VAE 编码为 identity token；音色侧用预训练 timbre encoder 抽取与语音语义解耦的干净音色 embedding；再为每个角色加可学习的 role ID embedding（视觉 p_j^v、音频 p_j^a）以防止相似角色之间的身份坍缩。配套 identity-aware masking 策略：视频自注意力中 token 只与自身或同镜头出现角色的视觉锚点交互；音频自注意力中 token 只与在其时间区间内说话的角色声音锚点交互；文本注意力中角色 prompt 严格只attend对应的视觉与声音锚点；交叉注意力中只有同一角色的视觉与声音锚点互通。四条掩码共同保证多角色场景下身份不串。

## 记忆与一致性机制

- **memory_mechanism**:
  无跨镜头持久记忆库——这是 MAVIN 在记忆机制轴上的定位。它不用 LTM/STM 槽、不用 KV-cache 检索、不用记忆重建损失，而是靠“单次全序列联合生成 + 角色级 identity token/anchor 在整个序列内共享”来实现跨镜头一致性：由于全部 1–6 个镜头在同一次去噪中一起产生，跨镜头信息通过注意力直接流动，角色的视觉锚点与声音锚点作为常驻 token 贯穿全序列。这套设计在 15 秒/6 镜头的尺度上足够有效（镜头转场准确率 0.9897），但天然缺乏向更长序列外推的机制。
- **memory_budget**:
  无独立记忆槽，因此不存在“固定槽位 vs 无限增长 KV”的取舍问题——代价是根本不具备长序列扩展性。单次生成硬上限为 15 秒 / 6 镜头 / 3 个定制角色，注意力开销随序列长度增长（identity token 数量随角色数增长），无跨镜头外推、无窗口拼接机制。与 UnityShots 的 O(1) 双槽（可外推到 99 镜头）、EntityMem 的按实体数增长的持久记忆库相比，MAVIN 在“记忆有界性”这一轴上不参与竞争，它的赛道是“短序列内的精确时序与身份控制”。
- **character_consistency**:
  多角色定制的完整方案，是该工作的第二大卖点。每个角色提供参考图与参考音频，分别经 VAE 编码为视觉锚点与声音锚点；音色侧额外用预训练 timbre encoder 抽取与语音内容解耦的音色 embedding（保证换台词不换音色）；再叠加可学习的 role ID embedding（p_j^v / p_j^a）防止外观相似的角色发生身份坍缩。identity-aware masking 确保角色级 prompt 只作用于对应角色的锚点、跨角色的视觉与声音不互相污染。最多支持 3 个定制角色。实测跨镜头角色一致性 0.6319，相对基座 OVI 的 0.6121 提升 +3.2%——提升幅度明显小于其时序类指标（转场准确率 +98%、语音时间对齐 +83%），说明该工作的增益主要来自时序控制而非身份保持，跨镜头身份一致性仍是弱项。
- **scene_style_consistency**:
  由三级 caption 中的 global caption 统一承担：全局 caption 描述整体剧情与场景设定并作用于全序列所有 token（不受时间掩码限制），shot caption 在其时间戳内补充镜头级细节。没有场景 anchor token（对比 CineDance 的 <scene_k>）或场景参考图机制。实测跨镜头背景一致性 0.8013 对 OVI 的 0.7789，提升 +2.9%，同样属于小幅改善。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  boundary-aware token routing（边界感知 token 路由），是该工作命名与最强实验结果的来源。机制为：每个 shot caption 携带显式的时间戳区间 T_i^s，这些区间决定路由矩阵 M 中各 token 的可见性；在注意力计算中加 log(M) 实现硬掩码，从而强制视频与音频 token 只能“看到”属于自己时间段的镜头描述。这使模型对“在第几秒切镜、切成几个镜头”的指令达到近乎确定性的遵循——Shot Transition Accuracy 0.9897，而基座 OVI 仅 0.4992（接近随机），是全文最悬殊的对比。与 boundary token（离散标记）或 boundary-conditioned gate（连续门控记忆）不同，这里的边界机制作用于注意力可见性而非记忆更新，属于第三条技术路线：用掩码把时间结构硬编码进注意力。对白区间支持十分之一秒（decisecond）级的时间戳精度。
- **per_shot_control**:
  结构化分层脚本，三级解耦，是该品类中控制语义最清晰的设计之一。①global caption {g}：整段序列的总体故事线与剧情推进，作用于全序列。②shot caption {(s_i, T_i^s)}：第 i 个镜头的对白区间与动作事件，严格锚定到该镜头的时间戳。③role caption {(d_j^v, d_j^a, T_j^r)}：角色级的细粒度身份锚定，其中视觉描述 d_j^v 在该角色出场时激活、音频/音色描述 d_j^a 在该角色的对白区间内激活，T_j^r 为出现区间。三级 caption 通过路由矩阵各自作用于正确的时间片段，实现了“全局剧情—镜头动作—角色身份”的解耦控制。对白区间为十分之一秒级时间戳，因此可以精确控制“谁在第几秒说到第几秒”。
- **camera_control_granularity**:
  文本描述级。多智能体脚本流水线中的 Narrative Refiner 阶段会为每个镜头补充 camera language（镜头语言）描述，但这只是自然语言 prompt，无相机内外参、无 6-DoF 轨迹、无轨迹对齐机制。在相机控制粒度轴上属较粗的一档——该工作的控制精度全部投在时间轴（切点位置、对白区间）而非空间轴（机位、运镜）。
- **max_shots_duration**:
  单次生成最长 15 秒、1–6 个镜头、24fps、480p 分辨率、最多 3 个定制角色。训练数据同样是 3–15 秒 / 1–6 镜头，因此不存在“训练上限与推理外推上限”的差距——两者一致，也就没有外推质量崩溃点，但代价是完全不具备长序列能力。这是 MAVIN 与同期 av_joint 工作最大的差距：UnityShots 可外推到 99 镜头、CineDance 评测到 60 秒/20 镜头，而 MAVIN 止步于 15 秒/6 镜头。作者在局限中把这一点列为首要限制。
- **streaming_interactive**:
  离线批量生成。全部镜头在单次去噪中一起产出，不支持流式输出，不支持运行中追加 prompt 而不重算历史镜头。多智能体脚本流水线本身是可交互的（用户给自由文本，agent 产出结构化 caption 后可人工修改再送入生成），但生成阶段是一次性的。
- **audio_video_joint**:
  是，原生联合生成，且在音视频时序对齐的精度上是该品类当前最强的一档。基座 OVI 的双塔 DiT 同时生成对白语音与画面。跨镜头音频连续性的处理方式有三层：①每个角色的音色由预训练 timbre encoder 抽取的、与语音语义解耦的 embedding 承载，作为常驻声音锚点贯穿全序列，保证同一角色在不同镜头中音色一致；②对白区间由 boundary-aware routing 用十分之一秒级时间戳硬约束，保证“谁在什么时候说话”严格可控；③identity-aware masking 保证音频 token 只与在该时段说话的角色声音锚点交互，多角色对话不串音。实测语音 WER 0.048（OVI 0.093，降低 48%）、唇音同步 Sync 6.032（OVI 4.231，提升 42.5%）、ImageBind AV 对齐 0.263（0.227）、语音时间对齐指标 0.8104（OVI 0.4432，提升 83%）。音乐与音效未单列为独立能力。

## 叙事规划

- **script_decomposition**:
  支持自由文本的故事级输入，由三阶段多智能体脚本流水线（用现成的 Qwen3-Omni 实现）完成分解：①Structure Parser（结构解析器）——抽取全局场景属性，拆解每个镜头的边界，识别离散的角色集合，抽取各角色的对白区间；②Identity Aligner（身份对齐器）——把角色接地到具体身份，整合用户可选提供的视觉与音频参考；③Narrative Refiner（叙事精修器）——丰富镜头级的动作事件、镜头语言与对白，产出最终的分层 caption。这条流水线把 agent 路线的“故事级输入能力”与端到端模型的“时序精确执行能力”接在了一起，是 MAVIN 相对纯端到端工作（如 UnityShots 需用户自行提供逐镜头 caption）的实用性优势。
- **narrative_semantics_preservation**:
  有叙事遵循度的评测但无专门的语义转场指标。用户研究设有 Audio Narrative Adherence（音频叙事遵循，偏好率 66.4%）与 Video Narrative Adherence（视频叙事遵循，64.6%）两个维度，均大幅领先基线（3–9%）；自动指标中的 Time Alignment Metric for Speech（0.8104）度量语音是否落在剧本指定的时间区间。但没有 KathaTrace 式的语义轨迹坍缩（STG）指标，不按因果、情绪、后果等维度拆解转场语义。值得注意的是，MAVIN 的三级 caption 结构本身把“全局剧情推进”显式建模为 global caption，这在架构层面为叙事语义提供了一个持续作用的条件通道，理论上比只有逐镜头 prompt 的方法更有利于语义连贯——但作者未对此单独做消融验证。

## 评测

- **eval_benchmark_used**:
  自建 MAVINSet 评测子集：1,000 条人工校验样本。对比对象分两类：级联式 T2V + V2A 方法，以及联合式 T2AV 生成方法（主要基线为其基座 OVI）。指标体系覆盖六个方面：视频质量（FVD）、音频质量（FAD）、文本-视频与文本-音频相似度、语音质量（WER）、音视频同步（Sync、ImageBind AV 对齐）、多镜头专项（Shot Transition Accuracy 镜头转场准确率、跨镜头角色一致性、跨镜头背景一致性、语音时间对齐 Time Alignment Metric）。另有 4 维用户研究。未使用 EntityBench / CineBench / MSAVBench 等外部基准。
- **key_results**:
  相对基座 OVI 的全面提升（Table 1）：FVD 231.6 对 318.4（降低 27.3%）；FAD 6.8 对 8.3（降低 18.1%）；文本-视频相似度 0.2471 对 0.1983（提升 24.6%）；文本-音频相似度 0.2392 对 0.2203（提升 8.6%）；语音 WER 0.048 对 0.093（降低 48.4%）；Sync 6.032 对 4.231（提升 42.5%）；ImageBind AV 对齐 0.263 对 0.227（提升 15.9%）；Shot Transition Accuracy 0.9897 对 0.4992（提升 98.1%，全文最悬殊项）；跨镜头角色一致性 0.6319 对 0.6121（+3.2%）；跨镜头背景一致性 0.8013 对 0.7789（+2.9%）；语音时间对齐 0.8104 对 0.4432（提升 82.8%）。用户研究偏好率（Table 3）：音视频质量 36.8%、多镜头身份一致性 42.2%、音频叙事遵循 66.4%、视频叙事遵循 64.6%，而各基线仅 3–9%。核心解读：MAVIN 的增益高度集中在时序控制维度（转场准确率 +98%、语音时间对齐 +83%、WER -48%、Sync +43%），而跨镜头一致性维度仅 +3% 左右——这与其“用注意力掩码硬编码时间结构、但无持久记忆”的架构选择完全吻合。它解决的是“按剧本精确执行”的问题，不是“长程身份保持”的问题。

## 落地信息

- **product_status**:
  ECCV 2026 Oral 论文；项目页 https://liukqchoco.github.io/MAVIN/ 在线，含六类应用场景演示：镜头转场控制、对白时序控制、多主体定制（图像参考 / 音频参考 / 身份参考三种方式）、语速变化、身份编辑、从自由 prompt 出发的智能剧本规划。页面上的 Code 链接为占位状态，截至 2026-07 未见实际代码仓库；模型权重发布状态无信息；MAVINSet 数据集的公开发布状态未确认。总体处于“论文已发表、Oral 已接收、但工程产物尚未开放”的阶段，可复现性目前为零，需持续跟踪。
- **limitations**:
  作者明确列出：①最长只能生成 15 秒视频，最多支持 3 个定制角色——这是最根本的限制，使其无法直接用于分钟级短剧生成；②当前状态下要用于实际制片流程仍需反复提示（iterative prompting）与人工后期处理；③作者认为需要接入更强的基础模型并扩大参数规模才能提升实用性。未被作者列出但值得注意的：分辨率仅 480p，低于同期工作；无持久记忆机制导致长序列能力缺失；跨镜头角色/背景一致性提升幅度仅 +3% 左右，是明显短板；identity-aware masking 依赖准确的角色-时间标注，标注错误会直接导致身份错配；代码、权重与数据集均未发布，全部结论无法独立验证；outline 中标注的“待验证”状态在论文内容层面已验证（论文真实存在且细节吻合），但在工程可用性层面仍未验证。

## 其他信息

- **reference_conditioning_modalities**: 三种模态：文本（三级分层 caption）、图像（每角色 1 张参考图 → 视觉锚点）、音频（每角色 1 段参考音 → 声音锚点/音色 embedding）。数量上限明确：最多 3 个定制角色，即最多 3 组图像+音频参考；参考为可选项（Identity Aligner 阶段整合“用户可选提供的”视觉与音频参考），未提供参考时由文本描述驱动。

## ⚠️ 未确定字段

- base_model_and_license
- recurrence_distance_robustness
- training_data
- inference_cost

---
*来源: [`results/MAVIN.json`](../../results/MAVIN.json)*