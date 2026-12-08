---
{
  "title": "新辅助 MIBC 的表达亚型定义 ICI 病理应答（PURE01，Robertson 2023, Nature Communications）",
  "status": "draft",
  "sources": [
    "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.md",
    "archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json"
  ],
  "sources_meta": [
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json",
      "libraryID": 1,
      "itemKey": "MIBC2023",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.md",
      "libraryID": 1,
      "itemKey": "MIBC2023",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json",
      "libraryID": 1,
      "attachmentKey": "MIBCPDF2",
      "parentItemKey": "MIBC2023",
      "read_scope": ["metadata", "text", "pages"],
      "text_pages": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12],
      "image_pages": [3, 4, 6, 12]
    }
  ]
}
---

# 新辅助 MIBC 的表达亚型定义 ICI 病理应答（PURE01，Robertson 2023）

Robertson、Meghani、Cooley、Meeks 等（Nature Communications 2023;14:2126，DOI 10.1038/s41467-023-37568-9）对 PURE01 试验（NCT02736266，新辅助 pembrolizumab 3 周期后根治性膀胱切除）的肌层浸润性膀胱癌（MIBC）标本做了转录组 + 遗传学 + 数字空间蛋白（GeoMx DSP）的整合分型，提出 5 个与病理应答绑定的表达亚型，并在 **ABACUS**（新辅助 atezolizumab，n = 84）与 **IMvigor010**（辅助 atezolizumab，n = 670）两个独立队列中验证，同时以 KDM5B/FGFR3 机制解释最差应答亚型 S1 的免疫抑制来源。本页以 PDF 第 1–12 页（正文、讨论与 Methods 开头）为证据基础；第 13–19 页（Methods 后续统计/软件细节、参考文献、致谢与利益声明）未读。

> PDF 页码引用（`p.X`）均指向 [MIBCPDF2 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json)；正文引用指向 [MIBC2023 条目](../archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json)。

> [!summary] 核心结论
> - **场景与规模**：PURE01 共 143 例接受新辅助 pembrolizumab，114 例构成总体研究队列；本文分析 **82 例生物标志物可评估的预处理肿瘤**，并新增 **31 例术后肿瘤（其中 27 对为同一解剖部位的前后配对）**（p.2）。无进展的 68 例中位随访 22 个月，14 例复发（中位 11 个月）（p.2）。
> - **五个表达亚型**（无监督 consensus clustering，1005 个差异基因）：S1 Luminal-Excluded/LumE（26 例，32%）、S2 Lum-Responsive/LumR（15，18%）、S3 Basal/Squamous-ImmunoBasal/ImmBas（19，23%）、S4 Myc-Unstable/MycU（8，10%）、S5 Stroma-rich/StroR（14，17%）（Fig 7，p.12 目视核对）。
> - **病理应答梯度**：整体 pCR（ypT0N0）37%、PR 23%、NR 40%（Fig 1b 目视核对，p.3）；**S3 63% CR、S2 47% CR** vs **S1 15% CR、S4 25% CR**（p.2）。亚型与病理应答相关（Fig 1b 标注 p = 0.016）。
> - **应答与复发一致**：S1、S2、S3、S4 的病理应答与根治术后无复发生存（RFS）相关（log-rank **p = 0.026**，24 个月截尾）；2 年复发率 **S1 26%、S4 38%** vs **S2 7%、S3 5%**，S5 仅 7%（Fig 1c/Fig 7，p.3、p.12 目视核对）。S5 是例外：病理应答 50% 但极少复发，作者称其为"临床应答不一致"。
> - **免疫类别是主轴**：免疫浸润（S2/S3，高 ESTIMATE ImmuneScore、高 T/CTL/B/mDC）应答最好；免疫沙漠（S1/S4，最低 ImmuneScore、最少免疫细胞）最差；S5 为**免疫排斥**（免疫细胞多但被致密间质/CAF 阻隔在瘤外）（p.4、p.6）。
> - **两条不同的抵抗机制**：S1 = FGFR3 通路激活 + **KDM5B regulon 抑制免疫基因网络**（KDM5B regulon 在 18/26 = 69% 的 S1 中最高，p.10–11）；S4 = MYC 靶基因/细胞周期/DDR 上调，CMap 提示 CDK 抑制剂（p.2、p.4）；S5 = CAF/间质排斥。
> - **外部验证**：ABACUS（atezolizumab，n = 84）用 GLMnet 单样本分类器预测亚型，S1 的 CR 仅 18%（低于全队列 24%），且 S2/S3 的 OR 反而下降；IMvigor010 辅助 atezolizumab 臂中"可应答亚型（S2+S3+S5）"优于"不可应答（S1+S4）"（**p = 0.046**，未校正多重比较），观察臂无差异（p.4、p.6）。
> - **跨文献定位（与 [Boll 2025 六队列 meta](bladder-cancer-immunotherapy-meta-2025.md)）**：两文都认为"免疫浸润"不能单独作为应答代理，但**结论方向相反**——Boll 的免疫浸润 TCGA 亚型（Ba/Sq、LumInf）应答率并不高于总体（31% vs 33%），只有 neuronal 显著（62.5%）；本文的免疫浸润亚型 S2/S3 反而显著更高（47%/63% CR）。差异来自终点口径（RECIST vs 病理 pCR）、疾病分期（转移 vs 局限肌层浸润）、亚型体系（TCGA 谱系标签 vs 表达程序标签）与治疗背景（详见下方跨文献对比与 `> [!warning]`）。

