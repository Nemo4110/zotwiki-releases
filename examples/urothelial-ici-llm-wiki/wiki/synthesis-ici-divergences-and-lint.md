---
{
  "title": "跨文献综合与 Wiki Lint 004：为什么 ICI 应答格局在转移与新辅助队列分叉，静态 TMB 与治疗后 ΔNART 如何互补（Boll 2025 · Robertson 2023 · Holm 2022）",
  "status": "draft",
  "sources": [
    "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json",
    "archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json"
  ],
  "sources_meta": [
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json",
      "libraryID": 1,
      "itemKey": "BLADDER1",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json",
      "libraryID": 1,
      "attachmentKey": "BLADPDF1",
      "parentItemKey": "BLADDER1",
      "read_scope": ["metadata", "text"],
      "text_pages": [1, 2]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json",
      "libraryID": 1,
      "itemKey": "MIBC2023",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json",
      "libraryID": 1,
      "attachmentKey": "MIBCPDF2",
      "parentItemKey": "MIBC2023",
      "read_scope": ["metadata", "text"],
      "text_pages": [2, 3]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json",
      "read_scope": ["metadata"]
    },
    {
      "path": "archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json",
      "libraryID": 1,
      "attachmentKey": "NEOAGPDF",
      "parentItemKey": "NEOAG2022",
      "read_scope": ["metadata", "text"],
      "text_pages": [2, 3]
    }
  ]
}
---

# 跨文献综合与 Wiki Lint 004

本页是本知识库的第一次 **跨文献 Query（回答问题）+ Wiki Lint（结构体检）**合并记录：把三篇已编入文献（[Boll 2025 六队列晚期 meta](bladder-cancer-immunotherapy-meta-2025.md)、[Robertson 2023 PURE01 新辅助](mibc-neoadjuvant-ici-subtypes-2023.md)、[Holm 2022 治疗后外周血 NART](neoantigen-cd8-peripheral-muc-2022.md)）放进同一坐标系，回答两个核心问题，并逐条登记三文之间的**终点与口径冲突**、全库**未读补证缺口**与 [index.md](index.md) 的索引一致性。

> **证据标记约定**（本页全文适用）
> - **【核 pX】** = 本轮以 `zotwiki_read_attachment` 直接读取的页（Boll `BLADPDF1` p1–2；Robertson `MIBCPDF2` p2–3；Holm `NEOAGPDF` p2–3），并已核对三份 PDF 的 contentHash 与本库记录一致。
> - **【页】** = 引自本库三篇知识页的已核验读数（各页 `sources_meta` 声明其 PDF read_scope；本页未重复读那些页）。
> - **【推断】** = 本页综合推理，不是任何单一原文的结论。

> [!summary] 核心结论（6 条）
> 1. **"免疫浸润高不获益" vs "免疫浸润亚型 pCR 47%/63%"不是两个互斥真相，而是同一信号在两种聚合粒度与两种终点下的读数。** Boll【核 p1–2】在**连续变量层**明确报告免疫激活（CD8⁺ T、M1、IFN-γ、CD8 effector 特征）在应答者更高【核 p2】，但把样本压进 **TCGA 五标签**后，Ba/Sq 与 LumInf 的应答率回落到全体水平（31% vs 33%）【页】；Robertson 把**免疫类别（沙漠/浸润/排斥）当作一等分类维度**，于是同一批 luminal 谱系肿瘤在 S1（15% CR）与 S2（47% CR）之间被劈开【核 p2】。**标签层丢失的梯度，在程序层重现**。
> 2. **终点决定标志物"看起来"有多强。** pCR 要求 3 个周期内把膀胱病灶清空（对间质排斥/免疫进入极敏感）；RECIST 应答要求转移灶在持续用药下退缩（对可识别靶点总量更敏感）。三文都没有同队列双终点对照，所以这条是**解释性假设**，但可被两文的数值格局支持【推断】。
> 3. **静态 TMB 与 3 周 ΔNART 回答的是两个不同问题**：TMB 是**可识别靶点的供给上限**（Boll 最强单特征、亚克隆 OR 1.55）【核 p2】【页】；ΔNART 广度是**供给是否被兑现为识别**（DC vs PD p = 0.012、CR vs PD p = 0.022）【核 p3】。在 Holm 自己的 24 例里，**预处理 NART 数与该患者最佳 RECIST 无关**，只有"变化"携带信号【核 p3】——这直接说明动态读数不是锦上添花，而是信号所在层。
> 4. **两者的"互补"有一处不可跨越的口径鸿沟**：Boll 的阳性组是 **CR+PR（SD/NE 被排除）**【核 p2】；Holm 的阳性组是**疾病控制 = SD+PR+CR**【核 p3】。即 Holm 的阳性组**多含一个"稳定"类别**。任何"两文都在预测应答"的合述必须声明这一点。
> 5. **本库没有任何一文提供"标志物—OS"的阳性证据**：Boll 报告的是 RECIST + 模型 AUC；Holm 的 DCB（PFS > 6 个月）分组不显著、PFS/OS 仅趋势【页】；Robertson 的 RFS（log-rank p = 0.026）是唯一显著的生存类关联，但它与 pCR 绑定，因此无法区分"ICI 特异生物学"与"pCR 本身的固有预后价值"【核 p2–3】【推断】。
> 6. **Lint 结论：无版本漂移、无遗漏页面、无附件错配**；但发现 4 项结构性缺口（阳性组构成冲突、分析单位不一致、index 冲突条目数少一条、队列同源性仍未闭环）——详见下方 Lint 004 各节。

