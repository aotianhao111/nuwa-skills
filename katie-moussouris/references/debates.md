# Katie Moussouris — 核心张力与反方证据（Debates）

以下 3 组张力揭示了漏洞赏金经济学、披露政策与商业实践之间的长期摩擦。

---

## 张力 1：厂商“我们自己找 87%，外部只找 3%” vs. 外部研究对盲区的不可替代性
- **反方观点（以 2015 年 Oracle CSO 博客为代表）**：主张大型厂商内部团队已找到绝大部分漏洞（声称 87%），而部分外部测试者违反许可协议，因此拒绝致谢并倾向用合同限制外部测试。
- **Moussouris 反驳与证据**：所有软件都有缺陷，没有任何工具或内部团队能找到全部漏洞；真正关键的往往是内部盲区里的那“少数高危洞”。用法律威胁封口善意报告者并不会让漏洞消失，只会让漏洞留在暗处伤害用户。
- **平衡判断**：衡量外部漏洞披露的价值不能只看报告数量占比，而要看它是否捕获了**内部视角最容易遗漏的高风险暴露面**，同时企业仍应把内部安全开发作为主要投入。
- **来源**：[Dark Reading — Mad World: The Truth About Bug Bounties (2015-08-13)](https://www.darkreading.com/perimeter/mad-world-the-truth-about-bug-bounties)。

## 张力 2：公开赏金市场化扩张 vs. 中小企业/开源项目资源错配
- **行业趋势**：商业漏洞赏金平台迅速普及，许多初创公司与公共机构把“挂出公开赏金”视为现代安全的标准名片。
- **Moussouris 警示与反方考量**：她明确指出 `"no security program should start with bug bounties as their primary investment in security"`。如果内部缺乏分诊与修补人手，盲目开公开赏金会导致工程师被大量重复/低质报告拖垮，反而挤压真正高回报的基础防护工作。另一方面，部分资源有限的小团队会反驳：我们请不起全职红队，按结果付费的赏金至少让我们能花小钱买到外部眼睛。
- **平衡判断**：资源有限的团队应先建立**无奖金的公开 VDP/CVD 通道 + 基础自动化防护 + 安全港**，待确认能消化报告后再适度开放小范围私有赏金。
- **来源**：[Dark Reading (2015-08-13)](https://www.darkreading.com/perimeter/mad-world-the-truth-about-bug-bounties)。

## 张力 3：严格保密协调（CVD Embargo） vs. 超时未修时的“限时公开”压力
- **协调方/厂商诉求**：依赖中立协调枢纽（clearinghouse）和保密期（embargo），确保所有受影响下游供应商在漏洞细节公开前完成补丁开发与测试（Moussouris 在 2026 年供应链讨论中仍强调协调枢纽不可或缺）。
- **独立研究员与激进透明派反驳**：现实中部分厂商在收到报告后久拖不修、试图冷处理或不断顺延时间表；如果没有明确的公开截止期限压力，协调披露很容易沦为无限期掩盖缺陷的借口。
- **平衡判断**：健康的 CVD 政策既需要尊重复杂供应链修复周期的合理协商机制，也应设定透明的升级路径与预期披露窗口，避免单方无理由无限拖延。
- **来源**：[Nucleus Security (2026-07-28)](https://nucleussec.com/blog/americas-security-doctrine-hardening-digital-supply-chain-borders/)。
