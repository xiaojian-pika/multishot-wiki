# ShotStream

> ShotStream（全称：ShotStream: Streaming Multi-Shot Video Generation for Interactive Storytelling）

## 基本信息

- **name**: ShotStream（全称：ShotStream: Streaming Multi-Shot Video Generation for Interactive Storytelling）
- **org**:
  香港中文大学 MMLab + 快手可灵（Kling）团队 + CPII under InnoHK。作者：Yawen Luo、Xiaoyu Shi、Junhao Zhuang、Yutian Chen、Quande Liu、Xintao Wang、Pengfei Wan、Tianfan Xue
- **release_date**: 2026年3月26日（arXiv v1 提交）；训练与推理代码、模型权重于2026年3月27日发布
- **venue_type**: ECCV 2026（已录用）；预印本 arXiv:2603.25746 [cs.CV]
- **links**:
  论文：https://arxiv.org/abs/2603.25746 ；代码：https://github.com/KlingAIResearch/ShotStream ；项目页：https://luo0207.github.io/ShotStream/ ；权重：https://huggingface.co/KlingTeam/ShotStream ；HuggingFace 论文页：https://huggingface.co/papers/2603.25746

## 技术范式

- **paradigm**:
  记忆增强的因果自回归 + 流式交互。把多镜头视频生成重新表述为『基于历史上下文的 next-shot 生成』，先把双向 T2V 模型微调为双向 next-shot 教师模型，再经分布匹配蒸馏（DMD）转为因果学生模型，实现逐 chunk 因果流式输出。用户可在生成过程中通过 streaming prompt 动态指挥叙事走向，属真正的流式交互范式（与同团队离线批量的 MultiShotMaster 形成路线分工）
- **architecture_highlights**:
  核心是『双向教师 → 因果学生』的两阶段蒸馏流水线，加上双缓存记忆与 RoPE 不连续边界信号。（1）多镜头适配：仅微调 DiT 的 3D 自注意力层，把 Wan2.1-T2V-1.3B 变为可条件于历史镜头的 next-shot 生成器；分层 prompt（全局叙事 caption + 镜头级 caption）分别注入。（2）双缓存记忆：global context cache 存稀疏的历史条件帧维持镜头间一致性，local context cache 存当前镜头内已生成帧维持镜头内连续性，两者在因果注意力中共同作为可见上下文。（3）RoPE discontinuity indicator：第 k 个镜头第 t 个 latent 的时间旋转角为 Θt=φt+kθ，θ 为镜头边界处的相位跳变，用于区分『镜头内延续』与『跨镜头切换』两种上下文。（4）动态帧采样：按 ⌊f_context/S_hist⌋ 从每个历史镜头等比采样帧写入 global cache，使记忆预算不随镜头数增长。（5）三阶段蒸馏：先训 50 步双向教师；再用 5K 条 ODE 轨迹对初始化因果学生；最后两阶段 DMD——Stage 1 用 ground-truth 历史（intra-shot self-forcing），Stage 2 换成自生成历史（inter-shot self-forcing），以消除训练-推理分布差并抑制误差累积

## 记忆与一致性机制

- **memory_mechanism**:
  双缓存（dual-cache）记忆，是 2026 年记忆增强路线中『固定槽位有界 KV 缓存』的代表实现。两个缓存分工明确：① Global Context Cache——存放从全部历史镜头中稀疏采样出的条件帧，负责镜头间（inter-shot）的主体与场景一致性；② Local Context Cache——存放当前镜头内刚生成的帧，负责镜头内（intra-shot）的运动与外观连续性。二者均为固定 chunk 数的滑动/采样式缓存，写入策略为动态帧采样 ⌊f_context/S_hist⌋（历史镜头越多，每个镜头贡献的帧越少，总量恒定）。与 CausalCine 的『内容感知检索（CAMR）』相比，ShotStream 走的是『均匀稀疏采样』而非按内容相关性 top-k 检索；与 StoryMem 的显式关键帧库相比，ShotStream 的记忆是隐式的 latent/KV 上下文而非语义筛选的关键帧。此外，镜头级 caption 在写入时与对应历史视觉内容绑定，形成图文对齐的记忆条目
