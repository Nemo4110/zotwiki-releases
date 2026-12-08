---
{
  "title": "PD-L1 阻断后外周血新抗原特异性 CD8 T 细胞应答预测转移性尿路上皮癌结局（Holm & Funt 2022）",
  "status": "draft",
  "sources": [
    "archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json"
  ],
  "sources_meta": [
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json",
      "libraryID": 1,
      "attachmentKey": "NEOAGPDF",
      "parentItemKey": "NEOAG2022",
      "read_scope": ["metadata", "text", "pages"],
      "text_pages": [1, 2, 3, 4, 5, 6, 7, 8, 9],
      "image_pages": [6, 7]
    }
  ]
}
---

# PD-L1 阻断后外周血新抗原特异性 CD8 T 细胞应答预测转移性尿路上皮癌结局（Holm & Funt 2022）

本篇把「突变负荷 → 新抗原 → **外周血 T 细胞是否真的识别** → 结局」链条的第三段接上：24 例 atezolizumab 治疗的转移性尿路上皮癌（mUC）患者，用**患者个体化 neopeptide 文库 + DNA barcode 标记 pMHC multimer** 做纵向筛选，结论是**预处理到 3 周之间新抗原反应性 CD8 T 细胞（NART）群体的"广度扩增"**（而非新抗原总量、也非这些群体的频率总和）与疾病控制相关，且控制者的 NART 呈 Ki67⁺PD-1⁺CD39⁺ 效应态 [PDF p1, p2–3](../archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json)。

> [!summary] 核心主张（均来自 PDF p1–9 文本 + p6/p7 页面图像核对）
> - **广度而非频率**：ΔNART（预处理→3 周）DC vs PD **p = 0.012**，CR vs PD **p = 0.022**；但 3 周时点绝对 NART 数仅 p = 0.067，而 SEF（估计频率）及其变化 **全部无关联**。
> - **静态负荷在这 24 例里两次落空**：TMB p = 0.21、预测新抗原条数 p = 0.12，都不预测 RECIST 结局（Fig 1c/1d）。
> - **表型是功能性证据**：控制者的 NART 富集 Ki67⁺/PD-1⁺/部分 CD39⁺，CD57⁺ 更偏 PD；**三阳性 Ki67⁺PD-1⁺CD39⁺ 细胞在 PD 组完全缺失**（Fig 4g）。
> - **预处理肿瘤的 mRNA 程序决定了"能否扩增"**：高 NART 组预处理肿瘤高表达 CD3D/PPARG/TNFSF15，低 NART 组高表达 FN1/ITGA5/COL3A1/CXCL5。
> - 对本知识库的方法论意义：这是三篇里唯一测量**治疗后功能性识别**的研究，而 [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) 与 [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md) 都只有基线静态特征。

## 队列与技术链（Fig 1a、Fig 2a）

- 人群与治疗：24 例 mUC，单药抗 PD-L1（atezolizumab）[p2](../archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json)。Best RECIST 1.1：**PD 13、SD 4、PR 2、CR 5**（Table 1），即"疾病控制（SD+PR+CR）"共 11 例。长期随访可得，6 例长期应答者样本延伸至 >231 周。
- 新抗原预测：WES + RNAseq → **MuPeXI**；筛选条件为 **EL%Rank < 0.5 且表达 > 0.1 TPM**，由此得到每人 **14–587** 条候选新肽；为覆盖低突变负荷患者，再按 EL%Rank 最优顺序补足到**每人至少 200 条**，最终文库为 **200–587** 条（Fig 1b）。24 例共代表 56 个 HLA-ABC 单倍型，其中 31 个可用于 multimer 制备，**人均覆盖约 4 个 HLA**；合计 **6,237** 条 HLA-feasible 新肽进入筛查。
- 检测原理：DNA barcode 标记的 pMHC multimer 池 → 染 PBMC → 分选 multimer⁺CD8⁺ → barcode 扩增测序 → 按 barcode 富集度判定特异性（Fig 2a、2b）。
- 应答判定口径：正文为 **Log2FC > 2 且 FDR < 0.1**；而 Fig 2b 图注写的是 **Log2FC > 2、count fraction > 0.1%、p < 0.001**（两处口径不完全一致，见下方 `> [!warning]`）。
- 技术验证：对 3 周/9 周检出的 65 个 NART 应答用常规 neo-pMHC tetramer 复核，**50 个确证、9 个边界可检**（作者解释为低亲和力 NART，得益于 barcode multimer 更高灵敏度，Fig 2c）。

