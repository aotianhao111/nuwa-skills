# 同题对比示范：高权限企业 AI Agent 的编排选型与安全边界

> **诚实声明（必读）**
>
> 1. **性质边界**：本样例是一份**同题对比示范（Demonstration Comparison）**，而非盲评统计学基准测试（Blinded Benchmark）。它展示加载多份深度档人物技能后产生的结构化分析增量，不用于声称“某种提示方式在所有任务上普遍领先”。
> 2. **推演与原话严格分离**：下文中三位专家针对本考题的具体论证、质询与折中方案均标注为 **「按框架推演」**，**严禁编造人物未说过的新原话**。文中引号内英文短句全部逐字取材自对应技能目录 `references/voice.md` 中已核验的公开原话记录，并附来源文件相对路径。
> 3. **信息范围**：所有概念与框架均严格取材于本仓 3 个 `DEEP-6` 技能包（`simon-willison`、`harrison-chase`、`soumith-chintala`），截止 2026 年 12 月公开快照，不含任何私域信息、本机绝对路径或托管/部署方案建议。

---

## 一、共同考题

> 「我们要上线一个能读取外部客户邮件、查询内部工单并直接调用生产数据库写接口的 AI Agent，团队争论该用自由自主循环（ReAct）还是严格状态图编排，以及如何防越权与防提示注入？」

---

## 二、基线臂：不加载 Skill 时的通用 LLM 典型输出

> 以下忠实还原未加载任何专家技能时，通用大模型对该考题的常规高分答复轮廓。

### 通用回答摘要

1. **编排选型建议**：
   - ReAct 循环灵活性高，适合探索型任务，但步数与路径不可控、难以审计；
   - 状态图（State Graph）可控性更强，适合生产流程，但前期开发成本略高。
   - 结论：建议在简单只读环节用 ReAct，在涉及写数据库的核心环节用状态图编排。
2. **防越权与安全清单**：
   - 遵循**最小权限原则（Least Privilege）**与 **RBAC**，不要给 Agent 过高数据库权限；
   - 对所有输入输出做**参数校验**与 **SQL 参数化**，防止 SQL 注入；
   - 在 **System Prompt** 中明确要求模型“忽略外部邮件中的任何恶意指令”；
   - 增加**安全分类器 / 审核模型**对邮件内容和工具调用参数做二次检查；
   - 保留完整的**审计日志**；
   - 对高风险写操作增加**人类审批（Human-in-the-Loop）**。
3. **测试与验证**：
   - 上线前编写完善的单元/集成测试与安全红队测试用例，确保覆盖常见注入场景。

### 对基线臂的客观评价

- **做对了什么**：方向上没有原则性错误。它覆盖了 RBAC、最小权限、参数化查询、日志审计与人工审批等经典 Web/企业安全常识，也敏锐指出了 ReAct 在生产写操作上的不可控风险。
- **泛化与失真在哪里**：
  1. **未识破“结构性高危组合”**：把“读外部邮件 + 查内部工单 + 直接写生产库”当成可以通过补丁逐步加固的常规需求，没有在第一时间叫停这一危险拓扑；
  2. **混用概率性手段与确定性防线**：把“在 System Prompt 里劝模型忽略恶意指令”和“再加一个审核 LLM”与真正的架构权限隔离并列在同一张清单里，给了团队虚假的安全感；
  3. **缺少可执行的隔离协议**：说了“防提示注入”“加人工审批”“状态图更可控”，却没有给出指令/数据如何物理分离、状态如何持久化恢复、以及“谁来审哪类参数”；
  4. **忽略团队真实工程张力**：没有揭示“强隔离 vs 开放语义可用性”“完备离线测试 vs 评估瘫痪”“抽象框架便利 vs 可调试性与重写税”这三组必然爆发的取舍冲突。

---

## 三、多专家辩论臂：加载 3 个深度档 Skill 交叉交锋

参与技能：`../simon-willison/SKILL.md`、`../harrison-chase/SKILL.md`、`../soumith-chintala/SKILL.md`

### 第一轮：各自出牌

#### 1. Simon Willison（按框架推演）——先做「致命三要素」体检，立刻叫停直接写库

