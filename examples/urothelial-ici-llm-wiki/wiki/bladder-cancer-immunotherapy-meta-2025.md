---
{
  "title": "晚期膀胱癌 ICI 应答预测：六队列整合 meta 分析（Boll 2025, Nature Communications）",
  "status": "draft",
  "sources": [
    "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.md",
    "archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json"
  ],
  "sources_meta": [
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json",
      "libraryID": 1,
      "itemKey": "BLADDER1",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.md",
      "libraryID": 1,
      "itemKey": "BLADDER1",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json",
      "libraryID": 1,
      "attachmentKey": "BLADPDF1",
      "parentItemKey": "BLADDER1",
      "read_scope": ["metadata", "text", "pages"],
      "text_pages": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15],
      "image_pages": [3, 7, 9]
    }
  ]
}
---

# 晚期膀胱癌 ICI 应答预测：六队列整合 meta 分析（Boll 2025）

Boll、Vázquez Montes de Oca 等（Nature Communications 2025, 16:1213, DOI 10.1038/s41467-025-56462-0）把 6 个独立晚期/转移性膀胱癌（BLCA）队列整合成一个 707 例抗 PD-1/PD-L1 治疗 meta 队列，用突变 + 表达多组学变量训练随机森林模型预测 RECIST 应答，并在 JAVELIN Bladder 100 试验上完成外部验证。本文以全文（15 页正文，无补充材料）为证据基础。

> [!summary] 核心临床结论
> - **总体规模**：707 例下载，466 例有可用 RECIST 分类（163 应答者 R / 303 非应答者 NR，SD 与 NE 被排除）；RNA-Seq 可分析 420 例，TMB 可分析 378 例，多组学完整 348 例，17 项变量全备的「完整模型」子集仅 205 例。
> - **应答率基线约 33%**，五个 TCGA 亚型中只有 **neuronal 亚型显著更高（62.5%，10/16，Fisher p = 0.014）**；高免疫浸润的 basal-squamous 与 luminal-infiltrated 并不因此获益（均约 31%）。
> - **正向驱动因素**：TMB（尤其亚克隆 TMB，OR = 1.55 vs 克隆 TMB OR = 1.24）、APOBEC 富集（应答者中位 3.45 vs 2.85）、non-stop 突变、错义突变来源的新抗原、M1 巨噬细胞、CD8⁺ T 细胞、CD4 记忆活化 T 细胞、IFN-γ / CXCL9-13 / GZMA/B / PD-1 / PD-L1 / HLA-I / APM、肿瘤特异性 lncRNA 特征。
> - **负向驱动因素**：TGF-β、Stroma/EMT、CCND1 表达（均有临床可测的表达层含义，而非仅拷贝数）。
> - **「免疫浸润悖论」的解释**：相当一部分 CD8 高浸润肿瘤同时高表达 TGF-β；这类患者应答率 39.7%，低于 CD8 高/ TGF-β 低组的 52.4%（Fisher p = 0.0479）。
> - **模型表现**：完整模型 AUC 0.761（N = 205）> TMB+RNA 模型 AUC 0.747（N = 348）> 单 TMB 的 0.678（N = 378）> 「>10 mut/Mb」阈值模型的 0.61；外部验证 JAVELIN Bladder 100 AUC 0.764（N = 123，27R/96NR）。

## 证据与推演

### 1. 队列构建路径

```mermaid
flowchart TD
    A["707 例晚期 BLCA<br/>anti-PD-1/PD-L1"] --> B["466 例可判 RECIST<br/>163 R / 303 NR"]
    B --> C["RNA-Seq N = 420<br/>139 R / 281 NR"]
    B --> D["TMB N = 378<br/>137 R / 241 NR"]
    B --> E["WES N = 236 · panel N = 142"]
    C --> F["CIBERSORTx / GSVA / BLCAsubtyping"]
    D --> G["TMB · APOBEC · non-stop"]
    F --> H["完整模型 N = 205 · AUC 0.761"]
    G --> H
    F --> I["TMB+RNA 模型 N = 348 · AUC 0.747"]
    G --> I
    E --> I
    I --> J["外部验证 JAVELIN Bladder 100<br/>N = 123 · AUC 0.764"]
```

六队列的规模、数据类型与公开获取编号（方法部分第 1–6 项）：