- **memory_budget**:
  有界，固定槽位。实际配置为 global cache 2 个 chunk、local cache 7 个 chunk，每个 chunk = 3 个 latent frame，合计 27 个 latent frame 的恒定上下文预算。由于采用 ⌊f_context/S_hist⌋ 的动态采样写入，镜头数增加时每个历史镜头贡献的帧数按比例减少，缓存总量不变——因此显存与单步算力曲线随镜头数近似恒定（O(1)），这正是其能做到 16 FPS 实时流式与理论上无限外推的前提。代价是长程信息被稀疏采样压缩，超远距离的实体细节可能丢失
- **character_consistency**:
  四条机制叠加：（1）global context cache 提供跨镜头的历史视觉证据，是身份保持的主要载体；（2）动态帧采样 ⌊f_context/S_hist⌋ 保证每个历史镜头都在全局缓存中留有代表帧，避免只记住最近镜头；（3）镜头级 caption 注入时与其对应的历史视觉内容绑定，使文本描述与视觉记忆形成对应关系，降低多角色场景下的张冠李戴；（4）两阶段渐进蒸馏——Stage 2 的 inter-shot self-forcing 让学生模型在自生成历史上做自回归 rollout 训练，直接压制身份漂移的误差累积。定量上镜头间语义一致性（DINOv2）0.819，为对比方法中最高。注意其身份保持不依赖任何参考图注入或身份 LoRA，纯靠上下文记忆
- **scene_style_consistency**:
  与角色一致性共享同一套双缓存机制，未做单独设计。全局叙事 caption 承担风格与场景基调的统一；global cache 的稀疏历史帧提供背景与色调的视觉锚点；local cache 保证镜头内背景连续。评测中镜头内主体/背景一致性（DINO/CLIP）达 0.825（intra-shot subject），镜头间语义一致性 0.819，均为对比方法最优。RoPE 相位跳变使模型能区分『应保持背景』与『应切换场景』两种情形

## 多镜头核心能力

- **shot_boundary_mechanism**:
  RoPE discontinuity indicator——在时间维旋转位置编码上施加镜头级相位跳变，对第 k 个镜头的第 t 个 latent，时间旋转角为 Θt=φt+kθ，其中 θ 为镜头边界处的相位偏移量。该不连续性作为显式信号告诉模型『此处是硬切而非连续运动』，从而区分镜头内延续与跨镜头切换两种上下文语义。这与同团队 MultiShotMaster 的 Multi-Shot Narrative RoPE 属同一技术家族（位置编码相位跳变），区别在于 ShotStream 是在因果自回归 chunk 流中逐步施加，而非一次性全序列布局。不使用可学习 boundary token（区别于 ShotAdapter）、也不使用转场 latent。评测中 Shot Cut Accuracy 指标专门衡量切点控制精度
- **per_shot_control**:
  分层 prompt：全局 caption 描述整体叙事弧（narrative arc），镜头级 caption 描述该镜头的具体动作与内容。关键差异在于支持 streaming prompt——用户可在生成过程中动态追加/修改后续镜头的 prompt 来指挥正在进行的叙事，而非必须一次性给全脚本。镜头级 caption 在注入时与对应历史视觉内容绑定
- **camera_control_granularity**:
  文本描述级。镜头级 caption 中可写景别与运镜描述，但无独立的镜头类型标签体系，无 6-DoF 相机轨迹输入，也无轨迹对齐或规划-控制解耦机制（对比 ShotVerse/Auteur 路线）。论文重心在流式因果架构与记忆机制，相机控制非其贡献点
- **streaming_interactive**:
  全交互流式，是该工作的核心卖点。因果架构支持逐 chunk on-the-fly 出帧，单卡 16 FPS、亚秒级延迟；用户可在生成过程中通过 streaming prompt 动态指挥后续叙事，已生成的历史镜头不需重算（历史以有界 KV/latent 缓存形式保留并复用）。这是与 MultiShotMaster（离线批量）最本质的分野，也与 CausalCine 属同一交互范式
- **audio_video_joint**: 否。纯视频生成，论文未涉及音频、对白、音效生成，也无跨镜头音频连续性设计

## 叙事规划

