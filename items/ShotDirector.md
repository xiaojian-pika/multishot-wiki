# ShotDirector

> ShotDirector（ShotDirector：具备电影化转场的导演可控多镜头视频生成）

## 基本信息

- **name**: ShotDirector（ShotDirector：具备电影化转场的导演可控多镜头视频生成）
- **org**: 复旦大学 + 上海人工智能实验室（Shanghai AI Laboratory）；作者 Xiaoxue Wu、Xinyuan Chen、Yaohui Wang、Yu Qiao
- **release_date**: 2025年12月（arXiv v1 提交于 2025-12-11）
- **links**:
  论文 https://arxiv.org/abs/2512.10286 ；HTML 全文 https://arxiv.org/html/2512.10286v1 ；项目主页 https://uknowsth.github.io/ShotDirector/ ；代码 https://github.com/UknowSth/ShotDirector （已开源推理代码）；权重 HuggingFace NumlockUknowSth/ShotDirector ；数据集 ShotWeaver40K 标注为 Coming Soon（未开放）

## 技术范式

- **paradigm**:
  端到端单模型生成——在一个 DiT 内一次性生成多镜头序列，通过参数级相机控制与分层「剪辑模式感知」prompt 实现导演级可控。不含 LLM 规划器、不含 agent 编排、不含自回归记忆机制。核心主张是超越「简单的顺序镜头切换」，把专业剪辑意图（技术条件 + 语义引导）显式建模进生成过程，从而产出真正电影化的转场。
- **architecture_highlights**:
  相对 Wan2.1-T2V-1.3B 的三处关键改动。（1）双分支相机注入：外参分支用 MLP 把相机外参矩阵 E 直接注入视觉 latent；Plücker 分支把每帧的像素级观察射线编码为 Plücker embedding，经卷积层处理后注入视觉 latent；两路相机信息在自注意力之前加到第 i 个镜头对应的视觉 token z_i 上。双分支设计兼顾了全局位姿的显式数值控制（外参 MLP）与像素级视角几何的稠密表达（Plücker），比单用其一更稳。（2）镜头感知掩码（shot-aware mask）：第 i 个镜头的视觉 latent z_i' 经过 DiT 注意力层时，掩码约束 query 只与其对应的上下文交互——上下文分为全局部分（整段视频首帧的 token）与局部部分（当前镜头自身 token）。这既定义了镜头边界，又把跨镜头注意力开销降到可控范围。为促进早期去噪阶段的充分全局交互，在最初若干层保持所有 token 可见，之后才启用掩码，属于分层的注意力调度策略。（3）分层剪辑模式感知 prompt：局部信息包含镜头专属描述与摄影线索，全局信息包含共享的主体属性、整体叙事与转场语义，使模型既能捕捉主体连续性，又能理解专业机位设置的语义。训练采用两阶段：第一阶段 Adam、lr=1e-4、10,000 步；第二阶段 lr=5e-5、3,000 步。

## 记忆与一致性机制

- **memory_mechanism**:
  无独立的记忆库或 KV 检索机制。跨镜头信息共享靠一种「首帧锚定式全局上下文」：全局信息被定义为整段视频第一帧的 token 集合，作为所有镜头共享的参考；配合镜头感知掩码把注意力分流为「全局锚（首帧）+ 局部（当前镜头）」两部分。这是一种极简的、常数大小的隐式记忆——所有后续镜头都回看同一个首帧，而不是维护随镜头数增长的历史状态。另有一个训练技巧：在早期去噪层不施加掩码、全 token 可见，让全局信息在低频结构形成阶段充分扩散。
- **memory_budget**:
  记忆是有界的，且界非常紧——全局上下文固定为首帧 token，规模 O(1)，不随镜头数增长；局部上下文为当前镜头自身。掩码机制使注意力复杂度显著低于全序列稠密注意力，理论上具备向更多镜头扩展的结构基础。但必须强调：论文实际只验证到 2 个镜头，随镜头数增长的显存/算力曲线未测量，作者仅表示「在更多数据下扩展到更长时序是可行的」而未实证。因此「有界记忆」目前是设计属性而非已验证的可扩展性。
- **character_consistency**:
  无专门的角色身份保持模块，也不支持参考图/身份图注入。跨镜头角色一致性依赖两条路径：其一是首帧全局 token 作为共享视觉锚，所有镜头的注意力都可回看首帧中的主体外观；其二是分层 prompt 中的全局部分显式写入「共享主体属性」，用文本约束主体外观在镜头间保持。评测上用 DINOv2 与 DreamSim 计算相邻镜头间的主体与背景平均相似度，得 0.8251。这是本方法最明确的短板：论文自陈的失败模式正是「不同主体的视觉特征相互混淆，说明模型在多主体存在时缺乏清晰的一对一对应关系」，并提出未来应引入 bounding-box 级别的更细粒度标注来解决。
