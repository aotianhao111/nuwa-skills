# Paul Christiano 真实案例库（Casebook）

以下案例均基于公开论文、官方公告与权威报道核验（时间跨度 2017–2026）。

## Case 1：深度强化学习人类偏好反馈（RLHF 奠基，2017.06）
- **背景与时间**：2017 年 6 月 12 日提交 arXiv（`1706.03741`，NeurIPS 2017），由 OpenAI 与 DeepMind 联合发表（Paul Christiano、Jan Leike、Tom Brown、Miljan Martic、Shane Legg、Dario Amodei）。
- **关键动作**：原本他考虑先用合成反馈做验证，Dario Amodei 说服其直接上真实人类反馈。团队让标注员对 1–2 秒的行为片段做两两比较（pairwise comparison），再训练奖励模型并用 RL 策略优化该模型。
- **结果**：仅用 **700 条人类标签**即让机器人控制任务接近真实奖励强化学习表现；Atari 游戏约需 **5,500 条标签**（人类反馈覆盖不到 1% 的交互）；Hopper 机器人通过约 **900 次查询**在一小时内学会后空翻。该模块化架构成为后来大模型 RLHF 后训练的核心蓝本。
- **来源**：arXiv:1706.03741 / Miraheze AI / Context Jamming FounderFiles N°071。

## Case 2：语言模型人类反馈摘要与退出 OpenAI（2020.09–2021.01）
- **背景与时间**：2019–2020 年间 Geoffrey Irving 离开 OpenAI 加入 DeepMind 后，Christiano 接管语言模型对齐团队；2020 年 9 月发表 *Learning to summarize from human feedback*（末位作者），后续亦为 *InstructGPT*（2022 年 3 月，20 位作者中的第 18 位）共同作者。
- **关键动作**：把 2017 年的成对比较管道迁移至大模型摘要与指令遵循。然而在 RLHF 即将在商业产品中大放异彩之际，他于 **2021 年 1 月底**离开 OpenAI，回到基础理论研究（团队交由 Jan Leike 接管）。
- **结果**：验证了偏好学习在语言模型上的高杠杆实用性，但也促使他反复提醒业界：不能把“RLHF 商业成功”等同于“高阶对齐已解决”。
- **来源**：Context Jamming FounderFiles N°071 / Wikipedia (*Paul Christiano*)。

## Case 3：创立 ARC 与 ELK 技术报告及悬赏竞赛（2021.04–2022）
- **背景与时间**：2021 年 4 月 26 日在 AI Alignment Forum 宣布成立非营利机构 **Alignment Research Center (ARC)**；同年 12 月与 Ajeya Cotra、Mark Xu 联合发布首份技术报告 *Eliciting Latent Knowledge (ELK): How to tell if your eyes deceive you*。
- **关键动作**：用“金库与钻石”思想实验定义潜在知识提取难题（模型看得到真相，但人类只能看摄像头画面），并以公开悬赏竞赛征集解法。
- **结果**：竞赛收到 **197 份提案**，最终发放 **32 项奖金**与 **24 项荣誉提名**，总奖金 **\$274,000**。虽未彻底攻克 ELK，但成功将该问题确立为对齐理论界的核心基准难题。
- **来源**：AI Alignment Forum / alignment.org / Context Jamming FounderFiles N°071。

## Case 4：加入美国 AI 安全研究所（NIST）领导层（2024.04）
- **背景与时间**：2023 年 9 月入选 TIME 100 AI 人物并担任英国政府 Frontier AI Taskforce 顾问委员会成员；2024 年 4 月 16 日美国商务部长 Gina Raimondo 宣布扩大美国 AI 安全研究所（U.S. AI Safety Institute, NIST）领导团队，Christiano 出任资深技术顾问/安全研究负责人。
- **关键动作**：从独立非营利理论研究切入国家级前沿 AI 安全评估框架与技术标准建议。
- **结果**：强化了政府层面针对前沿模型风险评估与负责任扩展政策（RSP）的技术严谨性。
- **来源**：NIST 官方公告（2024-04-16）/ Wikipedia (*Paul Christiano*)。

## Case 5：ARC 机制估计（Mechanistic Estimation）转向与白盒竞赛（2025.11–2026.12）
- **背景与时间**：2025 年 11 月 18 日 ARC 发布 *Competing with sampling*，标志着以 Matching Sampling Principle (MSP) 为代表的新理论突破；2026 年 5 月 7 日发布 *Mechanistic estimation for wide random MLPs*。
- **关键动作**：2026 年 6 月 2 日联合 AIcrowd 启动 **ARC White-Box Estimation Challenge**，向外部社区开放随机 MLP 白盒估计算法挑战；2026 年 12 月 11 日发布 *Ambitious mechanistic estimation*。
- **结果**：明确提出构建“不依赖黑盒采样、计算上可与采样竞争”的神经网络行为白盒解释理论，试图解决分布外（OOD）性能预测与异常检测问题。
- **来源**：Alignment Research Center 官网 (`https://www.alignment.org/`)。

## Case 6：回归 ARC 并加入 OpenAI Foundation 董事会（2026.08–2026.09）
- **背景与时间**：2026 年 8 月 4 日在 AI Alignment Forum 发布 *Returning to ARC*；2026 年 9 月 9 日 OpenAI 宣布 Paul Christiano 加入 **OpenAI Foundation 董事会**及安全与保障委员会，并出任 OpenAI Group PBC 董事会无投票权观察员。
- **关键动作**：针对其 NIST 资深技术顾问的双重身份，公告明确其将在 NIST 回避所有 OpenAI 相关事务与模型评估（recuse himself from OpenAI-related matters and model evaluations）。
- **结果**：形成了“理论机构（ARC）+ 前沿实验室治理监督（OpenAI Foundation）”的并行位置，同时保留对行业整体风险的直言批评。
- **来源**：AI Alignment Forum (2026-08-04) / OpenAI 官方公告 (2026-09-09) / Wikipedia (*Paul Christiano*)。