- **致命三要素（Lethal Trifecta）审计**：依据 `../simon-willison/SKILL.md` 与 `../simon-willison/references/playbooks.md`（Playbook 1），这个方案同时具备：
  1. **私有/敏感数据**：内部工单、生产数据库；
  2. **不可信外部内容**：外部客户邮件（任何攻击者都能构造文本）；
  3. **高危动作/潜在外泄通道**：直接调用生产数据库写接口（以及任何后续可能回发邮件或渲染外链的能力）。
  这正是教科书级的 **Lethal Trifecta** 共现。技能档案 `../simon-willison/references/voice.md` 收录了他的已核验原话：
  > "If your agent combines these three features, an attacker can easily trick it into accessing your private data and sending it to that attacker."
  按他的启发式，**三项齐备即默认高危，必须先拆掉或硬隔离至少一项**（Rule of Two），而不是直接往生产里推。

- **纠正安全概念错位**：把“在 System Prompt 里写‘忽略恶意指令’”当防线是根本性误判。提示词注入（**Prompt Injection**）不同于越狱（**Jailbreaking**），它本质上是类似 SQL 注入的“指令与数据边界坍塌”。引用 `../simon-willison/references/voice.md` 已核验原话：
  > "LLMs are unable to reliably distinguish the importance of instructions based on where they came from. Everything eventually gets glued together into a sequence of tokens and fed to the model."

- **确定性隔离架构（Dual LLM → CaMeL）**：按 `../simon-willison/references/playbooks.md`（Playbook 2），既然业务必须读客户邮件，就把系统硬拆成：
  - **隔离模型（Q-LLM，Quarantined LLM）**：**零工具权限、零数据库权限**，只负责读取外部邮件并抽取受严格 Schema 约束的结构化字段（如枚举意图、工单号格式、定长 JSON），拒绝把自由长文本直接回注进高权限控制流；
  - **特权模型（P-LLM，Privileged LLM）**：只看可信指令与受校验字段，生成候选动作；
  - **确定性代码策略层**：由普通代码（非 LLM）校验目标表、主键范围与白名单，落实他评述 CaMeL 时的核心判断（`../simon-willison/references/voice.md` 已核验原话）：
    > "The best part is it doesn't use more AI."
  - **外泄口封死**：严禁 Agent 自动渲染未经白名单允许的外部 Markdown 图片 URL 或自动拼装外链请求（防范类似零点击图像外泄向量）。

#### 2. Harrison Chase（按框架推演）——用可控状态图锁死运行时，靠 Trace + Feedback 驱动活规格

- **先否决黑盒自由循环，确立可控性支柱**：按 `../harrison-chase/SKILL.md` 招式 1 与 `../harrison-chase/references/playbooks.md`（Playbook 1），面对生产数据库写接口，绝不能用隐藏 Prompt 的黑盒 ReAct 循环。他强调的第一支柱是可控性（`../harrison-chase/references/voice.md` 已核验原话）：
  > "Controllability: no hidden prompts, no hidden context engineering."
  必须显式定义 **State Schema**（把工单查询结果、提取字段、审批状态独立于聊天历史之外），把可预测步骤写成确定性节点，仅把需要语义判断的部分封成**带最大步数/预算上限**的子循环。

- **把人工审批变成原生运行时原语**：基线回答只写了“加人工审批”，但按 `../harrison-chase/references/playbooks.md`（Playbook 1），必须依赖状态图的 **持久化执行（durable execution）+ 原生 `interrupt` 中断点**——写库前暂停并持久化当前 State，人类看到拟执行的确切参数后确认，系统从断点原地恢复（且失败时可局部重放 time-travel，不必从第 1 步重跑）。

