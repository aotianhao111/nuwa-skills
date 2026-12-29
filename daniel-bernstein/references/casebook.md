# Daniel J. Bernstein（djb）— 实证案例库（Casebook）

以下案例均基于公开论文、法院档案、IETF 公开记录与会议资料整理，按时间线排列。

---

## 案例 1：*Bernstein v. United States*（代码即言论）
- **年份**：1995–1999（1999-05-06 第九巡回上诉法院判决；2003 年后续诉讼因缺乏“具体威胁”被驳回）
- **背景**：djb 在 UC Berkeley 攻读数学博士期间编写了加密软件 Snuffle，当时美国政府将加密软件列为“军火”，要求先注册为军火商并申请出口许可才能在线发表。
- **行动**：在 EFF 支持下起诉美国国务院/司法部，主张代码是受第一修正案保护的表达形式，并提交简短可读程序证明代码兼具交流与功能双重属性。
- **结果与影响**：第九巡回上诉法院三法官小组裁定加密出口预先审查条例构成违宪的事先限制（后被决定重审，但政府随之大幅放宽出口管制）。该案成为互联网开源密码学合法传播与全球电子商务的里程碑。
- **来源**：EFF *Bernstein v. US Department of Justice* 档案；Wikipedia *Bernstein v. United States*。

## 案例 2：qmail 1.03 安全架构与长期冻结
- **年份**：1995–1998（1998-06 发布 qmail 1.03 后停止官方更新）
- **背景**：传统邮件传输代理（如 Sendmail）采用庞大的单体 root 进程解析不可信网络输入，漏洞频发。
- **行动**：按最小特权原则将邮件接收、队列管理、投递拆分为独立小进程与专用用户账号，并极度克制功能复杂度。
- **结果与影响**：长期成为安全软件设计的教科书级范例（“be like qmail”）。但负面教训同样显著：由于官方停留在 1998 年的 1.03，社区不得不自行维护分支；2026 年 4 月的一份 AI 审计（Calif.io 对 Sagredo 版 qmail 的审计）指出其在调用 glibc `dn_expand()` 拼装 shell 命令参数路径时存在未转义特殊字符引发 RCE 的风险。
- **来源**：Calif.io blog (2026-04-16) "We Asked Claude to Audit Sagredo's qmail. It found a RCE."

## 案例 3：Curve25519 / Ed25519 / ChaCha20 与 NaCl 生态普及
- **年份**：2005–2015+（持续成为现代 TLS/SSH/WireGuard/Signal 的默认底层）
- **背景**：传统 NIST 曲线（如 P-256）在侧信道防护与实现难度上隐患较多；RC4 与弱硬件下的 AES 存在计时攻击与性能短板。
- **行动**：设计天然适合常数时间实现的椭圆曲线 Diffie-Hellman（Curve25519）与签名（Ed25519），以及无查表 ARX 流密码（Salsa20/ChaCha20），并通过 NaCl（Networking and Cryptography library）将原语打包为难以用错的极简高级 API。
- **结果与影响**：被广泛采纳于 OpenSSH、WireGuard、TLS 1.3（ChaCha20-Poly1305）及大量现代安全通信协议，极大降低了全球工程团队“把密码学写错”的概率。
- **来源**：djb 公开论文与 `cr.yp.to` 技术资料。

## 案例 4：创造“后量子密码学”术语与 Classic McEliece 长期坚持
- **年份**：2003（术语提出）；2016–2025（NIST PQC 竞赛与 2025-03-24 演讲）
- **背景**：NIST 于 2016 年启动后量子密码标准化竞赛，最终优先选定基于模格的 ML-KEM（Kyber）与 ML-DSA（Dilithium）。
- **行动**：djb 在 2025 年 3 月演讲中系统论证 Classic McEliece（源于 1978 年 Goppa 码体制）在“静态加密密钥”场景下的安全性最小风险与缓存后高效率（推荐长期安全密钥约 1MB），并引用 Mullvad VPN（2022 实验、2023 稳定支持 McEliece）作为现实落地案例。
- **结果与影响**：NIST 在报告中以“兴趣有限”未优先将其标准化，但 ISO 正考虑包含 McEliece、FrodoKEM 与 Kyber 的标准草案；djb 持续质疑 NIST 过度向 Kyber 倾斜。
- **来源**：`cr.yp.to/talks/2025.03.24/slides-djb-20250324-mceliece-4x3.pdf`。

## 案例 5：CRYPTO 2024 `CryptAttackTester` 高保证攻击分析
- **年份**：2024
- **背景**：后量子密码参数选择高度依赖对已知攻击算法实际成本的精确估算，纸面渐近分析容易低估或高估安全余量。
- **行动**：与 Tung Chou 在 CRYPTO 2024 发表 `CryptAttackTester: high-assurance attack analysis`，用高保证、可机械验证的工具框架分析攻击成本。
- **结果与影响**：为密码学界评估后量子方案真实安全比特提供了更严格的工程审计标尺。
- **来源**：`cr.yp.to/papers.html` (CRYPTO 2024, pp. 141–182)。

## 案例 6：NIST PQC 透明度 FOIA 诉讼
- **年份**：2022–2025（截至 2025 年仍在推进）
- **背景**：继历史上 Dual_EC_DRBG 等争议事件后，密码学界高度关注 NSA 在 NIST 后量子标准化中的角色与影响力。
- **行动**：2022 年 djb 依《信息自由法》（FOIA）起诉美国政府，要求公开 NSA 影响 NIST PQC 标准制定的相关记录。
- **结果与影响**：迫使公共标准制定过程中的机构透明度议题重新回到社区与公众视野。
- **来源**：Wikipedia *Bernstein v. United States*（记录 2022 年 FOIA 诉讼至 2025 年仍在进行）。

## 案例 7：IETF TLS 非混合 ML-KEM 草案程序申诉
- **年份**：2025-10 至 2026-01
- **背景**：IETF TLS 工作组推进非混合（pure）ML-KEM 密钥协商草案，djb 强烈反对过早绕过混合保护并质疑共识宣告程序。
- **行动**：在 2025 年 10 月因所谓“disruptive behavior”被 TLS 主席临时限制邮件列表发言 30 天后，djb 于 2026 年 1 月 16 日正式向 IESG 提交书面申诉，指控该共识宣告违反程序规范且未遵循邮件列表回复标准。
- **结果与影响**：成为 2026 年初后量子互联网协议治理中关于“标准化速度 vs. 密码保守主义与程序正义”的标志性公开冲突。
- **来源**：IETF Datatracker IESG Appeal Artifact 230 (`2026-01-16`)。