## 研究问题一：为什么"免疫浸润高 / 分子亚型预测"在两个队列里呈现不同格局

### 1. 口径层：两文把"应答"定义成了两件不同的事

- **Boll**【核 p2】：`RECIST` — CR + PR 计为应答者（R），PD 计为非应答者（NR），**SD 与 NE 被明确排除**；由此 707 例中只有 466 例（163 R / 303 NR）进入分析。作者自述排除 SD/NE 是为了让两组分离更干净。
- **Robertson**【核 p2】：`病理` — S1 的画像写作 65% NR（≥pT2 或 N+）、19% PR（≤pT1N0，含 CIS）、15% CR（pT0N0）；叙述层面 CR 为 ypT0N0，PR 为 ≤pT1N0（含 CIS），NR 为 ≥pT2 或 N+。全队列 pCR（CR）37%、PR 23%、NR 40%（Fig 1b，p3 图内标注）【核 p3】。
- **含义**【推断】：pCR 是"**清空**"型终点——它要求 T 细胞在有限（3 个周期）的暴露时间内进入瘤内并清除病灶，因此对**间质/排斥/免疫抑制**这类"进入障碍"极敏感；RECIST 应答是"**退缩**"型终点——转移灶在持续用药压力下缩小，对**可被识别的靶点总量**（即 TMB/新抗原）更敏感。同一标志物在两个终点上的强弱不同，因此"浸润高是否获益"的答案自然分叉。
- **证据强度提醒**：Boll 的 pCR 对照不存在，Robertson 的 RECIST 对照也不存在。两文**都没有**在同一队列里同时测 pCR 与 RECIST——这是本库的第一号设计级缺口。

### 2. 聚合粒度层：Boll 内部就并存两种读数（本条是本文最重要的综合发现）

| 聚合粒度 | Boll 的读数 | 结论方向 |
| --- | --- | --- |
| **连续变量层** | CD8⁺ T 细胞、记忆活化 CD4⁺ T、促炎 M1 巨噬细胞在应答者显著更高；CXCL9/10/11/13、IFN-γ、GZMA/B、CD8A、PD-1、PD-L1 亦更高；4 个 CD8 T-effector 特征中 3 个显著（Mariathasan 膀胱癌、McDermott 肾癌、POPLAR 肺癌；Bindea 结直肠版不显著）【核 p2】 | 免疫激活**是**正向预测因子 |
| **TCGA 标签层** | Ba/Sq 35/78 = 31.0%、LumInf 52/116 = 31.0%、LumP 31/56 = 35.6%、Lum 11/25 = 30.6%，全体 33.1%；仅 neuronal 10/16 = 62.5% 显著（Fisher p = 0.014）【页，Fig 4 图像已核对】 | 免疫浸润标签**不**带来获益 |

> [!note] 为什么同一篇论文会给出两种方向
> 这不是自相矛盾：**标签是肿瘤样本的平均，连续变量是逐样本读数**。当一个 TCGA 标签内部同时混有"激活态浸润"与"被 TGF-β/间质压制的浸润"时，标签层应答率被拉回基线，而变量的组间差异仍然显著。Robertson 的分类器恰恰把**免疫类别**拆成一等维度，于是同一个信号在标签层重现——S1 与 S2 在 TCGA 框架下**都属 luminal / luminal-papillary**（S1 24/26 判为 luminal 或 LumP，S2 为 LumP）【核 p2】，但 CR 分别为 **15% 与 47%**【核 p2】。

这条机制可以定量化：Boll 的 **LumP 35.6%** 落在 Robertson 的 **S1 15%** 与 **S2 47%** 之间【页】【核 p2】——**混合稀释**而非生物学矛盾。同理，Boll 的 **LumInf 31%** 与 Robertson 的 **S5（病理应答 50% 但 2 年复发仅 7%）**【核 p2】分属"基质拖累"与"免疫排斥"两种不同叙述，而 Robertson 自己指出 S5 在 TCGA 框架下正是被判为 **luminal-infiltrated**【核 p2】【推断：Boll 的 LumInf 组混有 S5 式排斥型肿瘤，故其 31% 不宜读作"浸润无用"】。

### 3. 抑制共程序层：浸润被 TGF-β / CAF / 排斥"掺水"

