# Chris Olah — Casebook（已核验研究与决策档案）

> 截至 2026-12 的 6 张真实研究节点/方法论决策卡。

---

## Card 1：放弃「拓扑弯曲数据」等不可扩展的早期路径（2014–2021）
- **背景**：奥拉在 Google Brain（2014 实习）与早期探索阶段尝试过多种理解神经网络的方法。
- **核心动作/判断**：发现“拓扑学解释网络如何弯曲数据”在超出极简玩具模型后完全无法扩展，坦率承认大量早期尝试都失败了（*"I've tried a lot of things over the years, and a lot of them haven't worked."*），果断转向电路（Circuits）与特征分析。
- **验证来源**：80,000 Hours 播客访谈（2021-08-04）。
- **后续校验/张力**：确立了其核心科研筛选律——任何不能向大模型扩展的可视化炫技都要尽早止损。

## Card 2：创办 Distill 并推动「标准模型与可视化」研究文化（2017–2020）
- **背景**：传统学术论文难以承载神经网络内部复杂的交互式机制展示，且不同人研究的模型各异。
- **核心动作/判断**：开创 Distill 式可交互解释与 *Circuits* 研究传统，提倡像生物学使用“标准模式生物”一样，让研究者围绕同一套固定权重共享解剖结论。
- **验证来源**：80,000 Hours（2021-08-04）；Medium 综述（2026-03-02）。
- **后续校验/张力**：极大拉升了行业入门与审美门槛，但早期视觉模型上的清晰电路在进入千亿级 LLM 后遭遇严重多义性（polysemanticity）瓶颈。

## Card 3：提出「显微镜 AI（Microscope AI）」与安全三层退守（2019–2021）
- **背景**：学界围绕“能力 vs 对齐”争论激烈，不少研究者怀疑可解释性是否赶得上规模扩张。
- **核心动作/判断**：在 2019 对齐论坛梳理及 2021 访谈中提出，可解释性的价值不只是“完全读懂超智能”（最乐观场景），哪怕退守到**精细解剖小切片**甚至**以一定概率抓住欺骗/异常行为**，也极具安全价值；并提出相比高风险黑盒代理，应探索把内部世界结构暴露出来的“显微镜 AI”。
- **验证来源**：AI Alignment Forum（2019-11-01）；80,000 Hours（2021-08-04）。
- **后续校验/张力**：批评者认为“显微镜 AI”能否在不损失商业竞争力的前提下落地仍有待验证。

## Card 4：突破叠加态——《Scaling Monosemanticity》（2024-05）
- **背景**：多义神经元与叠加态（superposition）让直接读懂 LLM 神经元几乎不可能。
- **核心动作/判断**：Anthropic 可解释性团队（含 Chris Olah、Tom Henighan 等）在 *Transformer Circuits Thread* 发表《Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet》（2024-05-21），将稀疏自编码器（SAE）字典学习扩展到前沿生产级大模型，提取出大量高度单义的可解释特征。
- **验证来源**：transformer-circuits.pub（2024-05-21）；arXiv:2605.29358（2026-05）。
- **后续校验/张力**：提取出特征只是第一步，仍缺乏特征之间如何串联成完整推理路径的机制图谱。

## Card 5：《On the Biology of a Large Language Model》（2025-03）
- **背景**：学界需要从“单个静态特征清单”跨向“动态多步计算图谱”。
- **核心动作/判断**：2025-03-27 发表里程碑论文，利用归因图（attribution graphs）与交叉层转码器（CLT）解剖 Claude 3.5 Haiku：揭示模型会在前向传播内部（“in its head”）执行多步推理与诗歌押韵提前规划；通过**抑制（inhibition）**与**特征替换（swapping）**（如 Texas → California / Byzantine Empire）验证因果性；并在图中显式加入**误差节点（error nodes）**诚实暴露未解释的缺口。
- **验证来源**：transformer-circuits.pub/2025/attribution-graphs/biology.html（2025-03-27）。
- **后续校验/张力**：论文坦承归因图大幅简化了真实机制，例如诗歌规划特征仅在约一半测试样本中检出。

## Card 6：将 Mechanistic Interpretability 推入主流与政策视野（2025–2026）
- **背景**：早期只有极少数人做可解释性，常被视作边缘兴趣。
- **核心动作/判断**：在 Anthropic 内部持续加码投入（对 *Wired* Steven Levy 称 *"It's been a major, major investment for us"*）；截至 2025 年底，新英格兰专题会议已聚集 200 位专职研究者，甚至被写入美国 AI Action Plan 政策文件。
- **验证来源**：Nick's Newsletter 援引 Wired 采访（2025-11-03）；AACL 2026 相关引用。
- **后续校验/张力**：尽管领域爆发，面对前沿模型指数级缩放，可解释性“是否跑得赢能力增长”仍是悬而未决的核心赌局。
