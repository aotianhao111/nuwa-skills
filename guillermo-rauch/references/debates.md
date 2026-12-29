# Guillermo Rauch — Debates & Counter-Evidence (核心张力与反证)

## Tension 1：极致集成体验 vs. React 中立性与平台锁死（Lock-in）
- **Rauch / Vercel 立场**：把框架、编译器与全球分布式云基础设施垂直整合，是同时拉高 DX 与 UX 的最有效路径；Next.js 仍可通过 Docker、SST 或 OpenNext 部署到任意平台，并非闭源。
- **反证与社区批评**：2023 年 Next.js Conf 发布绑定 RSC 的 App Router 时，多位 React 核心团队成员深度参与，引发“Vercel 过度主导 React 演进方向”的质疑；同时 Partial Pre-Rendering（PPR）与特定边缘缓存能力在 Vercel 上开箱即用，而在自托管环境实现复杂度高，导致部分团队转向 Astro、Remix 或更轻量的 SPA 方案。
- **当前判定**：垂直整合显著提升了 AI 原生全栈交付效率，但“可自托管”与“体验等价自托管”之间仍存在实质落差。

## Tension 2：“零配置极简”承诺 vs. App Router / RSC 心智复杂度
- **Rauch / Vercel 立场**：早期客户端单页应用（SPA）在真实规模下造成严重性能债务；将服务端渲染、流式传输与组件级数据获取下沉到框架层，是面向百万用户的必要进化，且需要兼顾向后兼容。
- **反证与社区批评**：大量中小团队反馈 App Router 的缓存心智模型、Server/Client Component 边界以及 canary 版本依赖显著增加了调试成本与学习曲线——早期“写一个文件就是一张页面”的极简 DX 被认为有所稀释。
- **当前判定**：在高复杂度生产应用与 AI 流式界面场景下收益明显；但在简单静态站或强交互纯后台场景下，复杂度可能过剩。

## Tension 3：中心化极致 DX 平台 vs. 单点供应链信任风险（2026 年事件）
- **Rauch / Vercel 立场**：将部署、环境变量与边缘扩容交给专业平台，能让开发者聚焦业务而非运维；2026 年 4 月事件源于第三方 AI 工具 Context.ai 的 OAuth 令牌泄露而非核心框架漏洞，且开源发布链已审计确认安全。
- **反证与行业警示**：HeroDevs、Safe Security 与 Trend Micro 的独立分析均指出，无论最初入口是否在第三方，像 Vercel 这类托管数百万应用的平台一旦内部系统遭渗透，即构成极高价值的单点故障（single point of failure），导致下游 SaaS、Web3 与 DeFi 组织被迫集体轮换密钥。
- **当前判定**：平台速度越快、集成越深，对 OAuth 最小权限、秘密零可读设计（sensitive-by-default）和供应链独立审计的要求就越苛刻。
