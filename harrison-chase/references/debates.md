# Harrison Chase — Debates（3 个核心技术/战略张力与反证）

## 张力 1：Agent 框架抽象 vs “Just Use the SDK”
- **Harrison Chase / LangChain 立场**：LLM 周围的通用难题（有状态运行、流式、人工中断、上下文管理、多供应商切换、Trace/Eval）高度重复，沉淀为可组合的开源框架与运行时（LangGraph + LangChain 1.0 + LangSmith）能大幅缩短从原型到生产的路径。
- **反方立场与反证**：自 2023 年中起，大批资深工程师提出“Just Use the SDK”——认为框架抽象层带来调试心智负担、版本破坏性升级（连 Chase 自己也在 1.0 博客中承认需要“massive breaking changes”）以及跨语言滞后；在 TypeScript 生态中，原生设计框架（如 Mastra）批评 `langchain.js` 像 Python 的移植品而非原生设计。
- **当前折中状态（2026）**：Chase 主动让 LangChain 1.0 瘦身、将 0.x 冻结为 `langchain-classic`，并把商业化核心 **LangSmith** 做成完全框架中立（framework-neutral），承认不是每个团队都必须绑定其编排库。

## 张力 2：上线前完备离线 Evals vs “先上线再靠线上监控迭代”
- **Harrison Chase 立场**：警惕 **eval paralysis（评估瘫痪）**；由于 Agent 行为高度依赖真实动态上下文，团队无法在上线前穷举所有边界。最佳路径是“先上线 → 宽口径线上监控与 Traces → 抓取真实失败 → 沉淀定向离线 Evals”（即 Evals as the new PRD）。
- **反方立场与反证**：在医疗、金融、高风险企业自动化领域，安全与合规团队指出“先上线再抓错”的代价可能不可承受；此外，在 2026 年 7 月同一场 VB Transform 圆桌上，专家也补充单条 Trace 评分本身有盲区——**对比分析（contrastive analysis）**显示，很多问题（例如“澄清提问次数达到基线 3 倍”“站外完成购买率达基线 5 倍”）只有在全量用户群分布对比中才会浮现，单靠逐条 Trace 审查会漏检。
- **当前折中状态（2026）**：混合策略成为主流——确定性红线（Regex/Schema）与高风险动作审批必须在上线前硬锁死；体验与长尾质量则通过上线后 Trace + 群体对比分析 + 蒸馏裁判持续收敛。

## 张力 3：重型脚手架（Harness）赋能 vs 模型变强后脚手架冗余化
- **Harrison Chase 早期/2025 立场**：在《Deep Agents》（2025-07）中论证仅靠裸 LLM 工具循环是“浅层”的，需要详细 System Prompt、Todo 规划工具、Subagents 和文件系统四件套才能稳定长程执行。
- **反方立场与自身反证（2026-07）**：随着前沿模型原生规划与长上下文能力跃升，过度预设的 Prompt 规则和冗余中间件可能限制模型发挥、增加 Token 成本。2026 年 7 月，Chase 与 Nick Hollon 本人就通过基准测试公开评估 Deep Agents 0.7 是否应该**移除 Todo-list 中间件并大幅缩短 System Prompt**。
- **当前折中状态（2026）**：Harness 并非一劳永逸的固定模板，而应随模型代际做“周期性减负消融”——保留真正能隔离上下文与持久化状态的原语（如文件系统/沙箱与 Subagents），随时剔除模型已内化的拐杖。
