# LTX-2.3

> LTX-2.3（Lightricks 开源音视频联合生成基础模型；HuggingFace 仓库 Lightricks/LTX-2.3，API 型号名 ltx-2-3-fast / ltx-2-3-pro）

## 基本信息

- **name**:
  LTX-2.3（Lightricks 开源音视频联合生成基础模型；HuggingFace 仓库 Lightricks/LTX-2.3，API 型号名 ltx-2-3-fast / ltx-2-3-pro）
- **org**:
  Lightricks Ltd.（以色列耶路撒冷/特拉维夫，同时运营 LTX Studio 影视创作平台）。技术报告作者共 29 人，通讯/首作 Yoav HaCohen，含 Zeev Farbman（Lightricks 联合创始人兼 CEO）
- **release_date**:
  2026年3月5日（HuggingFace 仓库 Lightricks/LTX-2.3 createdAt = 2026-03-04T22:28Z，官方与多家媒体口径为 3月5日发布）。版本谱系：LTX-Video 2B 于 2024年11月；LTXV-13B 于 2025年5月；LTX-2 闭源上线于 2025年10月；LTX-2 于 2026年1月6日 CES 期间全量开源（19B）；LTX-2.3 于 2026年3月升级至 22B。截至 2026-07-30 官方未发布 LTX-2.5 或任何更高版本，HuggingFace 上 Lightricks 组织在 7月26—30日仍在持续发布 LTX-2.3 系列 IC-LoRA（DubIt / Relight / In-Outpainting / Pixel-Spatial-Upscaler 等），佐证 2.3 仍是当前主线
- **venue_type**:
  开源产品 / 基础模型（非学术论文成果），配套技术报告 arXiv:2601.03233《LTX-2: Efficient Joint Audio-Visual Foundation Model》（2026年1月6日提交，描述的是 19B 的 LTX-2；LTX-2.3 本身没有独立论文，模型卡直接引用该报告）。截至 2026年7月未见会议/期刊录用信息
- **links**:
  代码 https://github.com/Lightricks/LTX-2 （monorepo：ltx-core / ltx-pipelines / ltx-trainer）；权重 https://huggingface.co/Lightricks/LTX-2.3 ；量化权重 https://huggingface.co/Lightricks/LTX-2.3-fp8 与 https://huggingface.co/Lightricks/LTX-2.3-nvfp4 ；技术报告 https://arxiv.org/abs/2601.03233 （HTML https://arxiv.org/html/2601.03233v1 ）；官方文档 https://docs.ltx.io/ （文档索引 https://docs.ltx.io/llms.txt ，任意页面加 .md 得 Markdown）；官网 https://ltx.io ；API Playground https://console.ltx.video/playground/ ；ComfyUI 节点 https://github.com/Lightricks/ComfyUI-LTXVideo ；许可证原文 https://github.com/Lightricks/LTX-2/blob/main/LICENSE ；Discord https://discord.gg/ltxplatform ；LTX-2 开源新闻稿 https://www.globenewswire.com/news-release/2026/01/06/3213304/0/en/Lightricks-Open-Sources-LTX-2-the-First-Production-Ready-Audio-and-Video-Generation-Model-With-Truly-Open-Weights.html

## 技术范式

- **paradigm**:
  端到端单次前向的音视频联合扩散生成（joint audio-visual diffusion），属于「基座模型」而非多镜头方法。一次去噪过程同时产出视频帧与对齐音轨，无 LLM 规划器、无 agent 编排、无记忆模块、无自回归镜头链。在本次多镜头调研中，LTX-2.3 的角色是**被复用的底座**而非多镜头方案本身：UnityShots、JoyAI-Echo、Script-a-Video 等多镜头音视频工作均在其之上加装记忆/边界机制。需明确纠正一个常见误解——LTX-2.3 原生只生成**单个连续镜头**，官方论文、README、模型卡全文均未出现 multi-shot / shot boundary / scene transition 等表述，论文反而把「场景多样性」列为超过 20 秒后的退化现象

