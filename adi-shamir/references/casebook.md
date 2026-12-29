# Adi Shamir — 实证案例集（Casebook）

以下 6 个案例均基于公开学术论文（CACM / CRYPTO / J. Cryptology）、ACM 图灵奖、沃尔夫奖与 Levchin 奖记录。

## 案例 1：RSA 公钥密码系统（1977–1978）
- **背景与问题**：Diffie 与 Hellman 在 1976 年提出公钥密码学构想后，学界急需一个既能加密又能进行数字签名的实用陷门单向函数。
- **关键动作**：Ron Rivest、Adi Shamir 与 Len Adleman 在 MIT 经过反复尝试与互相破译（Shamir 与 Adleman 多次击破 Rivest 的早期草案），最终基于大整数因子分解难题提出 **RSA** 算法，于 1978 年发表在 *Communications of the ACM*。
- **结果与影响**：成为人类历史上部署最广泛的公钥密码算法之一，为三人赢得 **2002 年 ACM 图灵奖**。

## 案例 2：Shamir 秘密共享（1979）与多项式门限架构
- **背景与问题**：把一把根密钥交给单个管理员有丢失或叛变风险，把密钥简单复制给多个人又会倍增泄露概率。
- **关键动作**：Shamir 在 1979 年 *Communications of the ACM* 发表仅两页的传奇论文 *How to Share a Secret*，利用拉格朗日插值多项式将秘密拆分为 $n$ 份，任意 $t$ 份即可精确重构，而少于 $t$ 份则提供**信息论意义上的零泄露**。
- **结果与影响**：引用量超 13,000 次，成为冷钱包多方计算（MPC）、根密钥托管、DNSSEC/HSM 分片恢复的标准基石。

## 案例 3：差分密码分析（1990）与对 DES/分组密码的降维打击
- **背景与问题**：长期以来，分组密码（如 DES 及各种自研加密算法）的安全性主要依赖经验设计与对暴力搜索的评估。
- **关键动作**：Adi Shamir 与研究生 Eli Biham 在 CRYPTO 1990 正式提出**差分密码分析（Differential Cryptanalysis）**，通过统计输入微小差分在多轮迭代后的输出差分分布概率，攻破了一大批当时流行的 DES 类变体（如 FEAL 等），并于 1992 年推进至完整 16 轮 DES 的理论分析。
- **结果与影响**：彻底改变了分组密码设计范式（此后所有现代标准如 AES 都必须证明抗差分与线性分析）；IBM 后来承认其 1970 年代设计 DES 的 S-box 时其实早已秘密知晓类似技术（当时称 T-attack）。

## 案例 4：差分故障分析 DFA（1997）——把硬件故障变成武器
- **背景与问题**：智能卡与嵌入式安全芯片将私钥锁在防篡改硬件内，纯数学分析极难突破。
- **关键动作**：Biham 与 Shamir（1997）提出**差分故障分析（Differential Fault Analysis）**，证明只需在芯片执行加密时诱导极轻微的瞬态计算错误（如电压毛刺、激光扰动），对比正确密文与出错密文即可在极短时间内恢复完整密钥。
- **结果与影响**：推动安全芯片与 HSM 强制引入冗余校验、随机掩码、传感器告警等抗故障注入设计。

## 案例 5：低带宽声学侧信道攻击（2013–2014）
- **背景与问题**：人们普遍认为，离线（air-gapped）笔记本电脑只要不连网、不接探针，其内部执行的 RSA-4096 解密私钥就绝对安全。
- **关键动作**：Daniel Genkin、Adi Shamir 与 Eran Tromer 证明，CPU 执行不同 RSA 解密操作时供电电容产生的高频细微啸叫（声学泄漏），只需用放置在旁边的普通智能手机麦克风录下约 1 小时声音信号，即可在低带宽声学信道下**完整提取 4096 位 RSA 密钥**。
- **结果与影响**：成为现实世界侧信道研究的教科书级里程碑，逼迫主流密码库（如 GnuPG）全面加固恒定时间与盲化保护。

## 案例 6：2024 沃尔夫数学奖 & 2025 Levchin 奖
- **背景与问题**：跨越近半个世纪，Shamir 在理论数学密码学与现实世界工程安全两个维度都保持着罕见的统治力。
- **关键动作**：2024 年因对数学密码学的奠基性贡献荣获 **Wolf Prize in Mathematics**；2025 年因对真实世界密码学（Real World Cryptography）的持续贡献荣获 **Levchin Prize**。
- **结果与影响**：再次印证了他在“优雅理论发明”与“冷酷现实破译”之间来回切换的独特学术地位。

## 来源索引
- Adi Shamir Wikipedia 履历与获奖记录（含 2024 Wolf Prize、2025 Levchin Prize）
- Japan Prize Foundation 官方档案（`japanprize.jp/en/prize_prof_2017_shamir.html`）
- GeneticFlow ACM Fellows 论文列表（RSA 1978, Secret Sharing 1979, Differential Cryptanalysis 1990, DFA 1997, Ring Signatures 2001, Acoustic Cryptanalysis）
