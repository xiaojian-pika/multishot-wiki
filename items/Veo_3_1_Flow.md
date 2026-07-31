# Veo 3.1 + Flow

> Veo 3.1 + Flow（Google 视频生成模型 Veo 3.1，及其配套的 AI 影视创作工作台 Flow；含 Veo 3.1 Fast / Veo 3.1 Lite 变体）

## 基本信息

- **name**: Veo 3.1 + Flow（Google 视频生成模型 Veo 3.1，及其配套的 AI 影视创作工作台 Flow；含 Veo 3.1 Fast / Veo 3.1 Lite 变体）
- **org**: Google DeepMind（模型）/ Google Labs（Flow 产品）
- **release_date**:
  Veo 3.1 与 Veo 3.1 Fast：2025-10-15 以付费预览形式在 Gemini API / Google AI Studio / Vertex AI 上线，同日进入 Gemini app 与 Flow（来源：blog.google/innovation-and-ai/products/veo-updates-flow/、developers.googleblog Veo 3.1 公告）。Flow 产品本身首发于 2025-05-20 Google I/O 2025。重大更新：2026-01-13 的 “Veo 3.1 Ingredients to Video” 更新（原生 9:16 竖版、1080p/4K 超分升采样、身份一致性提升，来源：blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/）。Veo 3.1 Lite：2026-04-04 在 Vertex AI 推出（来源：Google Cloud Blog）。
- **venue_type**:
  商业产品（闭源模型 + 托管 API + 消费级 Web 工具），非论文。形态包括：Gemini API / Vertex AI 模型端点、Gemini app、Google Flow（labs.google/flow）
- **links**:
  官方模型页 https://deepmind.google/models/veo/ ；Veo 3.1 发布博客 https://blog.google/innovation-and-ai/products/veo-updates-flow/ ；2026-01 更新博客 https://blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/ ；开发者公告 https://developers.googleblog.com/introducing-veo-3-1-and-new-creative-capabilities-in-the-gemini-api/ ；Gemini API 文档 https://ai.google.dev/gemini-api/docs/veo ；定价 https://ai.google.dev/gemini-api/docs/pricing ；官方 Prompt 指南 https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 ；Veo 3.1 Lite 与升采样 https://cloud.google.com/blog/products/ai-machine-learning/veo-3-1-lite-and-a-new-veo-upscaling-capability-on-vertex-ai ；Flow 产品 https://labs.google/flow ；Flow 帮助（Scenebuilder/编辑） https://support.google.com/flow/answer/16935718

## 技术范式

- **paradigm**:
  端到端闭源「文本/图像 → 视频+音频」联合生成模型，单次调用产出 4/6/8 秒单片段；多镜头能力来自两层：(1) 模型层——官方支持在单次 8 秒生成内用「时间戳 prompt」切分多个镜头；(2) 产品层——Flow 用 Extend / Frames to Video / Jump to / Scenebuilder 把多个片段串成场景。不是记忆增强自回归，也不是 LLM 规划分镜的 agent 架构；叙事规划仍由人（或 Flow 里的 Gemini 辅助）完成。
- **base_model_and_license**:
  完全闭源，不发布权重、不发布论文、不发布训练细节。仅以商业 API（Gemini API / Vertex AI）与产品（Gemini app / Flow）形式提供。模型 ID：veo-3.1-generate-preview、veo-3.1-fast-generate-preview、veo-3.1-lite-generate-preview（来源：ai.google.dev/gemini-api/docs/veo）。输出受 Google 生成式 AI 使用政策约束，所有输出嵌入 SynthID 隐形水印。

## 记忆与一致性机制