## 证据与推演

### 1. 试验架构与可分析样本漏斗

PURE01 是当时最大的新辅助 ICI MIBC 试验（143 例、3 周期 pembrolizumab、pCR 36%）；ABACUS 是唯一另一个单药新辅助 ICI 试验（atezolizumab，pCR 31%，且**应答与 TMB 或 PD-L1 无关**）（p.1–2）。本文的分析单位因此不是"队列"而是"肿瘤样本"：

| 层级 | 数量 | 说明 |
| --- | --- | --- |
| PURE01 治疗例数 | 143 | 新辅助 pembrolizumab ×3 → 根治性膀胱切除 |
| 总体研究队列 | 114 | 本文以其 82 例为生物标志物可评估子集（作者称"representative"）（p.2） |
| 预处理肿瘤（bulk RNA-Seq） | 82 | 分型与 GSEA 主分析；CR n = 30、NR n = 33 用于整体基因集比较（p.2） |
| 术后肿瘤 | 31 | 其中 27 对为同部位前/后配对（p.2、p.6） |
| 前后合并再聚类 | 113（82+31） | 产生术后亚型 S6/S7（p.6–7） |
| DSP 空间蛋白 | 9 个 ROI 样本（5 CR / 3 NR + 额外 1 CR） | 71 蛋白 panel，仅 S1/S2/S4 三对 CR–NR 加 S5、S3 各 1 CR（Fig 4b，p.6、p.8） |

> [!note] 应答定义与"被丢掉的中间态"
> CR = pT0N0（ypT0N0），PR = ≤pT1N0（含 CIS），NR = ≥pT2 或 N+（p.2）。这套定义把"化疗式深度应答"作为金标准，因此与 RECIST 的 CR+PR 并不等价（见跨文献对比）。与 Boll 2025 相同的是两者都丢弃了"中间类别"（Boll 丢弃 SD/NE，本文把 ≥pT2 与微小残留合并进 NR）。

### 2. 五个表达亚型：从免疫类别到病理应答

Fig 1b（p.3）的堆叠柱与 Fig 7（p.12）的汇总行给出完整亚型画像。以下百分比均为原文/图中数值，样本计数按 Fig 7：

| 亚型（PURE01 命名） | 免疫类别 | n（占 82） | CR | PR | NR | 2 年复发 | 定义性分子特征 | 对应既有分型（多数归属） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **S1** Luminal-Excluded (LumE) | 免疫沙漠 | 26（32%） | 15% | 19% | 65% | 26%（正文作 27%） | FGFR3 通路激活、免疫检查点/APM 抑制；FGFR3 突变 35%、KRAS 23%、PPARG 扩增 23%、CCND1 扩增 31% | TCGA luminal 或 LumP（24/26）、MDA luminal（20/26）、Lund Uro（23/26） |
| **S2** Lum-Responsive (LumR) | 免疫浸润 | 15（18%） | 47% | 未单列（见 Fig 1b） | 未单列 | 7% | IFN-α 高、炎症通路上调；ATR 突变 33%、TP53 73%；PD-L1(+) 比例高 | TCGA LumP、MDA luminal、Lund GU 或 Uro |
| **S3** Basal/Squamous-ImmunoBasal (ImmBas) | 免疫浸润 | 19（23%） | 63% | 未单列（见 Fig 1b） | 未单列 | 5% | IFN-α/IFN-γ + APM 上调、EMT 高；ATR 16%、TP53 68% | cMIBC 与 MDA 的 basal（Ba/Sq） |
| **S4** Myc-Unstable (MycU) | 免疫沙漠 | 8（10%） | 25% | 25% | 50% | 38% | MYC 靶基因、细胞周期、DDR/Fanconi 上调；EMT 低；CMap 首推 CDK 抑制剂 | TCGA luminal 或 **neuronal**；Lund SC/NE-like、GU、Uro |
| **S5** Stroma-rich (StroR) | 免疫排斥 | 14（17%） | 总体病理应答 50%（CR+PR） | — | — | 7% | MYC 低、EMT 高；CAF 标志物最高；CMap（用于 S3）提示 TGF-β 受体抑制剂 | Lund Mes-like、TCGA LumInf、MDA p53-like、cMIBC Stroma-rich |
| **合计** | — | **82** | **37%** | **23%** | **40%** | — | — | 作者明确称"没有任何既有分型可直接对应"（p.2） |

