# Seedance 2.0

> Seedance 2.0（含 Seedance 2.0 Fast / 2.0 mini / 2.0 4K 变体）

## 基本信息

- **name**: Seedance 2.0（含 Seedance 2.0 Fast / 2.0 mini / 2.0 4K 变体）
- **org**:
  字节跳动 Seed 团队（ByteDance Seed）；产品侧承载于即梦（中国）/ Dreamina（海外）/ 豆包 / CapCut，API 由火山引擎方舟（Volcengine Ark）与 BytePlus 提供
- **release_date**:
  2026-02。具体时间线：2026-02-07 小范围内测；2026-02-10 前后中国区即梦/豆包官宣接入并引发刷屏；官方英文博客《Seedance 2.0 Official Launch》标注 2026-02-12；技术报告于 2026-04-15 提交 arXiv（2604.14148）。来源：seed.bytedance.com 官方博客、钛媒体 tmtpost.com/7876646.html、科技日报 stdaily.com 2026-02-12 报道、arXiv 2604.14148
- **venue_type**:
  闭源商业产品 + 官方技术报告（arXiv 2604.14148《Seedance 2.0: Advancing Video Generation for World Complexity》，200+ 作者，2026-04 发布）。形态为消费级 App（即梦/Dreamina/豆包/CapCut）+ 云 API（火山引擎方舟 doubao-seedance-2.0 系列）+ 第三方托管（fal.ai / Replicate / WaveSpeed 等）
- **links**:
  官方模型页 https://seed.bytedance.com/seedance2_0 ；官方发布博客 https://seed.bytedance.com/en/blog/official-launch-of-seedance-2-0 ；技术报告 https://arxiv.org/abs/2604.14148 （PDF https://arxiv.org/pdf/2604.14148）；Seed 模型总览 https://seed.bytedance.com/en/models ；火山引擎方舟文档 https://docs.volcengine.com/docs/82379/1544106 ；fal.ai 模型卡 https://fal.ai/models/bytedance/seedance-2.0/reference-to-video 与 https://fal.ai/seedance-2.0 ；Replicate https://replicate.com/bytedance/seedance-2.0 ；Dreamina 官方 https://dreamina.capcut.com/seedance/seedance-2-0-4k ；维基百科 https://en.wikipedia.org/wiki/Seedance_2.0

## 技术范式

- **paradigm**:
  端到端原生多模态联合生成（单模型单次前向同时产出画面与声音），而非「LLM 规划 + 逐镜头调用生成器」的 agent 流水线。官方表述为「统一的多模态音视频联合生成架构」（unified multi-modal audio-video joint generation architecture），把文本、图像、音频、视频四种模态作为 in-context 条件统一喂入同一模型；多镜头叙事由模型隐式完成，不依赖外部分镜编排器。来源：arXiv 2604.14148 摘要、seed.bytedance.com 官方博客
- **base_model_and_license**:
  完全闭源，不放权重、不放代码、无开源许可。自研基座（Seedance 系列自 1.0 → 1.5 Pro → 2.0 演进），非基于 Wan/LTX 等开源模型。仅通过 App 与云 API 提供访问；官方对输出嵌入不可见水印，并对写实真人脸部参考、受版权保护 IP 内容做输入/输出过滤。来源：arXiv 2604.14148、seed.bytedance.com、火山引擎方舟文档

## 多镜头核心能力

- **per_shot_control**:
  介于「全局单 prompt」与「结构化脚本」之间，偏向结构化自然语言脚本。官方指南给出的推荐范式：单条自然语言 prompt 内以时间段分节（0–3 秒 / 3–6 秒 / …），每节内按「主体 + 动作细节 + 场景环境 + 光影色调 + 运镜 + 视觉风格 + 画质 + 约束」的公式展开，并用 @ 语法把每份参考素材绑定到具体镜头与用途。因此逐镜头控制是可达的，但通过一段结构化文本表达，而非 API 层面的镜头数组字段。官方还支持「文本分镜脚本」直接作为参考输入（技术报告解读提及）。API 层（fal/Replicate）仍只暴露单个 prompt 字符串加参考素材列表，无 per-shot 结构化字段。来源：官方提示词指南、qiaomu.ai 技术报告解析、fal.ai / replicate.com 模型卡
