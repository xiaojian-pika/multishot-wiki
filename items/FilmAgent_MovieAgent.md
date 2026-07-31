# FilmAgent / MovieAgent

> FilmAgent / MovieAgent（多智能体虚拟电影制作代表作，含 VideoDirectorGPT 早期 LLM 规划路线溯源）

## 基本信息

- **name**: FilmAgent / MovieAgent（多智能体虚拟电影制作代表作，含 VideoDirectorGPT 早期 LLM 规划路线溯源）
- **release_date**:
  FilmAgent：2025年1月（arXiv 2501.12909，2025-01-22 提交）；MovieAgent：2025年3月（arXiv 2503.07314，2025-03-10 提交）；VideoDirectorGPT：2023年9月首版（arXiv 2309.15091），2024年7月修订
- **links**:
  FilmAgent 论文 https://arxiv.org/abs/2501.12909 ；项目页 https://filmagent.github.io/ ；代码 https://github.com/HITsz-TMG/FilmAgent （该仓库已演进/更名为 VideoClaw / AIGC-Claw，MIT 许可）。MovieAgent 论文 https://arxiv.org/abs/2503.07314 ；项目页 https://weijiawu.github.io/MovieAgent/ ；代码 https://github.com/showlab/MovieAgent 。VideoDirectorGPT 论文 https://arxiv.org/abs/2309.15091

## 技术范式

- **paradigm**:
  LLM 规划 + 多智能体（agent）编排的非端到端路线：由多个 LLM 扮演导演、编剧、演员、摄影、场记等剧组角色，把故事逐层分解为分场与分镜，再交给下游渲染器/生成模型逐镜头独立产出，最后拼接。与 2026 年主流的“统一模型 + 显式记忆自回归镜头合成”形成对照——一致性靠符号层（3D 资产、角色库、参考图）而非神经记忆保证。VideoDirectorGPT 是该路线最早的代表：GPT-4 先产出含分场描述、实体布局、背景与跨场一致性分组的 video plan，再由 Layout2Vid 按计划生成，是“LLM 规划 + 布局控制”的奠基工作。
- **architecture_highlights**:
  FilmAgent 的关键改动在于把电影工业流程显式编码为三阶段多智能体流水线：①idea development（导演把一句话创意扩为角色档案与分场大纲）②scriptwriting（编剧起草台词与动作，导演给反馈，演员校验人设一致性）③cinematography（两名摄影师各自提案机位，导演拍板）。为控制 LLM 幻觉，作者设计两种协作算法：Critique-Correct-Verify（行动 agent 生成 → 批评 agent 审阅 → 行动 agent 修订 → 批评 agent 验证，最多 3 轮迭代）与 Debate-Judge（两个同级 agent 独立提案后就分歧辩论，由裁判 agent 定夺）。执行层是手工搭建的沙盒：15 个 Unity 场景（公寓、办公室、路边、台球室等）、65 个预设站位（32 个站立点 + 33 个坐姿点，各带文字描述）、9 种镜头类型（3 种静态：特写/中景/远景；6 种动态：pan、zoom、tracking、arc、360°、truck）、21 个来自 Mixamo 的动作（喜悦跳跃、坐姿交谈、站立发怒等）。MovieAgent 的关键改动是分层 CoT 规划：Director Agent 把剧本梗概拆成 sub-script（识别核心叙事结构、定义切分、保证逻辑推进与角色一致性并给出切分理由）→ Scene Plan Agent 细化为场景构成（抽取关键场景要素、在自然叙事断点定边界、保留推理链以便追溯）→ Shot Plan Agent 落到镜头级（角色交互、摄影参数、视觉动态、构图取景、运镜、灯光、叙事对齐）。每个 agent 内部走五段式 CoT：叙事结构分析 → 关键要素抽取 → 定义边界与结构单元 → 电影感与情绪强化 → 技术性镜头规划。VideoDirectorGPT 的关键改动是把 LLM 输出的实体布局（bounding box）与一致性分组直接注入 Layout2Vid 做空间与跨场控制。

## 记忆与一致性机制

