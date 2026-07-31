# 横向对比 · 叙事规划

[← 返回索引](../index.md)

## script_decomposition

> 故事/脚本到分镜的分解方式，是否支持故事级输入

| 条目 | 值 |
|---|---|
| [MultiShotMaster](../items/MultiShotMaster.md) | 不含故事级 LLM 规划或自动分镜。系统输入本身就是已分解好的结构化脚本（全局 caption + 逐镜头 caption + 每镜头帧数 + 可选参考图/bbox），故事到分镜的分解需由用户或外部 LLM 完成。训练数据侧的分镜标注则由自动管线（TransNetV2 切分 + Gemini-2.5 层次化 caption）完成 |
| [ShotStream](../items/ShotStream.md) | 不含 LLM 剧本规划智能体。输入为分层文本（全局叙事 caption + 逐镜头 caption），故事到分镜的分解由用户或外部模型完成；流式模式下用户可边看边写下一镜头 prompt，相当于把分镜决策交互式地交还给人。评测 prompt 由 Gemini 2.5 Pro 合成，训练数据的分层标注亦为自动管线产出 |
| [CausalCine](../items/CausalCine.md) | 不含 LLM 剧本规划智能体。输入即为逐镜头 prompt 序列，且可增量给出——故事到分镜的分解由用户在交互中实时完成，这恰是『在线导演』范式的意图：把分镜决策权交还给人，而非交给自动规划器。评测用的 100 条多镜头 prompt 由 Gemini 2.5 Pro 生成 |
| [StoryMem](../items/StoryMem.md) | 支持故事级输入但不含自动分镜规划器。系统输入是已分解好的故事脚本（story script）——由若干条镜头级文本描述加 scene-cut 指示符构成；故事到分镜的分解需由用户或外部 LLM 完成。ST-Bench 的 30 个故事脚本即为该格式的示例集，可作为脚本编写规范参考。框架另『自然支持』定制化故事生成应用（以参考图为记忆种子做主体定制） |
| [Memento](../items/Memento.md) | 支持故事级输入但不含自动分镜规划器。输入为 JSON 格式的多场景故事脚本（逐镜头描述 + 角色外观规格 + camera cut 标记），故事到分镜的分解需由用户或外部 LLM 完成。训练数据侧则有完整的三阶段自动 captioning 管线负责从长视频反向生成该结构（见 training_data） |
| [Echo-Forcing](../items/Echo_Forcing.md) | 不支持故事级输入，无脚本到分镜的自动分解能力。用户必须自行提供逐段prompt序列并手工标注转场类型与时长，方法本身不含LLM规划器或分镜生成模块。若要接入故事级输入，需要在上游额外串接一个规划模块 |
| [FilmWeaver](../items/FilmWeaver.md) | 不支持故事级输入与自动分镜分解。框架接受的是已经拆好的逐镜头prompt序列，不含LLM规划器。若需从故事级文本出发，需要在上游自行串接分镜规划模块。评测所用的20个叙事场景是作者手工构造的 |
| [Long Context Tuning](../items/Long_Context_Tuning_LCT.md) | 不支持故事级输入与自动分镜。模型接受的是已拆解好的「全局场景描述 + 逐镜头描述」，不含LLM规划器或脚本分解模块。项目主页展示的交互式创作流程中，分镜决策由人类创作者逐镜头做出 |
| [ShotAdapter](../items/ShotAdapter.md) | 不支持故事级输入与自动分镜分解。用户需自行提供逐镜头prompt及各镜头时长，无LLM规划器或脚本分解模块 |
| [HoloCine](../items/HoloCine.md) | 不支持故事级输入的自动分解。模型接受的是已写好的分层prompt（全局描述 + 各镜头描述 + [shot cut] 分隔），不含LLM规划器或脚本到分镜的自动转换模块。实践中通常需要用户或上游LLM先把故事拆成这种分层格式。仓库计划中的首帧输入、关键帧输入功能属于视觉条件扩展而非脚本分解 |
| [ShotVerse](../items/ShotVerse.md) | 不具备故事级输入到分镜的自动分解能力。系统输入已经是分层文本——全局 prompt 加上一组逐镜头 prompt，即假定分镜工作已由用户或上游完成。ShotVerse 承担的是「已有镜头级文本 → 电影化相机轨迹 → 视频」这一段，其 VLM 规划器规划的是相机运动而非叙事结构。若要接入故事级输入，需要外挂 LLM 剧本分解模块。这是它与 ViMax、Camera Artist 等 agent 类系统的分工差异。 |
| [ShotDirector](../items/ShotDirector.md) | 不支持故事级输入的自动分解。系统输入已是分层结构化文本——剧本级 caption 加逐镜头描述加转场类型，即分镜工作需由用户或上游模块完成。数据集侧的分层 caption 由 GPT-5-mini 自动生成，可视为一条可复用的「视频→分层脚本」逆向标注管线，但推理时并无内置的「故事→分镜」正向分解能力。若需从故事级输入起步，需外接 LLM 编剧/分镜模块。 |
| [Auteur](../items/Auteur.md) | 不支持故事级输入。系统输入是描述动作与取景的单条自然语言 prompt，内部的「分解」仅指两阶段因子分解——先把 prompt 解析为演员动作 DSL P_act，再据此生成相机 DSL P_cam。这是动作与相机的模态分解，不是故事到分镜的叙事分解。无编剧、无场景划分、无镜头列表生成能力，需外接分镜模块才能用于叙事级视频创作。 |
| [ViMax](../items/ViMax.md) | 能力最强的一项，支持三档故事级输入。（1）Idea2Video：几句话的高层创意，如「一个侦探在小镇上破解谜案」。（2）Novel2Video：完整小说。（3）Script2Video：已有的剧本草稿。分解流程：先由编剧 Agent 产出结构化剧本 S，含场景描述、角色对白与叙事推进；再由分层叙事引擎递归分解为「主要故事事件 → 构成场景 → 详细镜头规格」三级；全程由 RAG 索引原始素材并检索相关上下文，为局部规划注入全局叙事语境，避免长篇输入下的情节遗忘与前后矛盾。这套「递归分解 + RAG 全局锚定」的组合正是其处理小说级长输入（100 子分镜）的核心。 |
| [FilmAgent / MovieAgent](../items/FilmAgent_MovieAgent.md) | 两者都支持故事级甚至一句话创意级输入，这是该路线相对端到端模型的核心优势。FilmAgent 的分解链路为：头脑风暴创意 → 结构化故事大纲与角色档案 → 分场剧本（台词 + 动作） → 分镜表（站位 + 动作标签 + 机位标签），三阶段之间用 Critique-Correct-Verify 与 Debate-Judge 做质量闭环。MovieAgent 的分解链路为：剧本梗概 → Director Agent 切分 sub-script → Scene Plan Agent 定义场景与边界 → Shot Plan Agent 展开镜头级细节，每层内部走五段式 CoT 并保留推理轨迹以便追溯与调试。VideoDirectorGPT 的分解更浅：单个 prompt → GPT-4 生成 video plan（分场描述 + 实体布局 + 背景 + 一致性分组）。 |
| [Camera Artist](../items/Camera_Artist.md) | 支持故事级输入，是本方法的基本能力。用户提供故事大纲 O，导演 Agent 通过结构化思维链提示在题材、角色身份与故事线三个维度上扩写剧本级叙事 S，并将其分解为有序场景序列；随后摄影镜头 Agent 对每个场景递归展开为镜头序列，形成剧本-场景-镜头三层分层分镜。相比 ViMax 支持完整小说输入并配备 RAG 全局锚定，Camera Artist 的输入粒度停留在故事大纲级别，无长文本检索增强机制，处理长篇原著的能力较弱。 |
| [CineDance](../items/CineDance.md) | 支持纯文本（T2AV）的故事级输入，DARC 课程的目的正是让模型摆脱参考帧脚手架、实现纯文本条件推理。真正的分解工作发生在数据构建阶段而非推理阶段：film-theory-guided narrative parsing 把 TransNetV2 切出的原子镜头按电影理论（多机位连贯、交叉剪辑、因果动作、蒙太奇）自底向上分组成有叙事结构的序列，从而让训练数据本身携带“故事如何被分解为镜头”的先验。推理时用户需自行提供分层结构化 prompt；论文未提供从一句话故事自动生成该结构化 prompt 的 agent 或 LLM 前端（对比 MAVIN 的三阶段多智能体脚本流水线）。 |
| [MAVIN](../items/MAVIN.md) | 支持自由文本的故事级输入，由三阶段多智能体脚本流水线（用现成的 Qwen3-Omni 实现）完成分解：①Structure Parser（结构解析器）——抽取全局场景属性，拆解每个镜头的边界，识别离散的角色集合，抽取各角色的对白区间；②Identity Aligner（身份对齐器）——把角色接地到具体身份，整合用户可选提供的视觉与音频参考；③Narrative Refiner（叙事精修器）——丰富镜头级的动作事件、镜头语言与对白，产出最终的分层 caption。这条流水线把 agent 路线的“故事级输入能力”与端到端模型的“时序精确执行能力”接在了一起，是 MAVIN 相对纯端到端工作（如 UnityShots 需用户自行提供逐镜头 caption）的实用性优势。 |
| [EntityBench + EntityMem](../items/EntityBench_EntityMem.md) | 基准的脚本不是 LLM 凭空生成的，这是其相对既有基准的重要方法论改进。作者明确论证：靠纯 LLM 提示很难构造出实体动态自然的多镜头脚本（跨镜头调度实体、保证合理的出现模式、多样的交互与连贯的场景结构仍是开放难题），因此 EntityBench 从真实叙事媒体反向导出脚本。数据漏斗：10 万条原始素材片段 → 质量过滤（按视觉清晰度、美学、运动质量）保留 45,589 条（46%）→ 内容过滤 831 → 606 个 episode（73%）→ 窗口选择 55,142 → 2,491 个镜头（5% 保留率）。之后再用 LLM 做脚本精修：润色描述、丰富动作、矛盾校验。方法侧，EntityMem 的 Layout Agent 负责把叙事动作翻译为关键帧布局（含多关键帧的动作递进），是从“文字动作”到“视觉构图”的分解。 |
| [KathaTrace](../items/KathaTrace.md) | 支持完整的故事级输入，这是其相对多数视频基准的显著优势：输入是完整的古典叙事文本（整篇寓言/故事），由管线自动分解为 5 个结构化场景 + 4 个转场，并为每个转场抽取六元组源侧语义字段（动作/因果/意图/情绪/后果/寓意）。可恢复性问题（recoverability questions）与其标准答案、可接受答案集（accepted-answer sets）一并生成。分解结果经人工校验，校验项覆盖源场景忠实度、场景顺序、转场有效性、QA 可答性、可接受答案覆盖度、歧义标记、寓意目标一致性与对比变体有效性，人工一致性 Fleiss κ = 0.845 |
| [多镜头开源数据集群](../items/Multishot_Open_Datasets.md) | **AnimeShooter 与 MovieBench 支持故事级输入，其余三者不支持**。AnimeShooter 的故事级标注提供完整故事线、关键场景与主角档案，可直接支撑『故事 → 分镜』的训练与评测；MovieBench 的影片级提供剧情梗概（来自 IMDb 剧情简介，经 LLM 自动标注）与角色库，三级层次天然对应『剧本 → 场景 → 镜头』的分解结构，是五者中最贴近真实影视工业流程的。CI-VID、Cine250K、MuSS 的最高层级只到『一段多镜头视频 + 全局 caption』，无故事级抽象，适合训练但不适合做故事级规划的评测 |
| [Veo 3.1 + Flow](../items/Veo_3_1_Flow.md) | 无自动的「故事 → 分镜」分解能力。模型本身不接受故事级长文本输入并自动切分镜头。分解由三种方式完成：(1) 人工——用户自己写每个片段的 prompt，或在单个 8 秒片段内手写时间戳分段 prompt；(2) Flow 工作流——在 project 内先用 Ingredients（素材库）确立角色/场景/风格，再逐镜头生成，用 Extend / Jump to 推进叙事，最后在 Scenebuilder 里排序、裁剪、预览、导出；(3) 借助外部 LLM（如 Gemini）先把剧本拆成分镜 prompt 再逐条投喂——这是社区通行做法但不是官方内建管线。Flow 的 “Jump to” 是最接近「叙事自动衔接」的功能：由 Gemini 理解上一片段结尾再生成下一镜头。I/O 2026 之后 Flow 进一步支持在产品内 “vibe code” 自定义创作工具，并接入 Gemini Omni Flash 做会话式编辑。 |
| [LTX-2.3](../items/LTX_2_3.md) | **无**。LTX-2.3 不接受故事级输入，也不做任何脚本到分镜的分解——输入就是单个 200 词以内的镜头描述。唯一沾边的是 enhance_prompt 自动提示词增强参数（扩写单条 prompt，非叙事分解）。故事分解必须在应用层完成：LTX Studio 产品线提供分镜工具（属于平台功能，不是开源模型能力）；社区 ComfyUI「Movie Builder」工作流用 Qwen / Gemma 做场景规划与提示词序列生成后再逐镜头调用模型；学术侧 Script-a-Video 提出 MTSS 结构化多镜头脚本作为 LTX-2 的上游表示 |