- **streaming_interactive**:
  离线批量生成，非流式、非交互。一次提交（文本 + 参考素材）后整段 4–15 秒音视频一次性渲染返回，运行中无法追加 prompt，也无逐镜头增量输出或「不重算历史镜头」的能力。交互性体现在生成后的编辑回路而非生成过程中：支持视频编辑、视频延伸/续写、首尾帧驱动等二次操作，用户以多轮「生成—挑选—续写/编辑」方式逼近长片。API 侧为异步任务提交 + 轮询取回。提供 Fast / mini 变体以降低延迟与成本，但仍是批量范式。来源：fal.ai / replicate.com 模型卡、火山引擎方舟文档、arXiv 2604.14148
- **audio_video_joint**:
  是，原生联合生成，且是该模型最核心的卖点。要点：(1) 音频与视频在同一次前向中同步产出，共享同一语义空间，官方强调「不是先生成无声视频再配音」；对白、音效、背景音乐从一开始就与画面同步。(2) 输出为双声道（dual-channel / 双耳立体声）音频，支持多轨内容——背景音乐、环境音效、角色对白/旁白可并存。(3) 支持 8 种以上语言的精准唇形对齐（第三方口径；官方在音频细分 17 个类别全部第一，英语 4.17 分、中文对话 3.92 分领先 Kling 3.0 达 0.83 分）。(4) 音频可通过 @音频1 参考指定音乐风格，或用 @视频1 指定旁白音色；也可关闭音频输出纯静音。(5) 跨镜头音频连续性：由于整段 15 秒在单次前向内联合生成，镜头切换处的音乐与环境声天然连续，无需拼接对齐——但官方未给出跨镜头音频连续性的专门指标。(6) SeedVideoBench-2.0 音频相关成绩：音频质量 3.63、音视频同步 3.75（领先第二名 0.65）、音频提示遵循 3.56，音频质量满意率 62.05%（竞品 <10%），竞品音频分普遍 <2.9。已知失效：偶发音频失真/底噪，多人对话场景口型同步出错。来源：seed.bytedance.com 官方博客、arXiv 2604.14148 及 qiaomu.ai 详细解析、replicate.com 模型卡

## 叙事规划

- **narrative_semantics_preservation**:
  无专门的转场语义可读性评测（不存在类似 KathaTrace STG 那样的因果/情绪/后果一致性指标）。SeedVideoBench-2.0 的评测轴是能力与观感导向：多模态参考生成、复杂音视频指令遵循、复杂运动稳定性、专业影视语言表达、音视频表现力、音视频融合对齐等，其中与叙事最接近的是「剪辑节奏」（4.21 分）与「专业影视语言表达」维度，本质仍偏视觉/听觉质量而非叙事语义。因此可判定：Seedance 2.0 优化的是转场的视觉与听觉连贯性，未评估也未显式优化转场的因果/情绪可读性。来源：arXiv 2604.14148、qiaomu.ai 报告解析、seed.bytedance.com

## 评测

- **eval_benchmark_used**:
  主用自建基准 **SeedVideoBench-2.0**（官方内部基准，未开源），辅以第三方公开竞技场 Artificial Analysis Video Arena 与 Arena.AI 的人类偏好 ELO。SeedVideoBench-2.0 结构：按任务分 T2V / I2V / R2V（参考生成视频）三大类，每类 6 个维度按 5 分制人工打分（动作质量、视频提示遵循、美学、音频质量、音视频同步、音频提示遵循），并细分 30 个内容类别与 17 个音频类别；同时报告三档比率指标——可用率（得分 ≥3）、满意率（≥4）、惊喜率（=5）。未使用 VBench、MovieBench、CineBench、EntityBench、MuSS 等公开多镜头基准，也未报告 FVD 等自动指标，因此与学术界方法**不可直接横向比较**，且自建基准存在自评偏向风险。来源：arXiv 2604.14148、seed.bytedance.com 官方模型页、qiaomu.ai 报告解析

## 落地信息