## 第一次落空：新抗原"供给量"不预测结局

| 指标 | PD（n = 13） | SD/PR/CR（n = 11） | p |
| --- | --- | --- | --- |
| TMB（非同义突变数，Fig 1c） | 见图 1b 菱形标记 | — | **p = 0.21（NS）** |
| 预测新肽数（EL%Rank < 0.5，Fig 1d） | 中位 123（16–700） | 中位 292（26–898） | **p = 0.12（NS）** |

这是本篇对跨文献争论最直接的一次投喂：同一类"基线突变/新抗原负荷"指标，在 [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) 的 466 例转移性队列里是最强单特征（TMB AUC 0.678、Gini 0.217），在这里 24 例中不成立。作者本人的解释是"**除 TMB 之外，还有其他参数影响 ICB 启动后驱动此类 T 细胞应答的能力**"，并用 Fig 2d（NART 数 vs 预测新肽数，无明显关联）把"供给 ≠ 识别"写成一条独立结论。

## 主发现：3 周的 NART 广度扩增挑出疾病控制者

| 读数（Fig 3） | 比较 | 结果 |
| --- | --- | --- |
| 3 周时 NART 绝对数（3a–c） | DC vs PD | p = 0.067（**未达显著**）；CR vs PD 亦仅 * 级 |
| **ΔNART（预处理→3 周，3d–e）** | DC vs PD | **p = 0.012** |
| 同上 | CR vs PD | **p = 0.022** |
| SEF 绝对水平（3f–g） | DC vs PD、各 RECIST 亚组 | 全 NS |
| **ΔSEF（3h–i）** | DC vs PD、各亚组 | 全 NS |

- 动力学形态（Fig 3a 图像核对）：多数控制者的 NART 数在 3 周**先扩增、随后收缩**；PD 组则普遍**低位平坦**，且"PD 患者 20 周后无样本可用"，因此**后续时点之间的组间差异不可解释**（原文亦写明 "No samples after 20 weeks available for pts with PD"）。
- 频率量级：样本层面 SEF 总和 0.01%–3.9%（n = 62，均值 0.55%）；单个应答 0.01%–约 2.83%（n = 221），**>98% 的应答频率低于 1%**（均值 0.15%、中位 0.048%）。作者据此排除"单个超大克隆撑起结论"的可能。
- 稳健性：仅取 EL%Rank < 0.5 且表达 > 2 TPM、或将所有文库统一压到 200 条的敏感性分析，趋势一致（Supplementary Fig 4b–d，不在本 PDF 内）。
- **阴性边界**：按 **DCB（PFS > 6 个月）** 分组，NART 数无差异（Supplementary Fig 4e）；ΔNART 高（> 中位 0）组 PFS/OS 仅呈**非显著趋势**（Supplementary Fig 4f–h）。也就是说，本篇最强信号绑定的是**RECIST 疾病控制**，而不是 PFS/OS。
- 旁证：早期 bulk TCR clonality 出现与 NART 同步的尖峰，但 clonality/diversity 本身不能区分应答者（原文 "data not shown"）；另引既往分析指出 DCB 患者肿瘤克隆更多在 3 周血液中扩增。

## 表型：控制者的 NART 是"激活态"而非"终末分化"

样本：预处理、3 周、231+ 周共 n = 34 例次；UMAP 与流式 panel 见 Fig 4a–c、4j–p（p7 图像核对）。

| 参数 | 全体（基线→3 周） | 仅疾病控制组 | 仅 PD 组 |
| --- | --- | --- | --- |
| Ki67⁺ bulk CD8 | p = 0.00034 | **p = 0.00088** | 未达显著 |
| Ki67⁺ NART | p = 0.0054 | **p = 0.011** | — |
| Ki67⁺ VART | p = 0.001 | **p = 0.0091** | 仅边际、非显著升高 |
| PD-1⁺ bulk CD8 | p = 0.041 | 基线即偏高（**p = 0.0089**） | 由"基线为零"驱动的 p = 0.03 |
| PD-1⁺ NART | p = 0.043 | 基线 p = 0.02；3 周 **p = 0.028** | — |
| **三阳性 Ki67⁺PD-1⁺CD39⁺** | — | 存在 | **完全缺失（Fig 4g）** |