## 记忆与一致性机制

- **memory_mechanism**:
  **无**。LTX-2.3 不含任何跨镜头或跨片段记忆机制——没有实体记忆库、没有 KV-cache 检索、没有门控槽位、没有参考帧缓存。它是单次前向、单个连续片段的生成器，全部上下文限于当前这一段 latent 序列内部的自注意力。官方论文全文检索 multi-shot、shot boundary、scene transition、scene cut、long video、keyframe conditioning 等关键词均无命中。唯一与「跨片段」沾边的能力是工程层面的 extend（前缀/后缀条件续接，用输入视频尾部的若干 latent 帧作为干净条件）与 retake（重生成指定时间窗），二者都是片段内编辑/续写工具，不构成记忆。这恰恰是下游多镜头工作要补的洞：UnityShots（arXiv:2606.21661）在 LTX-2.3 上外挂**两个定长视频记忆槽**——长期槽 2 帧（锚定开场镜头）+ 短期槽 4 帧（前一镜头尾部），连同参考图与说话人锚点拼成条件 token；JoyAI-Echo（京东）则加装**配对式跨模态记忆库**，同时保存角色外观与音色
- **character_consistency**:
  **基座本身不提供跨镜头角色一致性**——单片段内的身份靠模型自身时序建模维持，跨片段无任何原生机制。实际做法全部是外挂条件，主要有四条路径：（1）**IC-LoRA-Ingredients**（LTX-2.3-22b-IC-LoRA-Ingredients，线索中提到的「IC-LoRA 条件」在角色一致性上最相关的就是它）：输入一张**合成参考表（reference sheet）**——黑底上分格排布，每个角色给一张面部特写加一张全身转身图，每件道具给产品级渲染图，另加一格干净的场景图；该参考表以「静态视频」形式送入，按输出长度与帧率循环成参考 latent，走 video_to_video 策略；提示词强制两段式结构「Reference sheet: <各格内容> / Generated video: <动作>」，把「长什么样」与「发生什么」解耦。官方用例明确写明「用共享参考表在多段生成中保持角色（面部与服装）一致」「把道具与场景锁定到预定义的视觉清单以实现场景间连续性」。（2）**first_frame 条件**（I2V）：以上一镜头末帧或统一设定图作为起始帧。（3）**likeness LoRA / ID-LoRA 微调**：ltx-trainer 支持对特定人物的「外观+声音」联合训练，官方称多数场景下不到一小时即可训完。（4）社区经验（官方博客 https://ltx.io/blog/how-to-maintain-character-consistency-in-ai-video ）：参考图放第 0 帧 + 角色 LoRA + 跨场景复用一段固定的 50—80 词角色描述块 + IC-LoRA 精控肢体；ComfyUI「LTX 2.3 Movie Builder」工作流进一步用**跨镜头复用同一 seed** 加 ID LoRA 来稳身份。真正做到跨镜头身份保持的是下游工作而非基座：UnityShots 用参考图加长/短期记忆槽，JoyAI-Echo 用配对跨模态记忆库同时锁外观与音色
- **scene_style_consistency**:
  无原生跨镜头场景/风格保持机制。可用手段：IC-LoRA-Ingredients 的参考表中可包含一格「干净场景图（clean location panel）」，官方用例即「把道具与场景细节锁定到预定义视觉清单，实现场景到场景的连续性」；Union Control IC-LoRA 提供 depth / canny / pose 三合一结构控制，可用统一深度或边缘图约束空间几何；风格层面依赖 style LoRA 微调与提示词模板复用。此外 Relight、Day-To-Night、Colorization 等 IC-LoRA 可对已生成片段做统一色调/光照后处理，属于事后对齐而非生成时约束。所有这些都作用于单片段，跨镜头一致性需靠使用者在编排层复用同一套条件输入

## 多镜头核心能力

