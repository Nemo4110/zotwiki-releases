# LLM Wiki 索引

> 本 wiki 收录已精读的 Zotero 文献，按主题聚合、跨文献交叉链接。页面均为 `status: draft` 的可演进草案。
> 维护约定：新增/更新页面后同步更新本索引与 [log.md](log.md)；索引条目保持「一行摘要」。
> 当前规模：**3 篇知识页 + 1 篇跨文献概念页 + 1 篇跨文献综合/体检页**（已完成 Ingest 001–003，即 Boll 2025 → Robertson 2023 → Holm 2022 的复利序列；Query+Lint 004 见 [综合页](synthesis-ici-divergences-and-lint.md)）。

## 主题主线

### 肿瘤免疫治疗应答预测（尿路上皮癌/膀胱癌 · 生物标志物三时相）

| 页面 | 一行摘要 | 已读范围 |
| --- | --- | --- |
| [膀胱癌 ICI 应答预测：六队列整合 meta 分析（Boll 2025）](bladder-cancer-immunotherapy-meta-2025.md) | 707 例晚期膀胱癌 meta 队列：TMB/APOBEC/non-stop + M1 巨噬细胞 + IFN-γ 为正向、TGF-β/Stroma-EMT/CCND1 为负向；完整模型 AUC 0.761、外部验证 JAVELIN 0.764；neuronal 亚型应答率 62.5% 唯一显著偏高 | 全文 15 页（text），Fig 1/4/6 图像核对（p3、p7、p9）；Query/Lint 004 另行直读 p1–2 |
| [新辅助 MIBC 的表达亚型定义 ICI 病理应答（Robertson 2023）](mibc-neoadjuvant-ici-subtypes-2023.md) | 82 例 PURE01 预处理肿瘤的五表达亚型：免疫浸润 S3/S2 pCR 63%/47% vs 免疫沙漠 S1/S4 15%/25%（p=0.016），2 年复发 5%/7% vs 26%/38%（log-rank p=0.026）；S1 由 FGFR3+KDM5B 抵抗、S4 由 MYC/DDR、S5 为 CAF 免疫排斥；ABACUS/IMvigor010 验证 | PDF p1–12（text），Fig 1b/1c、Fig 1/2 图注、Fig 7 图像核对（p3、p4、p6、p12）；p13–19 未读；Query/Lint 004 另行直读 p2–3 |
| [PD-L1 阻断后外周血新抗原 CD8 应答预测 mUC 结局（Holm & Funt 2022）](neoantigen-cd8-peripheral-muc-2022.md) | 24 例 atezolizumab mUC：**3 周 ΔNART 广度** DC vs PD p=0.012、CR vs PD p=0.022，而 TMB p=0.21、新抗原条数 p=0.12、SEF/ΔSEF 全 NS、DCB 分组 NS；控制者 NART 为 Ki67⁺PD-1⁺CD39⁺ 效应态，三阳细胞在 PD 组完全缺失；预处理 CD3D/PPARG/TNFSF15 高 → 更多 NART | PDF p1–9（text），Fig 3/Fig 4 图像核对（p6、p7）；**p10–17 未读**；补充图 1–6 不在 PDF 内；Query/Lint 004 另行直读 p2–3 |

### 跨文献概念页与综合报告