- **CD39 是把"肿瘤反应性"从"旁观者"里分出来的关键参数**：NART vs VART 的 CD39⁺ 比例预处理 **p = 0.007**、治疗后 **p = 0.018**；而在 DC 组内部，NART 的 CD39⁺ 预处理 **p = 0.013**、治疗后 **p = 0.041**。作者据此把 CD39 读作"近期抗原暴露"的证据（并援引 TIL 侧 CD39 区分肿瘤特异性与旁观者的既往结论）。
- 分化表型：3 周时最多约 **60% 的 NART 为 Ki67⁺CD45RA⁻**，且以 **CD27⁺ 为主、CD57⁺ 为辅** → 激活态而非终末分化；终末分化三阳（CD57⁺CD45RA⁺GzmB⁺）比例在组间与时相间均无差异（Supplementary Fig 6e/f，未在本 PDF 内）。可检出 NART 以 T_EM 为主，仅少量来自 naive 库。
- 反例价值：PD 患者 #7577 的 Ki67⁺ 比例高于其余 PD 患者，但 CD39⁺ NART 极少 → **"在增殖却未识别抗原"**，这是把"增殖"与"抗原驱动增殖"区分开的单例观察（n = 1，非统计结论）。
- 长期相：231+ 周（n = 6）多数长期应答者先出现 Ki67⁺/PD-1⁺/CD39⁺ 的初期爆发，随后**回落至预处理水平**（Fig 4q）——支持"早期窗口"而非"持续高反应"是判读重点。

## 哪些新肽真的被识别：EL%Rank 权重最大（Fig 5）

| 特征 | 识别 vs 未识别 | p |
| --- | --- | --- |
| EL%Rank | 识别者更低 | **p = 0.0016** |
| BA%Rank（结合亲和力百分位） | 识别者更低 | **p < 0.0001** |
| 新肽来源基因表达水平 | 无差异 | p = 0.73 |
| 组合条件（EL%Rank < 0.5 **且** 表达 > 2 TPM） | 富集 | **p < 0.001** |
| improved vs conserved HLA binder | 无差异 | p = 0.19 |
| 突变类型（missense / frameshift / inframe indel） | 无差异 | p = NS |
| 克隆性（clonal vs non-clonal） | 无差异 | p = 0.4 |
| 是否癌症驱动基因 | 无差异 | p = 0.066 |

- 规模：6,237 条筛查新肽中 **148 条**引出 T 细胞应答；文库中 **5,756/6,237（92%）**来自克隆突变，148 个应答里 **143 个来自克隆突变**，仅 2 个来自经典驱动基因（GPC3、MAML2），其余散布在约 120 个非经典基因。
- **解释力边界**：克隆性 p = 0.4 很可能被"92% 都是克隆突变"这一文库构成压住（作者自己注明）；同理"突变类型无差异"也不能读成"突变类别不重要"——原文同时指出**大量非错义来源的新肽也能引出应答**（并援引 RCC 的相似观察）。

## 预处理 TME 基因程序决定"能否扩增"（Fig 6）

- 分组：按 3 周 NART 数是否 ≥ 中位数 3 分为 high/low 两组，对预处理 RNA-seq 做差异表达 + MCP-counter。
- 高 NART 组预处理肿瘤高表达 **CD3D、PPARG、TNFSF15**（T 细胞活化/分化相关）→ 作者读作"预处理 TME 具 T 细胞刺激性"，且患者按这些差异基因出现**强聚类**。
- 低 NART 组（与 PD 患者重叠）高表达 **FN1、ITGA5、COL3A1**（与差的生存相关）以及 **CXCL5**（血管生成）；GO 富集在高 NART 组指向 **TCR 复合体与抗原呈递** 相关基因集。
- 与另两文的接口：这正是 [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md) 用"表达亚型"描述的东西（S2/S3 的 IFN-α/γ + APM 程序、S5 的 CAF/间质程序），但本篇**没有做亚型归属**；MCP-counter 的免疫细胞亚群结果在本 PDF 内于 p9 处被截断，故本篇不能直接换算成 S1–S5（见 Lint 缺口）。

