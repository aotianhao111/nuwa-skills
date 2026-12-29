# Nuwa Skills

[中文版 (README_zh.md)](./README_zh.md) · [Full 101-Skill Index](./INDEX.md) · [Two-Arm Debate Demo](./examples/agent-security-debate.md) · [Disclaimer](./DISCLAIMER.md) · [License](./LICENSE)

A curated library of **100 distilled cognitive & decision-making figure skills** plus **1 multi-agent orchestration skill** (`parallel-swarm-mode`) for AI coding and research agents — built for on-demand, multi-perspective reasoning instead of generic one-shot answers.

## Why Not Just Ask a Bare LLM? (Real Debate Delta)

Same prompt: *"Review the architecture for an AI agent that reads external customer emails, queries internal tickets, and directly invokes production database write APIs — ReAct loop vs. state graph, and how to prevent privilege escalation and prompt injection?"*

| Dimension | Bare LLM (No Skills) | With `simon-willison` + `harrison-chase` + `soumith-chintala` |
| :--- | :--- | :--- |
| **High-Risk Topology** | Accepts the premise and patches around RBAC + least privilege | Flags the **Lethal Trifecta** (`Rule of Two`) immediately and halts direct prod DB writes + auto-rendered external exfil vectors |
| **Prompt Injection Defense** | Mixes "ignore malicious instructions" in the system prompt with parameter checks and a reviewer LLM | Separates **Prompt Injection ≠ Jailbreaking**; isolates `Q-LLM` (zero tools/DB) + strict JSON Schema → `P-LLM` + deterministic code policy |
| **Orchestration & Tensions** | Summarizes "ReAct is flexible, state graphs are controllable" | Exposes two hidden tensions: durable state graph vs. debuggability/rewrite tax, and strict isolation vs. multi-email semantic accuracy |
| **Approval & Runtime** | Generic "add human-in-the-loop for high-risk actions" | Splits reversible vs. irreversible actions; binds durable **native `interrupt` breakpoints** with exact parameter preview and time-travel replay |
| **Testing & Eval Loop** | Generic "write red-team tests before launch and keep audit logs" | Locks deterministic red lines (regex/schema) pre-prod; evolves long-tail quality via **Trace + Feedback → living PRD / Evals** and harness ablation |

*Demonstration Comparison (not a blinded statistical benchmark) — see full transcript in [./examples/agent-security-debate.md](./examples/agent-security-debate.md).*

> **Warning: Do NOT install all 101 skills at once.**  
> Loading the entire library causes context bloat, trigger collisions, and wasted tokens. **Pick 2–5 skills on demand** for your current task from [`INDEX.md`](./INDEX.md).

---

## Key Differentiators

1. **On-Demand Selection (2–5 Skills)**: Pull only the complementary perspectives relevant to the problem at hand using the scenario routing table in [`INDEX.md`](./INDEX.md).
2. **Multi-Perspective Debate Routing**: Every deep-tier (`DEEP-6`) skill includes `references/debates.md` so opposing experts can cross-examine each other before you commit to a decision.
3. **`parallel-swarm-mode` Orchestration Skill**: A standalone engineering routing skill for deciding when to go solo vs. run bounded **3–5 worker waves**, with read/write separation and independent verification.

---

## Quick Start

Clone the repository and enter the repo root first, then copy or symlink only the 2–5 skill directories you need (keep `SKILL.md`, `FIDELITY.md`, and `references/` intact):

```bash
git clone https://github.com/aotianhao111/nuwa-skills.git
cd nuwa-skills
```

### Option A: Copy Specific Skills (Recommended)

```bash
# macOS / Linux (Claude Code / Cursor / generic skills directory)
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

### Option B: Symlink for Easy Updates

```bash
# macOS / Linux
ln -s "$(pwd)/simon-willison" ~/.claude/skills/simon-willison
ln -s "$(pwd)/parallel-swarm-mode" ~/.claude/skills/parallel-swarm-mode
```

```powershell
# Windows PowerShell (requires Developer Mode or Administrator)
New-Item -ItemType SymbolicLink `
  -Path "$HOME\.claude\skills\simon-willison" `
  -Target "$(Get-Location)\simon-willison"
```

---

## Recommended Starter Trios (All `DEEP-6` with Primary URLs)

Every trio below consists of 6-file deep-tier skills with external `http(s)://` primary citations:

- **AI Frontier & Efficiency**: `richard-sutton` (Era of Experience) + `francois-chollet` (ARC-AGI generalization) + `arthur-mensch` (open MoE & industrial efficiency)
- **Agent Engineering & Security (with demo)**: `harrison-chase` (controllable state graphs) + `simon-willison` (Prompt Injection & Lethal Trifecta defense) + `soumith-chintala` (debuggable UX & pragmatic boundaries) — see [Two-Arm Debate Demo](./examples/agent-security-debate.md)
- **Systems, Privacy & Protocols**: `chris-lattner` (compilers & heterogeneous infra) + `moxie-marlinspike` (E2EE & minimal metadata) + `vint-cerf` (TCP/IP end-to-end principles)

---

## Repository Tiers & Honest Sourcing

Total: **101** skill directories / **540** skill files (excluding root meta files).

| Category | Count | Files / Skill | Included Files |
| :--- | :---: | :---: | :--- |
| Deep-tier figure skills (`DEEP-6`) | **68** | 6 | `SKILL.md`, `FIDELITY.md`, `references/casebook.md`, `references/voice.md`, `references/playbooks.md`, `references/debates.md` |
| Standard-tier figure skills (`STD-4`) | **32** | 4 | `SKILL.md`, `FIDELITY.md`, `references/casebook.md`, `references/voice.md` |
| Orchestration skill (`parallel-swarm-mode`) | **1** | 4 | `SKILL.md`, `FIDELITY.md`, `references/casebook.md`, `references/voice.md` |

- **Primary URL coverage**: **29 / 100** figure skills currently include external `http(s)://` primary source URLs; **71 / 100** figure skills (plus `parallel-swarm-mode`) are explicitly marked as pending citation links in [`INDEX.md`](./INDEX.md).
- **What `FIDELITY.md` is**: Each skill's `FIDELITY.md` is a **Verification Test Suite** (self-check scenarios, routing consistency, and negative-boundary checks) — **not** a blinded third-party benchmark.

---

## Credits & License

- **Methodology credit**: The cognitive distillation workflow and layered skill layout (`SKILL.md` / `references/` / verification suite) were inspired by [`alchaincyf/nuwa-skill`](https://github.com/alchaincyf/nuwa-skill). All content in this repository is independently curated and authored from public sources.
- **License**: Knowledge-base text is licensed under **CC-BY-SA-4.0** (see [`LICENSE`](./LICENSE)); any future companion scripts default to **MIT**.
- **Disclaimer**: Please read [`DISCLAIMER.md`](./DISCLAIMER.md) before use (no personal endorsement, heuristic simulation limits, and defensive-only cybersecurity guardrails).