| 队列 | 下载例数 | 进入 466 分析集 | 数据类型 | 数据编号 |
| --- | --- | --- | --- | --- |
| IMvigor210（Mariathasan 2018） | 348 | 235 | 肿瘤/胚系 WES + RNA-Seq（Fig 1B：RNA-Seq 235、WES 170） | EGA EGAS00001002556（另注 EGAS00001004343） |
| HdM-BLCA-1（Boll 2023） | 27 | 27 | WES + RNA-Seq | EGA EGAS00001007086 |
| SNY-2017（Snyder 2017） | 25 | 16 | WES + RNA-Seq | dbGaP phs001743 |
| MIAO-2018（Miao 2018） | 26 | 23 | 仅 WES | dbGaP phs001565 / phs000694 |
| UC-GENOME（Rose 2021） | 191 | 81 | RNA-Seq + 部分靶向 panel DNA | dbGaP phs003066 |
| UNC-108（Damrauer 2022） | 89 | 84 | RNA-Seq + panel | GEO GSE176307 |
| *JAVELIN Bladder 100（外部验证，非六队列）* | — | 123（27R/96NR） | 仅处理后 TPM 与突变调用 | NCT02603432 |

> [!note] 计数一致性
> Fig 1B 中六个数据集的圆环规模（235 / 27 / 16 / 23 / 81 / 84）合计恰为 466，与 R/NR 分析集吻合；但方法部分列出的下载规模相加为 706（348+27+25+26+191+89），正文亦称 707 例，原文未解释这 1 例差异。另有 3 例原始数据损坏被剔除（IMvigor210 10059、10119；SNY-2017 9881），SNY-2017 患者 4072 因肿瘤平均覆盖度低被剔除。

**应答定义**（方法「RECIST and clinical data」）：707 例下载队列中共 56 CR、107 PR、303 PD，合计 466 例可判；仅 CR+PR 计为应答者（R），PD 计为非应答者（NR），稳定疾病（SD）与不可评估（NE）被刻意排除（与部分既往研究把 SD 计入 NR 的做法不同），意图是让两组分离更干净。临床变量中只有 **ECOG ≥ 1（χ² p = 0.006）** 与 **肝转移（p = 0.001）** 与缺乏应答显著相关；性别、年龄、吸烟状态不显著（肝转移状态缺失 202 例、ECOG 缺失 44 例）。

### 2. 突变层：TMB、APOBEC、non-stop 与 ARHGEF12

121 个 BLCA 相关基因的高分辨率突变图谱（Fig 1C）：TP53 最常见（132 个突变），其后 KMT2D（112）、ARID1A（78）、ELF3（67）、KDM6A（56）、FGFR3（55）；318 例 WES 患者共 64,275 个非同义突变，平均 202 个/例（R/NR 子集 210 个/例）。

- **TMB**：应答者 Z 分数中位 0.18，非应答者 −0.45（Wilcoxon p = 2.1e-13）；六个数据集中四个单独显著，总体趋势一致。**亚克隆比克隆更重要**：亚克隆 TMB OR = 1.55（95% CI 1.30–1.92），克隆 TMB OR = 1.24（1.10–1.42）——这与此前仅基于 HdM-BLCA-1 单队列、认为克隆突变影响更大的结论相反，体现「扩大样本量会修正单队列结论」。
- **APOBEC**：应答者富集分数中位 3.45 vs 2.85（p = 9e-04），与 TMB 中度相关（r = 0.47）；两个 APOBEC 特征中 SBS2 效应更强（B = 5.40, p = 0.0048）高于 SBS13（B = 1.91, p = 0.0107）。
- **突变类型**：错义突变显著（中位 202 vs 88 个），按功能影响分层后仍成立；非停止（non-stop，产生终止密码子丢失）突变在约 21% 肿瘤中出现并被报告为显著相关，但截短/移码 INDEL 与框内 INDEL 不显著；由错义突变预测的新抗原数（NetMHCpan 4.0，IC50 500 nM）中位 22.5 vs 12，而移码 INDEL 与非停止突变延伸肽段产生的新抗原无组间差异。
- **单基因**：唯一显著的单基因是 **ARHGEF12**（11 R vs 1 NR，校正 p = 0.015）；FGFR3 改变虽为低免疫浸润标志，但**与 ICI 应答无关**（该结论此前基于 103 例的报道已提出，此处获得更大样本支持）。
- **拷贝数**：CDKN2A/CDKN2B 缺失最常见（16 R / 30 NR），CCND1 区域扩增见于 51.30%（75 NR / 43 R），但**没有任何 CNA 与应答显著相关**（χ² p > 0.05）——因此作者主张在膀胱癌中「测 CCND1 表达」可能比「测拷贝数」更有预后价值。