- **Boll**【页，Fig 5F 已核对】：CD8 高 + TGF-β 高组应答率 **39.7%**，显著低于 CD8 高/TGF-β 低组的 **52.4%**（Fisher p = 0.0479）。作者以此解释摘要中"paradoxically, patients with high immune infiltration do not show an overall better response"【核 p1】。
- **Robertson**【核 p2】：S5 是"**临床应答不一致**"（clinical response was discordant for S5）——整体病理应答 50%，但复发仅 7%；其定义为 CAF/间质排斥（T 细胞被阻隔在瘤外）【页】。另据本库知识页，S2 内部的非应答者在空间蛋白上呈 **IDO1 高**的耗竭表型【页】。
- **综合**【推断】：两文其实**收敛到同一主张**——能预测的不是"有免疫细胞"，而是"免疫细胞处于**激活态**且**未被 TGF-β/间质/排斥**压制"。Boll 用 CD8/TGF-β 交叉分层证伪了朴素版本；Robertson 用 S5（排斥）与 S2 内非应答者（耗竭）给出两个并列的反例形态。差别在于：Boll 需要事后交叉分层才发现这层结构，Robertson 把它写进了分类器。

### 4. 规模与亚型样本量层：任何亚型级断言都只有 ≤26 例/格

| 亚型 | Boll：n（R/NR）【页】 | Robertson：n 与 CR【核 p2/p3】 | 可否互证 |
| --- | --- | --- | --- |
| 免疫浸润（Ba/Sq · LumInf / S2 · S3） | 113（35/78）· 168（52/116） | 15（47%）· 19（63%） | 不可：标签不同、终点不同 |
| 低浸润 luminal（LumP · Lum / S1） | 87（31/56）· 36（11/25） | 26（15%） | 不可：Boll 的 LumP 混有 S2 式肿瘤 |
| 神经内分泌样（Neuronal / S4） | 16（10/6 = 62.5%） | 8（25% = 2/8） | **同标签近似反向，两侧均 ≤16 例** |
| 间质/排斥（— / S5） | 无独立标签（并入 LumInf 等） | 14（OR 50%，复发 7%） | 无对应单元格 |

结论：Boll 唯一的显著亚型偏离（neuronal，p = 0.014，10/16）与 Robertson 的 S4（2/8）**都不能当作可推广的亚型结论**；两文的亚型层差异只能读作"方向性提示"。

### 5. 治疗背景与取样层

- **药物与暴露**：Boll 是六个队列混合的抗 PD-1/PD-L1，多为铂类后转移性设置，外部验证为化疗后 avelumab 维持【页】；Robertson 是一线新辅助单药 pembrolizumab ×3 后即切除【核 p2】。暴露时长（有限 3 周期 vs 直至进展）直接决定"免疫能否在窗口内清空病灶"。
- **跨药验证的负面结果**【核 p2】：ABACUS（新辅助 atezolizumab）pCR 31%，且**应答与 TMB 或 PD-L1 均无关**；本库知识页进一步记录 ABACUS 中 **S1 的 CR 仅 18%（低于全队列 24%）**、S2/S3 的 OR 反而下降【页】。这提示 Robertson 的亚型梯度并非在所有 PD-L1 抑制剂上都同样成立。
- **取样**：新辅助标本（活检 + 膀胱切除）与转移性活检的肿瘤纯度/间质含量不同；Robertson 更报告术后肿瘤普遍**肿瘤纯度下降、免疫与间质成分增加**【页】。
- **队列同源性**【核 p2】：Holm 的队列被写作 "a previously reported cohort of patients who were treated with the anti-PD-L1 antibody atezolizumab for metastatic urothelial carcinoma (ref 19)"，**p2 未复述试验注册号**；本库知识页记载摘要处为 NCT02108652。若该队列确与 Boll 六队列中的 IMvigor210/atezolizumab 队列同源，则两文共享患者，跨文比较需降级为"同队列不同测量层"。

### 6. 证据链图（供给 → 过滤 → 点燃 → 终点翻译）

```mermaid
flowchart TD
    S["突变供给<br/>TMB · 亚克隆 · APOBEC · non-stop<br/>(Boll 最强单特征 / Robertson 与 pCR 仅趋势 / Holm NS)"]
    F1["过滤层 1：免疫激活程序<br/>IFN-γ · APM · CD8 · M1 · IFN-α"]
    F2["过滤层 2：抑制与基质<br/>TGF-β · Stroma-EMT · CCND1 · CAF · FGFR3/KDM5B · IDO1"]
    IG["治疗后是否被点燃<br/>ΔNART 广度 + CD39⁺ 效应表型（Holm 独有）"]
    S --> F1 --> F2 --> IG
    F2 --> E1["终点 A · RECIST CR+PR<br/>(SD/NE 排除) · Boll 466"]
    IG --> E3["终点 C · 疾病控制 SD+PR+CR<br/>Holm 24"]
    IG --> E2["终点 B · pCR ypT0N0<br/>Robertson 82"]
    E1 --> W["口径警告：<br/>Boll 的 R 是 Holm 阳性组的真子集<br/>pCR 与二者均不可换算"]
    E2 --> W
    E3 --> W
```

## 研究问题二：静态基线 TMB 与治疗后 ΔNART 如何互补解释应答

### 1. 供给 vs 识别（互补逻辑 A）

