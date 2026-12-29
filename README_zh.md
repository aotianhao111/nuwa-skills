# Nuwa Skills（认知与决策蒸馏技能库）

[English (README.md)](./README.md) · [总索引 INDEX.md](./INDEX.md) · [两臂对比样板](./examples/agent-security-debate.md) · [免责声明](./DISCLAIMER.md) · [开源协议](./LICENSE)

一套面向 **AI Coding / Agent 工作流** 的多视角认知与决策蒸馏技能集合：**100 位**覆盖 AI 前沿研发与对齐、网络安全防御、系统架构与芯片、前端/游戏引擎、战略商业与组织投资的专家人物 Skill，加上 **1 个**配套多智能体编排技能 `parallel-swarm-mode`。

## 为什么不直接问裸大模型？（真实辩论增量）

同一道考题：*「我们要上线一个能读取外部客户邮件、查询内部工单并直接调用生产数据库写接口的 AI Agent，团队争论该用自由自主循环（ReAct）还是严格状态图编排，以及如何防越权与防提示注入？」*

| 对比维度 | 裸模型（无 Skill 通用回答） | 加载 `simon-willison` + `harrison-chase` + `soumith-chintala` |
| :--- | :--- | :--- |
| **高危拓扑识别** | 默认需求成立，只围绕 RBAC 与最小权限打补丁 | 第一时间用 **Lethal Trifecta（致命三要素 / Rule of Two）** 叫停单体直连生产写库，封死外链/外泄向量 |
| **提示词注入防御** | 把“在 System Prompt 里劝阻恶意指令”与参数校验、审核 LLM 并列 | 严格区分 **Prompt Injection ≠ Jailbreaking**；落地 **`Q-LLM`（零工具/零库权限）+ 严格 Schema → `P-LLM` + 确定性代码策略** |
| **编排选型与张力** | 笼统总结“ReAct 灵活、状态图可控” | 暴露两组隐藏张力：① 持久化状态图 vs 团队可调试性与框架“重写税”；② 强隔离 vs 多封含糊邮件的语义推理完成率 |
| **审批与执行原语** | 泛化建议“高风险操作加人工审批” | 按**可逆/不可逆**分级设闸，写库节点挂载持久化 **原生 `interrupt` 断点**、精确参数预览与局部重放（time-travel） |
| **测试与评估闭环** | 泛化建议“上线前写红队测试并留存审计日志” | **确定性硬红线（Regex/Schema）前置锁死**，长尾质量靠 **Trace + Feedback → 活 PRD / 回归 Eval** 与脚手架减负消融演进 |

*本表为同题对比示范（Demonstration Comparison，非盲评统计学基准测试）——完整推演与原话出处见 [./examples/agent-security-debate.md](./examples/agent-security-debate.md)。*

> ⚠️ **请勿一次性安装全部 101 个 Skill！**  
> 全量注入会导致严重的上下文膨胀（Context Bloat）、触发关键词碰撞（Trigger Collision）以及不必要的 Token 开销。**推荐每次仅按当前任务挑选 2–5 个技能**导入你的客户端目录。

---

## 核心差异化优势

1. **按需挑选 2–5 个（On-Demand Selection）**：从 [`INDEX.md`](./INDEX.md) 的场景路由表按需取用 2–5 个互补视角，而不是盲目加载整库。
2. **多视角正反辩论路由（Multi-Perspective Debate Routing）**：深度档（`DEEP-6`）内置 `references/debates.md`，支持在决策前让不同阵营专家交叉质询与正反交锋。
3. **配套 `parallel-swarm-mode` 编排技能**：独立于人物视角的工程调度 Skill，用于判断何时单兵直做、何时以 **3–5 路波次并发**、如何做读写分离与独立验证。

---

## 快速安装（单技能复制 / 软链示例）

先克隆仓库并进入仓库根目录，再仅复制或软链你当前任务需要的 2–5 个技能目录（完整保留目录内的 `SKILL.md`、`FIDELITY.md` 与 `references/`）：

```bash
git clone https://github.com/aotianhao111/nuwa-skills.git
cd nuwa-skills
```

