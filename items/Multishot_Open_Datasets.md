# 多镜头开源数据集群

> 多镜头开源数据集群（合并调研）：CI-VID / Cine250K / MuSS / AnimeShooter / MovieBench

## 基本信息

- **name**: 多镜头开源数据集群（合并调研）：CI-VID / Cine250K / MuSS / AnimeShooter / MovieBench
- **org**:
  **CI-VID**：北京智源人工智能研究院（BAAI）。**Cine250K**：复旦大学 + 上海人工智能实验室 + 上海交通大学（随 CineTrans 论文发布，作者 Xiaoxue Wu、Bingjie Gao、Yu Qiao、Yaohui Wang、Xinyuan Chen）。**MuSS**：华南理工大学（主导）+ 复旦大学 + 云南师范大学。**AnimeShooter**：香港大学 + 腾讯 PCG ARC Lab（作者 Lu Qiu、Yizhuo Li、Yuying Ge、Yixiao Ge、Ying Shan、Xihui Liu）。**MovieBench**：ShowLab（新加坡国立大学）+ 浙江大学（作者 Weijia Wu、Mingyu Liu、Zeyu Zhu、Xi Xia、Haoen Feng、Wen Wang、Kevin Qinghong Lin、Chunhua Shen、Mike Zheng Shou）
- **release_date**:
  **MovieBench** 2024年11月（arXiv v1 2024-11-22，v2 2025-03-31）→ 最早。**AnimeShooter** 2025年6月（arXiv 2025-06-03）。**CI-VID** 2025年7月（arXiv 2025-07-02）。**Cine250K** 2025年8月（随 CineTrans arXiv:2508.11484 首发，v2 2026年2月）。**MuSS** 2026年4月（arXiv v1 2026-04-26，v2 2026-05-09）→ 最新。整体呈现『2024 电影级长视频标注 → 2025 多片段交错/动漫参考 → 2026 大规模双轨电影数据』的演进
- **links**:
  **CI-VID**：论文 https://arxiv.org/abs/2507.01938 ；代码 https://github.com/ymju-BAAI/CI-VID ；数据 https://huggingface.co/datasets/BAAI/CI-VID ；CVPR 版 https://openaccess.thecvf.com/content/CVPR2026/papers/Ju_CI-VID_A_Coherent_Interleaved_Text-Video_Dataset_CVPR_2026_paper.pdf 。**Cine250K**：论文 https://arxiv.org/abs/2508.11484 （HTML https://arxiv.org/html/2508.11484）。**MuSS**：论文 https://arxiv.org/abs/2604.23789 ；代码 https://github.com/zhang-haojie/MuSS ；HF 论文页 https://huggingface.co/papers/2604.23789 。**AnimeShooter**：论文 https://arxiv.org/abs/2506.03126 ；项目主页 https://qiulu66.github.io/animeshooter/ ；代码 https://github.com/qiulu66/Anime-Shooter ；数据 https://huggingface.co/datasets/qiulu66/AnimeShooter 。**MovieBench**：论文 https://arxiv.org/abs/2411.15262 ；代码 https://github.com/showlab/MovieBench ；项目主页 https://weijiawu.github.io/MovieBench/

## 技术范式

- **paradigm**:
  均为『数据集 / 基准』而非生成方法，但服务的技术范式不同，可按输入-输出契约分为四类：（1）**TV2V 交错续接**——CI-VID，训练模型从『已有片段 + 文本』预测下一片段，直接服务自回归式多镜头生成；（2）**单序列多镜头联合生成**——Cine250K、MuSS Track 1，提供带帧级镜头标签的连续多镜头视频，服务端到端一次生成多镜头的模型（CineTrans、MultiShotMaster 一路）；（3）**参考引导的主体一致性生成（S2V）**——MuSS Track 2、AnimeShooter，提供跨镜头匹配的主体参考图，服务定制化角色的多镜头生成；（4）**层次化剧本→影片的长视频生成基准**——MovieBench，提供影片/场景/镜头三级标注与角色库，服务 agent/LLM 规划路线的端到端评测。选型建议：做记忆增强自回归选 CI-VID；做转场控制选 Cine250K；做角色定制选 AnimeShooter/MuSS；做故事级评测选 MovieBench