| 页面 | 一行摘要 | 已读范围 |
| --- | --- | --- |
| [尿路上皮癌 ICI 生物标志物三维度整合（Boll 2025 · Robertson 2023 · Holm 2022）](concept-urothelial-ici-biomarkers.md) | 把三篇合成一张**三维度对比矩阵**（基线肿瘤 DNA/RNA 静态组学 vs 新辅助表达亚型 vs 治疗后外周血功能性 NART 动态），配「同一标志物三读数」表、亚型字典与三 subgraph 机制图；判定「负荷 ≠ 识别」「浸润须为激活态浸润」「结局口径不可换算」，给出 8 条跨文引用纪律 | 三篇知识页 + NEOAG PDF p1–9/p6–7 重读，未引入这三篇之外的新证据（其 `sources_meta` **只覆盖 NEOAG2022/NEOAGPDF**，Boll/Robertson 读数为经知识页转引） |
| [跨文献综合与 Wiki Lint 004：应答格局为何分叉 + 静态 TMB 与 ΔNART 如何互补](synthesis-ici-divergences-and-lint.md) | 回答两个核心问题：①「浸润高不获益」vs「浸润亚型 pCR 47%/63%」是同一信号在**聚合粒度**（Boll 连续变量层显著、TCGA 标签层归零）与**终点**（pCR 清空 vs RECIST 退缩）下的两种读数；②TMB 是**供给上限**、ΔNART 是**识别兑现**，二者串行互补但阳性组不同构（Boll R=CR+PR ⊂ Holm DC=SD+PR+CR）。含三文献 12 维口径冲突表、未读补证缺口表、index 一致性检查（4 项缺陷）、证据链图与决策门图 | 本轮直读 `BLADPDF1` p1–2、`MIBCPDF2` p2–3、`NEOAGPDF` p2–3（text，无图像）+ 三份 item.json 元数据；其余读数引自三篇知识页（在页内以【页】标注） |

### 三维度速查（详见概念页与综合页）

| 维度 | 代表研究 | 时相 | 核心读数 | 主要失效场景 |
| --- | --- | --- | --- | --- |
| A · 基线肿瘤 DNA/RNA | Boll 2025（**466/707 可判 RECIST**） | 仅基线 | 整合模型 AUC 0.761 / 外部 0.764 | 小样本时 TMB 归零（Holm p=0.21）；瞬时/动态信息缺失 |
| B · 新辅助表达亚型 | Robertson 2023（82 例预处理肿瘤） | 仅基线 | S2/S3 pCR 47%/63%，RFS log-rank p=0.026 | 亚型标签不可跨分类器直译；ABACUS 应答下降 |
| C · 治疗后外周血 NART | Holm 2022（24 例 / 3 周 22 例有样本） | 基线+3 周+231 周 | ΔNART 广度 p=0.012/0.022；CD39 区分 NART/VART | n=24、p 未校正、DCB/PFS 均不显著、方法门槛极高 |

> **口径四问**（Query/Lint 004 归纳，引用任何读数前先答）：**终点**是什么（RECIST / pCR / 疾病控制 / RFS）？**时相**在哪（基线 / 治疗中 / 长期）？**分母**是谁（入组 / 可评估 / 分析单位是患者还是样本）？**p 值**是否校正？详见[综合页 L1 表](synthesis-ici-divergences-and-lint.md)。

## 待办与缺口