- **shot_boundary_mechanism**:
  **无**。基座不存在任何镜头边界或切换机制——没有 boundary token、没有边界门控、没有转场 latent、没有共享 noise schedule 的分段设计。官方文档体系中与「分段」有关的只有两个工程接口：**Retake**（POST /v1/retake，给定视频与 [start_time, end_time] 窗口，仅在窗口内按新提示词重生成，窗口外原样保留，且能保持运动方向、镜头流、环境音与唇形；视频与音频轨可独立重生成）与 **Extend**（POST /v1/extend，用输入视频的上下文帧向前或向后续接，若输入含音频则续接部分也生成音频）——二者都是**片段内编辑与续写**，产出的是连续画面而非真正的剪切点。社区实现镜头切换完全在模型之外：一是「末帧链式」（把第 n 段的末帧接入第 n+1 段的 I2V 输入，见 Civitai 教程），得到的是连续运镜而非硬切；二是「独立渲染再拼接」（ComfyUI LTX 2.3 Movie Builder 用 LTXVImgToVideoInplace 各镜头独立生成，再由 Video Output - Shot Assembler 节点串接，靠参考图、ID LoRA 与复用 seed 保一致性）——这是目前社区做真实硬切的主流做法。值得注意的是，UnityShots 刻意**绕开**了 Retake / KeyframeInterpolation / 末帧条件这些原生管线，自建**边界条件门控**——融合视觉切点概率、RMS 能量变化与节拍跟踪信号在每个切点做门控，并用 Strata-RoPE 划分时间频带使记忆 token 在位置上保持疏远。这说明官方管线不适合承担镜头边界职责
- **per_shot_control**:
  全局单 prompt，无逐镜头控制粒度。官方提示词规范是**单段连贯文字、200 词以内**，按「主要动作 → 具体动作与手势细节 → 角色/物体外观 → 背景环境 → 机位与运镜 → 光线与色彩 → 突发事件」的顺序线性铺陈，官方原话是「像摄影指导描述一份 shot list 那样思考」——但这仍是一条 prompt 描述**一个镜头**，而非多镜头脚本。管线支持 enhance_prompt 参数做自动提示词增强。要做逐镜头控制必须在应用层拆分为多次调用；Script-a-Video（arXiv:2604.11244）正是在 LTX-2 上提出 MTSS（Multi-Shot Structured Script）结构化多镜头脚本，并以「LTX-2-AV 整体单 prompt」对比「LTX-2-AV-MTSS」来隔离该范式的增益，反证基座本身不具备此粒度
- **camera_control_granularity**:
  三档能力，最高只到稀疏轨迹，**不支持 6-DoF 相机外参轨迹**。（1）文本描述：提示词中可写机位、景别、运镜与景深，是最常用方式。（2）**离散镜头类型 LoRA**：官方发布 7 个相机控制 LoRA（均为 LTX-2-19b 版本，2026年1月5日发布）——Dolly-In / Dolly-Out / Dolly-Left / Dolly-Right / Jib-Up / Jib-Down / Static，每种运镜一个独立 LoRA，属于标签级粒度。（3）**Motion-Track-Control IC-LoRA**（LTX-2.3-22b-IC-LoRA-Motion-Track-Control）：用样条稀疏轨迹（渲染为圆点轨迹带）引导**物体运动**而非相机位姿，支持多条独立路径同时生效；配套 ComfyUI 节点 LTX Draw Tracks（可视化画轨迹画布）与 LTX Sparse Track Editor（微调关键点位置与时序，把稀疏关键点插值成逐帧坐标路径）。此外 Union Control 中的 depth 通道可间接约束空间几何与相机透视。与 ShotVerse 这类输出数值化 6-DoF 外参并跨镜头统一到同一全局坐标系的方法相比，LTX-2.3 的相机控制明显更粗
