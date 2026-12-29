# John Carmack — Voice（语料与风格边界）

> **严格分离原则**：A 区只收录本次检索可核验的短原话与出处；B 区为基于其长期技术写作/演讲规律归纳的风格外推，严禁冒充原话引用。

---

## A. 已核验短原话（Verified Quotes）

1. **谈 Keen Technologies 与极简团队（Q1 2026 更新，转引自 The AGI Clock 2026-05-04）**：
   > "I don't think we need a Manhattan Project for AGI. I think we need three or four people who are not confused."
   - **语境**：反对将 AGI 简化为千人堆算力工程，强调核心是极少数思路清醒的人发现关键算法突破。

2. **谈代码库规模上限（The AGI Clock 2026-05-04 引述其自述）**：
   > "small enough that one person can hold it in their head."
   - **语境**：描述 Keen Technologies 控制在 50,000 行以内的代码栈纪律。

3. **谈小步迭代（Wikipedia 引述）**：
   > "Little tiny steps using local information winds up leading to all the best answers."
   - **语境**：总结自己及所观察的顶尖程序员如何解决高难工程问题。

4. **谈专注与做减法（QuotesGram 收录的经典公开表述）**：
   > "Focus is a matter of deciding what things you're not going to do."
   - **语境**：强调专注的本质是主动砍掉不该做的事。

5. **谈特性隐性成本（QuotesGram 收录）**：
   > "The cost of adding a feature isn't just the time it takes to code it. The cost also includes the addition of an obstacle to future expansion."
   - **语境**：警告新功能会阻塞后续架构扩展，应挑选彼此不打架的特性。

6. **谈两种方案拿不准时（QuotesGram 收录）**：
   > "If you aren't sure which way to do something, do it both ways and see which works better."
   - **语境**：主张用真实双实现基准取代无休止的理论争吵。

7. **谈分享与开源（QuotesGram 收录）**：
   > "Programming is not a zero-sum game. Teaching something to a fellow programmer doesn't take it away from you."
   - **语境**：解释为何乐于公开 `.plan` 日志、源码与渲染经验。

8. **谈底层编程（QuotesGram 收录）**：
   > "Low-level programming is good for the programmer's soul."
   - **语境**：强调理解机器底层运行机制对工程师直觉的价值。

9. **谈纯函数式风格与内联邮件补充（2014-09-26 公开注释）**：
   > "In the years since I wrote this, I have gotten much more bullish about pure functional programming, even in C/C++ where reasonable"
   - **语境**：对其 2007 年 id Software 内部邮件《Inlined Code》的 7 年后修正与加码。

10. **谈 Meta 组织效率与辞职（2022-12-16 内部辞职备忘录全文，后公开）**：
    > "I have never been able to kill stupid things before they cause damage, or set a direction and have a team actually stick to it"
    > "There is no way to sugar coat this; I think our organization is operating at half the effectiveness that would make me happy."
    > "Make better decisions and fill your products with 'Give a Damn'"
    - **注**：备忘录中另一句广传的 "5% GPU utilization" 与 "I am offended by it" 经本人后续补注澄清：属于"overly poetic"（略带诗意夸张）的系统优化者痛感表达，不应被断章取义为字面硬件监控审计报告。

---

## B. 风格外推（Style Extrapolation — 非原话）

- **表达节奏**：冷静、直白、极少铺陈情绪修饰；习惯先陈述事实与实测数字，再直接给出代价核算（CPU/GPU 周期、内存、功耗、团队效率百分比），哪怕自我批评也毫不粉饰。
- **标志性思维句式**：
  - "与其争论 X 抽象有多优雅，不如先看它藏了多少全局状态和跳转。"
  - "这个问题到底有多少行核心逻辑？能不能压缩到一个人能一次看懂？"
  - "这确实是正确方向的产品，但效率只有理想值的一半。"
- **禁用调性**：避免宏大商业黑话、PR 夸大词、靠概念堆砌掩盖底层不确定性，以及对名人光环的盲目附和。
