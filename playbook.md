# 核心总结与技术演进 Playbook

[← 返回索引](index.md)

> 基于 26 个条目的深度调研提炼（调研日期 2026-07-30）。每条结论都可回溯到条目页的具体字段。

## 一句话总结

多镜头视频生成在 2025 年底至 2026 年经历了范式迁移：从"LLM 规划 + 逐镜头独立生成 + 事后一致性对齐"转向 **"统一模型 + 显式记忆/KV 上下文的自回归镜头合成"**，其中"记忆怎么设计"取代"规划怎么做"成为区分方法的第一大轴；同时长出了**多镜头音视频联合生成**与**流式交互生成**两个全新品类，而评测侧则暴露出"视觉一致 ≠ 叙事成立"的系统性盲区。

## 1. 范式演进时间线

```
2023-2024        2025                       2025-12 ~ 2026-07
LLM规划期    →   端到端奠基期            →   记忆机制爆发期
VideoDirectorGPT LCT (ICCV'25, 全历史attention)  MultiShotMaster (无记忆全注意力上限)
FilmAgent        ShotAdapter (boundary token)    ShotStream/FilmWeaver (有界双缓存)
逐镜头独立生成    HoloCine (整体式生成)           CausalCine (KV检索) / StoryMem (显式关键帧库)
+事后对齐                                        Memento (记忆重建训练目标) / Echo-Forcing (免训练)
```

关键转折点：LCT 论文自述的局限——"自回归把全部历史 token 作为条件，有效但冗余"——正是整个 2026 有界记忆路线的问题起点。O(N²) 全注意力（MultiShotMaster，上限 5 镜头）与有界记忆（ShotStream 27 latent 帧双缓存外推到长叙事）的对比，就是这条演进线的两端。

## 2. 六条技术路线怎么选

| 路线 | 代表 | 适用场景 | 主要短板 |
|---|---|---|---|
| 记忆增强自回归 | ShotStream, StoryMem, Memento | 长叙事、需要角色跨镜头复现 | 多数未放权重；外推仍会衰减 |
| 无记忆整体式 | MultiShotMaster, HoloCine | ≤5-13 镜头的短叙事，质量优先 | O(N²)，镜头数硬上限 |
| 免训练记忆 | Echo-Forcing | 没有训练资源、想改造现有单镜头模型 | 无权重，继承基座许可 |
| 分镜/相机控制 | ShotVerse, ShotDirector | 需要精确摄影语言（景别/轨迹/转场类型） | 仅 2-4 镜头，相机精度与叙事长度成反比 |
| Agent 编排 | ViMax | 快速搭 demo、闭源模型组合、8-16 镜头 | 依赖商业 API（~$17.5/故事）；VLM 裁判不可靠 |
| 音视频联合 | UnityShots, MAVIN, CineDance | 需要对白/音效跨镜头连续 | 全部未真正开源；识别一致性弱 |

**开源可用性速查**（截至 2026-07，逐项核实）：
- ✅ **真正可用**：MultiShotMaster（Apache 2.0，权重+训练代码）、Memento（Apache 2.0 全开源）、StoryMem（LoRA 权重）、ShotDirector（代码+权重）、ViMax（MIT）、HoloCine（权重开源但 **CC BY-NC-SA 仅限非商用**，且只放了 15s 短版）
- ❌ **宣称开源但实际不可用**：UnityShots（repo 只有 README）、MuSS 数据集（只有构建管线）、ShotVerse（"acceptance 后放出"）
- ❌ **完全闭源**：LCT、ShotAdapter、FilmWeaver、Auteur、Camera Artist

## 3. 评测方法论的两个警告