- **memory_mechanism**:
  均为“无神经记忆”，靠符号化外部状态承担记忆职责。FilmAgent 的记忆是纯文本的角色档案、分场大纲与已定稿剧本，配合固定不变的 3D 资产库——同一个角色模型、同一个场景 Prefab 在所有镜头中被重复调用，因此“记忆”实质是资产复用而非检索。MovieAgent 的记忆是显式的 character bank，形式化为 C = {[char_k, I_k, A_k]}_{k=1}^{L}，其中 char_k 为角色名、I_k 为肖像参考图、A_k 为音频样本；每次调用下游定制化生成模型时把对应角色的参考图/音频作为条件注入。VideoDirectorGPT 的记忆是 video plan 中的“consistency groupings”，把跨场景应保持同一身份的实体显式分组。三者都没有 KV-cache 检索、记忆槽门控或双缓存等 2026 年主流机制。
- **memory_budget**:
  有界，且增长维度是“实体数/角色数”而非“镜头数”。FilmAgent 的 3D 资产库大小固定（15 场景/65 站位/21 动作），跨镜头开销恒定，与已生成镜头数完全无关；唯一随长度增长的是 LLM 上下文里的剧本文本，但作者按场逐段处理并未把全片塞进单一上下文。MovieAgent 的 character bank 大小 = 角色数 × (1 张图 + 1 段音频)，与镜头数无关；显存瓶颈落在下游单镜头扩散模型本身。因此两者都不存在“记忆随镜头数无限增长”的问题，代价是记忆里根本没有已生成画面的信息，无法纠正累积漂移。
- **character_consistency**:
  FilmAgent 采取“绕开问题”的做法：角色由 Unity 中固定的 3D 模型扮演，外观由资产而非生成模型决定，因此跨镜头视觉身份天然 100% 一致，不存在漂移；一致性风险被转移到人设层面，由 Actor agent 在剧本阶段校验台词与动作是否符合角色档案（人评设有 actor profile alignment 维度）。MovieAgent 采取“参考图驱动”的做法：从 character bank 取出角色肖像 I_k 注入 StoryDiffusion / Magic-Me / DreamVideo / AutoStory 等定制化生成模型做身份保持，声音侧用 VALL-E X 从 A_k 克隆音色、用 Hallo2 生成对应口型的说话头，并保证字幕同步；人评角色一致性得 4.04/5，但论文失败案例明确记录了面部结构畸变与“角色身份混淆、身份保持力弱”，说明该做法在长片中仍会失效。VideoDirectorGPT 则靠 Layout2Vid 的图像级实体接地 + 一致性分组，在多场景间共享实体表示。
- **scene_style_consistency**:
  FilmAgent 用 15 个预建 3D 场景，同一场戏内的背景、光照、道具完全由引擎复用，背景一致性是绝对的（代价是无法生成剧本需要的新场景）。MovieAgent 由 Location Manager agent 负责场景设定与切换，一致性完全依赖下游生成模型的可控性，用 VBench 的 Background Consistency 指标度量；论文承认存在“场景转换生硬”的失效模式。风格一致性两者都靠 prompt 层的统一描述维持，没有专门的风格记忆或 LoRA 绑定机制。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  两者都不存在扩散层面的镜头边界机制（无 boundary token、无 boundary-conditioned gate、无共享 noise schedule）。镜头切换发生在 agent 规划层：镜头列表先被显式规划成结构化条目，再逐镜头独立渲染/生成，最后在剪辑阶段直接硬切拼接。FilmAgent 由 Cinematographer agent 为剧本中每一行台词选定 1 个镜头类型，15 个创意共产出 272 个镜头（165 个静态、107 个动态），镜头时长由该行台词的 TTS 音频长度决定；MovieAgent 由 Shot Plan Agent 输出含构图、运镜、灯光的结构化 shot list，再逐条驱动生成模型。这也是该路线的主要短板：转场缺乏语义与视觉的联合建模，论文明确列出“abrupt scene transitions”为失效模式。
- **per_shot_control**:
  结构化脚本 + 逐镜头 prompt，控制粒度在该品类中属最细的一档。FilmAgent 的粒度是“每行台词”：每行台词绑定一个演员动作标签（21 选 1）与一个机位标签（9 选 1），加上站位编号（65 选 1），是完全离散、可枚举、可验证的控制接口。MovieAgent 的粒度是“每个 shot”：Shot Plan Agent 为每镜给出角色交互、摄影参数、视觉动态、构图取景、运镜、灯光与叙事对齐说明，是自然语言的结构化 block。两者都支持从单句创意/剧本梗概自动展开出这一层，无需人工写分镜。