关键读法：**应答差异沿着"肿瘤内是否有免疫细胞"分布，而不是沿"luminal vs basal"谱系分布**。最差的 S1 与 S4 都是免疫沙漠，却分属 luminal 与 MYC/NE 两类谱系；最好的 S2 与 S3 一个偏 luminal papillary、一个偏 basal。作者还声明本亚型体系与病理应答的关联强于 Lund/TCGA/cMIBC/MDA 任一既有分型（Supplementary Data 3，未读，仅正文陈述）。

```mermaid
flowchart LR
    A["预处理 MIBC<br/>n = 82"] --> B["免疫类别"]
    B --> C["免疫沙漠<br/>S1 (26) · S4 (8)"]
    B --> D["免疫浸润<br/>S2 (15) · S3 (19)"]
    B --> E["免疫排斥<br/>S5 (14)"]
    C --> F["pCR 15% / 25%<br/>2 年复发 26% / 38%"]
    D --> G["pCR 47% / 63%<br/>2 年复发 7% / 5%"]
    E --> H["OR 50%<br/>复发 7%"]
    C --> I["抵抗机制：<br/>S1 FGFR3+KDM5B<br/>S4 MYC+DDR"]
```

### 3. 与既有分型体系的映射：为什么"同一标签"不能跨文比较

Fig 1e（p.3 图，p.4 图注）并列展示四个分类器（Lund、TCGA、consensusMIBC、MDA）对同一批 82 个样本的判定，配对检验用 Fisher 精确检验 + Bonferroni（×4）：

- S1 → luminal/LumP（TCGA 24/26）、luminal（MDA 20/26）、Urothelial-like（Lund 23/26）。**即"最差应答"落在 luminal 谱系**——这与"basal 才对 ICI 有反应"的常见直觉冲突。
- S4 → SC/NE-like、GU 或 Uro（Lund），luminal 或 **neuronal**（TCGA）。
- S5 → Mes-like（Lund）、luminal-infiltrated（TCGA）、p53-like（MDA）、Stroma-rich（cMIBC）。
- S3 → basal（cMIBC 与 MDA）。
- S2 → LumP（TCGA）、luminal（MDA）、GU 或 Uro（Lund）。

> [!warning] 亚型标签的跨文不可比性
> 本文 S4 被 TCGA 分类器部分判为 **neuronal**，而 [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) 中 neuronal 恰是唯一显著高应答（62.5%，10/16）的亚型。S4 在此仅 8 例（2 CR），Boll 的 neuronal 也只有 16 例——两处都是极小样本、且来自不同分类器（TCGA mRNA 标签 vs GLMnet 100 特征表达分类器），**不能据此判定"neuronal 到底应答与否"**。同理，本文 S2（47% CR）在 TCGA 框架下是 LumP，而 Boll 的 LumP 应答率 35.6%，同一个 TCGA 标签在两文数值不同。

### 4. 突变与拷贝数：FGFR3/KRAS 与 DDR 的"双向"信号

Fig 3（p.4 图注、p.5、p.7）给出遗传层结论：

- **S1**：FGFR3（35%）与 KRAS（23%）突变频繁且**互斥**，PPARG 扩增 23%，**CCND1 扩增 31%**（作者引泛癌分析认为 CCND1 扩增与 CPI 差应答相关，p.4）。ABACUS 中 S1 的 FGFR3 突变与 CCND1 扩增富集获得确认（Supplementary Fig 6a，未读）。
- **S2/S3**（高应答）：ATR 突变（S2 33%、S3 16%）、TP53（S2 73%、S3 68%）；总体**应答者的 DDR 基因突变频率更高**（ATR、KMT2A、FANCD2、CDK12、PALB2）（p.4–5）。
- **TMB 在这篇里不是主角**：TMB 分布与亚型**无关**（Kruskal–Wallis **p = 0.49**），与应答只是"趋势"（**p = 0.10**）（p.5）。这是与 Boll 2025（TMB 为最强单特征，AUC 0.678、Gini 0.217）最尖锐的方向性差异，见跨文献对比。
- 突变频率总体与 TCGA MIBC 队列可比（Supplementary Fig 5a–c，未读）。

### 5. 肿瘤微环境：bulk 解卷积 + 空间蛋白

