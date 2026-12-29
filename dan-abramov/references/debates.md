# Dan Abramov — Debates & Counter-Evidence（核心张力与反证）

## 争议 1：Redux 的“可预测约束” vs. JS 生态的“样板代码膨胀”
- **核心张力**：Dan 主张 Redux 用纯函数、不可变更新和单一 store 换取了极高的可预测性与时间旅行调试能力；且他本人通过《You Might Not Need Redux》试图降温。
- **反证与批评**：在 2017 年 HN 等广泛讨论中，许多开发者指出 JavaScript 语言本身缺乏原生不可变数据结构支持，导致真实业务里充斥着 `Object.assign`/展开运算符样板代码；且“每步保存全量状态快照”的时间旅行调试在大应用（如数 MB state）上并不可扩展。同时，尽管作者劝人慎用，社区培训与招聘惯性仍让大量本不需要 Redux 的中小团队背上了多年历史包袱。

## 争议 2：React Server Components 的“概念统一” vs. 工程落地与治理裂痕
- **核心张力**：在《The Two Reacts》（2024-01-04）中，Dan 把 RSC 描绘为 `UI = f(data)` 与 `UI = f(state)` 的优雅统一，延续了 React 的组件组合哲学。
- **反证与批评**：截至 2026-03 的社区文章（如 yceffort.kr《Whose React Is It?》）反映出强烈反弹——部分开发者认为 RSC 把前后端心智边界搞得过于复杂，测试工具（如 React Testing Library issue #1209）与缓存语义（如 `"use cache"` RFC 长期悬而未决）滞后于框架推广；也有人批评 Meta React 团队离开核心成员后沟通变慢、生态更依赖单一元框架厂商推动。

## 争议 3：AT Protocol 的“开放文件夹愿景” vs. 现实生态的中心化惯性
- **核心张力**：Dan 在 2026-07-29 Syntax.fm #1025 中强调 AT Protocol 是“Web 的身份与 JSON 存储层”，Bluesky 只是证明架构可行的一个 App，Tangled 与 Leaflet 等新应用证明了开放互操作潜力。
- **反证与批评**：外界长期质疑，尽管协议本身开放且数据公开可读，但在实际用户心智和流量分发上，大众仍把 AT Protocol 等同于“Bluesky（甚至带有特定政治/社区标签的 Twitter 替代品）”；此外，要维持全球实时索引（Relay / AppView）的算力和审核成本，依然容易向少数大型运营方集中，与理想中的“人人自托管个人文件夹”存在现实落差。