## 与 Boll 2025、Robertson 2023 的三方对照

| 维度 | [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md)（466 例转移性，RECIST） | [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md)（82 例新辅助，pCR/RFS） | **Holm 2022**（24 例转移性，RECIST） |
| --- | --- | --- | --- |
| 时相 | 仅基线 | 仅基线 | **基线 + 治疗中（3 周为主）+ 长期（231+ 周）** |
| 测量层 | DNA（突变/CNA）+ RNA（程序） | RNA（表达亚型）+ DSP 空间蛋白 | **功能性细胞层（pMHC multimer 识别的 NART）+ 流式表型 + 预处理 RNA** |
| TMB | 最强单特征（AUC 0.678；亚克隆 > 克隆，OR 1.55 vs 1.24） | 与亚型 p = 0.49、与 pCR p = 0.10 | **p = 0.21（NS）** |
| 新抗原条数/负荷 | 正向特征（错义来源新抗原 22.5 vs 12） | 未建模 | **p = 0.12（NS）；且 NART 数与文库大小无关（Fig 2d）** |
| 克隆性偏好 | **亚克隆 > 克隆** | 未涉及 | **无偏好（p = 0.4，受 92% 克隆文库限制）** |
| 免疫激活程序 | IFN-γ/M1/APOBEC 为"超越 TMB"的增量 | S2/S3 的 IFN-α/γ + APM 定义性程序 → pCR 47%/63% | 预处理 CD3D/PPARG/TNFSF15 高 → 3 周 NART 更多（无亚型标注） |
| 抑制/基质程序 | TGF-β、Stroma-EMT、CCND1 负向；CD8 高 + TGF-β 高更差 | S5 CAF 排斥、S1 KDM5B/FGFR3 抵抗 | 低 NART 组 FN1/ITGA5/COL3A1/CXCL5 高（基质/血管生成型） |
| 动态/表型证据 | 无 | 无（仅术后图谱） | **ΔNART 广度 p = 0.012；Ki67⁺PD-1⁺CD39⁺ 三阳在 PD 缺失** |
| 结局关联强度 | AUC 0.761（外部 0.764） | pCR p = 0.016；RFS log-rank p = 0.026 | ΔNART p = 0.012 / 0.022（**未校正**，n = 24） |

三处可确证的跨文结论：
1. **"负荷"与"识别"是两件事**：Boll 的新抗原计数是供给侧代理量，Holm 的 NART 是识别侧读出；同一批 mUC 患者中后者与结局相关、前者不相关（Fig 1d + Fig 3d）。
2. **"浸润"必须进一步拆成"可被激活"**：Robertson 的 S2/S3 与 Holm 的高 NART 组在基因层同向（IFN/抗原呈递/T 细胞活化基因高），但两文用不同口径的语言描述同一现象。
3. **时相是第三根轴**：两篇基线研究与本篇的组合意味着一个三层预测结构——基线定"上限"（Boll 的 AUC、Robertson 的亚型），治疗早期定"是否被点燃"（Holm 的 ΔNART），单看任一层都不足。