- **architecture_highlights**:
  五个数据集在『标注结构』上的关键设计差异（这是复用价值的核心）：**CI-VID** — 独创『交错式双层 caption』：每个片段有独立 caption，**相邻片段之间另有 joint caption 描述连续性与差异**，这使模型能同时学到片段内内容与片段间转场关系，是 TV2V 范式的数据基础。**Cine250K** — 帧级镜头标签（精确起止帧索引）+ 时序密集 caption，并**刻意只保留硬切（hard cut 占 99.58%），显式剔除渐变转场**，以获得无歧义的镜头边界监督信号，保留电影剪辑风格。**MuSS** — 双轨设计：Track 1 多镜头蒙太奇叙事、Track 2 主体一致性；两项独创机制是『**渐进式 captioning**』（先保证单镜头局部准确、再强制全局叙事连贯，以消除时空文本-视频对齐冲突）与『**跨镜头匹配**』（参考图取自与目标镜头不同的镜头，从根上消除 S2V 的 copy-paste 捷径）。**AnimeShooter** — 三级层次标注：故事级（故事线、关键场景、带参考图的主角档案）/ 段落级 / 镜头级（场景、角色、叙事 caption + 描述性 caption 双 caption），并有 AnimeShooter-audio 子集提供逐镜头同步音轨 + 音频描述 + 声源标注。**MovieBench** — 三级层次：影片级（剧情梗概 + 含头像与音色的角色库 character bank）/ 场景级（背景、前景、服装一致性）/ 镜头级（角色出场、情节点、运镜、音频与对白对齐）

## 记忆与一致性机制

- **memory_mechanism**:
  不适用（数据集本身无记忆机制）。但从『能训练出何种记忆能力』看，各数据集提供的记忆监督信号强度不同：CI-VID 的 joint caption 提供了最直接的『跨片段关系』监督，适合训练 KV-cache 检索类与自回归记忆类方法；AnimeShooter 与 MuSS 的跨镜头主体参考对提供了『实体记忆』监督，适合训练显式实体记忆库；MovieBench 的角色库（character bank）本质上是一份人工构建的『外部实体记忆』，可直接用作记忆检索方法的 ground-truth 记忆条目；Cine250K 只有镜头边界与 caption，记忆监督最弱，主要服务边界控制而非长程一致性
- **character_consistency**:
  **跨镜头角色一致性的标注支持度排序（对短剧数据管线最关键的一项）**：（1）**MuSS 最强且方法最讲究** — 通过『跨镜头匹配机制』刻意让主体参考图取自与目标镜头不同的镜头，从根本上消除 S2V 的 copy-paste 捷径，并配套提出 ACP-Var（Anti-Copy-Paste Variance）与 CP-Rate（用 DINOv2 熵检测复制率）两个反抄袭指标——这是对『模型只是把参考图贴回画面』这一行业通病的直接回应，其基线达成 CP-Rate 7.35%（最低）、ACP-Var 0.8827（最佳）、Ref-Sub.Con 78.50、Inter-Sub.Con 62.27，且**把参考保真度与镜头间一致性解耦评测**，避免二者互相掩盖。（2）**AnimeShooter** — 故事级提供主角档案与参考图，用 Sa2VA（以角色 ID/外观为 prompt）做角色分割抽取参考，InternVL 做结构完整性过滤；基线 AnimeShooterGen 达 CLIP 0.7982、DreamSim 0.3717、人工跨镜头一致性 CRC 4.72（对比 IP-Adapter+I2V 2.26、CogVideo-LoRA 2.31，优势极大）。（3）**MovieBench** — 提供影片级角色库（含人像与音色），并配套 PrecisionID / RecallID / F1-ScoreID 三个角色 ID 一致性指标，管线用目标检测选角色图 + 人脸识别 + 说话人分离；论文明确指出『在多场景中为多个角色保持 ID 一致性』是其揭示的核心挑战。（4）**CI-VID / Cine250K** — 无显式角色标注与参考图，一致性只能从 joint caption 或视觉自监督中隐式学习
- **scene_style_consistency**:
  **MovieBench** 场景级标注显式覆盖背景、前景与服装（outfit）一致性，粒度最细。**AnimeShooter** 故事级标注含关键场景，镜头级标注含场景字段，且动漫域天然风格统一（平均每故事 2.20 个场景、2.26 个主角）。**MuSS** 用 CLIP/DINO ≥0.80 的语义一致性阈值 + SigLIP ≥4.00 美学阈值做级联过滤，保证同一多镜头样本内的视觉风格不跳变；Track 1 的多维视觉逻辑评测含 Scene 与 Spatial 两个维度。**Cine250K** 保留原始电影剪辑风格且按 10 个内容类别（旅行、纪录片为主）平衡采样，风格多样但无显式一致性标注。**CI-VID** 依赖 joint caption 中对连续性与差异的自然语言描述
