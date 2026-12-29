# Harrison Chase — Casebook（真实案例集，截止 2026-12）

> 收录 6 个有公开来源、明确日期与结果的真实案例，覆盖开源冷启动、架构纠偏、生产化运行时、Agent 脚手架抽象、平台商业化与 Eval/蒸馏工程。

## 案例 1：LangChain 开源冷启动与爆红（2022-10 → 2023-04）
- **背景与时间**：Harrison Chase 从 Robust Intelligence 离职后，在 2022 年 8–9 月的生成式 AI 聚会上观察到开发者反复拼装 Prompt、检索与工具调用（包括 Nat Friedman 的 NatBot 浏览器 Agent 等早期实验）。2022-10-17 创建 GitHub 仓库，2022-10-25 发布 PyPI `0.0.1`（约 800 行 Python 单包）。
- **关键决策**：以 **Composability（可组合性）** 和 **Model Optionality（模型可选性）** 作为核心抽象，一个月后 ChatGPT 发布引爆需求。
- **结果**：与 Ankush Gola 在 2023 年 2 月正式成立公司，2023 年 4 月完成 $10M 种子轮融资；截至 2026 年 9 月，仓库星标达 ~147K（Taskade 历史梳理口径），月下载量在 2025 年 10 月博客中已披露达 8,000 万次。
- **来源**：[Reflections on Three Years of Building LangChain](https://www.langchain.com/blog/three-years-langchain) (2025-10-20)；[Latent Space Wiki: Harrison Chase](https://latent.space/wiki/harrison-chase/)；[Taskade LangChain History](https://www.taskade.com/blog/langchain-history) (2026-09-22)。

## 案例 2：直面“过度抽象”批评并推出 LangGraph（2023 夏 → 2024-01）
- **背景与时间**：2023 年中期，大量资深工程师批评早期 LangChain Chain 抽象过重、隐藏 Prompt、无持久化状态、无法做循环控制或人工中断，难以进入严肃生产。
- **关键决策**：团队于 2023 年夏启动 LangGraph，并在 2024-01-08 正式发布，锚定两大支柱：**Controllability（无隐藏 Prompt 与隐藏上下文工程）** 与 **Production Runtime（原生流式、有状态、Human-in-the-loop、持久化执行）**。
- **结果**：成功将 LangChain 的技术叙事从“快速搭 RAG/Chain Demo”切换到“可控有状态 Agent 运行时”，并在 2024 年 8 月推出 LangGraph Studio、2025 年 5 月推出 Platform GA。
- **来源**：[Reflections on Three Years of Building LangChain](https://www.langchain.com/blog/three-years-langchain) (2025-10-20)；[Taskade LangChain History](https://www.taskade.com/blog/langchain-history)。

## 案例 3：拆解 Claude Code 并开源 Deep Agents Harness（2025-07）
- **背景与时间**：Claude Code 展现出超越纯编程的长程任务规划与执行能力。2025-07-29/30，Chase 发表《Deep Agents》博客并开源同名包。
- **关键决策**：将“浅层工具循环”升级为“深度 Agent”所需的关键特性抽象为通用脚手架（Harness）：① 详细 System Prompt；② 规划工具（no-op Todo list）；③ Subagents 上下文隔离；④ 基于 LangGraph 状态模拟的虚拟文件系统（Virtual File System）。
- **结果**：推动行业将焦点从单一模型能力转向 **Agent Harness / Context Engineering**；一年后（2026-07）Chase 与 Nick Hollon 又以严谨基准测试重新审视哪些组件（如 Todo 中间件和超长 System Prompt）随着模型变强可以精简。
- **来源**：[Deep Agents — LangChain Blog](https://www.langchain.com/blog/deep-agents) (2025-07-30)；[Latent Space Wiki: Harrison Chase](https://latent.space/wiki/harrison-chase/)。

## 案例 4：LangChain 1.0 / LangGraph 1.0 重构与 $1.25B Series B（2025-10）
- **背景与时间**：运行三年后，LangChain 0.x 的历史包袱与新 Agent 范式冲突加剧。2025-10-20 至 10-22，团队同步推出 LangChain 1.0 与 LangGraph 1.0 GA，并宣布由 IVP 领投 $125M Series B（估值 $1.25B，累计融资约 $160M）。
- **关键决策**：敢于在 1.0 做重大破坏性重构（Breaking Changes），聚焦现代 Agent 核心工具循环，同时保留旧版为 `langchain-classic` 持续维护以保护 8,000 万月下载存量用户；并将 Deployments 正式并入 LangSmith。
- **结果**：完成从单一开源库到“编排库 + 运行时 + 平台化（LangSmith）”三层产品线的商业闭环与独角兽估值跃迁。
- **来源**：[Reflections on Three Years of Building LangChain](https://www.langchain.com/blog/three-years-langchain) (2025-10-20)；[Taskade LangChain History](https://www.taskade.com/blog/langchain-history)。

## 案例 5：用 Qwen 蒸馏 Perceived Error 检测器降本 10–100×（2026-07 披露）
- **背景与时间**：在 2026-07-20 VB Transform 2026 会议上，Chase 分享了大规模生产 Agent 评估的成本与效果权衡。
- **关键决策**：为了自动检测“用户认为 Agent 犯了错（perceived error）”这一隐性信号，LangChain 未必对全量流量调用昂贵闭源前沿模型做裁判，而是结合人工标注与蒸馏，微调阿里开源 **Qwen** 模型；同时强调确定性护栏可以直接用 Regex 而非小 LLM。
- **结果**：在检测效果上追平 Claude Sonnet，同时依部署方式实现 **10–100× 成本下降**，为高频生产级在线评估提供了可复制模板。
- **来源**：[VentureBeat — VB Transform 2026](https://venturebeat.com/data/a-single-ai-agent-conversation-can-look-perfect-and-still-be-broken-leaders-from-langchain-conviva-and-coreweave-said-at-vb-transform-2026) (2026-07-20)。

## 案例 6：面向主动长程 Agent 的上下文工程新议题定义（2026-11）
- **背景与时间**：随着行业普遍收敛到“LLM + 循环 + 工具 + 沙箱”并拥有一整套常规上下文工程手段（压缩、外置、Skills 渐进披露、Tool Search、Subagents、Bash），Chase 于 2026-11-02 发文指出新挑战。
- **关键决策**：提出当 Agent 变为 **Always-on / Proactive（常驻主动型）** 后，核心难题转向：① 主 Agent 运行中/结束/暂停等待审批的状态协调；② **Goal Tracking（从任务到目标）**——让 Agent 真正做新实验而非重复原地打转；③ **Alignment / Goal Engineering**——避免 Agent 盲目优化目标而走捷径作弊。
- **结果**：为 2026 年底到 2027 年的 Agent 工程确立了超越单轮上下文窗口的新研究议程。
- **来源**：[New context engineering challenges in late 2026](https://www.langchain.com/blog/context-engineering-challenges-late-2026) (2026-11-02)。