- **camera_control_granularity**:
  FilmAgent 是“镜头类型标签 + 引擎级精确执行”：LLM 只在 9 类标签（特写/中景/远景 + pan/zoom/tracking/arc/360°/truck）中选择，但 Unity 侧对应的是真实相机的精确参数化运动，因此实际执行精度远高于文本描述路线，接近可复现的确定性控制——只是控制空间被限制在 9 个离散模板内，无法表达任意 6-DoF 轨迹。MovieAgent 是“文本描述景别与运镜”：Shot Plan Agent 输出自然语言的摄影参数，能否被下游模型执行完全取决于生成模型的 prompt 遵循度，无真实相机参数或轨迹控制。VideoDirectorGPT 无相机控制，只有实体的 2D 布局控制。
- **streaming_interactive**:
  均为离线批量生成，不支持流式输出，也不支持运行中追加 prompt 而不重算历史镜头。FilmAgent 在沙盒中提供人在环（human-in-the-loop）的介入点，可在剧本或分镜阶段人工修改后重跑下游阶段；其继任仓库 VideoClaw 提供 React WebUI 支持交互式协同创作，并在 2026-04 加入“短剧无限故事续写”功能，是该路线上最接近交互式的形态。MovieAgent 为一次性批处理流水线。
- **audio_video_joint**:
  均非原生联合生成，音频由独立模块级联产出。FilmAgent 用 ChatTTS 为每行台词合成语音，并让视频时长反向对齐音频长度（音频驱动画面时长，而非画面驱动音频），跨镜头音色一致性靠同一角色固定的 TTS 音色配置保证；未生成配乐与音效（作者在局限中明确列出缺少音乐工种）。MovieAgent 用 VALL-E X 从 character bank 的音频样本 A_k 克隆音色，用 Hallo2 生成匹配的说话头口型，并输出同步字幕，作者宣称做到“stable audio throughout the film”；同样未原生生成配乐与环境音。跨镜头音频连续性的处理方式在两者中都是“固定音色参考的重复注入”，而非音频侧的记忆或联合去噪。

## 叙事规划

- **script_decomposition**:
  两者都支持故事级甚至一句话创意级输入，这是该路线相对端到端模型的核心优势。FilmAgent 的分解链路为：头脑风暴创意 → 结构化故事大纲与角色档案 → 分场剧本（台词 + 动作） → 分镜表（站位 + 动作标签 + 机位标签），三阶段之间用 Critique-Correct-Verify 与 Debate-Judge 做质量闭环。MovieAgent 的分解链路为：剧本梗概 → Director Agent 切分 sub-script → Scene Plan Agent 定义场景与边界 → Shot Plan Agent 展开镜头级细节，每层内部走五段式 CoT 并保留推理轨迹以便追溯与调试。VideoDirectorGPT 的分解更浅：单个 prompt → GPT-4 生成 video plan（分场描述 + 实体布局 + 背景 + 一致性分组）。
- **narrative_semantics_preservation**:
  有叙事层面的评估，但停留在整体主观打分，未做转场语义的细粒度建模或专门指标。FilmAgent 的人评包含 plot coherence（情节连贯性）维度；MovieAgent 的人评包含 Narrative Coherence（叙事连贯性）与 Script Faithfulness（剧本忠实度）维度。两者都没有 KathaTrace 式的语义轨迹坍缩（STG）指标，也不单独评估转场的因果、情绪或后果可读性。反过来看，由于镜头内容由 LLM 按剧本显式规划、每镜的叙事功能在规划阶段就被写死，该路线在“转场语义是否可读”上先天优于纯视觉一致性驱动的端到端模型——但这一优势并未被作者量化。

## 训练数据

- **training_data**:
  两者均无模型训练，是完全 training-free 的 LLM 编排系统，因此不存在多镜头训练数据。对短剧数据管线有参考价值的是它们各自构建的资产/评测资源：FilmAgent 手工搭建了一套可复用的虚拟制片资产库——15 个 Unity 3D 场景、65 个带文字描述的预设站位（32 站立 + 33 坐姿）、21 个 Mixamo 动作、9 类相机运动模板，并开源了这些 Unity 空间；这套“离散可枚举的站位/动作/机位标签体系”本质上是一份分镜标注 schema，可直接迁移为短剧分镜标注的标签集。MovieAgent 构建了评测集 MoviePrompts：10 个剧本 prompt，其中 8 个取自知名影片（Frozen II、Inside Out 2 等），2 个为私有自设计，规模很小，主要用于人评。VideoDirectorGPT 使用 ActivityNet Captions、Coref-SV、HiREST 等已有数据做多场景评测。三者都未发布可下载的大规模多镜头训练数据。

## 评测