> [!warning] 版本与口径边界
> - 本页仅读 **PDF p1–9**（text）并渲染核对 **p6、p7**（images）；**p10–17（Discussion 后半、Methods 细节、参考文献、致谢、利益声明）未读**，因此本文所有"未提及/未建模"的表述都限于 p1–9 范围。Supplementary Figures 1–6、Supplementary Table 1、Source Data 均不在该 PDF 内，未读。
> - **附件页数核正**：`NEOAGPDF` 实际 **17 页**（`totalPages: 17`，与 item.md 的 "17 pages" 一致）；此前 [index.md](index.md) / [概念页](concept-urothelial-ici-biomarkers.md) 记录的"19 页"为早期笔误，已在本次维护中修正。
> - **原文内部口径不一致（2 处）**：(a) 应答判定在正文为 "Log2FC > 2 且 FDR < 0.1"，而 Fig 2b 图注为 "Log2FC > 2、count fraction > 0.1%、p < 0.001"；(b) 正文称 "PBMC samples, collected just prior to administration of atezolizumab, were screened … (n = 85 samples, median = 3 samples per patient)"，但 85 个样本显然横跨全部时相（Table 1 中预处理列合计仅 24 例次），句子本身表述含混。两处均不影响主结论，但引用时不要据其推断精确的样本计数口径。
> - **统计强度**：全文 p 值为 Mann–Whitney / Kruskal–Wallis Dunn's，**未见多重比较校正声明**；各 RECIST 亚组样本量为 SD 4、PR 2、CR 5、PD 11–13，Fig 3e/3i 的"CR vs PD"是在 n = 5 对 n = 11 上得到的 *，只能作为假设生成。
> - **队列嵌套性（推断，需核）**：摘要写明队列来自 **NCT02108652**（atezolizumab mUC 试验）；据试验注册号推断，这与 [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) 六队列中 cohort 的来源试验高度可能同源，即本篇 24 例可能是该队列的**嵌套生物标志物子研究**，因而不构成对 Boll 模型的独立外部验证。原文 p2 引用的 ref 19 未读，**此点未确认**。
> - 文中出现的链接指向本 wiki 的两篇知识页与两个附件元数据文件；跨文数值均标注为"引自对方页面所依据的原文读数"，本页不重复核验其 PDF。

## 覆盖度

| 页面应承载的单元 | 去向 |
| --- | --- |
| 队列构成、治疗、随访跨度、RECIST 分组 | 「队列与技术链」+ Table 1 概述 |
| 新抗原预测流程、EL%Rank/表达阈值、文库规模与 HLA 覆盖 | 「队列与技术链」 |
| multimer + DNA barcode 方法与应答判定口径（含图注不一致） | 「队列与技术链」+ `> [!warning]` |
| TMB/新抗原数不预测结局（含中位数与 p） | 「第一次落空」表 |
| ΔNART 主结果、SEF/ΔSEF 阴性结果、DCB 与 PFS/OS 边界 | 「主发现」表 + 阴性边界条 |
| NART 表型（Ki67/PD-1/CD39/CD57/CD27/CD45RA、三阳缺失、231+ 周回落） | 「表型」表 + 反例（#7577） |
| 新肽特征与可识别性的 8 个检验 | 「哪些新肽真的被识别」表 |
| 预处理 TME 基因程序与 GO 富集 | 「预处理 TME」节（并标注 MCP-counter 结果被页界截断） |
| 与 Boll/Robertson 的逐维对照及三处可确证结论 | 「三方对照」表 + 三条结论 |
| 未读边界、原文内部不一致、p 值未校正、队列同源性推断 | `> [!warning]` |
| 未纳入本页的内容 | Discussion 与 Methods 细节（p10–17 未读）；补充图 1–6、补充表 1、Source Data；本研究未做表达亚型归属，故不写入 S1–S5 映射结论 |

## 来源

- [NEOAG2022 条目元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json) — libraryID 1 / itemKey NEOAG2022，Nature Communications 2022;13:1935，DOI 10.1038/s41467-022-29342-0；read scope: metadata
- [neoantigen-cd8-muc-2022.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json) — libraryID 1 / attachmentKey NEOAGPDF / parentItemKey NEOAG2022，totalPages 17；read scope: metadata
- PDF 级证据：`zotwiki_read_attachment(libraryID=1, attachmentKey=NEOAGPDF)`，PDF contentHash `sha256:74f313ccceb251d08570285717cc1f419f682726421b22da250bb0e858782134`；**text_pages 1–9**（逐页文本），**image_pages 6、7**（核对 Fig 3 动态图与 Fig 4 表型面板）。p10–17 未读。
- [膀胱癌 ICI 应答预测：六队列整合 meta 分析（Boll 2025）](bladder-cancer-immunotherapy-meta-2025.md) — 本 wiki 知识页；本上下文重读，用于跨文对照
- [新辅助 MIBC 的表达亚型定义 ICI 病理应答（PURE01，Robertson 2023）](mibc-neoadjuvant-ici-subtypes-2023.md) — 本 wiki 知识页；本上下文重读，用于跨文对照