- **bulk（ESTIMATE / MCP-counter）**：S1、S4 的 ImmuneScore 最低、T/CTL/B/mDC 最少（"免疫沙漠"）；S2、S3 ImmuneScore 与各类免疫细胞更高（"免疫浸润"）；S5 ImmuneScore 与 **StromalScore** 都高、成纤维细胞多、**CAF 标志物表达最高**（"免疫排斥"，p.6）。
- **空间（GeoMx DSP，71 蛋白，5 CR vs 3 NR）**：CR 的 TME AOI 彼此较为一致，而 **NR 的 TME 沿主成分明显分离**，提示不同亚型的"非应答"由不同微环境实现（p.6、Fig 4c p.8）。在 NR 中，浸润型 S2 的 AOI 反而高表达 CD3/CD4/CD8、共刺激分子 B7-H3、ICOS 与抑制性检查点 **IDO1**——作者据此提出 S2 内部的非应答者处于"耗竭表型"（p.6）；免疫沙漠 S1/S4 的 NR 则免疫与调节蛋白整体偏低，其 PC2 上与 CTLA4、OX40L 相关性更强。
- **B 细胞受体 repertoire（TRUST4 + immunarch）**：IGHJ 片段使用在亚型间有差异（文本提取记为 IGHJ1 家族片段，具体片段命名以原文为准），OR 样本低于 NR（**p = 3.4 × 10⁻³**，卡方）；在五个亚型中的四个，IGHJ1 平均水平与 CR 频率负相关，S1 与 S4 使用率更高（p.6）。这是本文唯一的"体液免疫"线索，证据强度弱于 T 细胞/髓系层。

### 6. 术后肿瘤：S6/S7 与"治疗诱导的间质化"

对 113 个肿瘤（82 预处理 + 31 术后）再聚类（Fig 5a，p.6、p.9 图注）：

- **24/31（77%）术后肿瘤落入两个新亚型 S6、S7**；**21 例"CPI 抵抗"肿瘤中 11 例（52%）原本来自 S1**，其中 **11/14（79%）** 在 pembrolizumab 后被判为 S6 或 S7（p.6–7）。
- 组织学上 S6 更"瘢痕样"（scar-like）间质，S7 免疫细胞浸润更多；S6 的淋巴结阳性比例更高（5/11 vs 1/10，**p = 0.15**，不显著），肿瘤面积无差异（**p = 0.65**）（p.6）。
- GSEA：**S6 与 S7 都上调 EMT、下调增殖（G2M、E2F）**，且都抑制细胞周期/DDR 通路（与预处理阶段的方向相反）；S7 额外上调炎症基因集（allograft rejection、inflammatory response、IFN-α、TNF-α）（p.6–7）。
- 配对分析显示术后**免疫与间质成分普遍增加、肿瘤纯度下降**（除 2 例外 ImmuneScore 升高、除 5 例外 StromalScore 升高；S6 成纤维细胞显著增加，**p = 4.1 × 10⁻⁹**，Kruskal 检验）（p.7）。
- CMap 给出的术后候选治疗：S6 → FGFR 抑制剂、DNA 烷化剂（提示仍依赖 S1 样 FGFR3 通路）；S7 → PKC 激活剂、MAPK/MEK 抑制剂（讨论中另提 WEE1 抑制剂，NCT02546661 正在 Ib 期与 CPI 联合）（p.7–8、p.11）。

```mermaid
flowchart TD
    S1["S1 LumE（26）<br/>免疫沙漠 · FGFR3 高"] -->|"14/27 配对来自 S1"| P["术后 31 例<br/>24/31 落入新亚型"]
    P --> S6["S6：Mes-like · 瘢痕样间质<br/>EMT↑ 增殖↓ → FGFRi / DNA 烷化剂"]
    P --> S7["S7：LumInf · 免疫浸润<br/>EMT↑ + 炎症↑ → PKC 激活剂 / MEK / WEE1"]
    S1 --> K["KDM5B regulon 激活（18/26）<br/>→ 抑制 IFN/TLR4-NFκB 网络"]
```

### 7. KDM5B 与 FGFR3：S1 的可成药抵抗机制

这是本文超出"分型描述"的机制部分（p.9–11）：