### 3. 表达层：免疫激活、抑制与 lncRNA

- **免疫激活**（Fig 3A–E，N = 420）：应答者的 CXCL9/10/11/13、IFN-γ、GZMA/B、CD8A 更高，PD-1（PDCD1）与 PD-L1（CD274）也更高；CIBERSORTx 显示 CD8⁺ T 细胞（p = 0.00069）、CD4 记忆活化 T 细胞（p = 0.00465）、M1 巨噬细胞更高；4 个 CD8 T-effector 特征中 3 个显著（Mariathasan 膀胱癌、McDermott 肾癌、POPLAR 肺癌），Bindea 结直肠癌版本未达显著；IFN-γ（Ayers 与 Cristescu 两版）、VIGex、Neut-IFN-15、APM、HLA-I 也显著偏向应答者。
- **免疫抑制**：TGF-β 与 CCND1 在非应答者更高；Stroma/EMT 与应答负相关。机械论解释沿用 Mariathasan 的 TGF-β 阻断 T 细胞浸润模型，CCND1 则与 cyclin D1/CDK4 复合物经 cullin 3–SPOP 降解 PD-L1 的机制相连。
- **lncRNA 特征**（Fig 3F）：基于「肿瘤特异 + 含 ORF + 有肿瘤免疫肽组学证据」的 lncRNA 集合构建 GSVA 分数，合并六队列后应答者显著更高（p = 0.017），但**逐队列单独分析只有 IMvigor210 达显著**（补充图 4，未读）。这提示该特征目前是「整合层面的信号」，尚不足以作为独立临床指标。
- **变量结构**：PCA 归纳出 5 组变异来源——突变状态（TMB/APOBEC）、免疫激活、TGF-β/EMT 抑制、肿瘤特异 lncRNA、CCND1；免疫激活特征彼此强正相关，而 Stroma/EMT 与 TMB 弱负相关（r = −0.169, p = 0.002），CCND1 与 TGF-β 正相关（r = 0.177, p < 0.001）。

> [!warning] 原文内部表述不一致（已交叉核对）
> Fig 3 图注称 Fig 3A 中「除 TGFB1 与 CCND1 外所有基因比较均通过多重校正」，Fig 3D 称「除 T cells inflamed 与 Stroma/EMT 外均显著」；但正文明确写「应答者的 TGF-β 与 CCND1 表达显著更低」「Stroma/EMT 与应答负相关」。三处说法互相冲突，且随机森林把 CCND1 列为最强负向特征（重要性 0.063）。本页因此把 TGF-β / CCND1 / Stroma-EMT 的**方向**视为可靠（正文与模型特征重要性一致支持），而把它们的**单变量显著性**视为存疑。

### 4. 亚型分层：免疫浸润并不等于应答

Neuronal 是唯一显著偏离总体趋势的亚型（62.5% vs 全体 33%，Fisher p = 0.014）。值得注意的是，剔除 SD/NE 后，Ba/Sq 与 LumInf 的应答率（31.0%、31.0%）与 LumP（35.6%）、Lum（30.6%）几乎相同——这与「高免疫浸润 → 更好应答」的常见假设相悖，也与某临床试验提出「只有 neuronal 获益」的观察方向一致（该试验结论在本文被引为支持性背景）。

亚型的分子学差异（Fig 4，N = 420）：

| 亚型 | R / NR | 应答率 | TMB | 免疫浸润 / CD8 | HLA-I / APM | TGF-β | 关键特征 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Basal-squamous | 35 / 78 | 31.0% | 低 | 高（最高 CIBERSORT 绝对值） | APM 最高 | 高 | 免疫激活与免疫抑制并存 |
| Luminal-infiltrated | 52 / 116 | 31.0% | 低 | 高（CD4 记忆静息最高） | HLA 高 | 最高 | 最大亚组，TGF-β 拖累应答 |
| Luminal-papillary | 31 / 56 | 35.6% | 低 | 低 | 低 | 低 | 30% FGFR3 改变（26/87）；PD-1 表达驱动应答 |
| Luminal | 11 / 25 | 30.6% | 高 | 低 | 低 | 低 | Treg 缺失与应答相关 |
| Neuronal | 10 / 6 | 62.5%* | 高 | 低 | 低 | 最低 | *唯一显著富集应答（p = 0.014） |
| **合计** | **139 / 281** | **33.1%** | | | | | 计数与 RNA-Seq 子集（139 R/281 NR）吻合 |