- **供给侧（Boll）**【核 p2】【页】：TMB 是"突变负荷 → 新抗原"的代理量；应答者 TMB 显著更高，且**亚克隆 TMB OR = 1.55（95% CI 1.30–1.92）> 克隆 TMB OR = 1.24（1.10–1.42）**；APOBEC 富集亦为正向（SBS2 B = 5.40, p = 0.0048；SBS13 B = 1.91, p = 0.0107）；错义来源的预测新抗原数在应答者更高（中位 22.5 vs 12）【页】。本库记录其单 TMB 模型 AUC 0.678、Gini 0.217【页】。
- **识别侧（Holm）**【核 p3】：在 24 例中，**TMB p = 0.21（NS，Fig 1c）、EL%Rank < 0.5 的预测新肽数 p = 0.12（NS，Fig 1d）**；更关键的是，**全疗程检出的独有 NART 应答数与"预测并被筛查的新肽数"无关（Fig 2d）**——即"文库做多大"不决定"T 细胞认多少"。
- **互补读法**【推断】：TMB 给出**上限**（可用于识别的新抗原池有多大），NART 广度给出**兑现率**（池中有多少真被 CD8 识别并扩增）。二者不是同一条尺子的粗细两端，而是**两个序贯环节**；任一单独使用都会系统性误判：高 TMB + 未被点燃（基质/抑制型 TME）→ 不应答；低 TMB → 识别广度在生物学上被封顶。

### 2. 时相分工："上限"与"是否被点燃"（互补逻辑 B）

| 读数 | 时相 | 该文结果 | 证据性质 |
| --- | --- | --- | --- |
| 预处理 NART 数 | 基线 | **与最佳 RECIST 无关联**【核 p3】 | 静态细胞学读数，零信息 |
| 3 周 NART 绝对数 | 治疗中 | DC vs PD **p = 0.067（未达显著）**【核 p3】 | 单时点截面，弱 |
| **ΔNART（基线 → 3 周）** | 治疗中（变化量） | DC vs PD **p = 0.012**；CR vs PD **p = 0.022**【核 p3】 | 动态变化量，唯一稳定信号 |
| SEF / ΔSEF | 治疗中 | 绝对值与变化**均无关联**【核 p3】 | 频率读数，阴性 |

> [!summary] 时相结论
> 在**同一批患者身上**，静态 NART 数无信息、动态 ΔNART 有信息【核 p3】。这条内部对照比任何跨文比较都更有力：它证明"动态"不是同一指标的另一种表述，而是**另一层信息**。因此 Boll 的基线模型（AUC 0.761 / 外部 0.764【页】）与 Holm 的 3 周读数在逻辑上是**串行**的——前者回答"谁可能应答"，后者回答"谁正在被点燃"。

### 3. 功效与代理量精度（互补逻辑 C）

- Holm 的 n = 24（PD 13 vs SD/PR/CR 11）【核 p3】；Boll 的可判 RECIST 队列为 466 例【核 p2】。在 24 例中检测 TMB 的效应不显著（p = 0.21）与"TMB 无生物学作用"是两件事【推断】。同理，Boll 的 **neuronal 62.5% 也只有 10/16**【页】。
- 反向也有边界：Boll 的完整模型 AUC 0.761 意味着仍有约四分之一的信息未被解释【页】【推断：这部分残差**很可能**含识别失败与非肿瘤宿主因素，但原文未做该分解，本库无以证实】。
- 因此正确的跨文表述是：**"亚克隆负荷在转移性大样本中更强，但在小而纵向的识别研究中未能复现"**，而不是"TMB 有用/无用"。

### 4. 一条共同的过滤层（互补逻辑 D）

Holm 的预处理肿瘤 RNA 程序【页】：高 NART 组高表达 **CD3D / PPARG / TNFSF15**（T 细胞活化/分化相关），GO 富集指向 TCR 复合体与抗原呈递；低 NART 组（与 PD 患者重叠）高表达 **FN1 / ITGA5 / COL3A1**（与差生存相关）与 **CXCL5**（血管生成）。

这与另外两文同向：
- Boll 的负向特征正是 **TGF-β / Stroma-EMT / CCND1 表达**【页】；
- Robertson 的 S5 是 **CAF 排斥**、S1 是 **FGFR3 通路 + KDM5B regulon 抑制免疫基因网络**【核 p2】【页】。

**合起来的因果链**【推断】：突变供给 →（被激活程序放大）→（被基质/抑制程序衰减）→ 是否真的在血中被点燃。TMB 只测量链条第一段，所以它单独使用时中等（AUC 0.678）；Boll 的模型之所以能从 0.678 提到 0.761，靠的正是把**过滤层的读数**（M1、APOBEC、IFN-γ、CD8、TGF-β、Stroma-EMT、CCND1）与临床变量一起建模【页】。Holm 则把链条**最后一段**单独测出来并证明它与前段不冗余（Fig 2d）【核 p3】。

### 5. 不能互补的地方：口径不重叠