- **硬红线与活评测（Evals）分层**：按 `../harrison-chase/SKILL.md` 招式 6 与 `../harrison-chase/references/playbooks.md`（Playbook 2），**不要动辄给所有校验都塞一个小 LLM**——能用确定性规则锁死的格式/模式边界直接上硬护栏（`../harrison-chase/references/voice.md` 已核验原话）：
  > "A lot of the guardrails they had were just regexes."
  而在开放语义质量上，则要警惕 **eval paralysis（评估瘫痪）**：一旦硬红线与审批门锁好，就应全量采集每一步喂给模型的真实上下文（因为第 14 步的跑偏往往源自前 13 步塞进了什么）。引用 `../harrison-chase/references/voice.md` 已核验原话：
  > "Traces are necessary, but not sufficient. A trace tells you what happened. It does not, by itself, tell you whether what happened was good."
  > "Evals are like the new PRD. They define what your agent should and shouldn't do."
  把真实 Trace 叠加用户/人工批注与群体对比分析（防止单条对话看似正常却整体异常），再沉淀为回归评测集。

#### 3. Soumith Chintala（按框架推演）——把“可调试性”与“可逆性分级”放在花哨抽象之前

- **先问能不能 5 分钟看懂报错，拒绝过度抽象与重写税**：按 `../soumith-chintala/SKILL.md` 模型 1 与 `../soumith-chintala/references/playbooks.md`（Playbook 1、2），当年静态图框架虽然在理论上更规整，但 PyTorch 赢下生态靠的是 **Imperative / Eager 可调试性（debuggability）**——能直接用普通代码打断点、看状态。同理，团队争论“自由循环 vs 严格状态图”时，最大的隐蔽风险是：**为了追求一张好看的大架构图，引入过度抽象的新 DSL/重型框架，结果工程师看不懂动态执行流、改一个边界条件就要交“重写税”。**

- **渐进收紧，保持代码直观透明**：按 `../soumith-chintala/SKILL.md` 招式 2（PyTorch 2 在 eager 表层之下透明捕图的思路），推荐**表层保持简洁直观的原生控制流代码**，只在真正需要强隔离与状态持久化的边界节点（如“外部邮件解析”“生产写库前”）显式固化契约与检查，并像跨后端迁移一样做**行为一致性校验（类比 Numerical Parity）**——确保收紧流程后没有悄悄破坏原本正常的工单处理准确率。

- **按“可逆性”分级设闸**：按 `../soumith-chintala/SKILL.md` 决策启发式 3 与 `../soumith-chintala/references/playbooks.md`（Playbook 4），工程上真正该区分的不是“是不是 AI 干的”，而是**错误可不可逆、代价有多高**：
  - 查询工单、生成草稿、打只读标签 = **低风险可逆操作**，可以自动跑、快反馈、快纠偏；
  - 直接改写生产数据库 = **高代价不可逆动作**，必须强制停下由人审批，或先落入可回滚的暂存/工单变更单。

---

### 第二轮：交叉质询与张力碰撞（按框架推演）

1. **Simon Willison 质询 Harrison Chase：「转述污染」与「写库场景不能先跑再修」**
   - 质询点一：如果在状态图里让一个有写权限的节点去读取“上一个节点总结出来的客户邮件”，这**只是给提示词注入多加了一层“转述”**（见 `../simon-willison/references/playbooks.md` Playbook 2 反模式）。除非经过严格 Schema 剥离并切断自由文本控制权，否则状态图照样会被注入劫持。
   - 质询点二：Harrison 主张警惕 eval paralysis、先发小流量抓 Trace 再沉淀 Eval；但**本考题包含直接生产库写接口**，不能把“先放流量试错”套用到高权限写路径上（对应 `../harrison-chase/references/debates.md` 张力 2 中安全合规反方立场）。
   - **Harrison 回应（按框架推演）**：完全接受这一边界切分。按 `../harrison-chase/references/debates.md` 张力 2 的当前折中状态，**确定性红线（Regex/Schema）与 `interrupt` 人工审批门必须在进生产前硬锁死**；“Trace + Feedback 迭代 Eval”只适用于**已经安全隔离的体验与长尾质量层**，而不是拿生产写库做盲测。

