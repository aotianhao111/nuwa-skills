# Guillermo Rauch — Casebook (经核验案例库)

> 所有案例均来自公开新闻、访谈或安全公告，日期与结果严格对齐来源；未披露数据已注明。

## Case 1：Next.js 诞生与“页面优先”抽象（2016）
- **背景**：React 发布于 2013 年，生态强但配置繁琐，SSR、路由、构建工具链分散，开发者像在写偏底层的胶水代码。
- **动作**：2016 年 Guillermo Rauch 与团队推出开源框架 Next.js，将“超链接/页面”设为抽象边界，主打零配置与开箱即用的服务端渲染。
- **结果**：上线即在 React 社区迅速走红，并逐步演进为前端与全栈 Web 开发的事实标准之一（2021 年 First Round 访谈中提及已有超 50 万开发者与设计师使用，至 2025–2026 年成为 AI 原生 Web 与编码代理部署的主要目标框架之一）。
- **来源**：First Round Review (2021)、Code Story (Nov 2021)、ProNextJS 综述。

## Case 2：ZEIT 更名为 Vercel 与 Frontend Cloud 定位确立（2020–2021）
- **背景**：早期 ZEIT 以命令行工具 `now` 与极简部署体验吸引开发者，但“云端部署”仍被视为偏向运维的窄需求。
- **动作**：强化 **Develop, Preview, Ship** 工作流（每个 PR 自动生成独立 Preview URL），将公司定位升级为 Frontend Cloud / DX Platform，并在远程协作场景下打通团队评审闭环。
- **结果**：2021 年估值达 **$2.5B**，客户覆盖 Uber、Notion、Zapier 等标杆企业，奠定后续企业级增长基础。
- **来源**：First Round Review (2021)、Authority Magazine (June 2021)。

## Case 3：App Router 与 React Server Components (RSC) 的争议性押注（2023）
- **背景**：Web 应用规模膨胀导致客户端 JS 体积过大、首屏性能承压；与此同时 React 核心团队推进 RSC 架构。
- **动作**：在 Next.js Conf 2023 正式推广基于 RSC 的 App Router，并引入部分预渲染（Partial Pre-Rendering）及细粒度缓存策略，将 Next.js 与 React 最新 Canary 特性深度绑定。
- **结果**：推动了服务端渲染与流式传输的生态普及，但也引发了显著社区分裂——批评者质疑 Vercel 对 React 方向的影响力过高，且部分高级缓存/PPR 特性在 Vercel 平台外需依赖 OpenNext、SST 或自建 Docker 适配。
- **来源**：ProNextJS *The React, Next.js, and Vercel Controversy*。

## Case 4：AI Cloud 转型与 Series F $9.3B 估值（2025 年 9 月）
- **背景**：生成式 AI 与编码代理（coding agents）重塑软件生产方式，开发 bottleneck 从“手写组件”转向“生成、预览、验证并瞬间部署”。
- **动作**：Vercel 打造 **v0**（AI 应用构建器）与 **AI SDK**（统一多模型接入与流式 UI 框架），定位从 Frontend Cloud 跃升为 AI Cloud，服务 OpenAI、PayPal、Ramp、Supreme 等客户。
- **结果**：2025 年 9 月 30 日完成由 Accel 和 GIC 联合领投的 **$300M Series F** 融资，投后估值 **$9.3B**，并附带额外 **$300M** 二级市场要约收购。注：截至 2026 年 12 月 21 日，二级市场参考平台 Next Round 估算其 indicative valuation 为 **$8.2B**（非官方定价轮）。
- **来源**：BusinessWire (Sept 30, 2025)、Next Round (Dec 21, 2026)。

## Case 5：第三方 AI 工具引发的 Vercel OAuth 供应链安全事件（2026 年 4 月）
- **背景**：2026 年 3–4 月，攻击者入侵第三方 AI 工具 **Context.ai**，利用窃取的 OAuth 令牌接管一名 Vercel 员工的 Google Workspace 账号，进而横向渗透至 Vercel 内部系统并枚举部分客户环境变量。
- **动作**：2026 年 4 月 19 日 Vercel 发布安全公告，Rauch 在 X 发布长帖点名 Context.ai、给出明确的风险分层（标为 `sensitive` 的静态加密环境变量无被访问证据；非敏感环境变量建议轮换），并执行供应链完整性审计。
- **结果**：确认 Next.js、Turbopack 及 Vercel 开源项目未遭投毒；但下游依赖 Vercel 的 Web3、DeFi 与 SaaS 团队被迫紧急轮换凭证，该事件成为 2026 年“AI 工具清单盲区与开发者平台单点信任风险”的典型警钟。
- **来源**：Trend Micro Research (Apr 20, 2026)、Safe Security (Apr 20, 2026)、HeroDevs (Apr 20, 2026)。