- **recurrence_distance_robustness**:
  **这是五个数据集的共同短板：均未提供『实体间隔 N 个镜头后复现』的显式标注或评测协议**，因此都无法直接支撑 EntityBench 式的复现距离衰减分析。可间接支撑的程度：MovieBench 因覆盖整部影片（平均 45.6 分钟）且有角色库，理论上可自行构造任意间隔的复现样本，是五者中唯一具备**长程复现分析潜力**的数据源；AnimeShooter 的段落级样本平均 56.72 秒（约 15 个镜头，按镜头级样本均长 3.85 秒推算），可支持中等距离分析；Cine250K 平均每条仅 2–5 个镜头（87.99%）、MuSS 与 CI-VID 的多镜头样本亦以短序列为主，间隔跨度不足。**若要研究复现距离鲁棒性，建议以 MovieBench 或 EntityBench 为主，本组数据集仅作训练语料**

## 多镜头核心能力

- **shot_boundary_mechanism**:
  **镜头切分工具与边界标注质量（数据管线可直接照搬的部分）**：**Cine250K 最严格** — PySceneDetect 做初切 + **TransNetV2 做渐变转场剔除与精确边界定位**，最终 99.58% 为硬切，产出帧级起止索引，是边界监督质量最高的；其代价是丢弃了所有渐变/叠化转场，训不出软转场能力。**MuSS** — 级联过滤管线含 RAFT 光流做运动过滤，配合 VideoCLIPXL 评分（阈值 ≥0.20）保证切分后片段的文本-视频对齐质量。**AnimeShooter** — PySceneDetect 分割 + InternVL 结构完整性校验。**CI-VID** — 以『连贯片段序列』为单位组织，每个样本天然含多个片段边界，边界由 joint caption 在语义层面标注。**MovieBench** — 镜头级标注含运镜描述，边界来自 LSMDC 原有的镜头切分 + 音频描述对齐。**实践建议：TransNetV2 + PySceneDetect 双阶段（Cine250K 方案）是当前多镜头数据构建的事实标准**，MultiShotMaster 亦采用 TransNetV2
- **per_shot_control**:
  各数据集提供的逐镜头文本粒度：**CI-VID** — 逐片段独立 caption + 相邻片段 joint caption（双层，最适合训练逐片段可控生成）。**Cine250K** — 整段的时序密集 caption（平均 148.79 词）+ 各镜头独立的镜头级 caption（LLaVA-NeXT 生成），双层。**MuSS** — 两阶段渐进式：先 Qwen3-VL-32B-Instruct 生成单镜头细粒度描述，再由 VLM 扮演『导演助理』做多镜头连贯聚合，强制实体首次出现时初始化、后续保持上下文一致与结构化格式——**这套『先局部准后全局连贯』的两阶段 captioning 是解决『全局 caption 与逐镜头 caption 互相冲突』问题的最佳实践，对短剧数据管线参考价值最高**。**AnimeShooter** — 镜头级同时给叙事 caption（平均 10.62 词）与描述性 caption（平均 30.8 词）双路，共 41.42 词，叙事/视觉分离的设计便于分别驱动剧本理解与画面生成。**MovieBench** — 镜头级含角色出场、情节点、运镜、对白对齐，是唯一把对白显式挂到镜头上的
- **camera_control_granularity**:
  **MovieBench 最强** — 镜头级标注显式包含运镜（camera movements）描述，可支撑镜头语言学习。**MuSS** — 源自 3,000+ 部电影，含复杂蒙太奇转场，caption 中隐含摄影语言，但无结构化的运镜标签体系。**Cine250K** — 保留电影剪辑风格，caption 时序密集可能提及运镜，但无独立运镜字段。**CI-VID / AnimeShooter** — 无显式相机标注。**五者均无 6-DoF 相机轨迹标注**，若需轨迹级相机控制应转向 ShotWeaver40K（ShotDirector 发布，含镜头级摄影特征 caption）或 RealEstate10K/DL3DV 一类的位姿数据集