- **regulon 分析**发现 **KDM5B（H3K4 去甲基化酶）** 有多个被**负调控**的免疫靶基因；KDM5B regulon 活性在 **18/26（69%）的 S1** 中最高，在 ImmuneScore 最高的 S5/S3 中最被抑制（p.10、p.11）。
- 该"KDM5B 活性 ↑ ↔ ImmuneScore ↓"关系在独立的 **TCGA-BLCA（n = 404；activated 111/27%、repressed 147/36%）** 中得到复现；PURE01 内部为 activated 23（28%）、undefined 23（28%）、repressed 36（43%）（Fig 6b，p.10 图注）。
- STRING/Reactome 显示其负靶基因网络富集于免疫调节通路（TNFR1 诱导 NFκB、TLR4 级联）（p.10）。
- 单细胞 RNA-Seq（3 例人 MIBC，19 簇、9 个上皮亚簇）确认上皮细胞表达 luminal 标志且 KDM5B 在上皮亚群中较高，regulon 的激活/抑制与 KDM5B 表达水平一致（p.10–11）。
- **体外验证**：在带 FGFR3-TACC3 融合的 S1 样细胞系 **RT4** 中，KDM5 抑制剂 C70 使负靶基因上调；C70（1519 个差异基因）与 **erdafitinib**（454 个）的重叠显著（**p = 2.4 × 10⁻²⁸⁶**，Fisher），两者都上调 IFN-α、IFN-γ、IL6-JAK-STAT3 炎症表型；ATAC-Seq 显示 C70 处理后转录起始位点附近**开放染色质整体增加**，并在 **IFI27**（IFN-α 诱导基因）与 **HLA-DQA1**（MHC 基因）TSS 处富集（p.11、Fig 6f–g p.10）。
- 对照：另一个抵抗亚型 **S4** 的活跃 regulon 是 YY1、DNMT1 与 MYC 靶基因 MAZ（与黑色素瘤 PD-L1 抵抗相关），说明 S1 与 S4 的抵抗机制**不同**，不应给同一"补救方案"（p.11）。
- 临床背景引用：UTUC（FGFR3 突变 74%）在 CheckMate 274 辅助 nivolumab 中应答差（肾盂 HR = 1.16，95% CI 0.62–2.13；输尿管 1.55，0.7–3.45）（p.11）。

> [!warning] 机制证据的边界
> KDM5B/FGFR3 结论的证据链是"regulon 关联（含 TCGA 复现）+ 单个细胞系（RT4，FGFR3-TACC3 融合）+ 表观遗传读出（ATAC）+ 基因表达"，**没有**患者来源类器官、体内模型或任何临床干预数据。作者自己把"亚型间结局差异源于不同 ICI 药物"明确列为**无法用机制研究验证的假设**（p.12）。因此本页把"KDM5B/FGFR3 抑制可提升免疫原性"记为**前临床假说**，而非已验证的治疗策略。

### 8. 外部验证：分子特征相似，但应答不相似

| 队列 | 设计与 n | 关键结果 | 解释边界 |
| --- | --- | --- | --- |
| **ABACUS**（NCT02662309） | 新辅助 atezolizumab（PD-L1 抑制剂），n = 84 预处理 | GSEA Hallmark 与 CMap 连通性在两队列间高度一致（Spearman **p ≪ 10⁻³⁰**）；PD-L1 分布一致（S2/S3 高）；但 **S1 CR 仅 18%（全队列 24%）**，且 **S2、S3 的 OR 下降**；S4 复发最差 | 作者归因于药物差异（pembrolizumab vs atezolizumab）、试验设计与入组差异；两队列 PD-L1 阳性率、分期、给药时长/剂量与 IHC assay 均不同（p.4、p.11–12） |
| **IMvigor010**（NCT02450331） | 术后辅助 atezolizumab vs 观察，n = 670 | 分类器用于膀胱切除标本：atezolizumab 臂中"可应答"（S2+S3+S5）优于"不可应答"（S1+S4），**p = 0.046（未校正多重比较）**；观察臂亚型间无差异 | 用于验证"亚型在辅助设置也有预后/预测意义"，但 p 值未校正、队列偏向更具侵袭性的肿瘤（p.12） |

即：**分子程序可迁移，应答可迁移性较差**——这是本文最重要的负面结果，也是与 Boll 2025 对话的关键（Boll 的模型在 JAVELIN Bladder 100 上 AUC 0.764 保持稳定，但那是同一类药物、不同治疗线）。

### 9. 跨文献对比：新辅助 pCR vs 晚期 RECIST（与 [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md)）