> [!note] 图注与正文的亚型计数
> Fig 4 图注称「胞内浸润亚型 TMB 显著更低、TGF-β 更高」，与正文一致；但图注中统计检验为 Kruskal–Wallis（亚型间整体比较），而「neuronal 应答富集」为 Fisher 精确检验，二者不可混读。

**浸润 vs 抑制的定量证据**（Fig 5）：免疫浸润亚型（Ba/Sq + LumInf）TMB 更低，但 TMB 与 APOBEC 在其内部仍与应答显著相关。免疫相关特征在两组的效应量差异明显（应答组中位 − 非应答组中位）：IFN-γ 0.727 vs 0.229，CIBERSORT 总分 0.364 vs 0.112，M1 0.099 vs 0.037，CD8 T 细胞 0.07 vs 0.026。**lncRNA 特征只在免疫浸润组显著**。而 Fig 5F 揭示 CD8 高 + TGF-β 高组应答率仅 39.7%，显著低于 CD8 高 + TGF-β 低组的 52.4%（Fisher p = 0.0479，ROC 最优切点 TGF-β = 0.0163、CD8 T-effector = 0.246），这在机制上解释了「高浸润却不应答」。

### 5. 多变量预测模型

| 模型 | 变量数/构成 | 训练 N | AUC |
| --- | --- | --- | --- |
| 完整模型（all patients） | 17 项：TMB、non-stop、APOBEC + PD-1/PD-L1/CCND1 表达 + IFN-γ、Stroma/EMT、T cells inflamed、TGF-β、APM、lncRNA（GSVA）+ M1、CD4 记忆活化、CD8、Treg（CIBERSORT）+ ECOG、肝转移 | 205 | **0.761** |
| TMB + RNA 模型 | 去临床变量与 APOBEC/non-stop | 348 | 0.747（1000 seeds 平均） |
| 单 TMB | Z 分数 TMB | 378 | 0.678 |
| 阈值模型 | >10 mut/Mb 判 R | — | 0.61 |
| 完整模型（免疫浸润亚型） | 同 17 项 | 137 | **0.793** |
| TMB+RNA（免疫浸润） | — | 229 | 0.769 |
| 完整模型（非免疫浸润亚型） | 同 17 项 | 68 | 0.649 |
| TMB+RNA（非免疫浸润） | — | 119 | 0.647 |
| **外部验证（TMB+RNA）** | JAVELIN Bladder 100 | 123（27R/96NR） | **0.764** |

随机森林特征重要性（Fig 6B，Gini 不纯度下降，均为正数；方向来自前文单变量分析）：TMB 0.217、M1 巨噬细胞 0.109、APOBEC 0.106、IFN-γ 0.053、CD8⁺ T 细胞 0.050、PD-1 表达 0.033、HLA-I 0.031（以上 > 0.03 阈值，对应正文排序）；负向端依次为 CCND1 0.063、TGF-β 0.063、Stroma/EMT 0.055。即：**突变负荷是单一最强特征，但仅次于它的两项（M1 巨噬细胞与 APOBEC）才是「超越 TMB」的增量信息来源**。

稳健性检验（方法 + Fig 6F）：
- **Leave-one-dataset-out**（移除一个队列时 TMB+RNA 模型的 AUC）：−IMvigor210 0.740（N = 178）、−UNC-108 0.731（N = 265）、−UC-GENOME 0.735（N = 290）、−SNY-2017 0.740（N = 332）、−HdM-BLCA-1 0.740（N = 327）；方法写「除 UNC-108 外的改变 ≤ 0.007（0.94%），UNC-108 ≤ 0.016（2.14%）」，说明结果不被单一队列主导。
- **训练策略**：70/30 切分、15 折交叉验证、100 / 1000 个随机种子重复、Bootstrap .632+ 内部验证；三种算法（L1 逻辑回归作基线、SGD、随机森林）比较后选随机森林。
- **类别不平衡**：NR 约为 R 的两倍，作者称对结果无显著影响（补充图 12，未读）。

