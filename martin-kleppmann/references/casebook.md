# Martin Kleppmann — 实证案例集（Casebook）

以下 6 个案例均基于 Martin Kleppmann 个人主页、O'Reilly 出版记录及 Google Scholar / ACM / IEEE 公开文献。

## 案例 1：Kafka、Samza 与“派生数据架构”（LinkedIn, 2013–2015）
- **背景与问题**：大规模互联网平台同时维护关系库、搜索索引、缓存与离线分析仓，应用层“双写（Dual Writes）”导致数据漂移、竞态与难以回放的故障。
- **关键动作**：Martin Kleppmann 与 Jay Kreps 共同总结并发表 *Kafka, Samza and the Unix Philosophy of Distributed Data*（IEEE, 2015），提倡用可重放的不可变流日志作为中心骨干，将其他存储变为由流计算管道维护的“派生数据（Derived Data）”。
- **结果与影响**：推动 CDC（变更数据捕获）、流批一体与事件驱动架构成为过去十年大型互联网后端的事实标准。

## 案例 2：《Designing Data-Intensive Applications》第 1 版（2017）
- **背景与问题**：分布式系统学术论文晦涩难懂，而工业界架构博客又充斥碎片化口号（如过度简化 CAP 定理），工程实践与理论之间存在巨大断层。
- **关键动作**：Kleppmann 历时多年系统梳理存储引擎、索引、复制、分区、事务、一致性模型、批处理与流处理，于 2017 年由 O'Reilly 出版 DDIA 第 1 版；此前其经典长文 *Please stop calling databases CP or AP*（2015）已广泛纠正业界误读。
- **结果与影响**：成为全球后端工程师与系统架构师的“红宝书”，深刻重塑了工业界对隔离级别、线性一致性与故障模型的公共词汇。

## 案例 3：Local-First Software 宣言（Ink & Switch / ACM SIGPLAN, 2019）
- **背景与问题**：云端 SaaS 虽然方便协作，但剥夺了用户的数据主权——断网不可用、响应受制于往返延迟、一旦厂商倒闭数据可能永远消失。
- **关键动作**：Kleppmann 与 Ink & Switch 团队发表 *Local-first software: You own your data, in spite of the cloud*（2019），提出本地优先软件的核心原则（即时响应、离线可用、多端同步、无冲突协作、长期可读、端到端安全、用户拥有数据）。
- **结果与影响**：点燃了全球 Local-First 生态浪潮，催生大批本地优先笔记、画布与协作工具（如 Linear、Notion/Figma 同步架构讨论及众多开源同步引擎）。

## 案例 4：Automerge 与 CRDT 前沿理论突破（2018–2022）
- **背景与问题**：要在没有中心化协调服务器的前提下实现多端离线 JSON/树结构协作编辑，传统 OT（Operational Transformation）高度依赖中心服务器排序。
- **关键动作**：Kleppmann 与 Alastair Beresford 等持续推进开源 CRDT 库 **Automerge**（2018 MobiUK 论文，2021 线上讲座），并在学术上攻克两个难题：复制树的高可用移动操作（*A highly-available move operation for replicated trees*, IEEE TPDS 2021）及拜占庭容错 CRDT（2022）。
- **结果与影响**：使复杂树状/富文本数据在点对点、弱网与恶意节点场景下具备了坚实的无冲突合并理论基础。

## 案例 5：Bluesky 与 AT Protocol 去中心化社交协议（2024）
- **背景与问题**：传统去中心化社交网络常常面临“要么体验笨重难用、要么无法自由迁移账号与内容”的两难。
- **关键动作**：Kleppmann 与 Bluesky 团队合作发表 *Bluesky and the AT Protocol: Usable Decentralized Social Media*（ACM CoNEXT 2024 Workshop），剖析基于个人数据仓库（PDS）、内容寻址与可插拔算法/审核层的可用去中心化架构。
- **结果与影响**：截至公开学术记录该论文迅速获得超 130 次引用，成为 Web3 代币炒作之外务实去中心化互联网协议设计的代表案例。

## 案例 6：《Designing Data-Intensive Applications》第 2 版出版（2026 年 2 月）
- **背景与问题**：自 2017 年以来，云原生对象存储架构、现代 Serverless、流数据库、本地优先与 AI 数据管道彻底改变了数据基础设施图景。
- **关键动作**：Martin Kleppmann 与 Chris Riccomini 合作完成 **《Designing Data-Intensive Applications, 2nd Edition》**，由 O'Reilly 于 **2026 年 2 月**正式出版（672 页）。
- **结果与影响**：将经过近十年实战检验的新架构模式与经典分布式理论重新统一，为 2020 年代后半叶的工程师提供更新的系统设计指南。

## 来源索引
- Martin Kleppmann 个人主页：`martin.kleppmann.com`（含 2021-06-14 emergenCITY 讲座）
- O'Reilly 官方出版信息：*Designing Data-Intensive Applications, 2nd Edition*（2026-02，ISBN 9781098119058）
- Google Scholar 学术引用档案（`AT Protocol` 2024, `Making CRDTs Byzantine Fault Tolerant` 2022, `Replicated Trees` 2021, `Automerge` 2018, `Kafka & Samza` 2015）