| 口径项 | Boll【核 p2】 | Holm【核 p3】 | 后果 |
| --- | --- | --- | --- |
| 阳性组定义 | R = CR + PR | 疾病控制 = SD + PR + CR | **Holm 阳性组多含 SD**；Boll 的 R ⊂ Holm 的 DC |
| 阴性组定义 | NR = PD | PD | 大体一致 |
| 中间态 | SD / NE **排除** | SD 并入阳性组 | 同一名"仅 SD"患者在两文中分属"排除"与"阳性" |
| 生存类终点 | 正文 p1–2 未见 OS/PFS 分析，模型输出为 RECIST【核 p1–2】【页】 | DCB（PFS > 6 个月）分组**无差异**；PFS/OS 仅趋势【核 p3】【页】 | 两文都**没有**标志物—OS 的阳性证据 |
| 分析单位 | 患者 | 患者-时点（85 例次样本、148 个 NART 应答、24 例患者）【核 p2/p3】 | "n" 不可直接比较 |

> [!warning] 因此，"TMB 与 ΔNART 互补"这一表述必须带三个限定
> (a) 二者互补于**解释结构**（供给 + 兑现），不互补于**同一终点**（Boll 的 R 与 Holm 的 DC 不同构）；
> (b) 二者的**样本不独立**嫌疑未排除（Holm 队列 ref 19 未确认；本库推断其可能与 Boll 的 atezolizumab 队列同源）【核 p2】【推断】；
> (c) 三文都没有把"基线静态特征 + 3 周动态读数"放进**同一患者的联合模型**——这正是把三维度合成一个预测器的关键实验，目前不存在【页】。

### 6. 决策门图（按临床问题选层，而不是按"哪个标志物更强"选层）

```mermaid
flowchart TD
    Q1{"临床场景？"}
    Q1 -->|"晚期/转移性<br/>单药 ICI：谁可能应答"| A["维度 A（Boll）<br/>基线整合模型 AUC 0.761 / 外部 0.764<br/>仅覆盖 466/707 可判 RECIST 者"]
    Q1 -->|"局限 MIBC<br/>新辅助 ICI：能否 pCR"| B["维度 B（Robertson）<br/>S2/S3 pCR 47%/63% vs S1/S4 15%/25%<br/>p=0.016 未校正，S4 仅 8 例"]
    Q1 -->|"治疗已启动<br/>是否被点燃"| C["维度 C（Holm）<br/>3 周 ΔNART 广度 + CD39⁺ 表型<br/>n=24、未校正 p、方法门槛高"]
    A --> X["禁止跨门换算：<br/>pCR ≠ RECIST ≠ 疾病控制 ≠ PFS/OS<br/>亚型名必须带分类器"]
    B --> X
    C --> X
    D["正确用法：A/B 定『上限』（先验概率）<br/>C 定『兑现』（治疗中验证）<br/>联合模型尚未存在"] --> X
```

## Wiki Lint 004

### L1 · 三文献终点与口径冲突表

| 口径维度 | Boll 2025（晚期 meta） | Robertson 2023（PURE01 新辅助） | Holm 2022（mUC 外周血） | 冲突性质 |
| --- | --- | --- | --- | --- |
| **场景 / 治疗线** | 晚期/转移性，六队列，抗 PD-1/PD-L1【核 p1–2】 | 局限 MIBC，一线新辅助 pembrolizumab ×3 → 膀胱切除（NCT02736266）【核 p2】 | 转移性 mUC，单药 atezolizumab（"previously reported cohort"，ref 19）【核 p2】 | 分期 + 治疗线 + 药物三重不同 |
| **入组 N** | **707** 例下载【核 p2】 | **143** 例治疗【核 p2】 | **24** 例患者【核 p2】 | 规模差约 30 倍 |
| **可评估 N** | **466** 可判 RECIST（163 R / 303 NR）；RNA 420、TMB 378、完整模型 205【核 p2】【页】 | **82** 预处理可评估（占 114 总体队列）；基因集比较用 CR 30 vs NR 33【核 p2】 | **24** 例；**3 周时点仅 22 例有样本**；样本 85 例次（原文句子含混）【核 p2–3】 | 可评估率 66% / 57% / 100%，且分母逐年不同 |
| **终点定义** | RECIST：CR+PR = R，PD = NR，**SD/NE 排除**【核 p2】 | 病理：CR = (y)pT0N0、PR = ≤pT1N0（含 CIS）、NR = ≥pT2 或 N+【核 p2】 | 最佳 RECIST；疾病控制 = SD + PR + CR【核 p3】 | **三种终点不可换算** |
| **阳性组构成** | CR + PR | pCR（CR）；部分分析用 CR+PR | SD + PR + CR | **Holm 阳性组含 Boll 排除的 SD** |
| **被丢弃的中间态** | SD、NE | ≥pT2 中的"微小残留"被并入 NR | SD 被并入阳性组 | 三文都无法预测"稳定/微小残留"这一档 |
| **生存类终点** | 正文 p1–2 未见 OS/PFS 分析；模型输出为 RECIST AUC【核 p1–2】【页】 | **RFS**（Fig 1c log-rank **p = 0.026**）；2 年复发 S1 27%/S4 38% vs S2 7%/S3 5%【核 p2–3】 | **DCB（PFS > 6 个月）分组无差异**；PFS/OS 仅趋势【核 p3】【页】 | 唯一显著生存关联由 pCR 绑定 → 无法区分 ICI 特异效应与 pCR 固有预后【推断】 |
| **时相** | 仅基线【页】 | 仅基线（另有术后 S6/S7 图谱）【页】 | 基线 + 3 周 + 长期（6 例 >231 周）【核 p2–3】 | 静态 vs 动态 |
| **测量基质** | 肿瘤 DNA（WES/panel）+ RNA【核 p2】 | 肿瘤 RNA + DSP 空间蛋白 + 突变【核 p2–3】 | **外周血 PBMC 功能性 multimer 读数** + 预处理肿瘤 RNA【核 p2–3】 | 组织 vs 外周血（**最易被混读的一处**） |
| **分析单位** | 患者 | 肿瘤样本（含 27 对前/后配对）【核 p2】 | 患者-时点（148 个 NART 应答、85 例次样本）【核 p3】 | "n" 的口径本身不同 |
| **p 值性质** | 部分校正（ARHGEF12 adjusted p = 0.015）【核 p2】；其余未逐项声明 | Fig 1 图内**明示 "Uncorrected"**：CR **p = 0.016**、PR 0.57、NR 0.0014、CPS(PD-L1+) **6.9×10⁻⁴**、性别 0.690【核 p3】；正文另报 PD-L1 vs 病理结局 Pearson **p = 0.011**（来自补充图 2e）【核 p2】 | Fig 1c/1d 用 Mann–Whitney（p = 0.21 / 0.12）；DC vs PD ΔNART p = 0.012、CR vs PD p = 0.022、3 周 p = 0.067；**未见多重校正声明**【核 p3】 | 三文 p 值不可同等当量 |
| **同一标志物读数（TMB）** | 显著；亚克隆 TMB OR 1.55 > 克隆 1.24【核 p2】 | 与亚型 p = 0.49、与 pCR p = 0.10【页】 | **p = 0.21（NS）**【核 p3】 | 典型"同一标志物三读数" |