- **max_shots_duration**:
  镜头数：**恒为 1**（单个连续镜头，无多镜头能力）。时长上限按官方 API 支持矩阵精确如下（这是需要纠正线索的关键处——「4K/50fps/20 秒」的流行说法是把三项指标的最大值错误组合了）：ltx-2-3-fast 在 1080p@24/25fps 支持 6/8/10/12/14/16/18/20 秒，在 1080p@48/50fps、1440p 与 4K 的全部帧率下**仅支持 6/8/10 秒**；ltx-2-3-pro 在所有分辨率（1080p/1440p/4K）与所有帧率（24/25/48/50）下**一律只到 10 秒**。即 20 秒只在 1080p 低帧率的 Fast 档可得，4K 最长 10 秒。分辨率取 1920×1080 / 2560×1440 / 3840×2160，横竖屏均支持（9:16 对应 1080×1920 / 1440×2560 / 2160×3840，竖屏是 2.3 的新增能力，LTX-2 只有横屏）；帧率 24/25/48/50。论文给出的质量崩溃点明确：**超过约 20 秒会出现时间漂移、音画同步退化与场景多样性下降**。Extend 接口的计费上限为累计 505 帧（24fps 下约 21 秒），可视为官方认可的链式续接边界。作为对照，下游 JoyAI-Echo 基于 LTX-2 做到分钟级多镜头并演示到 5 分钟，但那是外挂记忆库后的能力，不属于基座
- **streaming_interactive**:
  离线批量生成，非流式、非交互。同步接口直接返回视频，异步 v2 接口提交后轮询 job 状态。不支持运行中追加 prompt、不支持在不重算历史的前提下续接镜头。有限的「事后交互」能力体现为两个编辑接口：Retake（重生成指定时间窗，窗口外保留）与 Extend（首尾续接）——但两者都是完整重新调用，且均**仅 Pro 档支持**（Fast 档不可用），Audio-to-Video、Retake、Extend、Reframe 四个端点都要求 Pro 模型。本地推理侧同样是一次性跑完整条两阶段管线
- **audio_video_joint**:
  **这是 LTX-2.3 最核心也最独特的能力，线索中「首个单次前向原生音视频同步开源模型」的说法基本准确**。实现方式是真正的原生联合建模而非后期配音：视频与音频各有独立 VAE 编码成 latent 后进入**同一个 Transformer**，两条流（LTX-2 为 14B 视频 + 5B 音频）通过**双向交叉注意力**互相交换信息，并用跨模态 AdaLN 共享同一 timestep 条件，二者共享时间轴，因此模型能学到视觉事件与声学事件的紧密对齐——单次前向即同时产出画面与对齐音轨。生成内容覆盖**对白（带唇形同步）、音乐、环境音与拟音（foley）**，论文称音轨会「跟随角色、环境、风格与情绪」，输出为立体声。支持的模态组合非常丰富（HuggingFace tags 列出 12 种）：文生音视频、图生音视频、图文生音视频、音频到视频（A2V，以给定音轨驱动画面）、视频到音频（V2A / Foley 配音）、文生音频（T2A）、音频到音频等。配套能力：**modality-CFG** 可对音频与视频分别调引导强度；ltx-trainer 的 flexible 训练策略允许把任一模态设为 is_generated: false 冻结成条件，从而覆盖 13 种训练模式（T2V / I2V / Video Extension / V2V IC-LoRA / A2V / V2A / 视频修复 / 视频外扩 / T2A / 音频续接 / 音频修复 / A2A IC-LoRA / AV2AV IC-LoRA）；LipDub IC-LoRA 支持换词重配音并保持说话人身份；Foley-V2A LoRA 专做视频配音效。**跨镜头音频连续性：无任何机制**——Extend 接口对续接部分会生成音频（若输入含音频），但那是片段内延续；真正的跨镜头音色/情绪一致性由下游工作补齐（JoyAI-Echo 的记忆库显式保存音色，UnityShots 的边界门控融合 RMS 能量变化与节拍信号）。已知短板：论文指出多说话人场景可能错误分配台词给角色，非语音音频质量偏低，且各语种表现不均