- **max_shots_duration**:
  **CI-VID**：341,550 个样本（训练 334k + 测试 8k），每样本为一段连贯片段序列。**Cine250K**：25 万条视频-文本对，平均时长 10.75 秒，87.99% 含 2–5 个镜头（多数为 2–3 镜头）——**镜头数上限偏低是其主要局限**。**MuSS**：70 万个视频片段、1,000+ 小时、720P@16fps（训练用 832×480），其中 30,000+ 条为专业标注的多镜头片段。**AnimeShooter**：29K 个视频（平均 286.57 秒）、148K 个故事级样本（平均 56.72 秒）、**2.2M 个镜头级样本（平均 3.85 秒）**，是五者中镜头总量最大的。**MovieBench**：**91 部影片（训练集 85 部 / 测试集 6 部）**，平均单片 45.6 分钟，是唯一覆盖完整影片长度的。注：GitHub 页面提到的「160 部」指的是源数据集 LSMDC 的影片总量，非 MovieBench 自身规模，此前的口径冲突已澄清。**汇总选型**：要镜头数量选 AnimeShooter（2.2M 镜头）；要单序列镜头数与叙事跨度选 MovieBench；要电影级画质与规模选 MuSS；要转场精度选 Cine250K；要交错续接监督选 CI-VID
- **streaming_interactive**:
  不适用（均为离线静态数据集，无流式或交互式生成模式）。仅 CI-VID 的 TV2V 交错格式在**数据组织形式上**天然适配流式/自回归训练——样本本身就是『前序片段 + 文本 → 下一片段』的序列，可直接切成因果训练样本，这也是 ShotStream、CausalCine 一类流式方法偏好该数据格式的原因

## 叙事规划

- **script_decomposition**:
  **AnimeShooter 与 MovieBench 支持故事级输入，其余三者不支持**。AnimeShooter 的故事级标注提供完整故事线、关键场景与主角档案，可直接支撑『故事 → 分镜』的训练与评测；MovieBench 的影片级提供剧情梗概（来自 IMDb 剧情简介，经 LLM 自动标注）与角色库，三级层次天然对应『剧本 → 场景 → 镜头』的分解结构，是五者中最贴近真实影视工业流程的。CI-VID、Cine250K、MuSS 的最高层级只到『一段多镜头视频 + 全局 caption』，无故事级抽象，适合训练但不适合做故事级规划的评测
- **narrative_semantics_preservation**:
  **整体薄弱，无一采用 KathaTrace 式的 STG（语义轨迹坍缩）类指标**。相对较好的是：**MuSS** 提出『多维视觉逻辑』（Multi-Dimensional Visual Logic）评测，含 Scene / Casting / Action / Spatial 四个维度（基线得分分别为 3.84 / 3.96 / 3.12 / 3.05），并强调数据构建时追求『真实叙事逻辑』（authentic narrative logic），且做了与 **15 位专业电影从业者的人工相关性研究，Spearman ρ=0.826**，是本组中评测可信度论证最扎实的；但其维度仍偏视觉逻辑，未直接测转场的因果/情绪/后果可读性。**MovieBench** 用完整性（completeness）与幻觉率（hallucination rate）间接触及叙事忠实度。**CI-VID** 的 joint caption 描述『连续性与差异』，在数据层面编码了转场语义，但评测端只有人工/VLM/相似度三类通用评估。**结论：若研究目标是转场语义可读性，本组数据集需与 KathaTrace 的 STG 协议或 EntityBench 组合使用**

## 评测

- **eval_benchmark_used**:
  **MuSS 的 Cinematic Narrative Benchmark**（本组中最完备的评测设计）：双轨——Track 1 叙事有效性（VideoCLIP 子镜头文本对齐 + Scene/Casting/Action/Spatial 四维视觉逻辑 + 光流时序动态）；Track 2 主体一致性（参考保真度与镜头间一致性**解耦**评测 + ACP-Var 反抄袭方差 + 基于 DINOv2 熵的 CP-Rate 复制率检测）；并做了 15 位专业电影从业者的人工相关性研究（Spearman ρ=0.826）。**MovieBench**：四项评测任务——文生关键帧/故事板、身份定制长视频生成、关键帧条件视频生成、音频驱动说话人生成；指标为 PrecisionID / RecallID / F1-ScoreID（角色一致性）+ Inception Score / FID（通用画质）+ 完整性与幻觉率。**CI-VID**：三位一体评测套件——人工评测、VLM 评测、相似度评测。**AnimeShooter**：CLIP、DreamSim、人工跨镜头一致性 CRC。**Cine250K**：随 CineTrans 论文评测，无独立基准