| 维度 | [Boll 2025：六队列晚期 meta](bladder-cancer-immunotherapy-meta-2025.md) | 本文 Robertson 2023：PURE01 新辅助 | 是否可直接比较 |
| --- | --- | --- | --- |
| 疾病设置 | 晚期/转移性 BLCA，抗 PD-1/PD-L1（含维持治疗 JAVELIN Bladder 100 作外部验证） | 局限肌层浸润（MIBC），新辅助 pembrolizumab ×3 → 膀胱切除 | ✗ 分期与治疗线不同 |
| 样本规模 | 707 下载 / **466 可判 RECIST**（163 R / 303 NR）；RNA 420 | 143 治疗 / **82 预处理可评估**；31 术后（27 配对） | ✗ 数量级差 5 倍 |
| 应答口径 | **RECIST**：CR+PR = R，PD = NR，**SD/NE 排除**；基线 33% | **病理**：CR = ypT0N0、PR = ≤pT1N0（含 CIS）、NR = ≥pT2 或 N+；pCR 37%，OR 60% | ✗ 深度应答 vs 影像应答 |
| 亚型体系 | **TCGA 五分类**（BLCAsubtyping 分配：Ba/Sq、LumInf、LumP、Lum、Neuronal） | **PURE01 五表达亚型**（GLMnet 100 特征分类器），免疫类别（沙漠/浸润/排斥）为一等维度 | ✗ 标签同名不同义 |
| "免疫浸润 → 更好应答"？ | **不成立**：Ba/Sq 31%、LumInf 31%，≈ 全体 33%；仅 neuronal 62.5%（p = 0.014）。解释是 CD8 高 + TGF-β 高组 39.7% vs CD8 高/TGF-β 低 52.4%（p = 0.0479） | **成立**：免疫浸润 S2 47% CR、S3 63% CR；免疫沙漠 S1 15%、S4 25%（p = 0.016）；免疫排斥 S5 OR 50% | ✗（方向相反，但机制可互补） |
| TMB 的权重 | **最强单特征**：单 TMB AUC 0.678、Gini 0.217；亚克隆 TMB OR 1.55 > 克隆 1.24 | **不显著**：TMB 与亚型无关（p = 0.49）、与应答仅趋势（p = 0.10）；GSEA 层面被 IFN/APM 程序取代 | ✗ 明显口径冲突 |
| PD-L1 | 应答者更高，但在免疫浸润亚型内与应答无关 → 单看 IHC 易误读 | PD-L1(+) 与亚型 CR 相关（Pearson **p = 0.011**）；S2/S3 PD-L1(+) 比例高；而 ABACUS 中 PD-L1 与应答无关 | ~ 部分一致（"相关但非充分"） |
| 抑制轴 | TGF-β、Stroma/EMT、CCND1 表达为负向（CCND1 Gini 0.063）；**CNA 层与应答无关**，主张"表达优于拷贝数" | S1 的 CCND1 **扩增** 31%（引用泛癌证据）；S5 的间质/CAF 排斥为主；TGF-β 受体抑制剂仅在 S3 的 CMap 中被提示 | ~ 方向一致，证据类型不同 |
| FGFR3 | **与 ICI 应答无关**（更大样本否定 FGFR3 作为应答标志） | **S1 最差应答的核心特征**：FGFR3 突变 35% + FGFR3 通路激活；FGFR3 抑制提升免疫原性（体外） | ✗ 直接冲突 |
| 结局维度 | 主要报告 RECIST 应答与模型 AUC（无亚型生存曲线） | 报告**RFS/DFS**：2 年复发 S1 26%、S4 38% vs S2 7%、S3 5%（log-rank p = 0.026）；ABACUS DFS；IMvigor010 p = 0.046 | ✗ 终点不同 |
| 外部验证 | JAVELIN Bladder 100：**AUC 0.764**（N = 123，削弱版模型） | ABACUS（n = 84）分子程序一致但应答不一致；IMvigor010（n = 670）p = 0.046 未校正 | ✗ 验证目标不同（模型 vs 分型） |

**三个可复利结论（本页推断，非原文合并陈述）**：

1. **"免疫浸润"在两名作者笔下指的不是同一件事。** Boll 的 Ba/Sq 与 LumInf 是 TCGA 谱系标签，其"浸润"里混有 TGF-β 高表达、EMT 高表达的肿瘤，因此群体应答率被拉回基线；Robertson 的 S2/S3 是按 **IFN-α/IFN-γ + APM 上调**定义的表达程序，浸润与"免疫激活"同向。两者其实**收敛到同一主张**：能预测应答的不是"有免疫细胞"，而是"免疫细胞处于激活而非被抑制/被排出状态"。Boll 用 CD8 高 + TGF-β 高（39.7% vs 52.4%）证伪了朴素版本；Robertson 用 S5 免疫排斥（OR 50% 但复发 7%，T 细胞在瘤外）与 S2 非应答者的 IDO1 高表达给出了两个并列的反例形态。
2. **谱系标签（luminal/basal/neuronal）不是预测轴，表达程序才是。** 两文都把最强信号放在"炎症/IFN 程序 + 突变负荷"的组合上，而在谱系标签上互相矛盾（S1 是 luminal 却最差；neuronal 在 Boll 最好、在本文 S4 最差之一）。这意味着跨文引用**必须带亚型定义与分类器**，否则"basal 应答好"这类断言会直接矛盾。
3. **终点口径决定标志物的可迁移性。** TMB 在转移性 RECIST 队列里是主力（Boll），在 neoadjuvant pCR 里近乎中性（本文）；FGFR3 在转移性队列无预测力（Boll），却是新辅助最差亚型的定义性特征（本文）。合理解释是：pCR 反映的是**肿瘤免疫微环境能否在 3 个周期内清空病灶**（对间质/排斥极敏感，故 S5、S1 的分化突出），RECIST 应答反映的是**转移灶在持续压力下的退缩**（对突变负荷/新抗原更敏感）。这是**解释性假设**，两文均未做同队列的双终点对照。