1. **DINOv2 余弦相似度测不出身份衰减**（EntityBench）：各方法的 DINOv2 分数几乎不随复现间隔变化，而 LLM 身份判别在相同样本上显示基线方法急剧衰减（HoloCine 0.765 → 0.420 @间隔11-20镜头）。DINOv2 奖励的是"泛化视觉自相似"而非身份保持。LLM 裁判经验证 κ=0.93-0.94，达到人际一致水平。**自建评测时不要用 embedding 相似度做跨镜头一致性指标。**
2. **视觉一致 ≠ 叙事成立**（KathaTrace 的"语义轨迹坍缩"）：画面连贯、角色一致，但镜头之间的因果/情绪/后果含义消失。视觉一致性最强的 StoryDiffusion 反而 STG 最差（34.8）。HoloCine 的自述失效模式是同一问题的生成侧版本：往杯子倒水，下一镜头杯子又是空的——动作改变物体状态的逻辑后果无法保持。

## 4. 商业产品现状（2026-07，官方口径核实）

| 产品 | 多镜头能力 | 关键限制 |
|---|---|---|
| Kling 3.0 Omni | 官方 API：最多 6 镜头/15s，逐镜头 prompt | 实测可用仅 2-4 镜头；**参考视频模式与原生音频互斥**；"共享 noise schedule"系第三方杜撰 |
| Seedance 2.0 | @-reference 9图+3视频+3音轨（≤12文件） | 单 clip 15s；转场控制弱于 Kling |
| Veo 3.1 + Flow | Extend 可达 148s | 长时长仅 720p，与 4K 不可组合；参考图上限 3 张 |
| LTX-2.3 | **本体无任何多镜头能力** | 许可非 Apache 2.0（$10M 营收门槛）；因唯一开源原生音视频联合而成为下游多镜头工作基座 |
| Sora | — | 独立应用已于 2026-04-26 下线，仅存于 ChatGPT |

## 5. 对短剧数据管线的可借鉴点

1. **MultiShotMaster 公开了完整自动标注管线**，与我们现有流程高度同构：TransNetV2 切分 → 场景分组 → YOLOv11/ByteTrack/SAM 主体追踪 → OmniEraser 背景提取 → Gemini-2.5 层次化 caption + 跨镜头身份合并。
2. **Group/层次化 captioning 已是事实标准**：全局场景描述 + 逐镜头描述，且（Memento 做法）全局与逐镜头 caption 使用固定的、无代词的主体名——直接解决"男人/他/穿夹克的人"这类指代漂移导致的身份索引失败。FilmWeaver 用 Gemini 2.5 Pro 一次性给整组镜头写 caption 也是同一思路。
3. **弱配对数据可能就够了**：CausalCine 主张必须用原生长多镜头视频训练，但 StoryMem 证明当记忆是显式的时，按元数据聚类的单镜头 clip（同上传者/同时段/caption 相似）即可——后者的获取成本低一个量级。ShotAdapter 也是纯合成多镜头数据。
4. **烧录字幕要在训练前抹除**：UnityShots 对约 20% 样本做了字幕抹除以对齐下游分布（与我们 EasyOCR 管线直接相关）。
5. **数据构建三档配方**（按源质量升序）：合成拼接（ShotAdapter，聚类单镜头 clip）→ 电影/纪录片两级边界检测（LCT，scene-boundary vs shot-cut，~500K 场景）→ 电影/剧集 + 字幕去除 + 美学打分（HoloCine，400K 样本，5s/15s/60s 分桶）。
6. **参考扰动防复制**（MAVIN）：用 Qwen-Image-Edit 改姿态、Qwen3-TTS 换语句生成参考，强迫模型学身份不变量而非直接复制参考帧。

## 6. 仍未解决的开放问题

- **长程复现衰减**：所有方法的跨镜头实体一致性都随复现距离衰减（EntityBench 最难档 48 镜头间隔，无方法可靠通过）。
- **相机精度 vs 叙事长度**：ShotVerse（相机最准）只有 2-4 镜头，ViMax（16 镜头）相机控制最弱，没有方法两者兼得。
- **音视频联合的身份短板**：MAVIN 转场准确率提升 98% 但角色一致性仅 +3.2%——时间结构可以用 attention mask 硬编码，身份保持仍需记忆。
- **训练/推理外推落差**：训练见过的镜头数上限与推理外推上限之间的差距（如 MultiShotMaster 训练 ≤5 镜头）是普遍的质量崩溃点。