- **memory_mechanism**:
  无任何公开的显式长程记忆机制（无实体记忆库、无 KV-cache 检索、无记忆槽）。跨镜头一致性完全依赖四种「短程条件化」手段：(1) Ingredients to Video——最多 3 张参考图作为角色/物体/场景/风格的持久锚点，在每次独立生成时重新注入；(2) Extend——新片段以上一片段「最后一秒」为条件继续（官方开发者博客原文：每个新片段基于 “the final second of the previous clip”）；(3) Frames to Video——给定首帧与尾帧做插值，尾帧可复用为下一镜头首帧，形成人工的状态传递链；(4) Flow 的 “Jump to”——官方描述为「用 Gemini 理解上一片段的结尾，据此生成序列中的下一个片段」，这是唯一带语义理解的跨镜头衔接，但仅在 Quality 模式可用。本质上模型没有跨镜头的持续内部状态，记忆是「每次生成重新喂条件」的无状态模式。
- **scene_style_consistency**:
  同样走参考图通路：官方模型页提供 “Match your style”（风格参考图）与场景参考图（“reference images of a scene, a character, or an object”）。Extend 会自然继承上一片段的背景与光照。2026-01 更新明确提到改善了「背景与物体一致性」。Flow 的 Scenebuilder 让同一 project 内的片段共享素材库（Ingredients）以维持统一美术风格。局限：跨 project、跨长时间间隔无任何持久风格锚定，只能靠人工重复投喂同一批参考图。

## 多镜头核心能力

- **shot_boundary_mechanism**:
  分两层，机制完全不同：
(1) 单次生成内的镜头切换——官方 Prompt 指南给出 “Workflow 3: Timestamp prompting”，把 8 秒 prompt 按时间戳切段，每段独立指定景别/动作/音频，例如 “[00:00-00:02] Medium shot… [00:02-00:04] Reverse shot… [00:04-00:06] Tracking shot… [00:06-00:08] Wide, high-angle crane shot…”，官方称可 “direct a complete, multi-shot sequence with precise cinematic pacing, all within a single generation”。这是纯 prompt 层的软控制，没有 boundary token 或转场 latent 之类的显式结构化机制，切点是否精确落在指定时刻不保证。
(2) 跨片段拼接——三种产品级手段：Extend（每次续接约 7 秒，以上一片段最后 1 秒为条件，属于「同一镜头延续」而非切镜）；Frames to Video（给定首尾图，在两图之间生成过渡，官方称可做 “smooth, artful, and epic transitions”，可用于制造有意义的转场）；Flow 的 “Jump to”（显式跳到新镜头/新场景，由 Gemini 读懂上一片段结尾后生成下一片段，仅 Quality 模式可用，第三方报道 Quality 100 credits/次、Fast 20 credits/次）。最终由 Scenebuilder 把多个片段排序、拖拽首尾裁剪、预览并导出为一条连续视频。
注意：Flow 官方帮助明确「已扩展（extended）的片段不能再套用 insert / remove / camera 等编辑模式」。
- **per_shot_control**:
  逐片段自然语言 prompt（无结构化脚本 DSL）。粒度有三级：(a) 每次生成一条完整 prompt 控制一个片段；(b) 片段内可用时间戳分段 prompt，为 8 秒内的每个子镜头单独指定景别、动作、对白与音效；(c) Flow 内还可对已生成片段做局部编辑（insert 插入物体、remove 移除物体、camera 调整机位），单次可编辑最长 10 秒的片段，并支持最多 3 轮不丢上下文的对话式追改（来源：support.google.com/flow/answer/16935718）。不支持逐镜头的结构化 JSON 分镜表输入。
- **camera_control_granularity**:
  文本描述级 + 产品级预设，无 6-DoF 轨迹。官方 Prompt 指南提供一整套电影语言词汇（景别 medium/wide/close-up、机位 high-angle/low-angle、运镜 tracking/crane/dolly/pan、反打 reverse shot 等），模型对这些词的遵循度是其宣传卖点之一。Flow 提供 “camera” 编辑模式对已生成片段调整机位（但不能用于 extend 过的片段）。不提供数值化相机轨迹、焦距、内外参输入，也没有轨迹对齐与规划解耦的机制。