### 方式 A：复制指定技能（推荐，隔离性最好）

```bash
# macOS / Linux（以 Claude Code / Cursor / 通用 skills 目录为例）
mkdir -p ~/.claude/skills
cp -r ./simon-willison ~/.claude/skills/
cp -r ./harrison-chase ~/.claude/skills/
cp -r ./soumith-chintala ~/.claude/skills/
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse .\simon-willison "$HOME\.claude\skills\"
Copy-Item -Recurse .\harrison-chase "$HOME\.claude\skills\"
Copy-Item -Recurse .\soumith-chintala "$HOME\.claude\skills\"
```

### 方式 B：创建符号链接（便于随仓库更新同步）

```bash
# macOS / Linux
ln -s "$(pwd)/simon-willison" ~/.claude/skills/simon-willison
ln -s "$(pwd)/parallel-swarm-mode" ~/.claude/skills/parallel-swarm-mode
```

```powershell
# Windows PowerShell（需开启开发者模式或管理员权限）
New-Item -ItemType SymbolicLink `
  -Path "$HOME\.claude\skills\simon-willison" `
  -Target "$(Get-Location)\simon-willison"
```

---

## 推荐首发试玩组合（全员 `DEEP-6` + 已附一手 URL）

以下 3 组均实测为全员 `DEEP-6`（6 文件深度档）且附外部 `http(s)://` 一手引用 URL：

- **AI 前沿路线与效率**：`richard-sutton`（经验时代）+ `francois-chollet`（ARC-AGI 泛化）+ `arthur-mensch`（开源 MoE 与工业效率）
- **Agent 工程化与安全边界（含实操对比样板）**：`harrison-chase`（可控状态图）+ `simon-willison`（Prompt Injection / 致命三要素防御）+ `soumith-chintala`（可调试 UX 与务实工程边界）——参考 [两臂对比样板](./examples/agent-security-debate.md)
- **底层系统、端到端隐私与协议演进**：`chris-lattner`（编译与异构基础设施）+ `moxie-marlinspike`（E2EE 与最小元数据）+ `vint-cerf`（TCP/IP 端到端原则）

---

## 仓库目录结构与诚实信源口径

总计 **101** 个技能目录 / **540** 个技能文件（不含仓库根目录元文件）：

| 类别 | 数量 | 每目录文件数 | 包含文件 |
| :--- | :---: | :---: | :--- |
| 深度档人物 Skill（`DEEP-6`） | **68** | 6 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md`、`references/playbooks.md`、`references/debates.md` |
| 标准档人物 Skill（`STD-4`） | **32** | 4 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md` |
| 配套编排 Skill（`parallel-swarm-mode`） | **1** | 4 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md` |

- **一手 URL 覆盖状态**：**29 / 100** 位人物 Skill 已附外部 `http(s)://` 一手来源 URL，其余 **71 / 100** 位人物 Skill 及 `parallel-swarm-mode` 标为 **待补链（蒸馏稿）**，详见 [`INDEX.md`](./INDEX.md)。
- **关于 `FIDELITY.md`**：每个技能目录下的 `FIDELITY.md` 属于 **自检测试题集（Verification Test Suite）**，用于检验路由一致性、心智模型触发与不适用边界，**不是**盲评的第三方基准测试（Blinded Third-Party Benchmark）。

---

## 方法论致谢与开源协议

- **方法论灵感**：认知蒸馏与分层技能结构（`SKILL.md` / `references/` / 自检题集）受开源项目 [`alchaincyf/nuwa-skill`](https://github.com/alchaincyf/nuwa-skill) 启发；本仓库全部内容均基于公开资料独立整理与编写，不含未授权逐字复制。
- **许可证**：文本知识库采用 **CC-BY-SA-4.0**（详见 [`LICENSE`](./LICENSE)）；未来若新增配套脚本，默认采用 **MIT** 协议。
- **免责与安全声明**：使用前请阅读 [`DISCLAIMER.md`](./DISCLAIMER.md)（非本人背书、启发式认知模拟、网络安全技能仅限授权防御场景）。
