---
{
  "title": "尿路上皮癌 ICI 生物标志物三维度整合：基线肿瘤 DNA/RNA · 新辅助分子亚型 · 治疗后外周血功能性新抗原 CD8 T 细胞动态（Boll 2025 · Robertson 2023 · Holm 2022）",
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

# 尿路上皮癌 ICI 生物标志物三维度整合

本页是跨文献概念页，把三次 Ingest 的三篇研究放到**同一坐标系**里：三篇各自只覆盖一个**维度**——基线肿瘤静态组学（[Boll 2025](bladder-cancer-immunotherapy-meta-2025.md)，466 例可判 RECIST 的晚期队列）、基线肿瘤表达亚型（[Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md)，82 例新辅助 MIBC 的 PURE01 队列）、以及**治疗后外周血功能性新抗原 CD8⁺ T 细胞动态**（[Holm 2022](neoantigen-cd8-peripheral-muc-2022.md)，24 例 atezolizumab mUC 的纵向 multimer 筛查）。本页不引入这三篇之外的新证据；Boll/Robertson 的具体读数引自各自的 wiki 知识页（其 PDF 证据范围见各页 `> [!warning]`），Holm 的读数来自本轮新读的 PDF p1–9 + p6/p7 图像。

> [!summary] 本页主张（经第三次 Ingest 修订）
> - **三个维度不是三个候选，而是三段链条**：维度 A（基线 DNA/RNA 静态特征）回答"肿瘤有没有足够的可识别靶点与激活程序"；维度 B（表达亚型）回答"这些程序在个案里落在哪一类"；维度 C（治疗后外周血 NART 动态）回答"**免疫检查点阻断后，T 细胞是否真的被点燃并识别了这些靶点**"。任一层单独使用都会系统性高估或低估应答。
> - **"负荷 ≠ 识别"是三维度整合后最硬的结论**：Boll 的 TMB（AUC 0.678）、新抗原计数（错义来源 22.5 vs 12）都是**供给侧代理量**；Holm 在同一疾病设置下实测识别侧，发现 NART 数与预测新肽数无关（Fig 2d）、TMB 与结局无关（p = 0.21）、预测新抗原条数与结局无关（p = 0.12）。供给侧的预测力在 n = 24 时归零、在 n = 466 时成立——这更可能是**统计功效差异 + 代理量稀释**，而非生物学矛盾（详见冲突清单第 1 条）。
> - **"浸润"必须改写成"可被激活的浸润"**：Boll 的免疫浸润 TCGA 亚型 Ba/Sq 与 LumInf 应答 31%（≈ 全体 33%），Robertson 的激活态浸润 S2/S3 为 pCR 47%/63%，Holm 的高 NART 组预处理肿瘤高表达 CD3D/PPARG/TNFSF15。三者共同支持的表述是"**激活程序 + 可扩增的克隆空间**"，而非任何"免疫细胞多"的粗标签。
> - **动态与频率的分离**（Holm 独有）：ΔNART 广度 DC vs PD **p = 0.012**、CR vs PD **p = 0.022**；但 3 周绝对 NART 数仅 p = 0.067，SEF/ΔSEF 全 NS，且按 DCB（PFS > 6 个月）分组无差异。**"广度"是这篇唯一稳定的读数，"频率"和"PFS 分组"都不是**——这提醒引用者不要把"血里新抗原 T 细胞变多"简化成"频率升高"。
> - **可操作分层（本页推断）**：新辅助决策优先维度 B（亚型 + 免疫类别）；晚期/转移性决策优先维度 A 的整合模型（AUC 0.76，跨队列稳定）；若需在治疗早期验证"是否点燃"，只有维度 C 提供了可测读数（3 周窗口 + CD39 表达），但其证据强度目前仅 n = 24、未校正 p，不可作为临床决策依据。

## 三维度对比矩阵

| 比较维度 | **A · 基线肿瘤 DNA/RNA 静态组学**（[Boll 2025](bladder-cancer-immunotherapy-meta-2025.md)） | **B · 新辅助表达亚型 + 免疫类别**（[Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md)） | **C · 治疗后外周血功能性 NART 动态**（[Holm 2022](neoantigen-cd8-peripheral-muc-2022.md)） |
| --- | --- | --- | --- |
| **队列与设置** | 六独立队列整合；707 例下载、**466 例可判 RECIST**（163 R / 303 NR）；转移性/晚期；抗 PD-1/PD-L1 | 82 例 **PURE01** 预处理 MIBC；pembrolizumab ×3 → 膀胱切除；pCR 37%（30/82）、PR 23% | 24 例 mUC（NCT02108652）；单药 atezolizumab；PD 13 / SD 4 / PR 2 / CR 5；6 例随访 >231 周 |
| **时相** | **仅基线** | **仅基线**（另有术后 S6/S7 图谱） | **基线 + 治疗中（3 周为主，兼 9/20–29/49–73/156–166 周）+ 长期（231+ 周）** |
| **测量层** | DNA（突变、CNA）+ RNA（GSVA/lncRNA 程序）+ 临床变量 → 随机森林 | 肿瘤 RNA（五表达亚型）+ DSP 空间蛋白 + 突变 | **功能性细胞层**（患者个体化 neopeptide 文库 + DNA barcode pMHC multimer 筛查 NART；6,237 条新肽）+ 流式表型 + 预处理 RNA |
| **结局口径** | RECIST 应答；模型 AUC（内部 0.761 / 外部 0.764） | pCR（ypT0N0）+ 2 年复发/RFS（log-rank p = 0.026） | **Best RECIST 疾病控制（SD+PR+CR）**；DCB（PFS > 6 个月）与 PFS/OS 仅作次级，均未达显著 |
| **① 突变/新抗原轴** | **最强单特征**：TMB AUC 0.678、Gini 0.217；亚克隆 TMB OR 1.55 > 克隆 1.24；APOBEC 3.45 vs 2.85；错义来源新抗原 22.5 vs 12 | **弱**：TMB 与亚型 p = 0.49、与应答 p = 0.10；但应答者 DDR 突变更多（ATR、KMT2A、FANCD2、CDK12、PALB2） | **中性**：TMB p = 0.21、预测新肽数 p = 0.12；且 **NART 数 vs 文库大小无关联（Fig 2d）**；克隆性无偏好（p = 0.4，但 92% 文库为克隆突变） |
| **② 免疫激活轴** | 正向且为"超越 TMB"的增量（M1 Gini 0.109、APOBEC 0.106、IFN-γ 0.053、CD8 0.050）；lncRNA 特征仅合并层面显著 | **主轴**：S2/S3 上调 IFN-α/IFN-γ + APM；高 ImmuneScore、高 T/CTL/B/mDC；空间上 CR 的 TME 更趋一致 | 预处理 **CD3D/PPARG/TNFSF15** 高 → 3 周 NART 更多；GO 富集指向 TCR 复合体与抗原呈递；**但未做亚型归属** |
| **③ 抑制/基质轴** | 负向：CCND1 Gini 0.063、TGF-β 0.063、Stroma/EMT 0.055；**CD8 高 + TGF-β 高 39.7% vs CD8 高/TGF-β 低 52.4%（p = 0.0479）** | 负向分机制：S5 CAF 间质排斥（OR 50%，但复发仅 7%，T 细胞在瘤外）；S1 KDM5B regulon 抑制 IFN/TLR4-NFκB + FGFR3 突变 35%；S4 MYC/DDR；S2 内非应答者 IDO1 高 | 低 NART 组预处理肿瘤高表达 **FN1/ITGA5/COL3A1**（与差生存相关）+ **CXCL5**（血管生成）；未做空间/亚型层 |
| **④ 临床变量** | ECOG ≥ 1（p = 0.006）、肝转移（p = 0.001）进入完整模型（AUC 0.761 vs 0.747） | 未纳入模型（新辅助人群本身以可切除 MIBC 为主） | 未纳入模型；仅以 RECIST 分组，无 ECOG/转移部位分层 |
| **最强信号 / 效应量** | 整合模型 AUC 0.761（N = 205）；外部 JAVELIN 0.764（N = 123） | 免疫类别 → pCR 47%/63% vs 15%/25%（p = 0.016）；RFS log-rank p = 0.026 | **ΔNART 广度：DC vs PD p = 0.012；CR vs PD p = 0.022**；三阳 Ki67⁺PD-1⁺CD39⁺ 细胞在 PD 组**完全缺失** |
| **主要失败模式 / 负结果** | neuronal 62.5% 为唯一显著偏高亚型；CNA（CCND1 扩增）与应答无关；逐队列 lncRNA 只 IMvigor210 显著 | ABACUS 分子程序一致但应答下降；IMvigor010 p = 0.046 未校正；S5 高应答但低复发（结局不一致） | 3 周 NART 绝对数 p = 0.067（未达显著）；**SEF 与 ΔSEF 全 NS**；**DCB 分组无差异**；PFS/OS 仅趋势 |
| **可迁移上限** | 跨六队列稳定，但仅覆盖基线；需要 WES+RNA | 单一前瞻队列（+2 外部分子验证），分类器依赖 FFPE 可行性 | **n = 24、单中心、单药**、p 未校正、无多变量模型；方法门槛极高（个体化文库 + barcode multimer） |

### 同一标志物在三个维度里的读数

| 标志物 | 维度 A（Boll） | 维度 B（Robertson） | 维度 C（Holm） | 三维度读法 |
| --- | --- | --- | --- | --- |
| **TMB** | 最强单特征（AUC 0.678） | 与亚型 p = 0.49、与 pCR p = 0.10 | **p = 0.21（NS）** | 只在最大样本的转移性队列成立；是"上限"而非"开关" |
| **新抗原条数** | 正向特征（22.5 vs 12） | 未建模 | **p = 0.12，且与 NART 数无关** | **供给侧代理量**，不能替代识别侧读出 |
| **克隆性** | **亚克隆 TMB 更强**（OR 1.55 vs 1.24） | 未涉及 | **无偏好（p = 0.4）**，但受 92% 克隆文库限制 | 冲突未解，Holm 的负结果可能是功效问题而非生物学 |
| **IFN-γ / APM / 免疫浸润** | 正向但被 TGF-β 稀释（CD8⁺TGF-β 高 39.7% vs CD8⁺TGF-β 低 52.4%，p = 0.0479） | S2/S3 定义性程序（pCR 47%/63%） | CD3D/TNFSF15 高 → NART 更多 | **三文同向**：这是唯一被三篇同时支持的轴 |
| **TGF-β / 基质 / CAF** | 负向（Gini 0.055–0.063） | S5 排斥、S1 FGFR3/KDM5B | FN1/ITGA5/COL3A1/CXCL5 高 | **三文同向**：基质型 TME 在任何时相读数都指向差结局 |
| **CD39** | 未涉及（仅在抑制机制叙述里提 IDO1） | 未涉及 | **NART vs VART 预处理 p = 0.007、治疗后 p = 0.018；DC 组内 p = 0.013/0.041** | 维度 C 独有：把"抗原暴露过的 T 细胞"从旁观者里分出来 |
| **PD-L1 / PD-1** | 应答者更高，但在浸润亚型内与应答无关 | PD-L1(+) 在 S2/S3 更高（Pearson p = 0.011），但 ABACUS 中与 TMB/PD-L1 无关 | PD-1⁺ NART 在 DC 组更高（基线 p = 0.02、3 周 p = 0.028） | 是伴随读数，不是跨场景开关 |
| **结局读数** | RECIST + AUC | pCR + RFS | RECIST 疾病控制（DCB/PFS/OS 均不显著） | **三者不可换算**：pCR ≠ RECIST ≠ PFS |

## 四条轴在三篇中的证据归属

| 轴 | 机制含义 | [Boll 2025](bladder-cancer-immunotherapy-meta-2025.md) | [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md) | [Holm 2022](neoantigen-cd8-peripheral-muc-2022.md) |
| --- | --- | --- | --- | --- |
| ① 突变/新抗原负荷 | 可被识别的靶点数量 | 正向、最强单轴 | 弱/不显著（DDR 突变例外） | **中性**：供给量不预测，识别量才预测 |
| ② 免疫激活程序 | 效应细胞能否被点燃 | 正向增量 | 正向主轴 | 预处理激活基因 → 可扩增性；表型 Ki67⁺PD-1⁺CD39⁺ |
| ③ 抑制/基质程序 | 效应细胞被排除/耗竭 | 负向 | 负向（分 4 种机制） | 负向（基质/血管生成基因型） |
| ④ 临床变量 | 宿主与肿瘤动力学 | 显著（ECOG、肝转移） | 未纳入 | 未纳入 |

> [!note] 一条被三篇同时"降级"的标志物：PD-L1
> Boll：应答者 PD-1/PD-L1 更高，但**在免疫浸润亚型内与应答无关**。Robertson：PD-L1(+) 与病理应答相关（p = 0.011），但 **ABACUS 验证队列中"应答与 TMB 或 PD-L1 无关"**。Holm：把 PD-1 当作**NART 表型读数**（DC 组 NART 的 PD-1⁺ 更高），而不是肿瘤 IHC 的预测变量。
> 三文合并读法：PD-L1/PD-1 是**免疫激活轴的伴随读数**，其预测力被所在亚型/炎症背景吸收；作为跨场景单一开关在三篇中均不成立。

## 亚型字典：A/B 两文之间的换算（以及为什么 C 无法接入）

| Robertson 亚型（PURE01，n） | 免疫类别 | pCR | 2 年复发 | TCGA/Lund/MDA/cMIBC 归属 | 对应的 Boll TCGA 亚型及应答率 | 换算陷阱 |
| --- | --- | --- | --- | --- | --- | --- |
| S1 LumE（26，32%） | 沙漠 | 15% | 26%（正文 27%） | TCGA luminal/LumP（24/26）、Lund Uro | LumP 35.6% | 同为 luminal 谱系，应答差 20 个百分点 |
| S2 LumR（15，18%） | 浸润 | 47% | 7% | TCGA LumP、Lund GU/Uro | LumP 35.6%（LumInf 31%） | "LumP"在 A/B 两文含义不同（程序 vs 谱系） |
| S3 ImmBas（19，23%） | 浸润 | 63% | 5% | cMIBC/MDA basal（Ba/Sq） | Ba/Sq 31% | 同一 basal 标签，63% vs 31% |
| S4 MycU（8，10%） | 沙漠 | 25% | 38% | TCGA luminal 或 **neuronal**；Lund SC/NE-like | Neuronal 62.5% | **同标签反向**，两侧样本 ≤16 例 |
| S5 StroR（14，17%） | 排斥 | OR 50% | 7% | Lund Mes-like、TCGA LumInf、MDA p53-like | LumInf 31% | 两文都指向"基质拖累"，但 S5 复发很低 |

**维度 C 为何不能进这张表**：Holm 2022 用的是预处理 RNA-seq 的**差异基因 + MCP-counter**，未做任何亚型分类器归属（p9 处 MCP-counter 的免疫亚群结果还被页界截断），因此"高 NART 组"无法映射到 S1–S5。只能做**基因层对齐**：高 NART 的 CD3D/PPARG/TNFSF15 ↔ S2/S3 的 T 细胞/APM 程序；低 NART 的 FN1/ITGA5/COL3A1 ↔ S5 的 CAF/间质程序。这是一个**待验证的假设**，不是已证实的映射。

## 证据机制图（三维度 + 判定门）

```mermaid
flowchart TD
    subgraph A["维度 A · 基线肿瘤 DNA/RNA 静态组学（Boll 2025）"]
        A1["① 突变/新抗原供给<br/>TMB · 亚克隆 · APOBEC · non-stop"]
        A2["② 表达程序<br/>IFN-γ · APM · CD8 · M1 ↑"]
        A3["③ 抑制/基质<br/>TGF-β · Stroma-EMT · CCND1 · FGFR3 ↓"]
        A4["④ 临床<br/>ECOG ≥ 1 · 肝转移"]
    end
    subgraph B["维度 B · 基线表达亚型（Robertson 2023）"]
        B1["S2 / S3 激活态浸润<br/>pCR 47% / 63%"]
        B2["S1 / S4 免疫沙漠<br/>pCR 15% / 25%"]
        B3["S5 CAF 排斥<br/>OR 50% · 复发 7%"]
    end
    subgraph C["维度 C · 治疗后外周血功能性 NART（Holm 2022，n = 24）"]
        C0["新抗原预测 MuPeXI<br/>EL%Rank < 0.5 · 表达 > 0.1 TPM<br/>6,237 条 HLA-feasible 新肽"]
        C1["DNA-barcode pMHC multimer 筛查<br/>148 个 NART 应答 · tetramer 复核 50/65"]
        C2["预处理 → 3 周 ΔNART 广度 ↑<br/>DC vs PD p = 0.012 · CR vs PD p = 0.022"]
        C3["表型 Ki67⁺ PD-1⁺ CD39⁺ 效应态<br/>三阳在 PD 组完全缺失 · CD39 区分 NART/VART"]
        C4["阴性边界：3 周绝对数 p = 0.067<br/>SEF / ΔSEF 全 NS · DCB 分组 NS · PFS/OS 仅趋势"]
    end

    A1 -->|"供给 → 呈现"| C0
    A2 -->|"预处理激活程序 = 可扩增性前提"| C2
    A3 -->|"基质型程序压制扩增"| C4
    B1 -->|"程序落地为亚型"| A2
    B2 -->|"无靶点可点燃"| C4
    B3 -->|"T 细胞在瘤外"| C1
    C0 --> C1 --> C2 --> C3 --> OUT["结局：疾病控制 / CR"]

    A1 -.->|"供给侧读数单独用：AUC 0.678，但 n = 24 时 p = 0.21"| OUT
    C4 -.->|"不能作为替代读数"| OUT
    A4 --> OUT

    OUT --> J["本 wiki 判定：<br/>维度 A/B 定『上限』，维度 C 定『是否被点燃』<br/>三层缺一不可，且结局口径不可互换"]
```

## 跨文冲突与引用纪律（Ingest 003 更新）

> [!warning] 冲突清单（跨文引用必须带条件）
> 1. **TMB**：不得写成"TMB 可预测膀胱癌 ICI 应答"。正确表述：**在晚期/转移性 RECIST 队列、n 足够大时**（Boll 466 例）TMB 是最强单特征（AUC 0.678）；在 n = 24 的纵向子研究（Holm）中 p = 0.21，在新辅助 pCR 队列（Robertson）中 p = 0.10。三文的方向不是"三个真相"，而是**功效与代理量精度**的差异。
> 2. **克隆性**：Boll 的"亚克隆 > 克隆（OR 1.55 vs 1.24）"与 Holm 的"clonal vs non-clonal 无偏好（p = 0.4）"直接对立；Holm 自己注明其文库 92% 为克隆突变，功效受限。**引用时应写"亚克隆负荷在转移性大样本中更强，但纵向识别研究未能复现"**。
> 3. **FGFR3**：Boll 在 466 例转移性队列未见关联；Robertson 把 FGFR3 通路激活作为最差亚型 S1 的定义性特征（突变 35%）+ 体外可成药靶点。不得写成通用结论。
> 4. **免疫浸润亚型**：Ba/Sq 31% vs S2/S3 47%/63% 不是"谁对谁错"，而是"标签 vs 程序 + 终点"差异；应写"**激活态浸润**"。
> 5. **频率 vs 广度（Holm 内部 + 跨文）**：Holm 的阳性读数是**ΔNART 数目**，阴性读数是**SEF/ΔSEF**。任何"血中新抗原 T 细胞频率升高"的表述都**没有**该文支持。同时 **DCB（PFS > 6 个月）分组不显著**，说明这组数据绑定的是 RECIST 疾病控制，而非长期获益。
> 6. **pCR ≠ RECIST ≠ PFS**：三种结局口径都丢弃了"中间态"（Boll 排除 SD/NE；Robertson 把 ≥pT2 与微小残留合并为 NR；Holm 把 SD 并入"疾病控制"）。因此三文都不能预测"疾病稳定"这一档。
> 7. **亚型名必须带分类器**：S2 ≠ LumP、S3 ≠ Ba/Sq、S4 ≠ neuronal；维度 C 目前完全无亚型标签。
> 8. **p 值性质**：Robertson Fig 1b/1d 为未校正 Fisher；IMvigor010 p = 0.046 未校正；**Holm 全文 p 值未见多重校正声明，且 CR/PR/SD 亚组 n = 5/2/4**。三文的 p < 0.05 都不应作为确认性证据。

**本轮 Lint 新发现的账实问题**：此前 [index.md](index.md) 与本页把 `NEOAGPDF` 记为"19 页"，实际 `totalPages` 为 **17 页**（与条目投影 item.md 的 "17 pages" 一致）。已在本轮 index/log 与两页正文中修正；`BLADPDF1`（15 页）、`MIBCPDF2`（19 页）此前记录与实附件一致，未发现错配。

## 证据缺口与下一步

- **维度 C 的未读边界**：Holm 2022 的 **PDF p10–17 未读**（Discussion 后半、Methods 细节、参考文献、利益声明），Supplementary Fig 1–6 / Table 1 / Source Data 不在该 PDF 内。MCP-counter 的免疫亚群结果在 p9 处被截断——这是把维度 C 接进亚型字典的**最直接补读点**（若补充图含逐患者亚型或 ImmuneScore，就能把 CD3D/FN1 那两组基因映射到 S1–S5）。
- **设计级缺口（三文均未提供）**：(a) 同一队列同时以 pCR 与 RECIST 双终点对照同一标志物；(b) 化疗/ADC（EV-Pembro）联合背景下"激活态浸润"是否仍预测应答；(c) **基线静态特征 + 3 周动态读数在同一患者中的联合模型**——这正是把 A/B/C 合成为一个预测器的关键实验，目前不存在。
- **Holm 队列同源性存疑（推断）**：其队列来自 NCT02108652，与 Boll 六队列中的 atezolizumab mUC 队列高度可能同源，若成立则维度 C 与维度 A 的 24 例并非独立样本，**跨维度"独立验证"的表述必须收回**。原文 ref 19 未读，未确认。
- **维度 A/B 继承的未读部分**：Boll 2025 的 Supplementary Fig 1–18 / Table 1–5 / Data 1；Robertson 2023 的 **PDF p13–19** 与 Supplementary Fig 1–11、Data 1–19。
- **值得入库的关联文献**（仅线索，未读）：Mariathasan 2018（IMvigor210 原始队列与 TGF-β 机制，很可能同时是 Holm 与 Boll 的底层队列）、Powles 2021（JAVELIN 外部验证）、Litchfield 2021、Damrauer 2022、Necchi PURE01 原始报告。

## 覆盖度

| 概念页应承载的单元 | 本页去向 |
| --- | --- |
| 三篇研究的设置、时相、测量层、结局口径 | 三维度对比矩阵（前 4 行） |
| 同一标志物在三维度中的读数差异 | 「同一标志物在三个维度里的读数」8 行表 |
| 四条轴的证据归属与方向 | 「四条轴」表（含维度 C 列） |
| 亚型标签的跨文换算、以及维度 C 为何不能接入 | 亚型字典表 + 换算陷阱列 + 「维度 C 为何不能进表」段 |
| 机制 → 时相 → 判定的结构 | 「证据机制图」Mermaid（三 subgraph + 三处判定门） |
| 冲突条目与引用纪律 | `> [!warning]` 8 条 + `> [!note]` PD-L1 |
| 证据强度分级（单队列/单样本/体外/未校正） | 矩阵「可迁移上限」行 + 冲突第 8 条 |
| 账实核验（PDF 页数、版本） | 「本轮 Lint 新发现的账实问题」段 |
| 下一步 ingest / 补读优先级 | 「证据缺口与下一步」5 条 |
| 三篇各自的未读边界 | 缺口节第 1、4 条（并继承各知识页 `> [!warning]`） |

## 来源

- [PD-L1 阻断后外周血新抗原特异性 CD8 T 细胞应答预测转移性尿路上皮癌结局（Holm & Funt 2022）](neoantigen-cd8-peripheral-muc-2022.md) — 本 wiki 知识页（底层条目 libraryID 1 / itemKey NEOAG2022，Nat Commun 2022;13:1935，DOI 10.1038/s41467-022-29342-0）；本页维度 C 的全部数值引自该页所载 PDF p1–9 读数
- [膀胱癌 ICI 应答预测：六队列整合 meta 分析（Boll 2025）](bladder-cancer-immunotherapy-meta-2025.md) — 本 wiki 知识页；维度 A 数值引自该页（其 PDF 证据范围见该页 `> [!warning]`）
- [新辅助 MIBC 的表达亚型定义 ICI 病理应答（PURE01，Robertson 2023）](mibc-neoadjuvant-ici-subtypes-2023.md) — 本 wiki 知识页；维度 B 数值引自该页（PDF p13–19 未读）
- [NEOAG2022 条目元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAG2022/item.json) — libraryID 1 / itemKey NEOAG2022；read scope: metadata
- [neoantigen-cd8-muc-2022.pdf 附件元数据](../archive/sources/library-1/000000000001-noncs20261208/NEOAGPDF/item.json) — libraryID 1 / attachmentKey NEOAGPDF / parentItemKey NEOAG2022，totalPages 17；PDF contentHash `sha256:74f313ccceb251d08570285717cc1f419f682726421b22da250bb0e858782134`；text_pages 1–9，image_pages 6、7；p10–17 未读