- **已闭环**：`NEOAG2022`（Holm 2022）已在 Ingest 003 编入知识页，此前 index 中「库内已有但未编入」条目已清除。
- **未读补充材料（Holm 2022）**：PDF **p10–17**（Discussion 后半、Methods 细节、参考文献、致谢、利益声明）未读；Supplementary Fig 1–6、Supplementary Table 1、Source Data 未读。其中最值得补读的是 **Fig 6 后半 / MCP-counter 免疫亚群结果**（p9 处被页界截断）——它是把维度 C 映射到 Robertson 亚型字典的唯一接口。
- **未读补充材料**：[膀胱癌 meta 分析](bladder-cancer-immunotherapy-meta-2025.md) 的 Supplementary Figures 1–18、Tables 1–5、Data 1、Source Data 均在本 PDF 之外；补充图 4（lncRNA 逐队列显著性）、补充图 12（类别不平衡敏感性）、补充图 13–14（亚型决策树）最值得补读。
- **未读补充材料**：[Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md) 的 PDF p13–19 与 Supplementary Figures 1–11、Data 1–19；其中补充图 2e（PD-L1 与病理结局）、补充图 5/6（FGFR3/CCND1 富集确认）、补充图 11（KDM5B regulon 与 scRNA-Seq）最值得补读。
- **队列同源性待核（推断）**：Holm 2022 队列来自 NCT02108652（atezolizumab mUC），与 Boll 2025 六队列中的 atezolizumab 队列高度可能同源 → 若是同一批患者，维度 C 不构成对维度 A 模型的独立验证。**Query/Lint 004 已直读 Holm p2：该处仅写 "previously reported cohort … (ref 19)"，未复述注册号 → 本项仍未闭环**；需 p1 摘要或 p13–17 的参考文献列表。
- **值得入库的关联文献**（尚未读取，仅线索）：Mariathasan 2018（IMvigor210 原始队列与 TGF-β 机制，很可能是 A/C 两维度的共同底层队列）、Powles 2021（JAVELIN Bladder 100 生物标志物分析）、Litchfield 2021（泛癌 ICI meta 分析）、Damrauer 2022（UNC-108 与 elastic net 模型）、Necchi PURE01 原始报告。
- **主线问题**：「免疫浸润高 ≠ 应答好」这一结论在有化疗/ADC 联合方案的当代治疗背景下是否仍成立，尚无本 wiki 内证据；三篇已编入文献都只覆盖单药 ICI。
- **设计级缺口**：(a) 同一队列同时以 pCR 与 RECIST 双终点对照同一标志物（TMB/FGFR3 冲突的唯一干净解法）；(b) **基线静态特征 + 治疗早期动态读数（ΔNART/CD39）在同一患者中的联合模型**（把三维度合成一个预测器的关键实验）；(c) 表达亚型分类器在 FFPE 小活检上的前瞻可行性与周转时间。三文均未提供。
- **标志物—OS 缺口（Lint 004 新增）**：本库**没有任何一文**提供"标志物 → 总生存"的阳性证据（Boll 为 RECIST+AUC；Holm 的 DCB/PFS/OS 均不显著；Robertson 的 RFS 与 pCR 绑定，无法区分 ICI 特异效应与 pCR 固有预后）。
- **未执行刷新**：Query/Lint 004 未调用 `zotwiki_refresh_workspace`，全部证据来自当前已导出的 `000000000001-noncs20261208` 代。

## 交叉文献矛盾与版本核验

- [膀胱癌 meta 分析](bladder-cancer-immunotherapy-meta-2025.md)：Fig 3 图注（TGFB1、CCND1、Stroma/EMT 未达校正后显著）与正文声明显著负相关冲突——已在页面内 `> [!warning]` 标注，方向以正文 + 随机森林特征重要性为准。同页：方法列出的六队列下载例数相加为 706，正文与 Fig 1 标题均称 707，原文未解释。
- [Robertson 2023](mibc-neoadjuvant-ici-subtypes-2023.md)：S1 的 2 年复发率正文作 27%、Fig 7 作 26%（7/26 = 26.9%），属四舍五入；已在页面表格内并列标注。
- [Holm 2022](neoantigen-cd8-peripheral-muc-2022.md) 原文内部不一致（2 处，已在其页 `> [!warning]` 标注）：(a) 应答判定正文为「Log2FC > 2 且 FDR < 0.1」，Fig 2b 图注为「Log2FC > 2、count fraction > 0.1%、p < 0.001」；(b) 「pre-treatment PBMC … n = 85 samples, median = 3 per patient」与 Table 1 预处理列合计 24 例次矛盾（句子表述含混）。
- **跨文口径冲突（汇总于[概念页](concept-urothelial-ici-biomarkers.md)与[综合页](synthesis-ici-divergences-and-lint.md)，Ingest 003 更新）**：
  - **TMB（三点读数）**：Boll 最强单特征（AUC 0.678、Gini 0.217）vs Robertson 与亚型无关（p=0.49）/与 pCR 仅趋势（p=0.10）vs **Holm p=0.21（n=24）**——现解释为功效与代理量精度差异，而非三个互斥真相。
  - **克隆性**：Boll「亚克隆 TMB 更强（OR 1.55 vs 1.24）」vs **Holm「clonal vs non-clonal 无偏好（p=0.4，文库 92% 为克隆突变）」**。
  - **新抗原供给 vs 识别**：Boll 错义来源新抗原 22.5 vs 12 为正向特征；Holm 预测新肽数 p=0.12 且 NART 数与文库大小无关（Fig 2d）。
  - **频率 vs 广度**：Holm 阳性读数为 ΔNART 数目，SEF/ΔSEF 与 DCB（PFS>6 月）分组均不显著 → 任何「血中新抗原 T 细胞频率升高」的表述都无该文支持。
  - **FGFR3**：Boll 466 例转移性队列未见关联 vs Robertson 把 FGFR3 通路激活作为最差亚型 S1 的定义性特征（突变 35%）+ 体外可成药靶点。
  - **免疫浸润亚型**：Ba/Sq 与 LumInf 应答 31%（≈ 全体 33%）vs S2/S3 的 pCR 47%/63%；由「浸润标签 vs 激活程序」与终点口径解释（Lint 004 进一步量化为「标签混合稀释」：Boll LumP 35.6% ≈ Robertson S1 15% 与 S2 47% 的混合）。
  - **CCND1**：Boll 主张「表达优于拷贝数」（扩增与应答无关）vs Robertson 引用泛癌证据把 S1 的 CCND1 扩增 31% 连到差应答。
  - **p 值性质（Lint 004 补入，原缺此条）**：Robertson Fig 1 图内明示 "Uncorrected"（CR p=0.016、CPS(PD-L1+) p=6.9×10⁻⁴、PR 0.57、NR 0.0014）；Holm 全文未见多重校正声明且亚组 n=5/2/4；Boll 仅部分校正（ARHGEF12 adjusted p=0.015）。三文 p<0.05 均不宜作确认性证据。
