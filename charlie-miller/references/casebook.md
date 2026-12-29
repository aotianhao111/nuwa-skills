# Casebook — Charlie Miller (`nuwa-charlie-miller`)

> 本文件收录 6 个经公开权威来源核验的历史案例（含日期与结果），严格不含任何可执行利用细节。

---

## 案例 1：2007 年首个公开 Apple iPhone 漏洞演示
- **时间**：2007 年
- **背景与行动**：作为 Independent Security Evaluators（ISE）首席分析师，Charlie Miller 演示了初代 iPhone 移动版 Safari 浏览器中的安全缺陷，这是 iPhone 发布后首个被公开演示的重大漏洞。
- **结果与影响**：打破了“全新移动操作系统天然更安全、无桌面历史包袱”的行业乐观预期，推动移动浏览器隔离与沙箱防御成为后续十年智能手机安全核心议题。
- **来源**：Wikipedia (*Charlie Miller (security researcher)*)。

---

## 案例 2：2008 年首个公开 Google Android 漏洞演示（复用旧版 WebKit）
- **时间**：2008 年
- **背景与行动**：Miller 与 ISE 同事 Mark Daniel、Jake Honoroff 在 Android G1 发布前夕，通过 SDK 与模拟器定位并验证了 Android 中的首个公开安全缺陷——根源在于系统复用了**旧版存在已知缺陷的 WebKit 库**。
- **结果与影响**：成为“新兴平台因复用历史开源解析库而继承陈年风险”的经典教科书案例。
- **来源**：Wikipedia (*Charlie Miller (security researcher)*)。

---

## 案例 3：2008–2009 年连续赢得 Pwn2Own 比赛
- **时间**：2008 年、2009 年（温哥华 Pwn2Own）
- **背景与行动**：2008 年，Miller 因率先发现 MacBook Air 中的关键漏洞赢得 10,000 美元奖金；2009 年，他又因成功验证 Apple Safari 浏览器缺陷赢得 5,000 美元奖金。
- **结果与影响**：确立了以可控竞赛和奖金机制（而非地下交易）激励研究者公开披露桌面与浏览器缺陷的现代行业范式（Pwn2Own 后来于 2019 年扩展至汽车与工控系统，2025 与 2026 年在柏林 OffensiveCon 举办）。
- **来源**：Wikipedia (*Charlie Miller (security researcher)*, *Pwn2Own*)。

---

## 案例 4：2009 年 iPhone 短信（SMS）处理缺陷研究
- **时间**：2009 年
- **背景与行动**：Miller 与 Collin Mulliner 共同演示了 SMS 短信处理路径中的漏洞，表明无需用户点击的底层通信协议解析缺陷能够对苹果 iPhone 造成严重危害并对其他手机引发拒绝服务。
- **结果与影响**：促使移动操作系统厂商大幅重视“零点击（zero-interaction）高暴露输入通道”的解析隔离与模糊测试。
- **来源**：Wikipedia (*Charlie Miller (security researcher)*)。

---

## 案例 5：2011 年 `Instastock` 应用商店安全机制实证
- **时间**：2011 年
- **背景与行动**：Miller 发现 iOS 应用存在一条可绕过预期限制、从远程服务器拉取未获批代码的机制缺陷，并制作了名为 `Instastock` 的概念验证应用提交至 Apple App Store 且**通过了官方上架审核**。随后他主动向 Apple 通报该漏洞。
- **结果与影响**：Apple 修复了该问题，同时将 Miller 移出开发者计划/App Store。此事件引发了业界关于“**平台审核者如何对待善意安全研究者**”及“**静态审核不等于运行时保证**”的长期大辩论。
- **来源**：Wikipedia (*Charlie Miller (security researcher)*)。

---

## 案例 6：2015 年 Jeep Cherokee 远程安全缺陷与 140 万辆汽车召回
- **时间**：2014 年 10 月通报厂商 → 2015 年 7 月 21 日 *Wired* 公开报道 → 2015 年 7 月 24 日 FCA 召回（2016 年 8 月发布后续研究）
- **背景与行动**：Charlie Miller 与 Chris Valasek 通过约三年的研究，验证了 2014 款 Jeep Cherokee 搭载的蜂窝连网 Uconnect 娱乐系统存在可被远程利用的路径，进而能够影响仪表盘、空调、传动、制动与转向等关键车辆功能。两人在公开前早已于 **2014 年 10 月** 通知 Fiat Chrysler Automobiles（FCA）。2015 年 7 月 21 日，*Wired* 记者 Andy Greenberg 在受控实测后发布报道；仅三天后（7 月 24 日），FCA 宣布**主动安全召回约 140 万辆汽车**以更新 Uconnect 软件（覆盖 2013–2015 年多款 Jeep、Chrysler、Dodge 与 Ram 车型）。2015 年 8 月 Miller 离开 Twitter 加入 Uber，后任职于自动驾驶公司 Cruise Automation。
- **结果与影响**：这是**汽车史上首次因独立黑客安全研究直接引发的大规模安全召回**，彻底重塑了 NHTSA 及全球汽车行业对车联网网络安全、OTA 更新与发布前安全测试的监管要求。
- **来源**：Forbes (2015-07-24)、Autoweek (2015-07-24)、Reuters (2015-08-24)、Real Safety AI Foundation (*AUTO-015*)、*Wired* / CocoonTech 存档 (2015-07-21)、The Truth About Cars (2016-08-05)。