> [!warning] 口径冲突（本页判定，供跨文引用时标注）
> 1. **TMB 的地位**：Boll 2025 的"最强单特征"vs 本文"与亚型无关、与 pCR 仅趋势"。非笔误，是终点与人群差异；引用时不可写成"TMB 可预测膀胱癌 ICI 应答"这样跨场景的结论。
> 2. **FGFR3**：Boll 2025 明确否定 FGFR3 改变与 ICI 应答的关联；本文把 FGFR3 通路激活作为 S1 抵抗的核心。两文证据层不同（转移性应答关联 vs 新辅助亚型定义 + 体外机制），不能择一否定另一。
> 3. **免疫浸润亚型的应答**：Ba/Sq/LumInf ≈ 31% vs S2/S3 = 47%/63%。表面矛盾，实为"标签-程序"错配与终点差异（见上）。
> 4. **本文内部四舍五入差异**：S1 的 2 年复发率在正文作 **27%**、在 Fig 7 作 **26%**（7/26 = 26.9%）；两处同源，本页表格采用 Fig 7 的 26% 并同时标注正文 27%。
> 5. **PD-L1 的方向**：本文称 PD-L1(+) 与病理应答相关（p = 0.011），但 ABACUS 中"应答与 TMB 或 PD-L1 无关"（p.2，引文献 10），且 Boll 2025 指出免疫浸润亚型内 PD-L1 与应答无关。三者并不等价（不同 assay、不同队列、不同终点），引用必须带条件。

## 范围与局限

> [!warning] 已读与未读的边界
> - **已读（text 模式，逐页文本）**：PDF 第 **1–12** 页——摘要、Results 全部、Discussion、以及 Methods 的"Clinical data/metadata、H&E、Tumor morphometry、RNA sequencing"开头部分。
> - **未读**：第 **13–19** 页（Methods 后续的突变调用、亚型分类器训练、统计与软件细节、Data availability、参考文献、致谢、作者贡献与利益声明）。因此本页**不评估**分类器 100 特征的构造细节、突变调用流程、以及作者与药企的利益关系（后者可能影响对 erdafitinib/KDM5Bi 的叙述偏倚）。
> - **仅正文陈述、未独立核对**：Supplementary Figures 1–11（含 lncRNA 类的补充分析不在本文）、Supplementary Data 1–19（含临床病理汇总、分类器映射检验、DSP 定量、配对队列统计）均不在本 PDF 内；凡正文指向补充材料的结论（如"本亚型与病理应答关联强于既有分型"、"ABACUS 确认 FGFR3/CCND1 富集"、"观察臂无亚型差异"）在本页标注为"正文陈述"。
> - **图像核对范围**：第 3、4、6、12 页以 `mode: "images"` 渲染（分别为 Fig 1 图形与图注、Fig 1 图注页、Fig 2 图形/图注页、Fig 7 汇总行）。核对到的数值：整体 **CR 37% / PR 23% / NR 40%**、S1–S5 的 n 与 2 年复发率（26/7/38/7/5%）、Fig 1c 的 log-rank **p = 0.026** 与每亚型 n/事件数（26/7、15/1、8/3、14/1、19/1）、Fig 2 图注关于 IMvigor010 p 值"未校正"的说明。**未逐一视觉核对**：Fig 2d/e/f 的 PD-L1 与 OR 柱值、Fig 3 的 oncoprint 频率、Fig 4/5/6 的箱线图点位与热图值（这些仅经文本提取，或经图注文字确认）。

**设计与解释层面的局限（作者自述 + 本页推断）**：

1. **单臂、小样本、单中心为主**：82 例预处理肿瘤来自 143 例治疗者，且作者称其为"代表性"子集但未给出与 114 例总队列的基线对照表（Supplementary Data 1 未读）。亚型内样本最小 8 例（S4），一切 S4 相关比例（25% CR、38% 复发）都极不稳定。
2. **跨药验证削弱结论**：ABACUS 用 atezolizumab，且病理应答在 S2/S3 反而下降——若"亚型"是真预测因子，跨 PD-1/PD-L1 药物不应出现方向性翻转。作者将其归因于药物差异与试验设计，但明确承认"无法用机制研究验证"。
3. **未校正批效应**：两个队列的 RNA/DNA 提取与测序方法不同，作者声明"未尝试校正潜在批效应"（p.12）。这意味着 GSEA/CMap 跨队列一致性（p ≪ 10⁻³⁰）可能被共同的批次结构部分放大。
4. **空间蛋白证据极薄**：DSP 仅 71 蛋白、5 CR vs 3 NR、且每亚型仅 1 对样本（p.6、Fig 4b）。IDO1 与"耗竭表型"的结论属**单样本观察**。
5. **术后队列不均衡**：31 例术后肿瘤中多数来自非应答者；ABACUS 的术后样本几乎全为非应答，作者因此无法评估"免疫编辑"或 TCR/BCR 多样性在应答者中的变化（p.12）。
6. **机制仅体外**：KDM5B/FGFR3 结论依赖 RT4 一个细胞系（FGFR3-TACC3 融合，且是融合而非 S1 中常见的点突变），无体内/临床验证（见上方 [!warning]）。
7. **多重比较**：Fig 1b/1d 的 p 值为 Fisher 精确检验**未校正**（图注明示）；IMvigor010 的 p = 0.046 同样未校正。本页因此不把 p = 0.016 / 0.046 当作确认性证据。
8. **临床可操作性未定**：分类器需 bulk RNA-Seq（100 特征、GLMnet），在 FFPE 活检小样本上的稳健性、周转时间与成本均未报告；这对"术前 3 周内决定化疗还是 ICI"的真实决策场景是硬约束。