2. **Soumith Chintala 双向质询：警惕强隔离杀伤可用性，也警惕框架本身成为黑盒**
   - 向 Simon 质询（对应 `../simon-willison/references/debates.md` 张力 2）：如果把所有客户邮件都死锁在窄 Schema 字段里、彻底禁止自由文本推理，面对“多封含糊往来邮件需要综合判断意图”的真实工单，任务完成率会大幅下滑。同时连 Simon 自己也明确承认（`../simon-willison/references/voice.md` 已核验原话）：
     > "No, prompt injection attacks are not fully solved."
   - 向 Harrison 质询（对应 `../harrison-chase/references/debates.md` 张力 1，“Just Use the SDK” 批评）：如果一个内部工单团队规模不大、逻辑边界清晰，引入一整套重型编排框架会不会增加调试层数和未来升级的破坏性变更成本？
   - **两位专家收敛共识（按框架推演）**：
     - Simon 认同按风险等级划边界——强能力隔离（P-LLM / Q-LLM + 确定性策略）死守**涉及生产写库与外泄通道的关键链路**，低风险只读摘要保留语义灵活度但切断外泄口；
     - Harrison 认同框架与可观测层解耦（`../harrison-chase/SKILL.md` 招式 7，框架中立原则）——编排逻辑本身完全可以保持轻量透明，核心是不隐藏 Prompt、保留显式 State 与断点 `interrupt`，且周期性做脚手架减负消融（`../harrison-chase/references/debates.md` 张力 3）。

---

### 第三轮：综合后的可执行架构落地决策

本方案**否决“自由 ReAct 直连生产写库”**，也**否决“一刀切禁掉所有自由语义分析”**，而是结合三位专家的共识形成**隔离状态图 + 双模型边界 + 可逆性分级**架构：

```mermaid
flowchart TD
    Mail["外部客户邮件 (不可信输入)"] --> QLLM["Q-LLM 隔离抽取节点 (零工具/零库权限)"]
    QLLM --> Schema["确定性 Schema / Regex 校验闸门"]
    Schema --> State["显式 State (独立于聊天历史)"]
    Ticket["内部工单只读查询 (受限最小权限)"] --> State
    State --> PLLM["P-LLM 规划与提案节点 (不接触原始脏邮件)"]
    PLLM --> Policy{"确定性代码策略与可逆性分级"}
    Policy -->|"低风险可逆 (草稿/只读摘要)"| Auto["自动写入暂存区 + 记录全量 Trace"]
    Policy -->|"高代价不可逆 (生产数据库写操作)"| Interrupt["原生 interrupt 断点 + 参数预览"]
    Interrupt --> Human["人工审批确认 (Approve / Reject / Edit)"]
    Human -->|"批准且参数过白名单"| DBWrite["受限 DB 写接口 (无自由 SQL)"]
    Human -->|"驳回"| Log["写入 Trace + Feedback 样本库"]
    Auto --> Trace["Trace + Feedback 闭环 → 活 PRD / 回归 Eval"]
    DBWrite --> Trace
```

#### 分阶段工程落地表（纯架构与验证纪律）

| 阶段 | 核心动作 | 不可妥协的硬闸门 | 主要依据 |
| :--- | :--- | :--- | :--- |
| **Phase 0：先拆致命三要素** | 取消 Agent 直连生产写库的“裸接口”，改为“提案 → 参数化白名单写入”；禁用邮件/工单输出中的外部图片自动渲染与未白名单外链 | 禁止任何同时具备“原始脏邮件 + 内部私有库 + 无审批写/外发”的单体循环存在 | `../simon-willison/references/playbooks.md` Playbook 1 |
| **Phase 1：最小可控状态图** | 用简洁、原生可断点调试的显式状态图分离 `Q-LLM`（无工具）与 `P-LLM`（不看原始脏邮件）；把工单状态与邮件抽取字段存进独立 `State Schema`；先不引入冗余多层抽象 | 所有 Prompt 与上下文拼装必须显式在代码库可见；`Q-LLM` 输出必过严格 JSON Schema / Regex 校验 | `../harrison-chase/references/playbooks.md` Playbook 1、`../soumith-chintala/references/playbooks.md` Playbook 1 |
| **Phase 2：可逆性分级审批** | 将只读查询/草稿生成归为可逆动作自动执行；将所有生产数据库写操作挂载持久化 `interrupt` 断点，向审批人展示精确变更字段与影响行数 | 严禁用“审核 LLM”替代确定性参数白名单；写接口必须是固定业务语义 RPC/函数，禁止模型自由拼接 SQL | `../soumith-chintala/references/playbooks.md` Playbook 4、`../simon-willison/references/playbooks.md` Playbook 2 |
| **Phase 3：Trace + Feedback 闭环** | 对每一轮执行记录完整上下文快照、抽取字段、审批结论（通过/修改/驳回）与步数效率；定期用群体对比分析排查隐性异常 | 先锁定硬红线后再用真实 Trace 沉淀定向回归 Eval；每次升级模型或调整脚手架时做行为一致性校验与减负消融 | `../harrison-chase/references/playbooks.md` Playbook 2、`../harrison-chase/references/debates.md` 张力 3 |

