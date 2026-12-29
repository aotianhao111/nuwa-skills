# Simon Willison — Casebook（真实案例库）

> 以下案例均锚定至 Simon Willison 公开博客、安全公告与行业引用（截至 2026-12）。

---

## Case 1: 联合创立 Django（2005–2025 二十周年）
- **背景与挑战**：报社新闻业务需要极快上线数据库驱动的 Web 应用，同时避免常见 Web 安全漏洞（SQL 注入、XSS、CSRF 等）。
- **关键动作**：与团队共同设计并开源 Django 框架，将“安全默认项”和“快速开发工具链”内置为框架基因。
- **结果**：成为全球最具影响力的 Python Web 框架之一，2025 年迎来 20 周年纪念；这段经历直接塑造了 Willison 后来用“SQL 注入”类比理解 LLM 安全的直觉。
- **可复用启发**：最好的安全教育是把经典的信任边界思维迁移到每一代新技术范式里。

## Case 2: 命名 `Prompt Injection` 并划清与 `Jailbreaking` 界限（2022-09）
- **背景与挑战**：Riley Goodside 等人在 Twitter 展示了 GPT-3 会被巧妙输入劫持指令，但行业缺乏统一概念框架。
- **关键动作**：2022 年 9 月 Simon Willison 正式提出并推广 **`prompt injection`** 一词，刻意对标经典的 SQL injection，强调漏洞根源在于 LLM 无法可靠区分系统级指令和不可信外部内容。
- **结果**：成为全球 AI 安全领域最通用的基础术语，被 OWASP、主流云厂商与学术论文广泛采用。
- **可复用启发**：精准的命名本身就是最高杠杆的威胁建模工具。

## Case 3: `Dual LLM` 模式与 DeepMind `CaMeL` 演进（2023-04 → 2025-04）
- **背景与挑战**：业界急需一种既能处理邮件/网页等不可信内容、又不会被劫持执行恶意动作的助手架构。
- **关键动作**：2023 年 4 月提出 **Dual LLM Pattern**（特权 LLM vs. 隔离 LLM，外加受控 Controller）；2025 年 4 月跟进分析 Google DeepMind 论文 *Defeating Prompt Injections by Design*（**CaMeL**），坦率承认自己早期提案存在缺陷，并剖析 CaMeL 如何借助自定义 Python 方言解释器、严格 Output Schema 与 Capability 策略在**不依赖更多 AI** 的前提下大幅提升防御保障。
- **结果**：成为 Agent 安全架构设计的重要里程碑，同时 Willison 明确提醒“prompt injection 仍未彻底解决”。
- **可复用启发**：面对安全难题，承认自己早期设计局限并拥抱确定性权限机制，比硬拗“护栏 Prompt”可靠得多。

## Case 4: 提出 `The Lethal Trifecta` 并影响行业防御准则（2025-06）
- **背景与挑战**：2025 年大量生产级 AI Agent 接通邮箱、文档、网页抓取与外部 API，导致零点击数据外泄漏洞频发（Willison 博客 `exfiltration-attacks` 标签汇总了数十起真实案例，覆盖 ChatGPT、Bing/Microsoft 365 Copilot、Google NotebookLM、GitHub MCP server、GitLab Duo、Slack 等）。
- **关键动作**：2025 年 6 月 16 日发表标志性博文 *The lethal trifecta for AI agents*，将风险浓缩为三要素共现：**私有数据访问 + 不可信内容暴露 + 对外通信/外泄通道**。
- **结果**：迅速成为 AI 安全界标配参考框架；据 Miraheze Wiki 与 2025-11 报道，包括 Meta 在内的机构直接据此提出了 **Agents Rule of Two** 防御原则（任何 Agent 最多同时拥有三项能力中的两项）。
- **可复用启发**：与其逐个打地鼠追逐漏洞品牌名（如 EchoLeak），不如在架构评审阶段直接拦截三要素共现。

## Case 5: 推广 `AI slop` 定义（2024-05）与提出 `vibe engineering`（2025-10）
- **背景与挑战**：生成式 AI 爆发带来两类沟通混乱：一是低质量垃圾内容泛滥，二是“vibe coding”被误读为专业工程师也可以不负责任地盲目提交代码。
- **关键动作**：2024 年 5 月帮助普及并精准定义 `slop`（区分于一般 AI 内容，专指毫无用心、未经请求强塞给别人的产物）；2025 年 10 月提出 `vibe engineering` 描述资深工程师带着测试、架构审查与安全纪律高效驾驭 AI 编程。
- **结果**：`slop` 迅速进入主流英语词典候选榜单，`vibe engineering` 成为工程社区区分“玩票”与“负责任 AI 辅助开发”的常用对照词。
- **可复用启发**：用精确定义对抗概念通胀，能显著提升团队沟通与工程标准。

## Case 6: `LLM` CLI 工具演进与并行 Coding Agents 批量升级 Datasette（2025–2026）
- **背景与挑战**：跨 OpenAI、Anthropic、Gemini 与本地 Ollama 模型进行统一实验、日志留存、工具调用及插件生态升级工作量巨大。
- **关键动作**：
  - 2025-05 发布 `LLM 0.26`，支持将任意 Python 函数注册为终端/库内工具；
  - 2025-11 围绕 `Datasette 1.0a20` 兼容性升级（已推进 35+ 插件），记录同时开启 **6 个并行 Coding Agent 会话**批量提交插件升级（`datasette-extract`、`datasette-create-view`、`datasette-write`、`datasette-secrets`、`datasette-write-ui`、`datasette-public`）；
  - 2026-05 推进 `Datasette Agent` 插件；
  - 2026-08 发布 `LLM 0.32`（支持可见推理轨迹、OpenAI Responses API、服务端工具、重构内容寻址 SQLite 日志）；
  - 2026-11 发布 `Datasette 1.0a39 / 0.65` 与 `llm 0.37.2`（修复 GHSA-v9h7-jj4g-f862 与 GHSA-r639-rr7r-x72w）。
- **结果**：以极小核心维护规模维持了极其活跃、安全透明、跨模型无锁定的开源生态。
- **可复用启发**：统一插件接口 + SQLite 本地可审计日志 + 并行 Agent 批处理，是 2026 年独立开源作者的高杠杆范式。

---

## 来源索引
- Simon Willison's Weblog (2025-06-16) — *The lethal trifecta for AI agents*: `https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/`
- Simon Willison's Weblog (2025-04-11) — *CaMeL offers a promising new direction*: `https://simonwillison.net/2025/Apr/11/camel/`
- Simon Willison's Weblog (2023-04-25) — *The Dual LLM pattern*: `https://simonwillison.net/2023/Apr/25/dual-llm-pattern/`
- Simon Willison's Weblog (2025-11-11) — *Six coding agents at once*: `https://simonwillison.net/2025/Nov/11/six-coding-agents-at-once/`
- Simon Willison's Weblog — *Releases tag* (incl. `LLM 0.26`, `LLM 0.32`, `llm 0.37.2`, `Datasette 1.0a39 / 0.65`): `https://simonwillison.net/tags/releases/`
- Simon Willison's Weblog (2025-12-31) — *2025: The year in LLMs*: `https://simonwillison.net/2025/Dec/31/the-year-in-llms/`
- Airia (2026-01-06, updated 2026-05-27) — *AI Security in 2026: Prompt Injection, the Lethal Trifecta, and How to Defend*
- Miraheze AI Wiki (2026-09-10) — *Simon Willison*