## 覆盖度

| 原文重要单元 | 本页去向 |
| --- | --- |
| 研究背景（MIBC 标准治疗、ICI 25% 应答、PURE01 36% pCR vs ABACUS 31%） | 引言段 + 第 1 节 |
| PURE01 样本漏斗（143 / 114 / 82 / 31 / 27 配对）与随访 | 第 1 节表格 + `> [!summary]` |
| 病理应答三分类定义（CR/PR/NR） | 第 1 节 `> [!note]` |
| 五亚型的免疫类别、n、CR/PR/NR、2 年复发 | 第 2 节主表（Fig 1b + Fig 7 目视核对） |
| 与 Lund/TCGA/cMIBC/MDA 的映射及"关联系更强" | 第 3 节 + 跨文不可比 `> [!warning]` |
| GSEA Hallmark/Mariathasan、CMap 候选药 | 第 2 节特征列、第 3、7、8 节的 CMap 结果 |
| 组织学（免疫沙漠/浸润/排斥、乳头状结构、坏死） | 第 2 节免疫类别列、第 5 节 |
| 突变/CNV（FGFR3、KRAS、KMT2C、PPARG、CCND1、ATR、TP53、DDR）与 TMB 非显著 | 第 4 节 |
| ESTIMATE/MCP-counter 解卷积 | 第 5 节 |
| DSP 空间蛋白（71 蛋白、PCA、IDO1/CTLA4/OX40L） | 第 5 节 |
| BCR repertoire（IGHJ 使用、p = 3.4 × 10⁻³） | 第 5 节末段（含片段命名的不确定性标注） |
| 术后 S6/S7、间质化、纯度下降、淋巴结与面积 | 第 6 节 + Mermaid |
| KDM5B regulon、TCGA 复现、scRNA-Seq、C70 vs erdafitinib、ATAC/IFI27/HLA-DQA1、S4 的 YY1/DNMT1/MAZ | 第 7 节（含前临床边界 `> [!warning]`） |
| ABACUS 与 IMvigor010 验证 | 第 8 节表格 |
| 讨论：PD-L1 作为伴随诊断的失败、IDO1 组合试验（NCT03661320）、UTUC/CheckMate 274、WEE1（NCT02546661） | 第 5、7、8 节内嵌 |
| 作者自述局限（药物差异、批效应、空间样本少、术后样本偏斜） | 范围与局限 2–5 条 |
| 与 Boll 2025 的跨文献对比（用户要求项） | 第 9 节整表 + 三条可复利结论 + `> [!warning]` 口径冲突 |
| Methods 统计/软件细节、参考文献、致谢、利益声明 | 未读（p.13–19），已在范围与局限中声明 |

## 来源

- [Expression-based subtypes define pathologic response to neoadjuvant immune-checkpoint inhibitors in muscle-invasive bladder cancer（条目元数据）](../archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json) — libraryID 1 / itemKey MIBC2023，Nature Communications 2023-04-27，DOI 10.1038/s41467-023-37568-9；read scope: metadata
- [条目的投影 Markdown 摘要](../archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.md) — 同一 Zotero 条目（MIBC2023）的投影，标注 PDF 附件 19 页；read scope: metadata
- [mibc-neoadjuvant-ici-2023.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json) — libraryID 1 / attachmentKey MIBCPDF2 / parentItemKey MIBC2023，totalPages 19；read scope: metadata
- PDF 正文证据：`zotwiki_read_attachment(libraryID=1, attachmentKey=MIBCPDF2, mode="text")`，PDF contentHash `sha256:7e88b6612987375850606b25defed290731ca3547b459f9872712d4baac4b3a1`；text_pages 1–12（逐页文本），image_pages 3、4、6、12（`mode: "images"` 渲染核对 Fig 1b/1c、Fig 1/2 图注、Fig 7 汇总行）。第 13–19 页未读。
- 跨文对比引用：[膀胱癌 ICI 六队列 meta 分析（Boll 2025）](bladder-cancer-immunotherapy-meta-2025.md)（本 wiki 内页面，本上下文已读）；其底层条目 [BLADDER1 元数据](../archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json) — libraryID 1 / itemKey BLADDER1，DOI 10.1038/s41467-025-56462-0；read scope: metadata
