# 可灵 Kling 3.0 / 可灵 Kling 3.0 Omni

> 可灵 Kling 3.0 / 可灵 Kling 3.0 Omni（中文官方名：可灵视频3.0 与 可灵视频3.0 Omni）。官方 API 模型 ID 为 kling-v3 与 kling-v3-omni（同代另有 kling-v3-turbo、kling-v3-motion-control）。需纠正一处常见误称：『Kling O3』并非快手官方模型 ID，而是 fal.ai、EvoLink 等第三方平台对 3.0 Omni 的简写（如 fal-ai/kling-video/o3/*、kling-o3-text-to-video）。二者是同代模型的两个档位而非两代：视频3.0 为基础视频生成模型，视频3.0 Omni 为全模态增强版（多模态参考输入、视频角色元素库、参考视频驱动、Omni Edit 视频编辑），快手官方中文文档称 Omni 为『O1 升级版』。同系列还含图片3.0 与图片3.0 Omni

## 基本信息

- **name**:
  可灵 Kling 3.0 / 可灵 Kling 3.0 Omni（中文官方名：可灵视频3.0 与 可灵视频3.0 Omni）。官方 API 模型 ID 为 kling-v3 与 kling-v3-omni（同代另有 kling-v3-turbo、kling-v3-motion-control）。需纠正一处常见误称：『Kling O3』并非快手官方模型 ID，而是 fal.ai、EvoLink 等第三方平台对 3.0 Omni 的简写（如 fal-ai/kling-video/o3/*、kling-o3-text-to-video）。二者是同代模型的两个档位而非两代：视频3.0 为基础视频生成模型，视频3.0 Omni 为全模态增强版（多模态参考输入、视频角色元素库、参考视频驱动、Omni Edit 视频编辑），快手官方中文文档称 Omni 为『O1 升级版』。同系列还含图片3.0 与图片3.0 Omni
- **release_date**:
  2026年2月（核心发布）。完整时间线（除标注外均有官方来源）：2026-01-31 首次对外披露并开启超前内测，面向铂金会员及以上（据 IT之家 https://www.ithome.com/0/918/081.htm ）；2026-02-04 宣布、2026-02-05 正式全球上线，优先向 Ultra/黑金会员开放（快手 IR 官方新闻稿标注 2026-02-05）；2026-03-05 全球全量开放，同期运动控制升级至 3.0（据腾讯新闻、京报网）；2026-03-11 官方 API 更新日志新增 shot_type=intelligence 智能分镜；2026-04-15 Adobe Firefly 宣布纳入 Kling 3.0 与 3.0 Omni 合作模型库（GA 时间标注为 2026 年晚些时候）；2026-06-17 官方 API 更新日志同日发布两项——kling-v3-omni 新增 4K 视频生成、参考视频时长扩展至 3-15 秒，以及 Kling 3.0 Turbo（kling-v3-turbo）正式发布；2026-07-15 官方 API 结构重构，Kling 3.0 / 3.0 Omni / 3.0 Motion Control / 2.6 迁移至新版接口
- **venue_type**:
  商业闭源产品（非论文）。形态为 SaaS 网页/App（app.klingai.com、klingai.com）+ 开放 API（需在开发者控制台生成 API Key 并单独订阅 API 套餐，仅有消费端积分不等于拥有 API 权限），并通过 fal.ai、Replicate（kwaivgi/kling-v3-omni-video）、Freepik/Magnific、PiAPI、EvoLink、WaveSpeed、Picsart、kie.ai、302.AI、极客智坊、Adobe Firefly 等第三方平台分发。重要澄清：Kling 3.0 本身没有技术报告，但快手 Kling Team 发布过两篇真实的 arXiv 技术报告——Kling-Omni Technical Report（arXiv:2512.16776，2025-12-18）与 Kling-MotionControl Technical Report（arXiv:2603.03160，2026-03）；前者是 3.0 Omni 的直接技术前身（O1 世代），是目前唯一可查的一手技术披露
- **links**:
  - 快手官方新闻稿（IR）: https://ir.kuaishou.com/news-releases/news-release-details/kling-ai-launches-30-model-ushering-era-where-everyone-can-be
  - 官方产品站: https://app.klingai.com / https://klingai.com
  - 官方 API 更新日志（模型 ID、4K 与 Turbo 上线日期、intelligence 分镜）: https://kling.ai/document-api/updates/api
  - 官方 3.0 Omni API schema（分辨率枚举、24fps、multi_shot、参考素材上限）: https://kling.ai/document-api/api/video/3-0-omni/video-omni
  - 官方文生视频 API 参数: https://kling.ai/document-api/apiReference/model/textToVideo
  - 官方 VIDEO 3.0 Omni 使用指南（积分表、参考素材上限、@ 语法）: https://kling.ai/quickstart/klingai-video-3-omni-model-user-guide
  - 官方 VIDEO 3.0 使用指南: https://kling.ai/quickstart/klingai-video-3-model-user-guide
  - 官方积分成本指南（4K = 30 积分/秒）: https://kling.ai/blog/kling-video-3-0-credit-cost-guide
  - 官方发版记录: https://klingai.com/release-note/release-history
  - 官方中文使用指南（快手轻雀文档）: https://docs.qingque.cn/d/home/eZQCqDGoymg61UKgMckSB2oMh
  - Kling-Omni 技术报告（3.0 Omni 的技术前身，唯一一手技术披露）: https://arxiv.org/abs/2512.16776 ；HTML 全文: https://arxiv.org/html/2512.16776v1
  - Kling-MotionControl 技术报告: https://arxiv.org/html/2603.03160v1
  - Kling Team HuggingFace（UniVideo）: https://huggingface.co/KlingTeam/UniVideo
  - 注：kling.ai 各页直接抓取返回 HTTP 446，可用 https://r.jina.ai/ 前缀代理获取官方原文
  - Replicate 模型页（完整 input schema 与美元定价表）: https://replicate.com/kwaivgi/kling-v3-omni-video
  - Freepik/Magnific API 参考（legacy multi_prompt schema）: https://docs.magnific.com/api-reference/video/kling-v3-omni/overview
  - MaasUnion 官方 schema 镜像: https://docs.maasunion.com/en/docs/api/ai-model/videos/kling/omni-video
  - fal.ai 上线公告: https://blog.fal.ai/kling-3-0-is-now-available-on-fal/ ；提示词指南: https://blog.fal.ai/kling-3-0-prompting-guide/
  - PiAPI: https://piapi.ai/kling-3-omni ；EvoLink: https://evolink.ai/kling-o3 ；kie.ai: https://docs.kie.ai/market/kling/kling-3-0
  - Artificial Analysis 文生视频榜: https://artificialanalysis.ai/video/leaderboard/text-to-video ；图生视频榜: https://artificialanalysis.ai/video/leaderboard/image-to-video
  - 腾讯新闻 可灵3.0/3.0 Omni 维度测试分析报告（最系统的中文实测）: https://news.qq.com/rain/a/20260210A06EG900
  - 量子位中文实测（含逐镜头失败案例）: https://www.qbitai.com/2026/02/377608.html
  - Curious Refuge 评测（含 8.29/10 量化打分）: https://curiousrefuge.com/blog/kling-3-ai-video-generator-review

## 技术范式

- **paradigm**:
  端到端原生多模态统一架构 + 生成前推理规划的混合范式，闭源商业模型。官方称之为 All-in-One 技术理念：将影像创作中的理解、生成与编辑整合进单一模型的连续流程，实现文本/图像/音频/视频的多模态输入与输出统一。与学术界『外挂 LLM 规划器 + 视频扩散模型』的两段式不同，可灵3.0 把分镜规划内化为模型自身的生成前推理步骤——官方通稿提到的 vCoT（视觉思维链）即在实际生成画面前先分析并解构复杂场景，确定叙事流程、景别与机位调度，再交由生成主干渲染。技术前身 Kling-Omni 技术报告将该范式定义为 MVL（Multimodal Visual Language，多模态视觉语言）：以自然语言为语义骨架、融合多模态描述构建统一输入表示，把视频生成、编辑与推理任务统一进一个系统。不属于记忆增强自回归或流式交互范式：单次生成为一次性离线渲染，无跨请求记忆

## 记忆与一致性机制

- **character_consistency**:
  以外部参考条件锚定为主，是可灵3.0 最被官方强调的卖点，官方称其解决了行业长期存在的『主体崩坏』痛点。具体分四层：（1）图生视频 + 主体参考（官方称全球首创）——上传单张或多张参考图，对人物面部特征、服装细节、关键道具、品牌标识等做二次视觉锚定；其技术前身见 Kling-Omni 技术报告的 subject library 机制（同一主体多图联合条件化，在 identity/status/style/shot composition/actions 五维度上解耦，并支持 sketch reference）。（2）视频角色元素（Omni 档独有）——从一段 3 至 8 秒的单角色视频片段中同时提取角色的动态形象与音色特征，绑定为可复用的『数字演员』（官方 Omni 用户指南原文『3-8s video clip of a single character』）；注意此 3-8 秒是视频角色元素的专属规格，与通用参考视频的 3-10 秒（用户指南）/3-15.5 秒（API 文档，2026-06-17 起扩展）是不同口径。（3）多主体指代——支持三人及以上角色的指代消解，官方语法为 @元素名（如 @Boxer A、@Male Protagonist），官方明确警告元素名不可互为子串；素材上限：无参考视频且仅多图元素时参考图与元素合计不超过 7 个，含两类元素或有参考视频时不超过 4 个，参考视频每任务最多 1 个。（4）音色绑定，使声音与形象一并保持。实测校验（三个独立来源，结论一致）：量子位在 4 镜头样例中发现镜头2 即出现明显身份漂移（肤色明显变深、发型从斜偏变成寸头），整体评价约 80 分；腾讯新闻维度测试称面部与肢体轮廓在切换与小幅动作中稳定无明显崩坏，但『大动度动作、多镜头频繁切换场景下人像细节仍有轻微偏移』；Curious Refuge 指出锁定特写表现很强，但『色彩分级常在切点之间发生偏移』。重要副作用：使用参考视频（feature 模式）时官方规定原生音频不支持、audio 只能为 off，即最强的一致性手段与对白互斥

## ⚠️ 未确定字段

- org
- base_model_and_license
- architecture_highlights
- memory_mechanism
- memory_budget
- scene_style_consistency
- recurrence_distance_robustness
- shot_boundary_mechanism
- per_shot_control
- camera_control_granularity
- max_shots_duration
- streaming_interactive
- audio_video_joint
- script_decomposition
- narrative_semantics_preservation
- training_data
- eval_benchmark_used
- key_results
- inference_cost
- product_status
- limitations
- reference_conditioning_modalities

---
*来源: [`results/Kling_3_0_Omni.json`](../../results/Kling_3_0_Omni.json)*