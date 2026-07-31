# 多镜头视频生成技术（multi-shot / multi-scene video generation）— Wiki

共收录 **26** 个条目（调研日期 2026-07-30）。每个条目一页（全部调研字段），另有按字段分类的横向对比页。⚠️ 表示部分信息不确定。

## 综合总结

- [核心总结与技术演进 Playbook](playbook.md) — 范式迁移、六条技术路线对比、评测方法论警告、对短剧数据管线的可借鉴点

## 横向对比页

- [基本信息](topics/basic-info.md) — 名称、机构、发布时间、venue/类型、链接
- [技术范式](topics/paradigm-architecture.md) — 技术范式、基座模型与许可、架构要点
- [记忆与一致性机制](topics/memory-consistency.md) — 记忆机制、记忆预算、角色/场景一致性、复现距离鲁棒性
- [多镜头核心能力](topics/multishot-core.md) — 镜头边界机制、逐镜头控制、相机控制粒度、镜头数/时长上限、流式交互、音视频联合
- [叙事规划](topics/narrative-planning.md) — 脚本分镜分解、转场语义保持
- [训练数据](topics/training-data.md) — 多镜头训练数据的规模/来源/标注方式/可下载性
- [评测](topics/evaluation.md) — 使用的基准与核心结论
- [落地信息](topics/deployment.md) — 推理成本、可用状态、已知局限

## 条目目录

### 一、端到端多镜头：记忆机制路线（2026 主导范式）

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 1 | [MultiShotMaster](items/MultiShotMaster.md) | 快手可灵 | 2025年12月2日 | CVPR 2026 | 端到端（统一模型一次性联合生成全部镜头）的双向扩散多镜头生成 |
| 2 | [ShotStream](items/ShotStream.md) | 香港中文大学 MMLab + 快手可灵 | 2026年3月26日 | ECCV 2026 | 记忆增强的因果自回归 + 流式交互 |
| 3 | [CausalCine](items/CausalCine.md) | 香港科技大学 | 2026年5月12日 | arXiv 预印本 arXiv:2605.1…⚠️ | 记忆增强的因果自回归 + 全交互流式 |
| 4 | [StoryMem](items/StoryMem.md) | 南洋理工大学 S-Lab | 2025年12月22日 | arXiv 预印本 arXiv:2512.1…⚠️ | 记忆增强的迭代式镜头合成 |
| 5 | [Memento](items/Memento.md) | 百度文心 | 2026年6月12日 | arXiv 预印本 arXiv:2606.1…⚠️ | 记忆增强的自回归镜头级生成，核心创新在训练目标而非架构 |
| 6 | [Echo-Forcing](items/Echo_Forcing.md) | 中国科学院计算技术研究所 人工智能安全全国重点实… | 2026年5月 | arXiv 预印本 | 记忆增强自回归 + 免训练 |
| 7 | [FilmWeaver](items/FilmWeaver.md) | 快手科技 Kling 团队 | 2025年12月 | AAAI-2026 正式录用论文，已收入 P… | 记忆增强自回归 |

### 二、端到端多镜头：早期奠基工作

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 8 | [Long Context Tuning](items/Long_Context_Tuning_LCT.md) | 香港中文大学 | 2025年3月 | ICCV 2025 正式录用 | 端到端（统一模型） |
| 9 | [ShotAdapter](items/ShotAdapter.md) | Adobe | 2025年5月 | CVPR 2025 正式录用 | 端到端 + 轻量适配 |
| 10 | [HoloCine](items/HoloCine.md) | 香港科技大学 | 2025年10月 | CVPR 2026 Highlight | 端到端整体式生成 |

### 三、分镜/摄影语言控制路线

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 11 | [ShotVerse](items/ShotVerse.md) | 香港科技大学 MMLab@HKUST + 腾讯 … | 2026年3月 | arXiv 预印本⚠️ | 混合范式——plan-then-control |
| 12 | [ShotDirector](items/ShotDirector.md) | 复旦大学 + 上海人工智能实验室 | 2025年12月 | arXiv 预印本⚠️ | 端到端单模型生成——在一个 DiT 内一次性生成多镜头序列，… |
| 13 | [Auteur](items/Auteur.md) | 科奇大学 Koç University | 2026年6月 | arXiv 预印本⚠️ | LLM 规划 + 下游生成器解码的模块化流水线 |

### 四、Agent/LLM 规划路线

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 14 | [ViMax](items/ViMax.md) | 香港大学 HKU 数据智能实验室 | 2026年6月 | arXiv 预印本⚠️ | agent |
| 15 | [FilmAgent / MovieAgent](items/FilmAgent_MovieAgent.md) | ⚠️ | FilmAgent：2025年1… | ⚠️ | LLM 规划 + 多智能体 |
| 16 | [Camera Artist](items/Camera_Artist.md) | 中国传媒大学⚠️ | 2026年4月 | arXiv 预印本⚠️ | agent |

### 五、多镜头音视频联合生成

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 17 | [UnityShots](items/UnityShots.md) | 香港科技大学 | 2026年6月 | ⚠️ | 端到端 + 记忆增强自回归 |
| 18 | [CineDance](items/CineDance.md) | 上海交通大学 | 2026年6月 | arXiv 预印本，未见正式会议/期刊接收信… | 端到端（数据驱动路线）+ 分层结构化 caption 条件 |
| 19 | [MAVIN](items/MAVIN.md) | 北京大学 | 2026年6月 | ECCV 2026 Oral | 混合范式：前端是多智能体 LLM 脚本规划 |

### 六、Benchmark 与数据集

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 20 | [EntityBench + EntityMem](items/EntityBench_EntityMem.md) | 莱斯大学 Rice University | 2026年5月 | arXiv 预印本 | 双重定位：主体是 benchmark |
| 21 | [KathaTrace](items/KathaTrace.md) | Ramaiah Institute of Tec… | 2026年7月1日 | ⚠️ | 评测协议 / 基准数据集，非生成方法 |
| 22 | [多镜头开源数据集群](items/Multishot_Open_Datasets.md) | **CI-VID**：北京智源人工智能研究院 | **MovieBench** 2… | ⚠️ | 均为『数据集 / 基准』而非生成方法，但服务的技术范式不同，… |

### 七、商业产品

| # | 名称 | 机构 | 发布 | venue/类型 | 范式 |
|---|------|------|------|-----------|------|
| 23 | [可灵 Kling 3.0 / 可灵 Kling 3.0 Omni](items/Kling_3_0_Omni.md) | 快手科技⚠️ | 2026年2月 | 商业闭源产品 | 端到端原生多模态统一架构 + 生成前推理规划的混合范式，闭源… |
| 24 | [Seedance 2.0](items/Seedance_2_0.md) | 字节跳动 Seed 团队 | 2026-02 | 闭源商业产品 + 官方技术报告 | 端到端原生多模态联合生成 |
| 25 | [Veo 3.1 + Flow](items/Veo_3_1_Flow.md) | Google DeepMind | Veo 3.1 与 Veo 3.… | 商业产品 | 端到端闭源「文本/图像 → 视频+音频」联合生成模型，单次调… |
| 26 | [LTX-2.3](items/LTX_2_3.md) | Lightricks Ltd. | 2026年3月5日 | 开源产品 / 基础模型 | 端到端单次前向的音视频联合扩散生成 |