- **key_results**:
  **MuSS 基线（Track 1 叙事有效性）**：用 MuSS 增强训练的模型取得最高多维视觉逻辑分——Scene 3.84 / Casting 3.96 / Action 3.12 / Spatial 3.05；可见 Casting（选角一致性）与 Scene 得分明显高于 Action 与 Spatial，说明**动作逻辑与空间连贯仍是多镜头生成最薄弱环节**。**MuSS（Track 2 主体一致性）**：Ref-Sub.Con 78.50（最高）、Inter-Sub.Con 62.27、ACP-Var 0.8827（最佳反抄袭）、CP-Rate 7.35%（最低复制率）；参考保真度（78.50）显著高于镜头间一致性（62.27），量化印证了『模型更擅长贴合参考图而不擅长在镜头间自洽演化』这一失败模式。**AnimeShooterGen**：CLIP 0.7982 / DreamSim 0.3717 / 人工 CRC 4.72，对比 IP-Adapter+I2V（0.7914 / 0.3941 / 2.26）与 CogVideo-LoRA（0.7332 / 0.4886 / 2.31）——**注意自动指标差距很小（CLIP 仅差 0.007）但人工评分差距巨大（4.72 vs 2.26，约 2 倍），强烈提示 CLIP 类指标对跨镜头一致性区分度不足，不应作为主指标**。**MovieBench**：核心结论是揭示了『在多场景中为多个不同角色同时保持 ID 一致性』这一未解挑战。**CI-VID**：341,550 样本规模本身即为主要贡献

## 落地信息

- **limitations**:
  **共性局限（本领域的结构性空白）**：（1）**均无实体复现距离标注**，无法直接支撑长程一致性衰减分析，需配合 EntityBench；（2）**均未采用转场语义可读性指标**（KathaTrace 式 STG），评测仍以视觉一致性为中心，存在『视觉一致性刷高但叙事讲不通』的盲区；（3）**多镜头 + 音频的开源数据严重不足**——仅 AnimeShooter-audio 与 MovieBench 有音频标注，且前者限动漫域、后者限授权访问，这直接导致多镜头音视频联合生成工作普遍自建私有数据；（4）**均无 6-DoF 相机轨迹标注**；（5）**版权与可再分发性普遍受限**——五者中无一可无条件商用（CI-VID 非商业、AnimeShooter CC BY-NC、MuSS 待定、Cine250K 仅研究、MovieBench 需授权），对产业落地是实质障碍；（6）**链接失效风险**——MuSS/AnimeShooter/Cine250K 均采用『发 ID 不发视频』模式，随时间推移可复现性递减。**个体局限**：Cine250K 只保留硬切、丢弃全部渐变转场，训不出软转场；且单条仅 2–5 镜头，叙事跨度不足。MuSS 论文与仓库的许可/发布口径冲突，且数据本体未放出。AnimeShooter 限动漫域，向真人短剧的域迁移有效性未验证。MovieBench 规模最小（91 部影片、训练 85/测试 6、约 69 小时）、授权门槛最高，且测试集仅 6 部影片，评测统计效力有限。CI-VID 无角色标注与参考图，不支持主体定制训练，且 6.97 TB 的体量对中小团队有门槛

## 其他信息

- **uncertain_notes**: venue_type: Cine250K（CineTrans）与 AnimeShooter 的 OpenReview 录用状态未能核实（OpenReview 页面需人机验证）；MuSS 未见录用信息
  memory_budget: AnimeShooter 与 Cine250K 的官方总存储体积未在论文中给出，文中数值为按平均时长×条数推算
  audio_video_joint: AnimeShooter-audio 子集的具体规模（条数/时长）论文未给出
  base_model_and_license: MuSS 论文声称 CC BY 4.0，但 GitHub 仓库写明许可仍在敲定中，二者冲突；MovieBench 未明示许可；Cine250K 无永久公开仓库链接
  training_data: Cine250K 的实际下载渠道与可获取性未验证；MuSS 数据本体截至 2026-07-30 未放出
  inference_cost: 各数据集重建管线的 GPU 小时 / API 调用成本均未披露
  product_status: 为 2026-07-30 快照，MuSS 与 MovieBench 处于活跃发布过程中，状态可能已变化
  reference_conditioning_modalities: 各数据集均未明确定义参考输入的数量上限，为按标注结构推断

## ⚠️ 未确定字段

- venue_type
- memory_budget
- audio_video_joint
- base_model_and_license
- training_data
- inference_cost
- product_status
- reference_conditioning_modalities

---
*来源: [`results/Multishot_Open_Datasets.json`](../../results/Multishot_Open_Datasets.json)*