- **Lint 004 新增口径冲突（本轮直接核验所得）**：
  - **阳性组构成冲突（最重要）**：Boll 的 R = **CR+PR**（SD/NE 被排除，`BLADPDF1` p2）vs Holm 的「疾病控制」= **SD+PR+CR**（`NEOAGPDF` p3）→ **Boll 的阳性组是 Holm 阳性组的真子集**；同一名「仅 SD」患者在前者被排除、在后者计入阳性。
  - **分析单位不一致**：Boll 以**患者**为单位（466）、Robertson 以**肿瘤样本**为单位（82，含 27 对前后配对）、Holm 以**患者-时点**为单位（85 例次样本 / 148 个 NART 应答 / 24 例）→ 「n」不可通约，禁止事件数/样本量式跨文比较。
  - **Robertson 的 PD-L1 双读数**：Fig 1 图内 CPS(PD-L1+) 组间检验 p=6.9×10⁻⁴（标注 Uncorrected）vs 正文引补充图 2e 的 Pearson p=0.011（`MIBCPDF2` p2–3）——不同检验、不同层级，不可互替。
  - **生存终点稀薄**：Boll 正文 p1–2 未见 OS/PFS 分析；Holm 的 DCB 分组无差异；唯一显著生存关联（Robertson RFS log-rank p=0.026）与 pCR 绑定。
- **PDF 版本核验（Ingest 003 修正一处账实不符；Query/Lint 004 复核通过）**：`BLADPDF1`（15 页，contentHash `sha256:262a9acf…561b93f`）与 Boll 2025 DOI 一致；`MIBCPDF2`（19 页，contentHash `sha256:7e88b661…4baac4b3a1`）与 Robertson 2023 DOI 及 item.md「19 pages」一致；**`NEOAGPDF` 实际 17 页（contentHash `sha256:74f313cc…782134`），与 item.md「17 pages」及 NEOAG2022 DOI `10.1038/s41467-022-29342-0` 一致——此前本索引与本概念页记载的「19 页」为笔误，已修正**。Query/Lint 004 重新读取三份 PDF，实测 contentHash 与 totalPages 与上列记录**逐字一致 → 无版本漂移、无附件错配。