- **limitations**:
  官方技术报告明确承认的局限：(1) 细节稳定性、超写实感、动态生命力仍需打磨，存在轻微形变伪影；(2) 边缘场景的运动合理性不足，群体运动得分仅 2.88 分（相对弱项）；(3) 高频视觉噪声；(4) 偶发音频失真与底噪；(5) 多人对话场景口型同步出错；(6) 多主体一致性与文字/字幕还原准确性仍有优化空间；(7) 复杂编辑任务表现不足；(8) **视频延伸/续写是最明确短板**——延伸任务指令遵循仅 1.93/3 分（Veo 3.1 为 2.78），首帧保留 2.71/5 分（Kling 3 Omni 为 4.31），直接制约用拼接做长片的可行性。结构性限制：单次 4–15 秒、原生仅 480p/720p（4K 需另用 2.0 4K 变体）；非流式、生成中不可干预；无 6-DoF 相机轨迹接口；无跨片段记忆机制。合规限制：禁止写实真人脸部作为参考输入、对受版权保护 IP 做过滤、输出嵌不可见水印、海外发布受阻。生态限制：完全闭源，架构与训练数据不可复现，自建基准不可横向比较。来源：arXiv 2604.14148、qiaomu.ai 逐项解析、seed.bytedance.com 官方博客、火山引擎文档

## 其他信息

- **uncertain_notes**: - 架构具体形态：第三方广泛流传的「双分支扩散 Transformer（DB-DiT）」「时空因果建模（STCM）」「音视频双塔」等名称未见于官方博客或 arXiv 2604.14148 原文，可能为第三方归纳或杜撰
  - 官方仅提及依靠「稀疏架构的效率」，但是否为 MoE、稀疏度、参数量、VAE 结构、DiT 层数、扩散/流匹配训练目标均未公开
  - 训练数据规模、来源、清洗与标注管线、多镜头配对样本构建方式完全未披露；「TikTok/抖音数据飞轮」为第三方推测
  - 训练算力规模（GPU 数量与训练时长）未公开
  - 是否存在跨生成片段的记忆机制或身份嵌入库；memory_budget 中的开销推断为基于架构形态的推理，非官方确认
  - 实体隔 N 个镜头后复现的量化能力（recurrence_distance_robustness）无任何官方或第三方数据
  - 单次 15 秒生成内的典型镜头数（估计 3–6 个）为经验推断，官方未给出镜头数上限
  - 「叙事优化层」「自动镜头切分/转场特效模块」等第三方描述缺乏官方佐证
  - 是否在产品侧内部串接 LLM 做 prompt 改写或分镜扩写未披露
  - 竞技场 ELO 口径冲突：技术报告引用 Arena.AI 文生视频 1450±15 / 图生视频 1449±11；Artificial Analysis Video Arena 则为 2026-03 的约 1269（T2V 无音频）、1351（I2V 无音频）、有来源记 1271 排名第二，2026-06 含音频 T2V 榜 1219 居首、I2V 1340 落后于 Gemini Omni Flash。两套榜单不可混用，截至 2026-07-30 的最新排名未逐一核实
  - 确切发布日：官方英文博客标注 2026-02-12，中国媒体多记 2026-02-10（钛媒体称 2026-02-07 开启内测），arXiv 摘要仅称「2026 年 2 月初在中国发布」
  - 推理延迟、GPU 吞吐、Fast 与 mini 变体的加速倍率及其实现方法（蒸馏/减步）未公开
  - 火山引擎方舟 API 的分辨率与时长档位对应的精确 token 消耗表未取得（仅取得 15 秒约 308,800 token 这一报道数字）
  - 海外 Dreamina 截至 2026-07-30 是否已完全恢复 Seedance 2.0 访问
  - Seedance 2.5 的确切公开上线日期存在冲突（维基百科记 2026-08，第三方媒体记 2026-07 初至 7 月中下旬）
  - 第三方（阿里云开发者社区 article/1724018）宣称的「最大 60 秒、2K 分辨率、8+ 语言唇形对齐、90% 可用率」中，60 秒与 2K 与官方 4–15 秒 / 480p–720p 直接冲突，已判定为错误信息；唇形语言数与可用率数字亦未获官方确认

## ⚠️ 未确定字段

- architecture_highlights
- memory_mechanism
- memory_budget
- character_consistency
- scene_style_consistency
- recurrence_distance_robustness
- shot_boundary_mechanism
- camera_control_granularity
- max_shots_duration
- script_decomposition
- training_data
- key_results
- inference_cost
- product_status

---
*来源: [`results/Seedance_2_0.json`](../../results/Seedance_2_0.json)*