## 叙事规划

- **script_decomposition**:
  **无**。LTX-2.3 不接受故事级输入，也不做任何脚本到分镜的分解——输入就是单个 200 词以内的镜头描述。唯一沾边的是 enhance_prompt 自动提示词增强参数（扩写单条 prompt，非叙事分解）。故事分解必须在应用层完成：LTX Studio 产品线提供分镜工具（属于平台功能，不是开源模型能力）；社区 ComfyUI「Movie Builder」工作流用 Qwen / Gemma 做场景规划与提示词序列生成后再逐镜头调用模型；学术侧 Script-a-Video 提出 MTSS 结构化多镜头脚本作为 LTX-2 的上游表示
- **narrative_semantics_preservation**:
  **无**。基座既不评估也不优化转场的语义可读性（因果、情绪、后果），根本原因是它压根不生成转场。论文中「场景多样性」被当作长视频的退化指标而非叙事目标。评测体系（人类偏好研究、Artificial Analysis Arena）衡量的全是单片段的视觉质量、音画同步与提示词遵循度，无任何叙事语义维度。与 KathaTrace 的 STG 这类叙事语义图结构毫无对应

## 评测

- **eval_benchmark_used**:
  官方未使用 VBench / MovieBench / EntityBench 等标准学术基准，也未报告 FVD / FID / CLIP-Score 等数值指标。实际用了两类：（1）**人类偏好研究**——把 LTX-2 与开源的 Ovi 及闭源的 Veo 3、Sora 2 做成对比较，评估音视频综合质量；（2）**Artificial Analysis Video Arena** 公开榜单——基于用户盲测投票的 Elo 评分体系。此外新闻稿承诺开源发布中包含「benchmarks、test suites 与训练洞察」。需注意：整套评测均针对**单片段**质量，没有任何多镜头、跨镜头一致性或叙事维度的评测。多镜头评测出现在下游工作中（UnityShots 自建 UnityShotsBench，200 个案例、13 种语言、6 个文化区，并把 LTX-2 列为单镜头基线之一）

## 落地信息

- **product_status**:
  **活跃且为当前主线**。LTX-2.3 权重在 HuggingFace 完全公开、无 gate、可直接下载（dev / distilled / distilled-1.1 / distilled-LoRA / 空间与时间 upscaler，另有独立的 fp8 与 nvfp4 量化仓库）；推理与训练代码在 GitHub 全量开源（ltx-core / ltx-pipelines / ltx-trainer 三包 monorepo）。ComfyUI 官方节点 day-0 支持（Lightricks/ComfyUI-LTXVideo，附 2.3 示例工作流）；另提供 LTX Desktop 桌面端。Diffusers 集成状态为「coming soon」（模型卡原文），尚未合入。云端可经官方 API（console.ltx.video/playground）及 fal.ai、WaveSpeed 等第三方平台调用。**重要变更：上一代 LTX-2（ltx-2-fast / ltx-2-pro）API 已标记弃用，将于 2026年8月15日下线**，官方要求迁移到 ltx-2-3-fast / ltx-2-3-pro（下线前仍按 LTX-2 原价计费）。生态仍在高频更新——2026年6月发布统一 LTX Trainer（13 种训练模式），7月26—30日连续发布 DubIt、Relight、In-Outpainting、Pixel-Spatial-Upscaler、Water-Simulation、Deblur、Colorization、Day-To-Night、Clean-Plate、Ingredients、HDR 等一批 IC-LoRA。**截至 2026-07-30 未见 LTX-2.5 或更高版本发布**

## ⚠️ 未确定字段

- base_model_and_license
- architecture_highlights
- memory_budget
- recurrence_distance_robustness
- key_results
- inference_cost
- limitations
- training_data
- reference_conditioning_modalities

---
*来源: [`results/LTX_2_3.json`](../../results/LTX_2_3.json)*