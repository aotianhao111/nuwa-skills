# Nuwa Skills（认知与决策蒸馏技能库）

一套面向 **AI Coding / Agent 工作流** 的多视角认知与决策蒸馏技能集合：**100 位**覆盖 AI 前沿研发与对齐、网络安全防御、系统架构与芯片、前端/游戏引擎、战略商业与组织投资的专家人物 Skill，加上 **1 个**配套多智能体编排技能 `parallel-swarm-mode`。

> ⚠️ **请勿一次性安装全部 101 个 Skill！**  
> 全量注入会导致严重的上下文膨胀（Context Bloat）、触发关键词碰撞（Trigger Collision）以及不必要的 Token 开销。**推荐每次仅按当前任务挑选 2–5 个技能**导入你的客户端目录。

---

## 核心差异化优势

1. **按需挑选 2–5 个（On-Demand Composable Selection）**：从 [`INDEX.md`](./INDEX.md) 的场景路由表按需取用 2–5 个互补视角，而不是盲目加载整库。
2. **多视角正反辩论路由（Multi-Perspective Debate Routing）**：深度档（`DEEP-TIER`）内置 `references/debates.md`，支持在决策前让不同阵营专家进行正反交锋（例如：`ilya-sutskever` + `jared-kaplan` + `richard-sutton` 辩论缩放 vs 研究 vs 经验时代）。
3. **配套 `parallel-swarm-mode` 编排技能**：独立于人物视角的工程调度 Skill，用于判断何时单兵直做、何时以 **3–5 路波次并发**、如何做读写分离与独立验证，避免无脑开多 Agent 烧掉 15× Token。

---

## 快速安装（单技能复制 / 软链示例）

先克隆仓库并进入仓库根目录（`git clone https://github.com/aotianhao111/nuwa-skills.git && cd nuwa-skills`），再执行以下单技能复制或软链命令：

仅安装你当前项目需要的技能目录，并完整保留目录内的 `SKILL.md`、`FIDELITY.md` 与 `references/`。

### 方式 A：复制指定技能（推荐，隔离性最好）

```bash
# macOS / Linux（以 Claude Code / Cursor / 通用 skills 目录为例）
mkdir -p ~/.claude/skills
cp -r ./andrej-karpathy ~/.claude/skills/
cp -r ./simon-willison ~/.claude/skills/
cp -r ./parallel-swarm-mode ~/.claude/skills/
```

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse .\andrej-karpathy "$HOME\.claude\skills\"
Copy-Item -Recurse .\simon-willison "$HOME\.claude\skills\"
Copy-Item -Recurse .\parallel-swarm-mode "$HOME\.claude\skills\"
```

### 方式 B：创建符号链接（便于随仓库更新同步）

```bash
# macOS / Linux
ln -s "$(pwd)/andrej-karpathy" ~/.claude/skills/andrej-karpathy
ln -s "$(pwd)/parallel-swarm-mode" ~/.claude/skills/parallel-swarm-mode
```

```powershell
# Windows PowerShell（需开启开发者模式或管理员权限）
New-Item -ItemType SymbolicLink `
  -Path "$HOME\.claude\skills\andrej-karpathy" `
  -Target "$(Get-Location)\andrej-karpathy"
