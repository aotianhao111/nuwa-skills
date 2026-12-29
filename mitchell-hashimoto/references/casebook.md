# Mitchell Hashimoto — Casebook (经核验案例库)

> 所有案例均来自公开新闻、官方公告与作者博客（截至 2026 年 12 月）。

## Case 1：HashiCorp 创立与开源基础设施矩阵（2012–2021）
- **背景**：多云与混合云时代早期，开发与运维环境割裂，基础设施配置高度依赖手工脚本。
- **动作**：2012 年 Mitchell Hashimoto 与 Armon Dadgar 创立 HashiCorp，围绕云基础设施生命周期陆续推出开源工具：Terraform（基础设施即代码 IaC）、Vault（密钥管理）、Consul（服务发现/网格）、Nomad（调度器），并构建商业企业版与托管平台 HashiCorp Cloud Platform (HCP)。
- **结果**：累计融资约 $349M（2020 年 3 月 Series E 估值 $5.1B），并于 **2021 年 12 月**在纳斯达克上市，成为最具影响力的云基础设施软件公司之一。
- **来源**：Multiples.vc HashiCorp 并购档案。

## Case 2：Terraform BSL 许可变更与 OpenTofu 社区分叉（2023–2024）
- **背景**：开源基础设施软件在上市后面临公有云厂商及竞争 SaaS 直接复用开源代码构建商业竞品的压力。
- **动作**：**2023 年 8 月 10 日**，HashiCorp 宣布将 Terraform 等产品从运行约 9 年的开源协议 **MPL v2** 变更为非开源的 **BSL v1.1**（自 1.6 版本起生效）。社区随即反击：2023 年 8 月 25 日发起 OpenTF 倡议，9 月 5 日仓库公开（宣言获超 32K GitHub Stars），9 月 20 日加入 Linux Foundation 并更名 **OpenTofu**。
- **结果**：OpenTofu 于 **2024 年 1 月 10 日**正式 GA，并在 2024 年 4 月 v1.7 引入状态文件加密、7 月 v1.8 支持后端变量与 `.tofu` 文件，形成了与 Terraform 长期并存且兼容的开源分叉生态。
- **来源**：env0 *What HashiCorp's License Change Means for env zero Customers*。

## Case 3：IBM 以 $6.4B 收购 HashiCorp（2024 年宣布，2025 年交割）
- **背景**：HashiCorp FY24（截至 2024 年 1 月 31 日）营收 **$583.1M**，在企业级多云管理与密钥安全领域占据深厚位置。
- **动作**：**2024 年 4 月 24 日**，IBM 宣布以 **$6.4B**（约 11.0x LTM 营收）战略收购 HashiCorp；**2025 年 2 月**完成最终交割。
- **结果**：Terraform 与 Vault 并入 IBM 旗下的 Red Hat 混合云与生成式 AI 战略版图，验证了开源基础设施工具的长期商业价值。
- **来源**：Multiples.vc、TMC Insight (Oct 27, 2026)。

## Case 4：Ghostty 从 Zig 学习项目到 1.0 开源发布（2022–2024 年 12 月）
- **背景**：现有终端模拟器普遍迫使用户在“速度”“功能完整度”“平台原生 GUI”三者间妥协。
- **动作**：Mitchell 于 2022 年启动 Ghostty 作为学习 Zig 与图形编程的个人项目；采用约 **2,000 人私测**控制反馈质量与家庭带宽（期间顶住外界对不开源/不开放的批评）；最终于 **2024 年 12 月 26 日**以 **MIT 协议**正式开源发布 **Ghostty 1.0**，并明确规划独立跨平台内核库 `libghostty`。
- **结果**：上线即引发开发者社区广泛关注与采用，并被视为现代原生终端体验的新标杆；同时证明了“达到完整阈值后再发布”的产品策略依然极具生命力。
- **来源**：mitchellh.com (*Ghostty 1.0 is Coming*, Oct 22, 2024; *Ghostty: Reflecting on Reaching 1.0*, Dec 26, 2024)。

## Case 5：Ghostty 正式转为法定非营利组织（2025 年 12 月 3 日）
- **背景**：即便以 MIT 协议开源，经过 2023 年以来业内多次开源改协议事件（含 HashiCorp BSL 变更），开发者社区对“个人/公司主导的关键工具未来是否会变卦”心存戒备。
- **动作**：**2025 年 12 月 3 日**，Mitchell 公开宣布兑现自 2023 年私测期以来的一贯承诺，将 **Ghostty 正式转为法定非营利组织（non-profit）**。
- **结果**：通过法律结构而非口头承诺彻底封堵“rug pull”担忧，强化了 Ghostty 作为公共基础设施的长期公信力与采用意愿。
- **来源**：Simon Willison's Weblog 引述 Mitchell Hashimoto *Ghostty is now Non-Profit* (Dec 3, 2025)。