- **script_decomposition**:
  不含 LLM 剧本规划智能体。输入为分层文本（全局叙事 caption + 逐镜头 caption），故事到分镜的分解由用户或外部模型完成；流式模式下用户可边看边写下一镜头 prompt，相当于把分镜决策交互式地交还给人。评测 prompt 由 Gemini 2.5 Pro 合成，训练数据的分层标注亦为自动管线产出
- **narrative_semantics_preservation**:
  未做专门评估或优化。评测指标集中在视觉侧（镜头内/镜头间一致性、Shot Cut Accuracy、文本对齐、美学质量），不含转场的因果/情绪/后果等语义可读性维度，未使用 KathaTrace 的 STG 类指标。全局 caption 描述 narrative arc 属于隐式的叙事约束，但无对应的量化验证

## 评测

- **eval_benchmark_used**:
  自建评测集，未使用 EntityBench/CineBench/MovieBench/MuSS/VBench 等公共基准。评测集为 Gemini 2.5 Pro 合成的 100 条多镜头 prompt。指标五类：镜头内一致性（DINO/CLIP 的 subject 与 background consistency）、镜头间一致性（DINOv2 语义一致性）、转场控制（Shot Cut Accuracy）、文本对齐、美学质量。对比基线为 Mask2DiT、EchoShot、CineTrans
- **key_results**:
  在自建 100 prompt 评测集上，ShotStream 在一致性指标上全面领先基线（Mask2DiT / EchoShot / CineTrans）：镜头内主体一致性 0.825、镜头间语义一致性 0.819，均为最高。效率侧是更突出的结论：单张 NVIDIA H200 上 16 FPS、亚秒级延迟，同时质量『匹配或超过更慢的双向模型』——即在把双向模型压成 4 步级因果学生后仍未损失一致性。需要注意的横向参照：后续的 CausalCine（arXiv 2605.12496）在其自建基准上把 ShotStream 列为被超越的自回归基线之一，报告主体一致性 0.9717、镜头间一致性 0.9529，但二者评测集与指标口径不同，数字不可直接比较

## 落地信息

- **product_status**:
  已开源可用。2026 年 3 月 27 日发布完整训练代码、推理代码与 checkpoint，托管于 GitHub（KlingAIResearch/ShotStream）与 HuggingFace（KlingTeam/ShotStream），支持单机与多机分布式训练，环境为 conda + CUDA 12.4，基于 Wan2.1-T2V-1.3B。作者声明这是 reference implementation，并提示开源版 prompt 相对原训练阶段存在 distribution shift（即复现效果可能与论文有差距）。属研究开源项目，非商业产品
- **limitations**:
  作者明确承认：（1）复杂场景下出现视觉伪影，归因于 backbone 容量有限——1.3B 基座偏小，作者认为放大模型会带来收益；（2）生成速度仍有加速空间，建议方向为稀疏注意力或 attention sink 机制；（3）开源版 prompt 与原训练分布存在 distribution shift，复现效果可能不及论文。可推断的其他局限：训练仅到 5 镜头/250 帧，超长 rollout 的稳定性无数据；global cache 仅 2 chunk 的固定预算在镜头数很多时会稀释单个历史镜头的证据；无音频；无参数化相机控制；无参考图注入的主体定制能力（相比 MultiShotMaster 缺失该维度）；训练数据完全未公开；因果自回归结构固有的误差累积虽经两阶段 self-forcing 缓解但未根除

## 其他信息

- **uncertain_notes**: base_model_and_license: 代码仓库的具体开源许可证条款未在可获取页面中明确标注，Apache 2.0 为参照同团队项目的推测
  recurrence_distance_robustness: 论文未报告复现距离衰减曲线；5–6 镜头为项目页演示值而非论证过的能力上限
  max_shots_duration: 推理外推上限论文未设显式数值，超长 rollout 的质量崩溃点无公开数据
  inference_cost: 训练所用 GPU 数量与总时长未披露；16 FPS/单卡 H200 为论文明确报告值
  training_data: 32 万条内部数据的采集来源、清洗与标注管线细节均未披露，数据不公开
  reference_conditioning_modalities: 论文未提及任何参考条件输入，判定为不支持系基于全文未见相关描述的推断

## ⚠️ 未确定字段

- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- training_data
- reference_conditioning_modalities

---
*来源: [`results/ShotStream.json`](../../results/ShotStream.json)*