```

---

## 推荐首发试玩组合（全员深度档 + 已附一手 URL）

以下 3 组均实测为全员 `DEEP-6`（6 文件深度档）且附高密度一手 URL，可直接按主题成组加载体验多视角交锋（另附实操 [两臂对比样板](./examples/agent-security-debate.md)）：

- **AI 路线与效率交锋**：`richard-sutton`（经验时代）+ `francois-chollet`（ARC-AGI 泛化）+ `arthur-mensch`（开源 MoE 与工业效率）
- **Agent 工程化与安全边界（含实操对比样板）**：`harrison-chase`（可控状态图）+ `simon-willison`（Prompt Injection / 致命三要素防御）+ `soumith-chintala`（可调试 UX 与务实工程边界）——参考 [两臂对比样板](./examples/agent-security-debate.md)
- **底层系统、端到端隐私与协议演进**：`chris-lattner`（编译与异构基础设施）+ `moxie-marlinspike`（E2EE 与最小元数据）+ `vint-cerf`（TCP/IP 端到端原则）

---

## 仓库目录结构与分级说明

总计 **101** 个技能目录 / **540** 个技能文件（不含仓库根目录元文件）：

| 类别 | 数量 | 每目录文件数 | 包含文件 |
| :--- | :---: | :---: | :--- |
| 深度档人物 Skill（`DEEP-TIER`） | **68** | 6 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md`、`references/playbooks.md`、`references/debates.md` |
| 标准档人物 Skill（`v2.0`） | **32** | 4 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md` |
| 配套主题 Skill（`parallel-swarm-mode`） | **1** | 4 文件 | `SKILL.md`、`FIDELITY.md`、`references/casebook.md`、`references/voice.md` |

- 完整分类目录、场景路由与**一手来源 URL 覆盖状态**见 [`INDEX.md`](./INDEX.md)。
- 当前磁盘统计：**29 / 100** 位人物 Skill 已附外部 `http(s)://` 一手来源 URL（`已附一手 URL`），其余 **71 / 100** 位人物 Skill 及 `parallel-swarm-mode` 标为 **待补链（蒸馏稿）**，持续补全中。
- **关于 `FIDELITY.md`**：每个技能目录下的 `FIDELITY.md` 属于 **自检测试题集（Verification Test Suite）**，用于检验路由一致性、心智模型触发与不适用边界，**不是**盲评的第三方基准测试（Blinded Third-Party Benchmark）。

---

## 方法论致谢与开源协议

- **方法论灵感**：认知蒸馏与分层技能结构（`SKILL.md` / `references/` / 自检题集）受开源项目 [`alchaincyf/nuwa-skill`](https://github.com/alchaincyf/nuwa-skill) 启发；本仓库全部内容均基于公开资料独立整理与编写，不含未授权逐字复制。
- **许可证**：文本知识库采用 **CC-BY-SA-4.0**（详见 [`LICENSE`](./LICENSE)）；未来若新增配套脚本，默认采用 **MIT** 协议。
- **免责与安全声明**：使用前请阅读 [`DISCLAIMER.md`](./DISCLAIMER.md)（非本人背书、启发式认知模拟、网络安全技能仅限授权防御场景）。

---

## English Summary

**Nuwa Skills** is a curated library of **100 distilled figure skills** (68 deep-tier 6-file skills + 32 standard-tier 4-file skills) plus **1 orchestration skill** (`parallel-swarm-mode`) for AI coding and research agents.

- **Key differentiator**: **Pick 2–5 skills on demand**, run **multi-perspective pro/con debate routing** (using `references/debates.md` on deep-tier skills), and pair with **`parallel-swarm-mode`** to decide when to go solo vs. run bounded 3–5 worker waves.
- **Do NOT install all 101 skills at once**: Loading the full catalog causes context bloat and trigger collisions. Copy or symlink only the 2–5 directories relevant to your current task (see commands above).
- **Recommended starter trios (all `DEEP-6` with primary URLs)**: (1) **AI paths & efficiency** — `richard-sutton` + `francois-chollet` + `arthur-mensch`; (2) **Agent engineering & security** — `harrison-chase` + `simon-willison` + `soumith-chintala` (paired with [`./examples/agent-security-debate.md`](./examples/agent-security-debate.md)); (3) **Systems, privacy & protocols** — `chris-lattner` + `moxie-marlinspike` + `vint-cerf`.
- **Honest verification & sourcing**: `FIDELITY.md` is a **Verification Test Suite** (self-check scenarios and negative-boundary tests), not a blinded third-party benchmark. Currently **29 / 100** figure skills include external `http(s)://` primary URLs; **71 / 100** (plus `parallel-swarm-mode`) are explicitly marked as pending citation links in [`INDEX.md`](./INDEX.md).
- **Methodology credit & legal**: Inspired by the distillation methodology of [`alchaincyf/nuwa-skill`](https://github.com/alchaincyf/nuwa-skill). Licensed under **CC-BY-SA-4.0** (with future companion scripts defaulting to **MIT**). See [`LICENSE`](./LICENSE) and [`DISCLAIMER.md`](./DISCLAIMER.md) for non-endorsement, heuristic simulation limits, and defensive-only cybersecurity guardrails.