- **scene_style_consistency**:
  三重手段。文本层面，分层 prompt 的全局部分承载共享主体属性、整体叙事与转场语义，统一各镜头的场景设定与调性。几何层面，所有镜头的相机位姿都以第一个镜头为参考系表达（数据构建时用 VGGT 估计相对第一镜头的旋转与平移），使多镜头处于同一坐标基准，从而在几何上约束场景一致。注意力层面，首帧 token 作为全局视觉锚被所有镜头共享。定量结果：视觉一致性（主体+背景平均，DINOv2/DreamSim）0.8251，语义一致性（ViCLIP 逐镜头特征）0.7918——这两项均略低于 SynCamMaster 的 0.8418 / 0.7949，属于本方法为换取更强转场可控性与动态性所付出的代价。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  两层机制协同。结构层面由镜头感知注意力掩码定义边界：掩码把 token 划分为不同镜头的归属组，约束每个镜头的 query 只与「全局锚（首帧）+ 本镜头局部上下文」交互，从而在注意力拓扑上刻出镜头分界。语义层面则是本文最大亮点——显式建模四类专业电影化转场：shot/reverse shot（对话场景中视角的交替正反打）、cut-in（切入同一主体的更近景别）、cut-out（切出到更宽的环境视野）、multi-angle（同一动作在不同视点间切换）。这四类转场作为可指定的语义条件写入分层 prompt 的全局部分。评测上专门设计两个指标度量边界质量：用 TransNetV2 取所有帧上的最大置信度得到 Transition Confidence Score（0.8956），以及用 VLM 分类预测转场类型并与真值比对的 Transition Type Accuracy（0.6744）。相比 ShotVerse 的 4D RoPE 位置编码路线，ShotDirector 走的是「注意力掩码 + 转场语义标签」路线，可控性更强但目前只覆盖 2 镜头。
- **per_shot_control**:
  分层结构化脚本，两级粒度。剧本级（全局）caption 承载共享主体属性、整体叙事走向与转场语义；镜头级（局部）描述包含该镜头的具体内容与摄影特征（cinematographic features）。这种分层标注结构使模型能同时捕捉主体连续性与专业机位设置的语义。数据集中的分层 caption 由 GPT-5-mini 自动生成。相比纯逐镜头 prompt，它额外把「转场意图」提升为可控字段，这是导演可控性的关键载体。
- **camera_control_granularity**:
  参数级 6-DoF 位姿 + 内参设置，是该方法明确宣称的能力（「parameter-level camera control supporting 6-DoF poses and intrinsic settings」）。具体表达为两种互补形式：显式的外参矩阵 E（经 MLP 注入）与稠密的 Plücker 射线嵌入（经卷积注入）。所有镜头位姿以第一镜头为参考坐标系表达。控制粒度可归为「6-DoF 轨迹」级别，且逐镜头独立指定；但与 ShotVerse 不同，ShotDirector 不含自动的文本到轨迹 VLM 规划器，轨迹需外部提供或从数据中取，因此在「规划解耦」这一维度上不如 ShotVerse 完整。另配有镜头感知掩码机制实现细粒度的内容控制。
- **streaming_interactive**: 离线批量生成。单次前向一次性去噪出完整的多镜头视频，不支持流式输出、不支持运行中追加 prompt、不支持在保留历史镜头的前提下续接。任何修改都需整段重新采样（单条约 15 分钟）。
- **audio_video_joint**: 否。纯视觉多镜头视频生成，不生成对白、音乐或音效，论文未涉及音频模态与跨镜头音频连续性。

## 叙事规划

- **script_decomposition**:
  不支持故事级输入的自动分解。系统输入已是分层结构化文本——剧本级 caption 加逐镜头描述加转场类型，即分镜工作需由用户或上游模块完成。数据集侧的分层 caption 由 GPT-5-mini 自动生成，可视为一条可复用的「视频→分层脚本」逆向标注管线，但推理时并无内置的「故事→分镜」正向分解能力。若需从故事级输入起步，需外接 LLM 编剧/分镜模块。
- **narrative_semantics_preservation**:
  部分具备，且是同类相机控制方法中做得较明确的。ShotDirector 显式把「剪辑模式」（editing pattern）提升为一等建模对象——四类转场各自对应明确的叙事功能：正反打服务对话交互、cut-in 强化情绪与细节、cut-out 交代环境与后果、multi-angle 增强动作可读性。分层 prompt 的全局部分包含「整体叙事与转场语义」，并用 VLM 判定的 Transition Type Accuracy（0.6744，基线 CineTrans 仅 0.3944）定量衡量模型是否真的执行了指定的剪辑意图。但这仍停留在「剪辑语法语义」层面，论文不评估因果链、情绪递进或事件后果等叙事可读性，也无类似 KathaTrace STG 的叙事语义结构。

## 训练数据