- **streaming_interactive**:
  离线批量 + 异步长任务模式。API 侧为 long-running operation：提交后轮询取结果，非流式、不可中途干预。产品侧（Flow）是交互式但非流式：用户逐片段生成、逐片段编辑，每次生成都是一次完整的离线任务，不支持「运行中追加 prompt 且不重算历史镜头」的真正流式交互。Flow 的对话式编辑（最多 3 轮保持上下文）与 I/O 2026 后引入的 Gemini Omni Flash 会话式编辑，提升了交互体验但底层仍是逐次重新生成。

## 叙事规划

- **script_decomposition**:
  无自动的「故事 → 分镜」分解能力。模型本身不接受故事级长文本输入并自动切分镜头。分解由三种方式完成：(1) 人工——用户自己写每个片段的 prompt，或在单个 8 秒片段内手写时间戳分段 prompt；(2) Flow 工作流——在 project 内先用 Ingredients（素材库）确立角色/场景/风格，再逐镜头生成，用 Extend / Jump to 推进叙事，最后在 Scenebuilder 里排序、裁剪、预览、导出；(3) 借助外部 LLM（如 Gemini）先把剧本拆成分镜 prompt 再逐条投喂——这是社区通行做法但不是官方内建管线。Flow 的 “Jump to” 是最接近「叙事自动衔接」的功能：由 Gemini 理解上一片段结尾再生成下一镜头。I/O 2026 之后 Flow 进一步支持在产品内 “vibe code” 自定义创作工具，并接入 Gemini Omni Flash 做会话式编辑。

## 评测

- **eval_benchmark_used**:
  官方：不使用公开学术基准（未报告 VBench / MovieBench / CineBench 等）。deepmind.google/models/veo 页面仅展示与竞品的人类偏好 side-by-side 对比图（脚注注明对比用的是 8 秒视频），未公布评测协议、样本量与评审人数。
第三方：主要以 Artificial Analysis Video Arena（盲测两两对比 ELO，分 text-to-video / image-to-video，且区分 with audio / without audio）为事实标准；另有 CodeSOTA 等镜像榜单。社区评测多为定性对比（vs Sora 2、Kling、Seedance）。无任何针对「多镜头一致性」的专门基准评测结果。

## 落地信息

- **inference_cost**:
  Gemini API 官方定价（含音频，按输出视频秒数计费，来源 ai.google.dev/gemini-api/docs/pricing）：Veo 3.1 标准档 $0.40/秒（720p 与 1080p）、$0.60/秒（4k）；Veo 3.1 Fast $0.10/秒（720p）、$0.12/秒（1080p）、$0.30/秒（4k）；Veo 3.1 Lite $0.05/秒（720p）、$0.08/秒（1080p），不支持 4k。对照：Veo 3 标准 $0.40/秒，Veo 2 $0.35/秒。官方开发者博客亦确认 “Veo 3.1 is the same price as Veo 3”。按此，一条 8 秒 1080p 标准档片段约 $3.2；用 Extend 拉到 148 秒（720p，20 次扩展）标准档约 $59。
Flow 侧按积分计费：第三方报道 Quality 模式 100 credits/次生成、Fast 模式 20 credits/次；Google AI Pro 订阅含约 1000 Flow credits，非订阅用户有每日 50 免费 credits[不确定，均为第三方数字，未在 Google 官方帮助页核实]。
- **limitations**:
  1) 单次生成硬上限 8 秒，是最根本的多镜头约束；4/6 秒档还不支持 1080p/4k 与参考图。2) 所谓 4K 是升采样通路而非原生 4K 扩散生成（官方措辞为 upscaling），且 Extend 全程只能 720p——即「长视频」与「高分辨率」不可兼得。3) Extend 总时长上限 148 秒（7 秒 × 20 次），链式扩展会累积视觉漂移；已 extend 的片段无法再用 insert / remove / camera 编辑。4) 参考图最多 3 张，无法承载复杂群像或多角色长剧本；角色一致性仍会漂移，社区实测（winterspeak 等）指出所需人工挑片量依然很高，长 prompt 下易出现伪影与幻觉。5) 无任何长程记忆机制，跨镜头信息只能靠人工重复投喂参考图，实体隔多镜头复现无保证也无指标。6) 时间戳 prompt 的镜头切点是软约束，不保证精确落点，也无法保证每段镜头都被执行。7) 相机只能文本描述，无数值轨迹控制。8) 完全闭源：无权重、无论文、无架构与训练数据披露，不可自托管、不可微调、不可复现。9) 输出强制 SynthID 水印，且受内容安全策略与人物生成限制约束。10) 竞争位次已下滑，在 Artificial Analysis 榜单上被包括 Google 自家 Gemini Omni Flash 在内的多个 2026 年新模型超越。11) Flow 侧上传/编辑限制多（≤60s 且 >30s 需裁剪、单次编辑段 ≤10s、对话式编辑仅 3 轮）。