### 6. 亚型特异的决策规则（非免疫浸润亚型的解释力来源）

由于非免疫浸润亚型模型的 AUC 仅 0.649，作者转而用决策树找「局部规则」，这是本文最具临床可操作性的部分：

- **Luminal-papillary（最大非浸润亚组，RF N = 71）**：PD-1 Z 分数是仅次于 M1 与 TMB 的第三重要特征。PD-1 z > −0.41 的 14 例中 11 例应答；其余 15 例应答者中 13 例 Stroma/EMT < −0.527。合计 **26 例应答者中 24 例**可由「PD-1 高」或「Stroma/EMT 低」解释。
- **Luminal**：Treg 缺失与应答相关——Treg > 0.003 的患者中应答者仅 9%（1/11），非应答者 58%（14/24）（p = 0.0095）。
- **Neuronal**：全部非应答者（6/16）的 APM Z 分数 < −0.36，提示抗原提呈能力不足是该亚型治疗失败的关键；结合该亚型 TGF-β 最低、应答率最高，形成「低抑制 + 高提呈 = 获益」的对照。
- **PD-(L)1 表达的解读陷阱**：PD-1/PD-L1 在应答者中更高，但在免疫浸润亚型中整体更高而与应答无关——因此单看 IHC 阳性率而不校正「亚型/炎症程度」会误读该生物标志物。

### 7. 与既往模型的横向对比

| 模型 | 构建数据 | 报告 AUC | 本文相对结论 |
| --- | --- | --- | --- |
| 本文完整模型（17 变量） | 六队列 meta（N = 205） | 0.761（免疫浸润亚型 0.793） | — |
| 本文 TMB+RNA（8 类变量） | N = 348 | 0.747；外部 JAVELIN 0.764 | — |
| Litchfield 2021（泛癌） | 多癌种 | 0.66–0.86（依测试集而定） | 与本文处于同一区间 |
| Damrauer 2022 elastic net | IMvigor210 训练 | 内部 0.84；UNC-108 0.82；UC-GENOME 0.65 | 内部更好，但跨队列衰减明显；本文以跨队列整合 + 外部试验验证为卖点 |
| 单 TMB | — | 0.678 | 本文的最小增量基线 |

## 范围与局限

> [!warning] 未读与不确定边界
> - **已读**：PDF 第 1–15 页全部正文（text 模式逐页提取）；第 3、7、9 页另以 `mode: "images"` 渲染核对 Fig 1、Fig 4、Fig 6 的数值（队列圆环规模、亚型 R/NR 计数、各 ROC 的 AUC 与 N、特征重要性条形值）。
> - **未读**：Supplementary Figures 1–18、Supplementary Tables 1–5、Supplementary Data 1、Source Data 文件均不在本 PDF 内，因此凡是正文指向补充材料的结论（lncRNA 逐队列显著性、类别不平衡敏感性、亚型分图、APM 亚组图等）在本页只能标注为「正文陈述，未独立核对」。
> - **仅文字未看图**：Fig 2（第 4–5 页）、Fig 3（第 6 页）、Fig 5（第 8 页）只经文本提取，图内箱线图/散点的具体点位与部分 p 值未逐一视觉核对。Fig 2 中「non-stop 显著」在正文与图注一致，但页面上并列的多个 p 值（2.6e-9 / 0.0012 / 0.26 / 0.8 / 4.4e-6 / 0.00046）与各箱线图的对应关系在纯文本提取中不可靠，故本页只用正文给出的中位数（202 vs 88 个错义突变、22.5 vs 12 个新抗原）而不引用这些 p 值的逐一映射。

**设计层面的局限（原文自述 + 本页推断）**：