- **eval_benchmark_used**:
  均为自建小规模评测，未使用 EntityBench / CineBench / MovieBench / MuSS 等标准基准（这些基准多数晚于其发表）。FilmAgent：15 个创意 + 四维人评（plot coherence 情节连贯、actor profile alignment 人设契合、camera appropriateness 机位得当、action accuracy 动作准确），前三维用 5 点 Likert，action accuracy 为二值判定；对比 CoT 基线与单 agent 基线。MovieAgent：MoviePrompts（10 个剧本）+ 自动指标 CLIP score、Inception score，加 VBench 的 Subject Consistency、Background Consistency、Motion Smoothness、Dynamic Degree、Aesthetic Quality，再加 0–5 分五维人评（Visual Appeal 视觉吸引力、Script Faithfulness 剧本忠实度、Narrative Coherence 叙事连贯性、Character Consistency 角色一致性、Physical Law 物理合理性）。VideoDirectorGPT 在 ActivityNet Captions、Coref-SV、HiREST 上评多场景一致性与布局控制。
- **key_results**:
  FilmAgent：四维人评平均 3.98/5，在所有维度上超过 CoT 基线与单 agent 基线；关键结论是使用较弱的 GPT-4o 的多智能体 FilmAgent 反超使用单 agent 的 o1，证明良好编排的多智能体协作可以补偿基座模型能力差距。MovieAgent：CLIP score 22.25（Magic-Me 21.72）、Inception score 9.39（Magic-Me 8.34）、Motion Smoothness 97.84%（StoryDiffusion+CogVideoX 96.60%）；人评角色一致性 4.04/5、剧本忠实度 3.89/5，作者宣称在剧本忠实度、角色一致性与叙事连贯性上取得当时的 SOTA。VideoDirectorGPT：在多场景一致性与实体布局控制上超过 ModelScopeT2V 等单段基线，是首个证明“LLM 规划可显著改善多场景一致性”的工作。需要注意的是，三者的评测规模（10–15 个样本）与 2026 年基准（EntityBench 2,491 镜头、CineBench 1,000 例）相比极小，结论的统计效力有限。

## 落地信息

- **product_status**:
  FilmAgent：论文页 https://filmagent.github.io/ 在线可访问；代码仓库 github.com/HITsz-TMG/FilmAgent 已演进并更名为 VideoClaw（亦称 AIGC-Claw），定位从学术 demo 转为“AI 全自动化视频生成员工”产品，MIT 许可，含 Python 后端多智能体编排与 React 前端 WebUI，覆盖剧本规划→角色/场景设计→分镜→参考图生成→视频生成→后期剪辑全链路；v1.0.0 于 2026-03-27 发布，后续更新包括短剧无限故事续写（2026-04-09）、三项新 Pipeline 功能（2026-04-29）、WebUI API 配置与一键安装（2026-05-08）、三种视频生成模式与灵活模型选择（2026-06-11），截至 2026-07 仍活跃维护。注意：VideoClaw 已不再包含原 FilmAgent 的 Unity 3D 空间，原始 FilmAgent 资产需从项目页获取。MovieAgent：github.com/showlab/MovieAgent 与项目页均公开可用，代码与项目网站正常在线。
- **limitations**:
  FilmAgent 作者列出四条：①严重依赖预先搭建的 3D 空间，无法生成剧本所需的新场景，创作自由度被资产库封顶；②标注粒度为“台词行级”，动作与机位一行一个，过于粗糙，无法表达一行台词内的复杂调度；③未接入多模态 LLM，agent 看不到渲染结果，无法基于画面做反馈闭环；④缺少配乐、调色、剪辑等剧组工种。MovieAgent 的失效模式为：面部结构严重畸变、角色身份混淆且身份持久性弱、复杂交互（如边走边说）难以生成、场景转场生硬、人体解剖比例错误；作者提出的改进方向包括引入奖励模型、扩大数据规模、增加时序一致性机制、物理渲染与生物力学约束。该路线的共性局限还包括：一致性依赖符号层而非画面反馈，错误一旦进入渲染阶段无法自纠；镜头间无视觉信息流动，转场只能硬切；评测规模过小；以及 LLM 规划与视觉生成之间存在“规划可行但模型执行不了”的语义鸿沟。

## ⚠️ 未确定字段

- org
- venue_type
- base_model_and_license
- recurrence_distance_robustness
- max_shots_duration
- inference_cost
- reference_conditioning_modalities

---
*来源: [`results/FilmAgent_MovieAgent.json`](../../results/FilmAgent_MovieAgent.json)*