> [!warning] L1 的最重要新发现（本轮直接核验所得）
> **(a) Robertson 的 PD-L1 存在两个不可并用的读数**：Fig 1 图内 CPS(PD-L1+) 组间检验 **p = 6.9×10⁻⁴**（并标注 Uncorrected），正文另引补充图 2e 的 Pearson **p = 0.011**【核 p2–3】。两者是不同检验（组间 CPS 分类 vs 连续表达与结局相关），**不能互相替代或取其一**。
> **(b) 三文的"阳性组"不是同一个集合**：Boll 的 R = CR+PR（SD 排除）【核 p2】；Holm 的 DC = SD+PR+CR【核 p3】。任何"两文都在预测应答"的合述都需注明 **Boll 的阳性组是 Holm 阳性组的真子集**。
> **(c) 三文的"n"不可通约**：707→466（患者）、143→82（肿瘤样本）、24→85 例次/148 应答（患者-时点）【核 p2–3】。"事件数/样本量"式的跨文比较在本库中应一律禁止。

### L2 · 全库未读补证缺口

| 文献 | 未读范围（本轮确认） | 最值得补读的一处 | 补读后会改变本库哪条结论 |
| --- | --- | --- | --- |
| [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) | Supp Figs 1–18、Tables 1–5、Data 1、Source Data（均不在 PDF 内）；PDF 正文 p3–15 中 Fig 2/3/5 未逐点图像核对【页】 | **Supp Fig 4**（lncRNA 特征逐队列显著性） | 决定 lncRNA 特征能否作为独立指标（正文只在合并层面 p = 0.017，逐队列仅 IMvigor210 显著） |
| | | Supp Figs 13–14（亚型决策树） | 决定 LumP 的"PD-1 高 / Stroma-EMT 低"规则能否外推（本库目前只记作探索性规则） |
| [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md) | **PDF p13–19**（Methods 后续统计、突变调用、分类器构造、参考文献、利益声明）；Supp Figs 1–11、Data 1–19【页】 | **Supp Data 1 / Data 3** + Supp Fig 2e | 决定"本亚型与病理应答的关联强于既有分型"与"82 例代表 114 例"这两条**仅属正文陈述**的主张是否成立；并补齐 PD-L1 p = 0.011 的原始检验口径 |
| | | Supp Figs 5–6（ABACUS 中 FGFR3/CCND1 富集确认） | 为 FGFR3 跨文冲突提供第四方证据（Boll 否定 / Robertson 肯定 / ABACUS 部分确认） |
| [Holm 2022](neoantigen-cd8-peripheral-muc-2022.md) | **PDF p10–17**（Discussion 后半、Methods 细节、参考文献、致谢、利益声明）；Supp Figs 1–6、Table 1、Source Data【页】 | **p9 被页界截断的 MCP-counter 免疫亚群结果** | 是把维度 C 接进 Robertson 亚型字典（S1–S5）的**唯一接口**；缺它则"高 NART 组 ≈ S2/S3"永远只能算基因层假设 |
| | | **p13–17 的参考文献 ref 19** | 决定队列同源性（Holm 的 NCT02108652 是否即 Boll 的 IMvigor210/atezolizumab 队列）→ 决定"独立验证"表述能否成立 |
| | | Supp Fig 4e–h（DCB / PFS / OS） | 决定"ΔNART 绑定 RECIST 而非长期获益"这一限定的强度 |
| **全库层面** | — | 无 | 本库仍缺：(a) 同一队列 pCR + RECIST 双终点对照；(b) 化疗/ADC（EV-pembro）联合背景下"激活态浸润"是否仍预测应答；(c) 基线静态 + 3 周动态的**联合模型**；(d) 表达亚型分类器在 FFPE 小活检上的前瞻可行性 |