1. **跨队列可比性靠 Z 分数**：TMB 与表达均按队列各自标准化后合并，因此模型输出的解释是「队列内相对位置」，绝对阈值（如 >10 mut/Mb）在队列间不可直接搬运；WES 与 panel 测出的 TMB 量纲差异（UC-GENOME、UNC-108 偏高）即以此校正。
2. **变量覆盖不全导致子集偏小**：完整模型仅 205 例（因非所有队列都有同一组变量），外部验证又因缺原始 WES/RNA-Seq 无法计算 non-stop 数、APOBEC 富集、肝转移、ECOG 与 lncRNA 特征（lncRNA 分数被置 0），所以 0.764 的验证值对应的是**削弱版模型**，这既说明模型稳健，也意味着验证与训练的特征集不完全等价。
3. **外部验证队列的治疗背景不同**：JAVELIN Bladder 100 患者先接受化疗再接受 avelumab（维持治疗），作者称不影响结果，但未做化疗交互分析；与 Enfortumab vedotin 等联合方案的可移植性仍属未验证（原文列为未来方向）。
4. **应答定义的取舍**：排除 SD/NE 使两组分离更干净，但也丢弃了 SD 这一临床上「疾病控制」的重要类别，模型无法预测「稳定」状态；且 466/707（66%）的可用率意味着约三分之一真实世界患者在建模外。
5. **小样本亚型**：Neuronal 仅 16 例（10R/6NR），62.5% 的应答率与 p = 0.014 的稳定性有限；Luminal 的非浸润模型 N = 68（完整模型），单亚型决策树（如 LumP N = 71）均属探索性规则，尚未在任何独立亚型队列中验证。
6. **生物标志物方向的可解释性缺口**：CCND1 与 TGF-β 的负向作用在文本与图注间存在表述张力（见上方 [!warning]），且 CNA 层（CCND1 扩增）与应答无关却被用于支持「表达优于拷贝数」的推论——该推论属原作者的解释性主张，而非直接的机制实验证据。

## 覆盖度

| 原文重要单元 | 本页去向 |
| --- | --- |
| 研究问题与总体设计（707/466/348/205 的漏斗） | `> [!summary]`、第 1 节 + Mermaid 流程图、六队列表 |
| 六队列身份、数据类型、获取编号 | 第 1 节表格；下载规模 706 vs 707 的计数差异以 [!note] 标注 |
| 应答定义（CR/PR vs PD，排除 SD/NE）与临床变量 | 第 1 节末段 |
| 突变景观与 TMB/APOBEC/突变类型/新抗原/ARHGEF12/CNA | 第 2 节，保留 OR、中位数与「非显著」结论 |
| 免疫激活、抑制、lncRNA、变量相关结构 | 第 3 节，并标注图注/正文不一致 |
| 五个 TCGA 亚型的应答率与分子差异 | 第 4 节亚型表（R/NR 计数经 Fig 4 图像核对） |
| 免疫浸润悖论与 CD8/TGF-β 交叉分层 | 第 4 节末段（含 39.7% vs 52.4% 与 ROC 切点） |
| 预测模型族、AUC、特征重要性、稳健性检验 | 第 5 节两张表 + LODO 数值 |
| 亚型特异决策规则（LumP/Lum/Neuronal）与 PD-(L)1 解读陷阱 | 第 6 节 |
| 与泛癌/单队列模型的横向对比 | 第 7 节表格 |
| 方法学细节（GATK 三 caller 集成、ASCAT、CCF、NetMHCpan 4.0、CIBERSORTx LM22、GSVA、BLCAsubtyping、统计与 ML 流程） | 压缩并入第 1、2、5 节与局限 1；未逐条复述软件版本号（属可复现性附录性质，不影响结论理解） |
| 参考文献、致谢、利益冲突 | 有意省略（不承载论证），利益冲突仅在需要评估偏倚时参考（J.B. 与多家 ICI 厂商有咨询/资助关系） |
| 补充材料（18 图、5 表、Data 1） | 未读，已在 [!warning] 中界定 |

## 来源

- [Predicting immunotherapy response of advanced bladder cancer through a meta-analysis of six independent cohorts（条目元数据）](../archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json) — libraryID 1 / itemKey BLADDER1，Nature Communications 2025, 16:1213，DOI 10.1038/s41467-025-56462-0；read scope: metadata
- [条目的投影 Markdown 摘要](../archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.md) — 同一 Zotero 条目（BLADDER1）的投影；read scope: metadata
- [bladder-immunotherapy-2025.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json) — libraryID 1 / attachmentKey BLADPDF1 / parentItemKey BLADDER1，totalPages 15；read scope: metadata
- PDF 正文证据：`zotwiki_read_attachment(libraryID=1, attachmentKey=BLADPDF1)`，PDF contentHash `sha256:262a9acf2158c9b4f56f65e49054ebce9cd176b4b03a1bbd97451b6c1561b93f`；text_pages 1–15（逐页文本），image_pages 3、7、9（渲染核对 Fig 1 / Fig 4 / Fig 6）
