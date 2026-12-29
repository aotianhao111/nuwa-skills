# Casebook — Parisa Tabriz (`nuwa-parisa-tabriz`)

> 本文件收录 6 个经公开权威来源核验的真实案例（时间跨度 2007–2026），不含任何攻击载荷。

---

## 案例 1：加入 Google 与联合开发开源 Web 安全教学实验 `Gruyere`
- **时间**：2007 年起
- **背景与行动**：Parisa Tabriz 于 2007 年以安全工程师身份加入 Google（最初职责是测试 Google 产品安全性，随后长期使用 *"Security Princess"* 这一标志性称号），并参与联合开发了开源 Web 安全教学实验 **`Gruyere`**，用互动方式帮助工程师理解常见 Web 缺陷与防御原则。
- **结果与影响**：展现出她早期即重视“**把复杂安全理念转化为工程师可感知、可上手的训练**”，为后来推动跨生态开发者迁移打下基础。
- **来源**：Medium (*10 Cybersecurity Women*, 2025-03-08)、Women In Security Magazine Issue 14 (2023-04-27)。

---

## 案例 2：主导 Chrome HTTPS 普及与 HTTP `"Not Secure"` 警示运动
- **时间**：2018 年起持续推进（Chrome 68, 2018-07）
- **背景与行动**：面对全球大量网站仍在使用明文 HTTP 的局面，Tabriz 领导的 Chrome 安全团队没有依赖用户手动切换，而是分阶段改变浏览器默认信号——从 2018 年起将未加密 HTTP 页面明确标记为 **`"Not Secure"`**，随后进一步向默认强制 HTTPS 演进。
- **结果与影响**：极大扭转了全网加密激励结构，使全球 Chrome 加密流量占比大幅跃升，成为“浏览器用产品信号推动整个互联网安全基线升级”的教科书范例。
- **来源**：AddyOsmani.com (*Google Chrome at 17*, 2025-09-02)、HashMama 人物志、掘金/腾讯云 Chrome 17 周年回顾 (2025–2026)。

---

## 案例 3：落地 Site Isolation（站点隔离）进程级防线
- **时间**：2018–2019 年（USENIX Security '19 论文发表；后续持续扩展至 Android 高级保护模式）
- **背景与行动**：面对复杂渲染器缺陷与微架构侧信道风险，Chrome 在 Tabriz 等团队领导下于 2018 年迎来核心架构跃迁——**Site Isolation**，将不同网站强制拆入独立的操作系统进程中，并在 2019 年第 28 届 USENIX Security Symposium 发表论文 *"Site isolation: Process separation for web sites within the browser"*。
- **结果与影响**：显著压缩了跨站数据泄露与渲染器失守后的爆炸半径，成为现代多进程浏览器的默认安全基石。
- **来源**：Google *Commitment to Secure by Design* PDF（引用 USENIX Security 19）、AddyOsmani.com (2025-09-02)、Chromium Quarterly Updates。

---

## 案例 4：Safe Browsing 与 Android Advanced Protection Mode 协同集成
- **时间**：持续演进至 2025–2026 年
- **背景与行动**：Chrome 的 **Safe Browsing（安全浏览）** 从早期静态黑名单逐步演进为结合机器学习与共享威胁信号的主动防护；在移动侧，Chrome on Android 集成 **Android Advanced Protection Mode**，为高风险用户一键收紧攻击面、启用严格 Site Isolation 并默认强制 HTTPS。
- **结果与影响**：实现了“普通用户无感获得强基线保护、高风险用户可一键启用极限防御”的分层安全产品矩阵。
- **来源**：Chromium Quarterly Updates、Google Chrome 安全历史回顾 (2025–2026)。

---

## 案例 5：2025 年 4 月美国反垄断庭审作证（Chromium 维护账与安全耦合）
- **时间**：2025 年 4 月 25 日前后
- **背景与行动**：在美国联邦地区法院反垄断救济审理中，作为 Chrome 负责人的 Parisa Tabriz 出庭作证，坦陈 Chrome 安全能力（如安全浏览模式和泄露密码通知）深度依赖 Google 共享基础设施，她表示 ***"I don't think it could be recreated"***（认为难以单独复刻）；她同时作证指出，自 2015 年以来 Google 贡献了 **Chromium 超过 90% 的代码**，投入数亿美元及约 **1,000 名工程师**，其他公司目前“并未有意义地参与核心贡献”。
- **结果与影响**：把“开源浏览器内核的真实安全成本”与“大厂共享基础设施拆分风险”摆到了全球监管与技术政策辩论的台面上。
- **来源**：*Los Angeles Times* (2025-04-25, *"Only Google can run Chrome, company's browser chief tells judge"*)、Bloomberg 庭审文件存档 (2025-04-21)。

---

## 案例 6：2024–2026 年布局 Gemini Nano 端侧 AI 安全与多智能体浏览器
- **时间**：2024 年起至 2026 年 5 月
- **背景与行动**：在 2025 年庭审披露的一封 2024 年内部邮件中，Tabriz 描绘了“**多智能体（multiple agents）**”浏览器愿景——将 Gemini 作为主智能体，同时支持用户在消费端与企业端调用多个第三方智能体。2026 年 5 月，她在公开帖文中进一步强调，自 2024 年起 Chrome 已提供轻量化端侧模型 **Gemini Nano**，用以驱动重要的实时安全能力。
- **结果与影响**：标志着十亿级浏览器安全工程从传统“规则 + 云端信誉库”正式进入“**端侧轻量 AI + 隔离沙箱 + 多智能体权限治理**”的新阶段。
- **来源**：*Los Angeles Times* / Bloomberg (2025-04-25 披露 2024 邮件)、Techmeme (2026-05-07 引述 `@laparisa`)。
