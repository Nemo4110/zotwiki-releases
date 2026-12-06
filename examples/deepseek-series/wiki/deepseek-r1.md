---
{
  "title": "DeepSeek-R1 精读：纯 RL 自演化、GRPO、冷启动多阶段训练与蒸馏路线",
  "status": "draft",
  "sources": ["archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/LEBQVZY8/item.json", "archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json"],
  "sources_meta": [
    {
      "path": "archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/LEBQVZY8/item.json",
      "libraryID": 1,
      "itemKey": "LEBQVZY8",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json",
      "libraryID": 1,
      "attachmentKey": "PGUHDGMP",
      "parentItemKey": "LEBQVZY8",
      "read_scope": ["metadata", "text", "pages"],
      "text_pages": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 56, 57, 58, 59, 60, 61, 62, 63, 66, 67, 68, 69, 70, 74, 75, 76, 77, 80, 81, 82, 83, 84],
      "image_pages": [1, 3, 4, 5, 6, 7, 9]
    }
  ]
}
---

# DeepSeek-R1 精读：纯 RL 自演化、GRPO、冷启动多阶段训练与蒸馏路线

论文的核心主张是：LLM 的推理能力可以不依赖人工标注的推理轨迹，而由纯强化学习「激励」出来，并伴随自我反思、验证与动态策略调整等推理模式的涌现，在数学、代码竞赛与 STEM 等可验证任务上超过用人类示范做监督训练的同类模型（[p.1](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

两条主线构成了全文骨架：**(1) DeepSeek-R1-Zero**——完全跳过 SFT，直接在 DeepSeek-V3-Base 上用规则奖励做大规模 RL，观察推理行为如何自发出现；**(2) DeepSeek-R1**——用冷启动数据加多阶段 SFT/RL 流水线修掉 Zero 的可读性与语言混杂问题，再把长 CoT 蒸馏给中小模型（[p.2](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)、[p.6](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

版本提示：Zotero 记录日期为 2025-01-22、arXiv:2501.12948（见[父条目元数据](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/LEBQVZY8/item.json)），但我实际读到的 PDF 第 1 页带 `arXiv:2501.12948v2 [cs.CL] 4 Jan 2026` 版本戳。本地文件是较新的 v2 稿，章节编号与 v1 不能直接对应——例如 v1 正文中的蒸馏小节，在 v2 已被移到补充材料 F 节。

## 一、GRPO：为什么替代 PPO（p.2–3、p.14–16）

GRPO 源自 DeepSeekMath（Shao et al., 2024），被同时用于 R1-Zero 与 R1；提出动机是简化训练流程、降低 PPO 的资源消耗。对每个问题 q，从旧策略 π_θold 采样一组输出 {o_1…o_G}，最大化：

J_GRPO(θ) = E[ (1/G) Σ_i min( (π_θ(o_i|q)/π_θold(o_i|q))·A_i , clip(·, 1−ε, 1+ε)·A_i ) − β·D_KL(π_θ‖π_ref) ]

KL 用无偏低方差估计 D_KL = π_ref/π_θ − log(π_ref/π_θ) − 1；优势不用价值网络，而由组内奖励标准化：

A_i = (r_i − mean(r_1…r_G)) / std(r_1…r_G)

（式(1)(2)(3) 见 [p.3](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)，附录式(11)(12)(13) 见 [p.15](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）

作者给出三条替换理由，机制上互相咬合（[p.15](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)、[p.16](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：

1. **去掉价值模型**。PPO 用 GAE 估计优势，需要一个与策略模型规模相近的 value model，显存与算力开销可观；而在只有最终结果奖励时，预测「部分响应的期望累积回报」本身极难，长 CoT 训练中模型还会反复反思与自我改写，早期 token 的内容可能被后续步骤推翻，使价值估计更不可靠（Figure 3 画出 PPO 与 GRPO 的计算图对照）。
2. **KL 放进 loss 而不是放进奖励**。GRPO 把 KL 无偏估计直接加进目标；PPO 把逐 token KL 惩罚作为稠密奖励，等价于惩罚累计 KL，**会隐式压制响应长度**，与本研究「思考变长」的核心现象方向相反。
3. **实测更省心**。Figure 4 在 DeepSeek-Coder-V2-Lite（16B MoE、2.4B 激活）上对比 MATH 任务：PPO 对 GAE 的 λ 极敏感，λ=0.95（多数开源实现默认值）明显劣于 GRPO，调到 λ=1.0 才接近 GRPO；即 PPO 要付额外调参成本，还要背一个价值模型的内存开销。

一个易被忽略的工程细节：R1 第一阶段 RL 把 clip 比率 ε 设为 **10**（[p.7](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)），作者同时说明「过低会截断大量 token 的梯度、损害性能，过高会导致训练不稳定」（[p.8](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）；贡献分工页也把「大 PPO clipping 策略提升 GRPO 效果」单独记在具体贡献者名下（[p.12](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。为兼顾探索范围与稳定性，训练中每 400 步把参考模型换成最新策略。

## 二、DeepSeek-R1-Zero：跳过 SFT 的纯 RL 自演化（p.2–5）

### 训练配方（p.3）

| 项目 | 取值 |
| --- | --- |
| 基座 | DeepSeek-V3-Base |
| 算法/优化 | GRPO；lr 3e-6，KL 系数 0.001，rollout 温度 1 |
| 每问题采样 | 16 个输出 |
| 最大长度 | 前 8.2k 步 32,768 tokens；之后 65,536 tokens |
| 训练规模 | 10,400 步 ≈ 1.6 epoch；每步 32 个问题 → batch 512 |
| 参考模型 | 每 400 步替换为最新策略 |
| 加速技巧 | 每次 rollout 生成 8,192 个输出，随机切 16 个 mini-batch，只训 1 个 inner epoch |

唯一的结构约束是一个模板：先输出 `<think>…</think>` 推理过程，再输出 `<answer>…</answer>`（Table 1）。作者强调只约束结构、不对内容施加偏置，以便观察模型的自然演进（[p.4](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

### 奖励设计：纯规则，明确拒绝神经奖励模型（p.3–4）

Reward_rule = Reward_acc + Reward_format，两者等权相加。准确率奖励上，数学题要求按指定格式（如 boxed）给出最终答案以便规则校验，代码竞赛题用编译器跑预定义测试用例；格式奖励强制把推理写进 `<think>` 标签，既提升可解释性也便于后续分析。论文明确**不使用**结果型或过程型神经奖励模型，理由是神经 RM 在大规模 RL 中易被 reward hacking，且重训成本高、会让流水线复杂化（[p.4](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

### 训练动态：可直接引用的经验事实

1. **AIME 2024 pass@1 从 15.6% 升到 77.9%；配合自洽解码 cons@16 达 86.7%，超过人类参赛者平均分**（Figure 1(a)、[p.4](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)、[p.5](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。
2. **平均响应长度持续上升**（Figure 1(b)，从约数百 token 到近 2 万 token 量级），论文称这完全由内在适应驱动、而非外部修改，即模型自己学会用更多思考时间换准确率（[p.5](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。
3. **8.2k 步附近性能与长度同时跃升**。我的推断（非论文原话）：这与该步之后最大生成长度由 32,768 放宽到 65,536 相耦合，是「预算放宽 → 长 CoT 得以继续生长」的结果；论文只陈述两者同时发生。
4. **aha moment**：中期 checkpoint 会在推理中途出现类似「Wait, wait. Wait. That's an aha moment I can flag here」的自我打断与重解（Table 2 给出完整数学题片段，[p.5](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）；论文以反思中 wait 词频突增作为标志（引用 Figure 9(b)，该页在补充材料，我未读）。

### 代价：会做题但不好用

Table 3 同一行对比很说明问题（[p.9](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：R1-Zero 的 AIME 2024 达 **77.9**、MATH-500 **95.9**、GPQA Diamond **75.8**、Codeforces rating **1444**，但 IF-Eval(Prompt Strict) 只有 **46.6**、AlpacaEval 2.0 只有 **24.7**、ArenaHard **53.6**。Table 12 的对照更刺眼：非推理的 DeepSeek-V3 在 AlpacaEval 是 70.0，而 R1-Zero 只有 24.7；反过来 AIME 上 V3 是 39.2、R1-Zero 是 77.9（[p.56](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。论文把病因归为三处：**可读性差**、**中英语言混杂**（后者源于 V3-Base 以中英为主的多语预训练，[p.13](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)），以及规则奖励 RL 只覆盖可验证推理域，写作与开放域问答能力受限（[p.2](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

## 三、DeepSeek-R1：冷启动与多阶段 SFT/RL 流水线（p.6–9）

Figure 2（[p.6](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)，我以页图形式核对过）把流水线画成四段，对应 Dev1/Dev2/Dev3 三个中间 checkpoint：

1. **冷启动 SFT（V3-Base → R1-Dev1）**：收集「数千条」具备对话式、人类对齐思考过程的数据，先让模型学会可读的长 CoT 书写方式。
2. **推理 RL（Dev1 → R1-Dev2）**：在推理 prompt 上用规则奖励（准确性/格式）叠加**语言一致性奖励**做 RL。
3. **拒绝采样 + SFT（Dev2 → Dev3）**：对采样结果做过滤与精修（Figure 2 中的 Filter / Refine），再把**推理数据与非推理数据混合**进 SFT，使模型同时具备推理、写作与通用能力。
4. **二次 RL（Dev3 → R1）**：在多样化 prompt 上混合规则奖励与偏好奖励（helpfulness/harmlessness），完成最终对齐。

### 奖励系统：规则加两个奖励模型

- **Helpful RM**：用 arena-hard prompt 格式让 V3 生成偏好对，每对查询 4 次并随机交换 A/B 位置以抑制位置偏差；只保留分差 Δ>1 的样本；并控制 chosen/rejected 长度可比以避免长度偏差。共 **66,000** 对，全部为非推理问题。训练 batch 256、lr 6e-6、1 epoch、最大序列 8192；架构与 R1 相同，另加一个预测标量分的 reward head（式(5)）。**关键设计：helpfulness 只评最终 summary**，以减少对推理过程的干扰（[p.6](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)、[p.7](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。
- **Safety RM**：**106,000** 条 prompt 及其模型响应，按安全准则标注 safe/unsafe，用 point-wise 而非 pairwise 损失（式(6)），超参与 helpful RM 相同；**harmlessness 评整段响应（含推理过程）**，以捕捉生成过程中的风险。
- 通用奖励按样本归属二选一，最终形式见式(8)(9)(10)：Reward = Reward_reasoning + Reward_general + Reward_language。

### 两阶段 RL 的差异（p.7–8）

| | 第一阶段 RL（Dev1→Dev2） | 第二阶段 RL（Dev3→R1） |
| --- | --- | --- |
| 温度 | 1 | **0.7**（作者发现高温导致生成不连贯） |
| 步数 | — | 共 1,700 步；通用指令数据与偏好奖励**只在最后 400 步**引入 |
| 奖励 | 规则奖励 + 语言一致性奖励 | 规则奖励 + 奖励模型 + 语言一致性奖励 |
| 其他 | lr 3e-6、KL 0.001、ε=10、16 采样/问题、batch 512、每 400 步换参考模型 | 保留第一阶段大部分参数 |

**语言一致性奖励**是缓解语言混杂的核心手段，定义为目标语言词占比（式(7)），同时加到推理与非推理数据上。作者诚实记录了代价：补充材料 B.6 的消融显示这种对齐会让性能轻微下降，但换来可读性与人类偏好一致性（[p.8](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。把偏好奖励限制在最后 400 步同理——用模型型偏好信号训太多步会引发 reward hacking（B.5）。

### 阶段之间到底谁贡献了什么（Table 3，p.9）

| 基准 | R1-Zero | Dev1 | Dev2 | Dev3 | R1 |
| --- | --- | --- | --- | --- | --- |
| AIME 2024 (Pass@1) | 77.9 | **59.0** | 74.0 | 78.1 | 79.8 |
| MATH-500 (Pass@1) | 95.9 | 94.2 | 95.9 | 95.4 | 97.3 |
| IF-Eval (Prompt Strict) | 46.6 | 71.7 | 72.0 | 78.1 | 83.3 |
| MMLU-Pro (EM) | 68.9 | 74.1 | 83.8 | 83.1 | 84.0 |
| AlpacaEval 2.0 (LC-winrate) | 24.7 | 50.1 | 55.8 | 62.1 | 87.6 |
| ArenaHard (GPT-4-1106) | 53.6 | 77.0 | 73.2 | 75.6 | 92.3 |
| Codeforces (Rating) | 1444 | 1534 | 1687 | 1746 | 2029 |
| Aider-Polyglot (Acc.) | 12.2 | 6.7 | 25.6 | 44.8 | 53.3 |
| CNMO 2024 (Pass@1) | 88.1 | 58.0 | 73.9 | 77.3 | 78.8 |

两个反直觉点：其一，**冷启动让推理显著退步**（AIME 77.9→59.0、CNMO 88.1→58.0、GPQA 75.8→66.1），作者归因于冷启动数据规模有限，但指令遵循同步大幅改善（IF-Eval 46.6→71.7、ArenaHard 53.6→77.0）。其二，第二阶段 RL 把推理拉回并超过 Zero（AIME 74.0 > 59.0），却只让 AlpacaEval 从 50.1 微升到 55.8，说明**纯推理向 RL 对用户偏好类基准影响有限**；直到 Dev3 混入非推理语料与代码工程数据，AlpacaEval 才到 62.1、Aider-Polyglot 到 44.8。最终 R1 的主要增量落在指令遵循与偏好：AlpacaEval 2.0 提升约 **25%**、ArenaHard 约 **17%**（[p.9](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

## 四、蒸馏路线：把长 CoT 迁移到小模型（p.60–62）

动机是能耗与可及性：LLM 训练部署需要大量高性能 GPU 与电力，对欠资源群体构成进入门槛（[p.60](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。做法极其朴素：**用 DeepSeek-R1 生成 80 万条样本，直接 SFT 开源基座（Qwen 与 LLaMA 系列）**，并且**只做 SFT、不加 RL**（数据集构造细节在附录 B.3.3，我未读）。作者说明这是为了先证明蒸馏技术本身有效，把 RL 阶段留给社区探索；同时报告蒸馏自高质量教师输出的模型稳定优于用人类数据直接训练的模型。

Table 15（[p.61](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：

| 模型 | AIME24 pass@1 | AIME24 cons@64 | MATH-500 | GPQA Diamond | LiveCodeBench | Codeforces rating |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-4o-0513 | 9.3 | 13.4 | 74.6 | 49.9 | 32.9 | 759 |
| Claude-3.5-Sonnet-1022 | 16.0 | 26.7 | 78.3 | 65.0 | 38.9 | 717 |
| R1-Distill-Qwen-1.5B | 28.9 | 52.7 | 83.9 | 33.8 | 16.9 | 954 |
| R1-Distill-Qwen-7B | 55.5 | 83.3 | 92.8 | 49.1 | 37.6 | 1189 |
| R1-Distill-Qwen-14B | 69.7 | 80.0 | 93.9 | 59.1 | 53.1 | 1481 |
| R1-Distill-Qwen-32B | 72.6 | 83.3 | 94.3 | 62.1 | 57.2 | 1691 |
| R1-Distill-Llama-8B | 50.4 | 80.0 | 89.1 | 49.0 | 39.6 | 1205 |
| R1-Distill-Llama-70B | 70.0 | 86.7 | 94.5 | 65.2 | 57.5 | 1633 |

读法要点：**1.5B 的学生模型在数学上就已超过 GPT-4o 与 Claude-3.5-Sonnet**（AIME 28.9 对 9.3/16.0；MATH 83.9 对 74.6/78.3），但在 GPQA、LiveCodeBench、Codeforces 这类更依赖广博知识与工程能力的基准上仍落后于闭源基线——说明能力迁移是**不均匀**的，蒸馏主要搬运长 CoT 的解题程序，而非全部知识。性能随学生规模单调上升（Qwen 7B→14B→32B，Llama 8B→70B）。

### 蒸馏 vs 大规模 RL：决定性对照（F.1，p.61–62）

Table 16 直接回答「小模型是否必须靠自己 RL」：

| 模型 | AIME24 pass@1 | cons@64 | MATH-500 | GPQA | LiveCodeBench |
| --- | --- | --- | --- | --- | --- |
| QwQ-32B-Preview | 50.0 | 60.0 | 90.6 | 54.5 | 41.9 |
| Qwen2.5-32B-Zero（>10K 步 RL） | 47.0 | 60.0 | 91.6 | 55.0 | 40.2 |
| R1-Distill-Qwen-32B | **72.6** | **83.3** | **94.3** | **62.1** | **57.2** |

即：32B 基座做上万步大规模 RL 只追平 QwQ-32B-Preview，同尺寸蒸馏版本则在所有基准上显著领先。作者由此得出两条结论：第一，把更强模型蒸馏给弱模型既经济又有效，小模型自己靠大规模 RL 反而消耗巨量算力且可能达不到蒸馏水平；第二，若想突破人类水平的边界，仍需更强基座与更大规模 RL。为排除「见过 o1 推理轨迹」的疑虑，他们在 o1 发布前用 Qwen2-Math-7B 做了约 10,000 步策略梯度更新，得 Qwen2-Math-7B-Zero：AIME 2024 达 22.3%、AIME 2025 达 18.1%，远高于同族 instruct 版的 7.9%/4.6%（Table 17，[p.62](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。

### 蒸馏反过来暴露的前置条件：基座规模（G.1，p.62–63）

作者坦白早期失败：在 **7B 稠密与 16B MoE** 上做同样的纯 RL，AIME 上**始终看不到有意义的提升**——响应变长后模型陷入重复，无法把长 CoT 转化为准确率。换到 32B 稠密、230B MoE、671B MoE 后才观察到显著收益。结论是纯 RL 效果**强依赖模型容量**，复现时应优先使用足够大且有表达力的模型。

## 五、局限、失败尝试与开放问题（p.10–11、p.63）

能力层面（第 6 节，[p.10](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)、[p.11](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：

- **结构化输出与工具使用**弱于现有模型，也不能调用搜索引擎或计算器；作者认为相应 RL 环境不难构造，留待下一版。
- **token 效率**：R1 会按题目难度自适应分配思考 token（极简问题 <100 token），但仍存在「简单题过度思考（overthinking）」。
- **语言混杂**：主要针对中英优化，其他语言查询可能出现用英文推理与作答。
- **提示工程敏感**：few-shot 提示会稳定地降低性能，作者建议 zero-shot 直接描述问题并指定输出格式。
- **软件工程任务**收益有限，原因是评测耗时长导致 RL 效率低；后续拟用拒绝采样或异步评测。

方法论层面——这是全文最该记住的边界：**纯 RL 的成败取决于可靠的奖励信号**。推理域可用规则 RM 保证可靠，但写作等任务无法用规则验证；一旦奖励由模型给出，训练越久越易被捷径利用（reward hacking）。因此对不可验证任务，他们的做法是人工标注 SFT 数据、只做数百步 RL，并把「为复杂任务构造稳健奖励模型」列为开放挑战。

失败尝试（G.2，[p.63](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：**PRM**（过程奖励模型）有三重困难——通用推理中难以明确粒度的「步骤」、中间步骤正确性难判（模型标注不可靠、人工标注不可扩展）、引入模型型 PRM 必然招致 reward hacking 并使流水线复杂化；其价值主要在 top-N 重排与引导搜索，相对大规模 RL 阶段的额外开销收益有限。**MCTS** 受 AlphaGo/AlphaZero 启发被用于扩展测试时算力（把答案拆成小块以系统探索解空间），该段在 p.63 末尾才开始，具体结论需读 p.64，我未覆盖。

还有一个结构性判断（A.2，[p.14](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：作者认为 **SFT 会妨碍模型探索更优推理策略**，因为人类示范常缺失显式反思与验证步骤；于是 R1-Zero 让模型自行探索，再把探索出的轨迹蒸馏给其他模型。这正是「为什么先做 Zero、再做 R1」的论证基础。

## 六、评测与外部有效性（补充材料关键数字，均来自我读到的页）

- **整体取向对比**：Table 12（V3-Base / V3 / R1-Zero / R1）在 [p.56](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)。MMLU 学科细分（Figure 16）显示 STEM 提升最大，但 MMLU 的 STEM 已接近饱和、增益小于 MMLU-Pro；意外的是长 CoT 也改善社科与人文，作者推测是题意理解变好。
- **未见数据泛化**（E.2，[p.57](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：AIME 2025 上 R1 解出率 **75%**（o1-1217 为 80%）；AMC 12 2024 平均分 **143.7/150**，与 AIME 组合的 USAMO index 达 **256.7**（o1 为 261.0，人类平均 123.7），超过 251.5 的资格线。
- **数学分类拆解**（E.3，Figure 17，p.57–58）：在 2024 年 93 场竞赛共 **366** 题上，数论与代数较强（图中 R1 最高柱约 73.4%），几何与组合类仍有明显空间（最低柱约 14.5%），对照 GPT-4o-0513 的约 32.3% 与 4.5%。
- **测试时算力自适应**（E.4，Figure 18，[p.59](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：同一 2024 竞赛题集上以平均 **8,793** 个思考 token 达到 **61.8%** pass@1；简单题 <7,000 token、最难题 >18,000 token。对照 GPT-4o-0513 仅 24.7%、平均 711 token。
- **多数投票能否追平**（p.59–60）：AIME 2024 上 GPT-4o 用 64 样本多数投票只从 9.3% 升到 13.4%，仍远低于 R1 的 79.8% 或 o1 的 79.2%；作者归因于独立采样之间不互相累积、无法回溯自纠，token 效率极低。反过来给 R1 本身加多数投票可从 **79.8% 升到 86.7%**，Pass@64 达 **90.0%**，说明单条长链仍会走错，传统测试时扩展可与之互补（[p.60](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）。
- **各阶段在不同难度上的增益**（E.5，Table 14，[p.60](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：LiveCodeBench Hard 从 R1-Zero 17.09 提升到 R1 34.44，Medium 58.78→83.45，Easy 98.07→100.00；几乎全部增益来自中难题。

## 范围与限制

- **已读**：PDF 共 86 页。我实际读取了第 **1–16、56–63、66–70、74–77、80–84** 页文本。其中第 1、3、4、5、6、7、9 页同时返回页面图像（auto 模式），第 2、8 页仅文本；第 12–16、56–63、66–70、74–77、80–84 页为 text 模式、无图像。所有批次对应的 PDF contentHash 一致（sha256:b191b0a3…52018f4），期间文件未变化。
- **超出你给的页码范围**：你要求先读 1–5 页，并允许「如需补充训练曲线图或推理基准对比表」再读 6–8 页。实际训练曲线（Figure 1）在第 4 页、流水线图（Figure 2）在第 6 页，但**主结果对比表 Table 3 在第 9 页**、**蒸馏节 F 在第 60–62 页**。为覆盖你指定的「推理基准对比表」与「模型蒸馏路线」两个重点，我额外读取了 9–16、56–63、66–70、74–77、80–84 页；这是我主动扩读，一并说明。
- **未覆盖**：第 17–55 页（附录 B：RL 基础设施、数据构造含 80 万蒸馏集 B.3.3、训练成本 B.4.4、reward hacking 案例 B.5、消融 B.6；附录 C：含 Figure 9 的行为分析；附录 D 前半）、第 64–65 页（MCTS 结论与工具/推理环境讨论）、第 71–73 与 78–79 页（其余评测说明与提示模板）、第 85–86 页（参考文献尾部）。因此**蒸馏数据的具体构造、RL 系统实现与成本数字、PRM/MCTS 的最终结论、安全评测细则（D.3）我都没有一手证据**；正文涉及这些只写「论文提到但未展开」。
- 第 5 节（伦理与安全）只读到正文概要（[p.10](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json)）：作者自评整体安全水平为「中等，与 GPT-4o(2024-05-13) 相当」，配合风险控制可达更高标准；具体数据在 D.3，未读。
- 版本风险：本地 PDF 是 v2（2026-01-04 版本戳），Zotero 记录日期是 2025-01-22（v1 首版日期）。v1 中蒸馏位于正文第 4.3 节，v2 已移到补充材料 F，**章节编号与页码不能跨版本互相引用**。

## 覆盖范围

| 重要主题单元 | 落在本文 | 证据页 |
| --- | --- | --- |
| 论文主张与两条主线 | 开头段 | p.1–2 |
| GRPO 目标、优势、KL；与 PPO 的三点差异与 λ 敏感性 | 第一节 | p.3, p.14–16 |
| R1-Zero 完整超参配方与 think/answer 模板 | 第二节表格 | p.3 |
| 规则奖励设计、拒绝神经 RM 的理由 | 第二节 | p.3–4 |
| AIME 15.6%→77.9%、cons@16 86.7%、长度增长、8.2k 步跃升 | 第二节 | p.4–5 |
| aha moment（Table 2 片段） | 第二节 | p.5 |
| Zero「会做题但不好用」，与 V3 的取向对照 | 第二节、第六节 | p.9, p.56 |
| 四段式流水线与 Dev1/2/3 定位 | 第三节 | p.6（含页图） |
| helpful/safety RM 数据规模、损失形式、评 summary 与评全响应之分 | 第三节 | p.6–7 |
| 语言一致性奖励、两阶段 RL 超参、400 步偏好奖励窗口 | 第三节 | p.7–8 |
| 阶段间性能迁移（含冷启动导致推理退步） | 第三节 Table 3 | p.9 |
| 蒸馏：80 万样本、只 SFT、学生模型性能表 | 第四节 | p.60–61 |
| 蒸馏 vs 大规模 RL 的两条结论、Qwen2-Math-7B-Zero 佐证 | 第四节 | p.61–62 |
| 基座规模是纯 RL 的前置条件（7B/16B 失败 → 32B+ 成功） | 第四节末 | p.62–63 |
| 五类能力局限、prompt 敏感、reward hacking 作为核心开放问题 | 第五节 | p.10–11 |
| PRM 三重困难、MCTS 尝试、SFT 会抑制探索 | 第五节 | p.63, p.14 |
| AIME 2025/AMC12 泛化、数学分类、自适应 token、投票对照、难度分层增益 | 第六节 | p.56–60 |
| 未覆盖章节（B/C/D 细节、D.3 安全、蒸馏数据构造、MCTS 结论） | 「范围与限制」 | — |

刻意省略：第 7 节作者名单与贡献分工只保留与机制相关的信息（GRPO 提出者、大 clip 策略、R1-distill 系列负责人，p.11–12），逐条罗列对知识页无增益；参考文献页（80–84）仅用于确认附录顺序，不作论证来源；附录 I/J 的评测提示模板（66–70、74–77）只记录基准名与判分方式，未逐题抄录。

## 来源

- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning（父条目归档元数据）](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/LEBQVZY8/item.json) — Zotero itemKey `LEBQVZY8`，library 1，preprint，日期 2025-01-22，arXiv:2501.12948；read_scope: metadata
- [deepseek-r1.pdf（PDF 附件归档元数据）](../archive/sources/library-1/000000000001-a1db89cf-2992-460c-9bfe-739f78da11d7/PGUHDGMP/item.json) — attachmentKey `PGUHDGMP`，parentItemKey `LEBQVZY8`，library 1，共 86 页；read_scope: metadata, text, pages；text_pages 1–16、56–63、66–70、74–77、80–84，image_pages 1、3、4、5、6、7、9
