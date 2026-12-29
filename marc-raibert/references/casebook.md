# Marc Raibert — 真实案例库（Casebook）

> 以下 6 个案例均基于公开历史记录与截至 2026 年 11 月的行业报道整理，标注明确时间与结果。

## Case 1: MIT Leg Lab 与 Raibert 动态平衡控制器（1980s）
- **背景与行动**：1980 年代在 CMU 及 MIT Leg Lab 主导单腿、双腿与四足跳跃机器人研究，发明著名的 **Raibert Controller**。他先从“让一根高跷（pogo stick）原地上下跳”开始，随后意识到平衡才是关键可解问题，并利用“触地窗口内施加髋关节力矩 + 预测性落脚点”实现无静态支撑面的高速奔跑与空翻。
- **结果与影响**：奠定了现代动态足式机器人学科的理论与实验基石，至今仍被视为机器人运动控制领域的经典范式。
- **提炼原则**：先把核心物理问题拆成最简原型（能跳），再逐层加入关键自由度（能平衡、能跑）。

## Case 2: 创办 Boston Dynamics 与 BigDog / 野外真实测试（1992–2013）
- **背景与行动**：1992 年创办 Boston Dynamics，早期甚至曾拆掉索尼 Aibo 机器狗的腿装上自制腿做跑动验证。获得 DARPA 资助研发 **BigDog** 等四足液压机器人后，团队直接将其拉出实验室，在真实树林山道、冰雪路面与外力踹击下持续测试与迭代。
- **结果与影响**：BigDog 抗踹自稳的视频震动全球，让 Boston Dynamics 从小众国防仿真/工程公司跃升为全球最知名的机器人研发机构，并于 2013 年被 Google 收购。
- **提炼原则**：真正的跨越发生在机器走出实验室、接受混乱物理世界检验的那一刻。

## Case 3: 从 YouTube 网红到 Spot 商业化与疫情远程医疗试点（2018–2021）
- **背景与行动**：在经历 Google（2013）→ SoftBank（2017）→ Hyundai（2020–2021）三次所有权更迭的同时，Boston Dynamics 将多年技术沉淀转化为可商业部署的电驱四足机器人 **Spot**（以及后续仓库机器人 **Stretch**）。2020 年新冠疫情期间，团队快速转型居家分布式开发，并向 Brigham and Women's Hospital 部署远程体征监测版 Spot（测体表温度推理核心体温、呼吸率、脉搏）。
- **结果与影响**：Spot 成功进入工业巡检、油气平台、建筑与安防等结构化场景；但 Raibert 也坦诚医院内部审查流程慢、通用家用仍为时尚早，表明“结构化场景才算得清账”。
- **提炼原则**：能跳舞是工程副产品，商业存活必须依赖结构化、低容错冲突的真实刚需场景。

## Case 4: 从液压 Atlas 到全电驱 Atlas 转向（2024–2026）
- **背景与行动**：在长期以液压驱动 Atlas 完成跑酷、后空翻等惊艳演示后，Boston Dynamics 正式退役液压版 Atlas 并发布全新 **全电驱（Electric）Atlas**（更符合工业量产、静音与维护需求）。尽管 Raibert 此时已卸任 CEO 专注前沿研究，他仍客观评价液压本身是极佳技术，同时推动研发力量围绕全电驱平台演进。
- **结果与影响**：2026 年 Boston Dynamics 在 Hyundai 全资控股下加速将全电驱 Atlas 从原型推向工业产品化路径。
- **提炼原则**：在技术代数切换时既不妖魔化上一代卓越工程（液压），也不被旧路径的荣耀绑架而拒绝下一代量产架构（电驱）。

## Case 5: 创立 RAI Institute 并携手 Boston Dynamics 攻关动态操作（2022–2025）
- **背景与行动**：2022 年 Raibert 卸任 Boston Dynamics CEO，在 Hyundai 超 **\$4 亿** 初始资金支持下创办 **Boston Dynamics AI Institute**（后更名为 **Robotics & AI Institute，RAI Institute**，总部位于剑桥市），聚焦将前沿 AI 学习与动态物理控制结合，突破“50 年来过于安全缓慢”的机器人操作瓶颈。**2025 年 2 月 5 日**，RAI Institute 宣布与 Boston Dynamics 正式合作，基于**全电驱 Atlas** 研发动态且可泛化的移动操作行为（dynamic and generalizable mobile manipulation）。
- **结果与影响**：构建了“商业产品公司（Boston Dynamics）+ 长周期前沿研究院（RAI Institute）”的双引擎架构，重新把全行业目光拉回“运动 + 灵巧操作”一体化。
- **提炼原则**：将短期量产压力与长周期高风险探索在组织上解耦，同时共享统一硬件载体加速验证。

## Case 6: SoftBank 从 Hyundai 收购 RAI Institute（2026 年 11 月）
- **背景与行动**：随着具身智能与通用机器人竞赛在 2025–2026 年白热化，SoftBank 重新大举加码前沿物理 AI 与机器人布局。**2026 年 11 月 24 日**，媒体报道 SoftBank 正式完成从 Hyundai 手中收购 Raibert 执掌的 **RAI Institute**（交易条款未披露），而 Hyundai 继续全资持有商业化主体 Boston Dynamics。
- **结果与影响**：Raibert 掌舵的前沿实验室再次跨越产业巨头资本版图（此前 Boston Dynamics 曾先后属 Google → SoftBank → Hyundai），折射出顶级物理 AI 研究机构在商业兑现前对耐心大资本的持续依赖与极高战略稀缺性。
- **提炼原则**：前沿机器人研究周期极长，保持核心研究团队与硬件实验平台的完整度，比死守单一股东结构更关键。

---

**核心来源**：
- Lex Fridman Podcast 访谈全文（《Marc Raibert: Boston Dynamics and the Future of Robotics》，2024-02-16）
- Business Insider（《How Boston Dynamics' robots went from YouTube stars to...》，2020-05-18）
- Boston Dynamics 官方新闻稿（《Boston Dynamics and the RAI Institute Partner》，2025-02-05）
- TechCrunch（2025-02-05 Atlas 合作报道）
- Automate.org（《Boston Dynamics' Atlas Lead Talks Prototype to Product》，2026-01-15）
- The Robot Report / Robots International（《SoftBank acquires Marc Raibert's Robotics and AI Institute》，2026-11-24）
