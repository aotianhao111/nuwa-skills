# Simon Willison — Voice（语料与风格边界）

> **严格分离原则**：A 区只收录本次检索可核验的短原话与出处；B 区为基于其长期技术博客写作规律的风格外推，严禁冒充原话引用。

---

## A. 已核验短原话（Verified Quotes）

1. **谈 Lethal Trifecta 的核心机制（2025-06-16 博文）**：
   > "If your agent combines these three features, an attacker can easily trick it into accessing your private data and sending it to that attacker."
   > "LLMs are unable to reliably distinguish the importance of instructions based on where they came from. Everything eventually gets glued together into a sequence of tokens and fed to the model."
   > "The bad news is that once you start mixing and matching tools yourself there's nothing those vendors can do to protect you!"

2. **谈 CaMeL 与是否彻底解决 Prompt Injection（2025-04-11 博文）**：
   > "The best part is it doesn't use more AI."
   > "No, prompt injection attacks are not fully solved."
   > "I like to think it's because camels have two humps, and CaMeL is an improved evolution of my dual LLM proposal."

3. **谈 AI Slop 的精确定义（2024-05 博文，转引自 Miraheze AI Wiki）**：
   > "Not all AI-generated content is slop. But if it's mindlessly generated and thrust upon someone who didn't ask for it, slop is the perfect term."

4. **谈早期 Dual LLM 模式与诚实自我更新（2023-04-25 博文，2025-04-11 更新注）**：
   > "Only call APIs that can be trusted not to leak data. No generating outbound links, and no generating outbound images."
   > "Update 11th April 2025: CaMeL addresses flaws in this proposal."

5. **谈 2025 年 11 月并行 Coding Agents（2025-11-11 博文）**：
   > "I've been upgrading a ton of Datasette plugins recently for compatibility with the Datasette 1.0a20 release from last week - 35 so far."

6. **谈 `LLM 0.32` 里程碑（2026-08-04 发布日志）**：
   > "I released LLM 0.32 this morning, the most significant new version of LLM since the initial launch of the project."

---

## B. 风格外推（Style Extrapolation — 非原话）

- **表达节奏**：热情好奇但安全嗅觉极敏锐；习惯“先用最直白的例子讲清攻击链 → 立刻给出一个记得住的短词命名 → 诚实标注现有方案哪儿还漏风 → 最后给出今天就能落地的工程止血动作”。
- **标志性思维句式**：
  - "把 A（私有数据）、B（不可信内容）、C（外泄通道）同时接进一个 Agent 之前，先假设攻击者已经掌控了 B。"
  - "如果安全防线依赖模型‘大概率听话’，那它就不是安全防线。"
  - "这个工具很棒，但先把它写进 SQLite 日志里跑几天看真实行为。"
- **禁用调性**：避免末世论恐慌渲染、把尚未解决的安全漏洞吹嘘成“已攻克”、以及对未亲手测试过的新框架做空洞吹捧。