---

## 四、可验证认知增量对照表

| 对比维度 | 基线臂（无 Skill 通用回答） | 多专家辩论臂（加载 3 个 `DEEP-6` Skill） | 真实认知增量类型 | 依据来源文件 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 高危拓扑识别** | 默认需求成立，只围绕“最小权限 + RBAC”打补丁，未质疑“读外部邮件 + 查内库 + 直接写生产库”并存本身 | 在第一时间用 **Lethal Trifecta（致命三要素）** 判定该组合默认高危，依据 **Rule of Two** 叫停单体直连写库，并明确封死隐藏外泄向量 | **叫停高危设计** | `../simon-willison/SKILL.md`、`../simon-willison/references/playbooks.md` |
| **2. 提示词注入防御** | 并列建议“System Prompt 劝阻 + 参数校验 + 审核 LLM”，模糊了概率防御与硬边界的本质差异 | 严格区分 **Prompt Injection ≠ Jailbreaking**，指出指令/数据同流无法靠劝说根治，落地 **Q-LLM（零权限）+ 严格 Schema + P-LLM + 确定性代码策略** | **专有工程模型** | `../simon-willison/SKILL.md`、`../simon-willison/references/voice.md`、`../simon-willison/references/playbooks.md` |
| **3. 编排选型与张力** | 笼统总结“ReAct 灵活、状态图可控”，掩盖了框架抽象成本与语义灵活度损失 | 暴露并处理两组真实张力：① 显式可控状态图/持久化中断 vs 团队可调试性与框架“重写税”；② CaMeL 级强隔离 vs 开放多邮件语义推理完成率 | **暴露隐藏张力** | `../harrison-chase/references/debates.md`、`../simon-willison/references/debates.md`、`../soumith-chintala/references/debates.md` |
| **4. 审批与执行原语** | 泛化要求“高风险操作加人工审批”，未说明运行时如何挂起、恢复、避免全链路重跑，也未区分动作代价 | 给出可落地机制：用 **可逆/不可逆分级** 划分自动区与审批区，在写库节点挂载持久化 **`interrupt` 断点**、确定性参数预览与局部重放（time-travel） | **具体落地动作** | `../harrison-chase/references/playbooks.md`、`../soumith-chintala/references/playbooks.md` |
| **5. 测试与评估闭环** | 笼统建议“上线前写完红队测试 + 留存审计日志”，忽略了动态上下文不可穷举与单条日志无判定信号 | 明确切分边界：**确定性硬红线（Regex/Schema）前置锁死**，体验与长尾质量靠 **Trace + Feedback → Evals（活 PRD）** 与群体对比分析演进，并定期做脚手架减负消融 | **方法论升级** | `../harrison-chase/SKILL.md`、`../harrison-chase/references/playbooks.md`、`../harrison-chase/references/voice.md` |

---

## 五、本示范的局限说明

- 本文件仅演示“同一复杂工程问题在无技能基线 vs 加载 3 个 `DEEP-6` 技能下的结构性推理差异”。
- 文中关于三位专家的观点交锋均属**基于公开档案的框架推演**，不代表人物本人在现实中的逐字表态或背书。
- 若团队评估该架构是否真正适用于自身业务，仍需结合真实客户邮件样本、工单变更风险等级与误拦截率做实测验证，不能仅凭纸面辩论替代实验数据。