*⚠️ 3 个条目该字段不确定，未列出*

## narrative_semantics_preservation

> 是否评估/优化转场的语义可读性（因果/情绪/后果），而非仅视觉一致性（参考KathaTrace的STG）

| 条目 | 值 |
|---|---|
| [MultiShotMaster](../items/MultiShotMaster.md) | 部分涉及但不深入。评测中设有 Narrative Coherence 一项，由 Gemini-2.5 从 4 个维度对生成结果打分（属 LLM 主观评分），得分 0.472，实际略低于基线 CineTrans 的 0.496。未针对转场的因果/情绪/后果语义做专门优化，也未采用 KathaTrace 的 STG（语义轨迹坍缩）类指标，仍以视觉一致性与切点精度为主要优化目标 |
| [ShotStream](../items/ShotStream.md) | 未做专门评估或优化。评测指标集中在视觉侧（镜头内/镜头间一致性、Shot Cut Accuracy、文本对齐、美学质量），不含转场的因果/情绪/后果等语义可读性维度，未使用 KathaTrace 的 STG 类指标。全局 caption 描述 narrative arc 属于隐式的叙事约束，但无对应的量化验证 |
| [CausalCine](../items/CausalCine.md) | 未做专门评估或优化。评测指标全部落在视觉与文本对齐侧（美学分、ViCLIP 文本对齐、DINO/CLIP 镜头内一致性、DINOv2 镜头间一致性、Shot-Cut Accuracy），不含转场的因果/情绪/后果等语义可读性维度，未采用 KathaTrace 的 STG 类指标。基准的 prompt 类别设计（角色再现、场景切换、正反打、视角变化、时间跨度）体现了对叙事结构的关注，但考察的仍是视觉一致性而非语义连贯 |
| [StoryMem](../items/StoryMem.md) | 未做专门评估或优化。ST-Bench 的三类指标（美学质量、prompt 遵循度、跨镜头一致性）全部落在视觉与文本对齐层面，不含转场的因果/情绪/后果等语义可读性维度，未采用 KathaTrace 的 STG 类指标。补充了用户研究作为主观质量的佐证，但同样未针对叙事语义设维度 |
| [Memento](../items/Memento.md) | 未做专门评估或优化。评测维度全部为视觉与语义对齐类（美学质量、故事级/镜头级语义一致性、背景一致性、镜头内/镜头间/场景间主体一致性），不含转场的因果/情绪/后果等叙事语义可读性指标，未采用 KathaTrace 的 STG 类方法。story-level semantic consistency 指标衡量的是生成结果与全局故事描述的语义对齐，而非转场本身的叙事可读性 |
| [Echo-Forcing](../items/Echo_Forcing.md) | 部分涉及但不充分。作者确实把转场质量单独拎出来做了评测——为smooth transition、hard cut、scene recall三类交互模式各建立独立评测子集，并以text consistency（文本一致性）为核心指标衡量转场后是否正确响应新语义。这已超出「纯视觉一致性」的范畴，触及了转场的语义可读性。但评测仍停留在「转场后画面是否符合新prompt描述」这一层，并未像KathaTrace的STG那样评估因果关系、情绪递进、动作后果等叙事语义维度 |
| [FilmWeaver](../items/FilmWeaver.md) | 未做。评测指标全部是视觉一致性与文本对齐层面（角色一致性、整体一致性、Inception Score、角色对齐），没有针对转场语义可读性、因果关系、情绪递进、动作后果的评估或优化。这是该工作相对KathaTrace类叙事语义评测路线的明显空白 |
| [Long Context Tuning](../items/Long_Context_Tuning_LCT.md) | 未做。评测集中在VBench类视觉质量指标与以跨镜头一致性为主要考量的人工排序，没有针对转场语义可读性、因果链、情绪递进或动作后果的评估与优化。「可控场景插值」任务提到了中间镜头的「语义连贯性（semantic coherence）」，但这是定性演示而非量化评测维度 |
| [ShotAdapter](../items/ShotAdapter.md) | 未做。评测指标为身份一致性（DINOv2）、背景一致性、文本对齐（ViCLIP）与人工偏好，全部属于视觉一致性与文本对齐层面，未涉及转场的因果关系、情绪递进或动作后果等叙事语义可读性的评估或优化 |
| [HoloCine](../items/HoloCine.md) | 未做，且这恰是论文自述的核心失效模式所在。评测指标（转场控制、镜头间一致性、镜头内一致性、Shot Cut Accuracy）全部属于视觉一致性与切镜精度层面，未评估因果关系、情绪递进或动作后果。论文明确承认模型「无法渲染动作改变物体状态后的逻辑后果（fails to render logical consequences when actions alter object states）」，典型例子是：前一镜头把水倒进杯子，后一镜头却重新生成了一个空杯子——即模型优先保证视觉一致性（杯子长得一样）而牺牲了因果推理（杯子里应该有水了）。这一失效模式精准印证了fields中「转场语义可读性 vs 纯视觉一致性」这一区分的必要性，也是KathaTrace的STG类叙事语义评测所针对的问题 |
| [ShotVerse](../items/ShotVerse.md) | 部分具备，但聚焦于「电影语法语义」而非「叙事因果语义」。论文用 VLM 评分与用户研究评估四个电影性维度：运动类型恰当性（4.447）、运动时长恰当性（4.304）、主体强调与显著性（4.426）、电影化节奏（3.384），这些衡量的是运镜是否符合专业摄影意图。但不评估转场的因果关系、情绪递进或事件后果等叙事语义可读性，也没有类似 KathaTrace 的 STG 那样的叙事语义图结构。可以说它优化的是「拍得像不像电影」，而非「故事讲没讲通」。 |
| [ShotDirector](../items/ShotDirector.md) | 部分具备，且是同类相机控制方法中做得较明确的。ShotDirector 显式把「剪辑模式」（editing pattern）提升为一等建模对象——四类转场各自对应明确的叙事功能：正反打服务对话交互、cut-in 强化情绪与细节、cut-out 交代环境与后果、multi-angle 增强动作可读性。分层 prompt 的全局部分包含「整体叙事与转场语义」，并用 VLM 判定的 Transition Type Accuracy（0.6744，基线 CineTrans 仅 0.3944）定量衡量模型是否真的执行了指定的剪辑意图。但这仍停留在「剪辑语法语义」层面，论文不评估因果链、情绪递进或事件后果等叙事可读性，也无类似 KathaTrace STG 的叙事语义结构。 |
| [Auteur](../items/Auteur.md) | 否。评测完全集中在取景几何的合规性——朝向对齐 F-Ori、三分法构图 F-RoT、景别符合度 F-Scale、俯仰角准确度 F-Tilt、荷兰角准确度 F-Roll，以及演员出框率 Out-Rate。不评估因果关系、情绪递进、事件后果等叙事语义可读性，也无转场语义概念（因为不建模转场）。可以说 Auteur 优化的是「这一个镜头拍得规不规范」，完全不触及叙事层面。 |
| [ViMax](../items/ViMax.md) | 是，且评测覆盖最完整。专门设计了六项 1–5 分的叙事规划指标：角色行为一致性 CBC、叙事连贯性 NC、情节节奏与韵律 PPR、视觉具体性与镜头可用性 VSU、场景转场与连续性质量 STQ、叙事忠实度 NF。这套指标直接针对因果、节奏、转场语义等叙事可读性维度，而非仅视觉一致性，与 KathaTrace 的 STG 思路同源。在小说转视频规划任务上六项均分 4.107，优于 AniMaker 3.827、MovieAgent 3.533、RAG-Anything 3.062。此外人工评测中的语义遵从 SF 指标也直接衡量生成内容对叙事意图的忠实度。 |
| [FilmAgent / MovieAgent](../items/FilmAgent_MovieAgent.md) | 有叙事层面的评估，但停留在整体主观打分，未做转场语义的细粒度建模或专门指标。FilmAgent 的人评包含 plot coherence（情节连贯性）维度；MovieAgent 的人评包含 Narrative Coherence（叙事连贯性）与 Script Faithfulness（剧本忠实度）维度。两者都没有 KathaTrace 式的语义轨迹坍缩（STG）指标，也不单独评估转场的因果、情绪或后果可读性。反过来看，由于镜头内容由 LLM 按剧本显式规划、每镜的叙事功能在规划阶段就被写死，该路线在“转场语义是否可读”上先天优于纯视觉一致性驱动的端到端模型——但这一优势并未被作者量化。 |
| [Camera Artist](../items/Camera_Artist.md) | 部分具备。RSG 机制的设计目标就是显式强化「镜头到镜头的叙事连续性」，通过条件于前一镜头上下文并区分场景起点/中点/终点三类镜头来组织叙事推进，这在动机层面直接指向叙事语义而非仅视觉一致。评测侧有相应支撑：VLM 打分的剧本一致性 3.90、运镜一致性 3.55，用户研究的剧本一致性 4.28、真实电影相似度 4.12。但仍缺少针对因果关系、情绪递进、事件后果等叙事语义可读性的专门指标（对比 ViMax 的 CBC/NC/PPR/STQ/NF 六项量表），评估深度明显不及。 |
| [UnityShots](../items/UnityShots.md) | 有叙事层面的评测维度但无专门的语义转场指标。基准中的 Narrative Coherence（NC）与 Story consistency 两项由 Gemini 与人类评分者打分，覆盖“故事是否讲得通”这一层；此外切点类型先验（first/continue/hard）在建模层面区分了“连续动作的接续”与“硬切”，可视为对转场语义的粗粒度显式建模。但没有 KathaTrace 式的语义轨迹坍缩（STG）指标，也未按因果、情绪、后果等维度拆解转场的语义可读性，因此无法回答“视觉连贯但叙事语义是否消失”这一问题。 |
| [CineDance](../items/CineDance.md) | 有 Narrative Continuity 评测维度，但其内涵是视觉层面的连续性（Identity Continuity 用 ArcFace、Scene Continuity 用 DINOv2），而非叙事语义层面；另有 Shot Structure Response 维度检验镜头结构的结构性正确。因此 CineBench 度量的是“视觉上是否连贯、结构上是否对”，不度量“转场在因果、情绪、后果上是否可读”，没有 KathaTrace 式的语义轨迹坍缩（STG）指标。不过数据构建阶段的电影理论指导分组（因果动作、蒙太奇模式）在训练数据层面注入了叙事语义先验，这是该工作在语义保持上的间接贡献。 |
| [MAVIN](../items/MAVIN.md) | 有叙事遵循度的评测但无专门的语义转场指标。用户研究设有 Audio Narrative Adherence（音频叙事遵循，偏好率 66.4%）与 Video Narrative Adherence（视频叙事遵循，64.6%）两个维度，均大幅领先基线（3–9%）；自动指标中的 Time Alignment Metric for Speech（0.8104）度量语音是否落在剧本指定的时间区间。但没有 KathaTrace 式的语义轨迹坍缩（STG）指标，不按因果、情绪、后果等维度拆解转场语义。值得注意的是，MAVIN 的三级 caption 结构本身把“全局剧情推进”显式建模为 global caption，这在架构层面为叙事语义提供了一个持续作用的条件通道，理论上比只有逐镜头 prompt 的方法更有利于语义连贯——但作者未对此单独做消融验证。 |
| [EntityBench + EntityMem](../items/EntityBench_EntityMem.md) | 无。评测聚焦实体一致性与动作正确性——动作维度设 action_overall、action_subject（主体身份是否正确）、action_interaction（交互是否正确）三项，由 LLM 判读六帧带边界框的网格图。但不含 KathaTrace 式的语义轨迹坍缩（STG）指标，不按因果、情绪、后果等维度评估转场语义的可读性。也就是说，EntityBench 回答“角色是不是同一个人、动作对不对”，但不回答“这个转场在叙事上讲不讲得通”。二者在评测维度上互补。 |
| [KathaTrace](../items/KathaTrace.md) | 这正是本工作的全部核心贡献，也是其在整个多镜头调研谱系中的独特位置。六个评分维度 K_QA = {action, causal, emotional, consequence, temporal, moral}：动作可见性、因果恢复、情绪状态变化、结果/后果恢复、事件时序恢复、寓意语义目标。相比只做视觉一致性的既有基准，KathaTrace 是首个把『转场的因果、情绪、后果是否还能被读出来』量化为单一可比指标（STG）的工作，并进一步证明该指标可行动——用它做重排序与桥接修复能真实降低 STG。对多镜头视频生成的启示：应当把 STG 类指标与 DINO/CLIP 一致性指标并列上报，因为二者可能给出相反的排序 |
| [多镜头开源数据集群](../items/Multishot_Open_Datasets.md) | **整体薄弱，无一采用 KathaTrace 式的 STG（语义轨迹坍缩）类指标**。相对较好的是：**MuSS** 提出『多维视觉逻辑』（Multi-Dimensional Visual Logic）评测，含 Scene / Casting / Action / Spatial 四个维度（基线得分分别为 3.84 / 3.96 / 3.12 / 3.05），并强调数据构建时追求『真实叙事逻辑』（authentic narrative logic），且做了与 **15 位专业电影从业者的人工相关性研究，Spearman ρ=0.826**，是本组中评测可信度论证最扎实的；但其维度仍偏视觉逻辑，未直接测转场的因果/情绪/后果可读性。**MovieBench** 用完整性（completeness）与幻觉率（hallucination rate）间接触及叙事忠实度。**CI-VID** 的 joint caption 描述『连续性与差异』，在数据层面编码了转场语义，但评测端只有人工/VLM/相似度三类通用评估。**结论：若研究目标是转场语义可读性，本组数据集需与 KathaTrace 的 STG 协议或 EntityBench 组合使用** |
| [Seedance 2.0](../items/Seedance_2_0.md) | 无专门的转场语义可读性评测（不存在类似 KathaTrace STG 那样的因果/情绪/后果一致性指标）。SeedVideoBench-2.0 的评测轴是能力与观感导向：多模态参考生成、复杂音视频指令遵循、复杂运动稳定性、专业影视语言表达、音视频表现力、音视频融合对齐等，其中与叙事最接近的是「剪辑节奏」（4.21 分）与「专业影视语言表达」维度，本质仍偏视觉/听觉质量而非叙事语义。因此可判定：Seedance 2.0 优化的是转场的视觉与听觉连贯性，未评估也未显式优化转场的因果/情绪可读性。来源：arXiv 2604.14148、qiaomu.ai 报告解析、seed.bytedance.com |
| [LTX-2.3](../items/LTX_2_3.md) | **无**。基座既不评估也不优化转场的语义可读性（因果、情绪、后果），根本原因是它压根不生成转场。论文中「场景多样性」被当作长视频的退化指标而非叙事目标。评测体系（人类偏好研究、Artificial Analysis Arena）衡量的全是单片段的视觉质量、音画同步与提示词遵循度，无任何叙事语义维度。与 KathaTrace 的 STG 这类叙事语义图结构毫无对应 |

*⚠️ 2 个条目该字段不确定，未列出*