> [!warning] 本轮已读 / 未读的精确边界
> - **本轮直接读取**：`BLADPDF1` **text p1–2**、`MIBCPDF2` **text p2–3**、`NEOAGPDF` **text p2–3**（均以 `mode: "text"`，无图像渲染）。
> - 因此 Boll 的 AUC（0.678 / 0.747 / 0.761 / 0.764）、亚型 R/NR 计数、CD8/TGF-β 39.7% vs 52.4%；Robertson 的 TMB p = 0.49 / p = 0.10、S5 空间/CAF 证据、ABACUS 的 S1 CR 18%；Holm 的 SEF/DCB/PFS 读数与表型面板——**全部引自本库三篇知识页的既有核验记录（【页】）**，本轮未重读其原页。
> - Lint 结论因此分两级：**版本与页数核验、三条口径冲突的原文定义**属本轮直接证据；**具体效应量与 p 值**依赖知识页记录。

### L3 · `wiki/index.md` 索引一致性检查

| 检查项 | 结果 |
| --- | --- |
| 目录/索引覆盖 | `wiki/` 现有 7 个文件（3 知识页 + 1 概念页 + 本页 + index + log）；index 已覆盖前 4 篇内容页，**无遗漏页面**；本轮新增本页后需同步（已同步，见下） |
| 来源侧清点 | `sources/library-1/` 与 `archive/sources/library-1/000000000001-noncs20261208/` 均只有 6 个目录（3 条目 + 3 附件 PDF），**无"库内已有但未编入"的残留条目** |
| PDF 版本一致性 | 本轮实测 `BLADPDF1` = `sha256:262a9acf…561b93f`、`MIBCPDF2` = `sha256:7e88b661…4baac4b3a1`、`NEOAGPDF` = `sha256:74f313cc…782134`，与 index「PDF 版本核验」段记录**逐字一致**；`totalPages` 实测 **15 / 19 / 17**，与 index 及三篇知识页一致 → **无版本漂移、无附件错配** |
| 缺陷 1（结构不对称） | index「交叉文献矛盾与版本核验」列 **7 条**跨文冲突，而概念页引用纪律为 **8 条**；index 缺「p 值性质（未校正）」这一条（虽在待办段以零散形式提及） |
| 缺陷 2（分母混用） | index 在「三维度速查」与主表混用 **707**（下载）与 **466**（可判 RECIST），并非每处都标注"入组 vs 可评估"，易被读成同一分母 |
| 缺陷 3（二手引用未标注） | index 未说明概念页 `sources_meta` 只覆盖 NEOAG 两文件（Boll/Robertson 读数为**经知识页转引**），读者可能误以为概念页直接核验了三份 PDF |
| 缺陷 4（待办未闭环） | index 待办写"需读 Holm p2 的 ref 19"以确认队列同源性；**本轮已读 p2，该处仅写 "previously reported cohort … (ref 19)"，未复述注册号** → 缺口**仍未闭环**，需 p1 摘要或 p13–17 的参考文献列表 |
| 已修正项复核 | index 已注明 `NEOAGPDF` 由"19 页"笔误更正为 **17 页**，与实测一致；`BLADPDF1`（15 页）、`MIBCPDF2`（19 页）无错配 → 复核通过 |

### L4 · 本次未执行 / 环境说明

- **未调用 `zotwiki_refresh_workspace`**；本轮全部证据来自当前已导出的 `000000000001-noncs20261208` 代（`archive/sources/` 与 `sources/` 同构）。
- 未读取 `wiki/` 之外的任何文件；未修改任何 Zotero 条目字段（仅按用户要求为 `BLADDER1` 追加语义标签）。
- 概念页 `sources_meta` 只声明 NEOAG 两文件，故本页在引用 Boll/Robertson 读数时统一标【页】，不把它们当作本轮直接 PDF 证据。

## 范围与局限