- **training_data**:
  数据集名为 ShotWeaver40K，其构建管线对短剧数据工程有直接参考价值。规模与来源：以 16K 部完整电影为原始视频源，产出 40K 条视频样本。管线分五步。第一步切分与去重：用 TransNetV2 做镜头切分，用 ImageBind 特征相似度做初步过滤。第二步粗筛：按帧率、空间分辨率、时长（保留 5–12 秒）、整体美学质量四个维度筛选。第三步精筛：计算 CLIP 特征相似度并剔除相似度大于 0.95 的镜头对（避免选到几乎相同的冗余镜头对，这一步对保证「转场确实发生了视角变化」很关键），再叠加 VLM 的连贯性检查确认两镜头属于同一叙事情境。第四步文本标注：用 GPT-5-mini 为每条精选视频生成分层 caption——剧本级全局描述加逐镜头描述，其中每条镜头描述同时包含镜头内容与摄影特征（景别、机位、运镜等），这是「镜头级摄影特征 caption」的具体含义。第五步几何标注：用 VGGT 估计相机位姿，统一表达为相对第一个镜头的旋转与平移。可迁移的经验要点：完整长片作源 → TransNetV2 自动切分 → 双层（粗筛+精筛）过滤 → CLIP 相似度上限剔除冗余对 → VLM 连贯性把关 → 大模型分层加标 → 位姿自动标注。公开状态：项目页与 GitHub 更新日志均标注 ShotWeaver40K「Coming Soon」，截至 2026年7月尚无下载链接。

## 评测

- **eval_benchmark_used**:
  无外部公开基准，全部为自建评测：90 条测试 prompt 的 2 镜头生成任务。指标体系分四组。转场质量（本文新提出）：Transition Confidence Score，用 TransNetV2 在所有帧上取最大置信度衡量切点是否清晰；Transition Type Accuracy，用 VLM 分类生成视频的转场类型并与指定真值比对，衡量导演意图是否被执行。画质：美学预测器与 MUSIQ 成像质量，以及 FVD。一致性：ViCLIP 逐镜头特征的语义一致性，DINOv2 与 DreamSim 的相邻镜头主体+背景视觉一致性。对比基线覆盖多个路线：CineTrans（转场类）、SynCamMaster（多视角相机类）、Phantom、StoryDiffusion（故事生成类）等共 8 个方法。
- **key_results**:
  优势项（转场可控性，本文主打）：Transition Confidence Score 0.8956，显著高于最强基线 CineTrans 的 0.7976；Transition Type Accuracy 0.6744，相对 CineTrans 的 0.3944 提升约 71%，是全文最大幅度的领先，证明显式建模四类剪辑模式确实让模型学会了按指定意图剪辑。画质项：FVD 68.45，优于 StoryDiffusion 的 92.21；美学 0.6374，优于 Phantom 的 0.6183。劣势项（需如实记录）：语义一致性 0.7918 略低于 SynCamMaster 的 0.7949，视觉一致性 0.8251 也低于 SynCamMaster 的 0.8418——即在纯一致性维度上并未超越专注多视角一致的方法，这与其追求更强转场变化与动态性存在内在张力。整体结论应表述为：ShotDirector 用轻微的一致性代价换取了大幅领先的转场类型可控性与更优的分布相似度（FVD）。

## 落地信息

- **inference_cost**:
  官方披露：单张 A800 GPU 上采样一条视频约需 15 分钟，显存占用约 30GB。训练：在 NVIDIA A800 上分两阶段（Adam，lr=1e-4 训 10,000 步 + lr=5e-5 训 3,000 步），具体 GPU 数量与总 GPU 小时数未披露。相比动辄数十上百卡的整体式方法，基于 1.3B 小底座使其训练与推理门槛显著更低，30GB 显存意味着单张 A100/A800 即可跑通，这是其工程可及性的主要优势。
- **product_status**:
  开源研究项目，可复现性在同类工作中较好。推理代码（generate.py）与模型权重均已发布（GitHub + HuggingFace），使用需自备 Wan2.1-T2V-1.3B 底座权重。ShotWeaver40K 数据集仍标注为待发布。仓库未声明开源许可证，商用需谨慎。无任何商业产品或在线 demo 服务。
- **limitations**:
  论文明确承认的失效模式：多主体场景下不同主体的视觉特征会相互混淆，说明模型在存在多个主体时缺乏清晰的一对一对应关系；作者提出的补救方向是引入 bounding-box 级别的更细粒度标注。范围性局限：当前工作仅限 2 镜头序列，向更长时序、更多镜头的扩展被表述为「在额外数据下可行」但完全未经验证，这是评估其实用性时最大的保留点。其他可归纳的局限：纯一致性指标上未超越 SynCamMaster；不支持故事级输入的自动分镜；无音频；离线批量、不支持流式或交互修改；不支持参考图/身份图注入；ShotWeaver40K 未开放导致数据侧不可复现；仓库无明确许可证。

## ⚠️ 未确定字段

- recurrence_distance_robustness
- reference_conditioning_modalities
- venue_type
- max_shots_duration
- base_model_and_license

---
*来源: [`results/ShotDirector.json`](../../results/ShotDirector.json)*