## 其他信息

- **reference_conditioning_modalities**: 支持图像参考与视频延续两类条件，无音频参考。（1）**Ingredients to Video（参考图生视频）：最多 3 张参考图**（可为角色、物体或场景），官方明确上限为 3；使用参考图时单次生成被强制为 8 秒。（2）**Frames to Video（首尾帧）**：支持给定首帧与尾帧做插值过渡，可用于制造受控转场。（3）**Extend（延续）**：以已生成视频的最后 1 秒为条件继续生成，每次 +7 秒、最多 20 次、总上限 148 秒，但**全程仅 720p**。（4）Flow 侧的 “Jump to” 由 Gemini 读取上一片段结尾语义后切到新镜头，是整套方案中唯一带语义理解的跨片段条件化机制，仅 Quality 模式可用。**不支持音频参考/音色克隆**。综合看，Veo 3.1 的参考条件属「短程无状态」型——每次生成都要重新喂入 ≤3 张参考图，没有跨镜头累积的记忆通道，这是其角色一致性上限的根本约束。
- **uncertain_notes**: - 架构细节完全未公开：是否为单一联合扩散过程生成音视频、音频采样率/声道、lip-sync 延迟指标等第三方说法均无官方文档佐证
  - 训练数据的规模、来源、是否使用 YouTube 数据、多镜头数据的构建与标注方式——Veo 3 Model Card PDF 未能成功解析，仅第三方转述称用 Gemini 模型做标注与过滤
  - Veo 3.1 Lite 的确切能力边界（是否真的不支持 4K、video extension 与 lip-sync 级音频）仅见第三方报道，未在官方文档逐条核实
  - Artificial Analysis 与 CodeSOTA 给出的 Veo 3.1 ELO 数字严重冲突（约 1098 vs 1381），未能在原站交叉对齐；榜单排名随时间变动快
  - Flow 的积分定价（Quality 100 credits / Fast 20 credits、AI Pro 含 1000 credits、每日 50 免费 credits）均来自第三方，未在 Google 官方帮助页核实
  - Flow 中 Scenebuilder 单个 scene 的最大片段数与总时长上限，官方帮助页未给出
  - Flow 与 Whisk / ImageFX 是否已正式合并为统一工作台，来自第三方报道
  - 实体隔 N 个镜头后的复现稳定性无任何官方或第三方量化数据
  - 跨片段音频连续性（背景音乐节拍、对白音色）的实际表现无官方说明与实测数据
  - Veo 3.1 preview 端点转 GA 的时间表、以及在 Gemini Omni 推出后 Veo 3.1 的退役计划均无官方公告
  - 官方模型页人类偏好对比图的评测协议、样本量与评审规模未披露

## ⚠️ 未确定字段

- architecture_highlights
- memory_budget
- character_consistency
- recurrence_distance_robustness
- max_shots_duration
- audio_video_joint
- narrative_semantics_preservation
- training_data
- key_results
- product_status

---
*来源: [`results/Veo_3_1_Flow.json`](../../results/Veo_3_1_Flow.json)*