> [!warning] 本页的边界
> - **直接证据仅覆盖 3 份 PDF 的 6 页文本**（Boll p1–2、Robertson p2–3、Holm p2–3，`mode: text`，无图像渲染）。所有标记为【页】的数值、所有亚型计数与图像读数均来自本库三篇知识页的既有核验记录，本页未重复读取那些页。
> - **两个研究问题的回答中，凡涉及"为什么"的因果解释均为【推断】**：pCR vs RECIST 的敏感性差异、"标签混合稀释"的定量解释、"Boll 的 LumInf 混有 S5 式肿瘤"的类比、AUC 0.761 残差含识别失败——这些是跨文推理，不是任何单一原文的陈述。三文均未做同队列双终点对照或跨维度联合建模。
> - **同源性风险会削弱本页第二条结论**：若 Holm 的 24 例确为 Boll 某队列的嵌套子研究，"静态与动态互补"应改述为"同队列不同测量层的分工"，且 Holm 的 TMB 负结果只是子集功效现象。该点**未确认**（ref 19 未读）。
> - **未做**：跨文数值的重复核验（除上述 6 页）、补充材料读取、`zotwiki_refresh_workspace` 刷新、任何 Zotero 字段改写（标签除外）。

## 覆盖度

| 本次任务的单元 | 本页去向 |
| --- | --- |
| 读取 index / 三篇知识页 / 概念页 | 全部本上下文读完（各页 contentHash 记录于 L3 与 log） |
| Q1：免疫浸润与亚型预测为何在两队列格局不同 | 「研究问题一」5 层分解（口径 / 聚合粒度 / 抑制共程序 / 样本量 / 治疗与取样）+ 证据链 Mermaid |
| Q2：静态 TMB 与 ΔNART 如何互补 | 「研究问题二」4 条互补逻辑 + 1 条不可互补 + 决策门 Mermaid |
| Lint：终点与口径冲突（RECIST vs pCR vs OS/PFS） | L1 冲突表（12 行 × 3 文献）+ 3 条新发现 `> [!warning]` |
| Lint：基线组织 vs 治疗后外周血 | L1「测量基质」行 + 研究问题二第 2 节时相表 |
| Lint：入组 N vs 可评估 N | L1「入组 N / 可评估 N」两行 + L1 新发现 (c) |
| Lint：未读补证缺口 | L2 表（3 文献 + 全库层）+ 精确已读边界 `> [!warning]` |
| Lint：index 一致性 | L3 表（7 个检查项，含 4 项缺陷与 1 项复核通过） |
| 本篇写入 + index 更新 + log 追加 + Zotero 标签 | 见 [index.md](index.md)、[log.md](log.md)；`BLADDER1` 追加 `跨文献主线`、`口径冲突` |
| 未纳入本页 | 三篇文献的方法学/突变调用细节（各自知识页已承载）；补充材料（未读）；概念页的三维度矩阵与亚型字典（不重复，仅链接） |

## 来源

- [BLADDER1 条目元数据](../archive/sources/library-1/000000000001-noncs20261208/BLADDER1/item.json) — libraryID 1 / itemKey BLADDER1，Nat Commun 2025;16:1213，DOI 10.1038/s41467-025-56462-0；read scope: metadata
- [bladder-immunotherapy-2025.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/BLADPDF1/item.json) — libraryID 1 / attachmentKey BLADPDF1 / parentItemKey BLADDER1，totalPages 15；PDF contentHash `sha256:262a9acf2158c9b4f56f65e49054ebce9cd176b4b03a1bbd97451b6c1561b93f`；**text_pages 1–2**（本轮直接核验）
- [MIBC2023 条目元数据](../archive/sources/library-1/000000000001-noncs20261208/MIBC2023/item.json) — libraryID 1 / itemKey MIBC2023，Nat Commun 2023;14:2126，DOI 10.1038/s41467-023-37568-9；read scope: metadata
- [mibc-neoadjuvant-ici-2023.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/MIBCPDF2/item.json) — libraryID 1 / attachmentKey MIBCPDF2 / parentItemKey MIBC2023，totalPages 19；PDF contentHash `sha256:7e88b6612987375850606b25defed290731ca3547b459f9872712d4baac4b3a1`；**text_pages 2–3**（本轮直接核验）
- [NEOAG2022 条目元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json) — 条目投影（libraryID 1 / itemKey NEOAG2022，Nat Commun 2022;13:1935，DOI 10.1038/s41467-022-29342-0）；read scope: metadata；身份以附件记录的 parentItemKey 为准
- [neoantigen-cd8-muc-2022.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json) — libraryID 1 / attachmentKey NEOAGPDF / parentItemKey NEOAG2022，totalPages 17；PDF contentHash `sha256:74f313ccceb251d08570285717cc1f419f682726421b22da250bb0e858782134`；**text_pages 2–3**（本轮直接核验）
- 本 wiki 内转引（本上下文已读，非本轮 PDF 证据）：[膀胱癌 ICI 六队列 meta（Boll 2025）](bladder-cancer-immunotherapy-meta-2025.md)、[新辅助 MIBC 表达亚型（Robertson 2023）](mibc-neoadjuvant-ici-subtypes-2023.md)、[外周血新抗原 CD8 应答（Holm 2022）](neoantigen-cd8-peripheral-muc-2022.md)、[三维度概念页](concept-urothelial-ici-biomarkers.md)、[索引](index.md)
