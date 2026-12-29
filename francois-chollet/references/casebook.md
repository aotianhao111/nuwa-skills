# François Chollet 真实案例集（Casebook）

> 说明：以下 6 个案例均基于 ARC Prize 官方博客/主页、公开访谈整理文档、以及 Ndea 公开档案与 Wikipedia/研究报道。

---

## 案例 1：创建 Keras 并在 Google 长期开源维护（2015–2024-11）
- **背景**：早期深度学习框架（Theano、Torch、早期 TensorFlow）配置繁琐、学习门槛高。2015 年 Chollet 发布开源框架 **Keras**，并随后在 Google 任职逾九年持续主导其演进（同时撰写经典教材 *Deep Learning with Python*）。
- **关键动作**：坚持以人类开发者认知体验为核心，提供清晰、模块化、可扩展的 API 抽象，并最终支持多后端（TensorFlow/JAX/PyTorch 兼容思路）。
- **结果与验证**：Keras 成为全球最广泛使用的深度学习框架之一；2024 年 11 月 Chollet 宣布离开 Google 创业时，仍明确表示将在外部继续参与 Keras 开源项目维护。
- **来源**：[Ndea Wiki Profile](https://vivarium.sh/wiki/wiki/Ndea.html)

---

## 案例 2：发表《On the Measure of Intelligence》与首代 ARC 基准（2019）
- **背景**：AI 社区长期用 ImageNet、Atari、GLUE 等单任务榜单高分来宣称“超越人类”，但 Chollet 发现高分往往源于针对考卷的过拟合与海量数据记忆。
- **关键动作**：2019 年发表奠基论文 *On the Measure of Intelligence*，将智能重新定义为“在任务范围内获取新技能的效率（skill acquisition efficiency）”，并发布仅依赖少量核心人类先验（Core Knowledge）的抽象视觉推理数据集 **ARC-AGI-1**。
- **结果与验证**：ARC-AGI 成为全球争论“缩放 LLM 是否等于通向 AGI”的最核心标尺之一，在长达约 5 年内成功抵御了多代纯前向 GPT 模型的暴力突破。
- **来源**：[Ndea Wiki Profile](https://vivarium.sh/wiki/wiki/Ndea.html)；[ARC Prize](https://arcprize.org/)

---

## 案例 3：OpenAI o3 在 ARC-AGI-1 突破 75.7% / 87.5% 与冷静拆解（2024-12-20）
- **背景**：2024 年 12 月 20 日，OpenAI 发布推理模型 o3，ARC Prize 官方同步公布了 o3 在 ARC-AGI-1 Semi-Private Evaluation 集上的评测结果。
- **关键动作**：Chollet 与 ARC Prize 团队客观披露两个关键配置：
  - 在公开榜 \$10k 算力上限配置下，o3 得分 **75.7%**；
  - 在高算力（**172x**）配置下，o3 得分 **87.5%**。
  同时他严厉克制行业 hype：明确强调这证明了测试时搜索/推理范式的重大拐点，但**高算力成本与是否真正具备通用学习效率仍存疑问，绝不等于 AGI 已达成**，并呼吁 2025 年通过竞赛推动开源复现。
- **结果与验证**：成为 AI 评测史上“透明披露算力成本、拒绝过度解读跑分”的典范案例。
- **来源**：[ARC Prize Blog: o3 Breakthrough](https://arcprize.org/blog/oai-o3-pub-breakthrough) (2024-12-20)；[Reddit r/MachineLearning Discussion](https://www.reddit.com/r/MachineLearning/comments/1hiq3tz/d_openai_o3_875_high_score_on_arc_prize_challenge/)

---

## 案例 4：与 Mike Knoop 联合创立研究实验室 Ndea（2025-01）
- **背景**：离开 Google 后，Chollet 于 **2025 年 1 月** 与 Zapier 联合创始人 Mike Knoop 共同创立远程优先的研究实验室 **Ndea**（Knoop 任 CEO）。
- **关键动作**：定位为“纯研究优先实验室（research-first lab）”，旨在打造**融合直觉模式识别（深度学习）与形式化推理（程序合成）的统一架构**，追求能持续自我改进、加速科学发现的 AGI。公开资料显示其参与了 Y Combinator Winter 2026 批次，截至 2026 年报道累计融资约 4300 万美元。
- **结果与验证**：截至 2026 年中，Ndea 尚未发布商业化产品，属于押注非纯 LLM 缩放路线的新锐基础研究力量。
- **来源**：[Ndea Wiki Profile](https://vivarium.sh/wiki/wiki/Ndea.html)

---

## 案例 5：发布 ARC-AGI-2，持续提高泛化与抗记忆难度（2025）
- **背景**：在 o3 等推理模型攻克大部分 ARC-AGI-1 任务后，原有静态网格谜题已接近饱和，且暴露出大量可借助高算力枚举的弱点。
- **关键动作**：ARC Prize 推出 **ARC-AGI-2**，强化多步符号组合、上下文规则依赖与更高的新奇性要求，继续坚持“人类直观易解、AI 难以靠死记硬背或纯插值解决”。
- **结果与验证**：在 ARC Prize 2025–2026 竞赛中被设为开源方案攻关的核心赛道之一。
- **来源**：[ARC Prize](https://arcprize.org/)；[ARC-AGI-3 Launch Blog](https://arcprize.org/blog/arc-agi-3-launch) (2026-03-25)

---

## 案例 6：发布 ARC-AGI-3 — 首个全交互式智能体基准（2026-03-25）
- **背景**：2026 年 3 月 25 日，Chollet 在旧金山 Y Combinator HQ 主持发布 **ARC-AGI-3**（现场与 OpenAI CEO Sam Altman 进行炉边对话），同时开启总奖金超过 **200 万美元**的 ARC Prize 2026。
- **关键动作**：将评估范式从“静态输入→输出谜题”升级为**首个完全交互式基准**——由人类游戏设计师团队手工打造数百个原创回合制环境，要求智能体在没有说明书的情况下通过交互探索规则、规划动作并高效适应新环境。
- **结果与验证**：截至 2026 年底，ARC Prize 仍将 ARC-AGI-3 标为“全球唯一尚未被攻克的衡量智能体智能（agentic intelligence）的基准”，推动行业从“静态推理刷分”转向“真实交互学习效率”。
- **来源**：[ARC Prize Blog: Announcing ARC-AGI-3](https://arcprize.org/blog/arc-agi-3-launch) (2026-03-25)；[ARC Prize](https://arcprize.org/)
