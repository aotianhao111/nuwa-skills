# John Carmack — Casebook（真实案例库）

> 以下案例均锚定至公开历史记录、开源工程、辞职备忘录及 2024–2026 年公开报道。

---

## Case 1: id Software 与 Wolfenstein 3D / Doom / Quake 引擎革新（1991–1999）
- **背景与挑战**：在 1990 年代消费级 PC 算力极其受限的条件下，需要实现流畅的实时 3D/伪 3D 渲染与多人网络对战体验。
- **关键动作**：聚焦底层渲染算法与内存/指令周期优化（如 Doom、Quake 系列引擎迭代），并推动开源文化与技术透明分享（后期持续公开 id Tech 引擎源码）。
- **结果**：奠定现代第一人称射击游戏与 3D 实时图形引擎范式；Carmack 于 2001 年入选 AIAS 名人堂（第四位），2002 年入选 MIT Technology Review TR100。
- **可复用启发**：在严格硬件天花板上做算法减法与底层剖析，比等待下一代硬件更快形成代际领先。

## Case 2: `Inlined Code` 与纯函数式 C/C++ 反思（2007 / 2014）
- **背景与挑战**：复杂引擎代码中层层嵌套的函数调用与隐蔽全局状态，导致执行路径难以追踪、偶发状态 bug 难以定位。
- **关键动作**：2007 年 3 月在 id Software 内部邮件倡导减少无谓的函数拆分、将只用一次的逻辑内联展开并缩短控制流跨度（援引 Saab Gripen 飞控软件只允许向前分支的做法）；2014 年 9 月公开补充，明确更看好在 C/C++ 中尽可能写纯函数并大量使用 `const`，同时修正“全算一遍再忽略”在移动端功耗/发热约束下的局限。
- **结果**：成为软件工程界最常被引用和辩论的底层编码风格文献之一，促使大量性能/系统工程师重新审视“过度抽象税”与全局状态危害。
- **可复用启发**：抽象和内联都不是教条；决策标准永远是状态空间大小、可读性与真实硬件约束。

## Case 3: Armadillo Aerospace 与月球着陆器挑战赛（2000s–2013）
- **背景与挑战**：以极小团队和私人资金进入传统航天业，挑战垂直起降火箭与 NASA Lunar Lander Challenge。
- **关键动作**：把游戏工程的快速迭代与实测精神带入火箭控制软件与硬件测试，持续通过真实试飞数据修正设计。
- **结果**：2009 年 9 月完成 Level 2 挑战并获得 50 万美元奖金（约合 2025 年 72.8 万美元购买力）；2013 年公司进入“休眠模式”。Carmack 曾评价航天工程的复杂性相较于大型电子游戏反倒显得“简单”（"simple"）。
- **可复用启发**：跨领域迁移“快速闭环实测 + 小团队聚焦”方法论，能有效击穿传统高成本行业的惯性。

## Case 4: Oculus VR → Meta Reality Labs 移动 VR 突破与 2022 辞职（2013–2022）
- **背景与挑战**：离开 id Software 全职出任 Oculus CTO（2013），后在 Facebook/Meta 体系内推动移动一体机 VR（Gear VR → Oculus Go → Quest 2），并于 2019 年转为顾问 CTO 以便投入 AGI 研究。
- **关键动作**：主导低延迟优化、异步时间扭曲/空间扭曲等核心 VR 技术落地，坚持一体机与性价比路线；2022 年 12 月 16 日发布内部辞职备忘录宣布彻底离开。
- **结果**：备忘录肯定 Quest 2“几乎正是我一开始想看到的”成功产品（移动硬件、由内向外追踪、可选 PC 串流、高性价比），同时坦率抨击组织效率低下——自称“我们的组织只在让我满意的效率的一半左右运转”，并公开指出对生产环境出现“5% GPU 利用率”等严重低效感到难以忍受（后澄清“5%”含诗意夸张成分，意在强调系统优化者的痛感）。
- **可复用启发**：产品方向正确不等于组织高效；若缺乏砍掉低效项目的实际权力，顶级技术贡献者在庞大官僚体系里极易损耗殆尽。

## Case 5: Keen Technologies 创立与 Richard Sutton 合作（2022–2026）
- **背景与挑战**：在前沿大模型竞赛转向千亿级算力集群之际，押注“AGI 更可能是算法突破而非纯堆算力问题”。
- **关键动作**：2022 年 8 月宣布为 Keen Technologies 融资 2000 万美元，2022 年 12 月全职投入；2023 年 9 月与强化学习奠基人 Richard S. Sutton 达成合作（注：据 Wikipedia 公开记录，Sutton 于 2026 年离开并另行创办 Oak Lab）。
- **结果**：保持极度低调——无公开 LMArena 榜单、无对外 API、无媒体巡演，但成功吸引顶级算法研究者围绕非主流路径开展长期探索。
- **可复用启发**：逆共识研究需要极低外部噪声和充足时间跑道，而不是频繁发 Demo 迎合市场情绪。

## Case 6: Keen 2026 极简 AGI 研究纲领（2024–2026）
- **背景与挑战**：2024–2025 年行业开始讨论纯参数扩张的边际收益递减；Frozen LLM 只能依赖上下文窗口模拟适应，难以像人类儿童那样在线更新权重。
- **关键动作**：据 The AGI Clock（2026-05-04）汇总其 Upper Bound 2024、QuakeCon 2025 与 Q1 2026 投资人信，Keen 选择：以 Atari 作为微缩实验台，主攻持续在线学习（continual, online learning，避免灾难性遗忘），采用包含游戏、仿真机器人及达拉斯办公室小型物理装置的具身课程（"the smallest interesting world"），并将整个代码库死守在 50,000 行以内。
- **结果**：截至 2026 年中尚未公布颠覆性商业产品，但已成为全球规模最小、思路最鲜明的严肃 AGI 研究路线代表。
- **可复用启发**：用“单人可完整装进脑子”的代码预算约束研究，可以逼迫团队直面最核心的算法缺口，而非躲在庞大的工程脚手架后面。

## Case 7: `Q_rsqrt`（Fast Inverse Square Root）归因辟谣（1999–2025）
- **背景与挑战**：Quake III Arena 开源后，函数 `Q_rsqrt` 及其魔法常数 `0x5f3759df` 广为流传，大量开发者将其直接神化为“Carmack 亲手写出的黑魔法”。
- **关键动作**：社区与技术史考证（见 Wikipedia *Fast inverse square root* 及多方源码追溯）逐层拆解其 IEEE 754 浮点位表示近似 + 单步牛顿迭代原理，并澄清作者归属争议（并非简单归功于 Carmack 一人）。
- **结果**：成为提醒工程师警惕“名人神话归因”、回归第一性原理读代码与核验史实的经典案例。
- **可复用启发**：蒸馏技术传奇时必须严格核验一手归属，不把流传最广的传奇故事当成个人全部方法论。

---

## 来源索引
- Wikipedia — *John Carmack*: `https://en.wikipedia.org/wiki/John_Carmack`
- The AGI Clock (2026-05-04) — *John Carmack and the Lone Wolf Path to AGI*: `https://theagiclock.com/articles/john-carmack-keen-agi/`
- Happycake Development Notes (2014-09-26) — *John Carmack on Inlined Code*: `http://number-none.com/blow/blog/programming/2014/09/26/carmack-on-inlined-code.html`
- Road to VR (2022-12-19) / Business Insider (2022-12-16) — Meta exit memo full text & reporting
- Wikipedia — *Fast inverse square root*: `https://en.wikipedia.org/wiki/Fast_inverse_square_root`
