# 维护日志（append-only）

> 仅追加，不删改历史条目。每条记录动作类型（Ingest / Query / Lint / Tag）、对象、证据范围与结论。

## Ingest 001 — 膀胱癌 ICI 应答预测六队列 meta 分析

- **对象**：Zotero `libraryID 1 / itemKey BLADDER1` — Boll LM, Vázquez Montes de Oca S, et al. *Predicting immunotherapy response of advanced bladder cancer through a meta-analysis of six independent cohorts.* Nature Communications 2025;16:1213. DOI 10.1038/s41467-025-56462-0.
- **附件**：`BLADPDF1`（`bladder-immunotherapy-2025.pdf`，15 页）。
- **证据范围**：`zotwiki_read_attachment(libraryID=1, attachmentKey=BLADPDF1)`，PDF contentHash `sha256:262a9acf2158c9b4f56f65e49054ebce9cd176b4b03a1bbd97451b6c1561b93f`；text 模式读取 pages 1–15（逐页文本）；images 模式渲染 pages 3、7、9（核对 Fig 1 队列构成、Fig 4 亚型 R/NR 与箱线图、Fig 6 ROC 的 AUC/N 与特征重要性数值）。补充材料不在该 PDF 内，未读。
- **产出**：新建 [bladder-cancer-immunotherapy-meta-2025.md](bladder-cancer-immunotherapy-meta-2025.md)（中文深度知识页，含 `> [!summary]` 核心结论、`> [!warning]` 图注/正文矛盾、`> [!note]` 计数一致性、六队列表、五亚型表、AUC 模型表、LODO 稳健性数据、覆盖度表）。
- **关键结论摘要**：466 例可判 RECIST（163 R/303 NR）；完整模型 AUC 0.761（N=205）、TMB+RNA 0.747（N=348）、单 TMB 0.678、外部验证 JAVELIN Bladder 100 0.764（N=123）；neuronal 亚型应答率 62.5%（p=0.014）为唯一显著偏离；CD8 高 + TGF-β 高组应答率 39.7% vs 52.4%（p=0.0479）解释「免疫浸润悖论」。
- **索引动作**：已在 [index.md](index.md) 新增「肿瘤免疫治疗应答预测」主线条目与待办缺口。
- **Zotero 标签动作**：读取 live metadata 后追加语义标签（保留原有 `immunotherapy`、`bladder-cancer`）。

## Lint 001 — 首轮结构检查（伴随 Ingest 001）

- **PDF 与条目一致性**：附件 15 页、DOI 与条目元数据一致，无版本错配。
- **原文内部矛盾（2 处，均已在页面内标注）**：
  1. Fig 3A/3D 图注称 TGFB1、CCND1、Stroma/EMT 未通过多重校正，正文称三者与应答显著相关；以正文方向 + 随机森林特征重要性（CCND1 0.063 为最强负向）为准。
  2. 方法列出的六队列下载例数相加 706 ≠ 正文 707。
- **索引完整性**：`wiki/` 下页面共 1 篇知识页，索引已覆盖，无遗漏页面。
- **缺口**：补充材料（18 图/5 表/Data 1）未读；关联文献（Mariathasan 2018、Powles 2021、Litchfield 2021、Damrauer 2022）尚未入库，已记入 index 待办。

## Ingest 002 — 新辅助 MIBC 表达亚型与 ICI 病理应答（跨文献复利第二轮）

- **对象**：Zotero `libraryID 1 / itemKey MIBC2023` — Robertson AG, Meghani K, Cooley LF, …, Meeks JJ. *Expression-based subtypes define pathologic response to neoadjuvant immune-checkpoint inhibitors in muscle-invasive bladder cancer.* Nature Communications 2023;14:2126. DOI 10.1038/s41467-023-37568-9.
- **附件**：`MIBCPDF2`（`mibc-neoadjuvant-ici-2023.pdf`，19 页）。
- **证据范围**：`zotwiki_read_attachment(libraryID=1, attachmentKey=MIBCPDF2)`，PDF contentHash `sha256:7e88b6612987375850606b25defed290731ca3547b459f9872712d4baac4b3a1`；text 模式 pages 1–5、6–10、11–12（逐页文本，合计 text_pages 1–12）；images 模式 pages 3、4、6、12（核对 Fig 1b 的整体 CR 37%/PR 23%/NR 40% 与亚型堆叠、Fig 1c 的 log-rank p=0.026 与每亚型 n/事件数 26/7、15/1、8/3、14/1、19/1、Fig 1 与 Fig 2 图注中「p 值未校正」的说明、Fig 7 汇总行的 n 与 2 年复发率 26/7/38/7/5%）。**p13–19 未读**（Methods 后续、参考文献、致谢、利益声明）；Supplementary Figures 1–11、Data 1–19 不在该 PDF 内。
- **产出 1**：新建 [mibc-neoadjuvant-ici-subtypes-2023.md](mibc-neoadjuvant-ici-subtypes-2023.md)（含 `> [!summary]`、两处 `> [!warning]`（亚型标签跨文不可比、机制仅体外）、`> [!note]`（应答口径与被丢弃的中间态）、样本漏斗表、五亚型 pCR/2 年复发主表、突变层、ESTIMATE/MCP-counter + DSP 空间、S6/S7 术后图谱（2 张 Mermaid）、KDM5B/FGFR3 机制、ABACUS/IMvigor010 验证表、**与 Boll 2025 的 11 维跨文献对比表**、口径冲突清单、覆盖度表）。
- **产出 2**：新建跨文献概念页 [concept-urothelial-ici-biomarkers.md](concept-urothelial-ici-biomarkers.md)（生物标志物四条轴、15 行跨研究对照表、5 行亚型字典与换算陷阱、Mermaid 关系图、6 条引用纪律、缺口与下一篇 Ingest 建议）。
- **关键结论摘要**：82 例预处理肿瘤五个表达亚型（S1 LumE 26 / S2 LumR 15 / S3 ImmBas 19 / S4 MycU 8 / S5 StroR 14）；pCR S3 63%、S2 47% vs S1 15%、S4 25%（p=0.016）；2 年复发 S2 7%、S3 5% vs S1 26%、S4 38%（log-rank p=0.026）；免疫类别（沙漠/浸润/排斥）为应答主轴；TMB 与亚型无关（p=0.49）、与应答仅趋势（p=0.10）；S1 的 FGFR3 突变 35% + KDM5B regulon 激活构成可成药抵抗机制（体外）；ABACUS 分子程序一致但 S2/S3 应答下降，IMvigor010 p=0.046（未校正）。
- **跨文献判定**：与 Boll 2025 形成三处口径冲突（TMB 权重、FGFR3 预测力、免疫浸润亚型应答方向）；另发现 CCND1「表达 vs 扩增」证据类型冲突、以及 Robertson 内部 S1 复发率 27% vs 26% 的四舍五入差异。均已在两页内以 `> [!warning]` 标注并写入 index 的矛盾清单。
- **索引动作**：index.md 新增 Robertson 2023 行、「跨文献概念页」小节、NEOAG2022 未编入条目、Robertson 补读清单、设计级缺口，并扩充跨文口径冲突段。
- **Zotero 标签动作**：读取 live metadata 后追加 `已编入Wiki`、`跨文献主线`、`含关键图表`、`口径冲突`（保留原有 `immunotherapy`、`bladder-cancer`、`neoadjuvant`）。

## Lint 002 — 跨文献一致性检查（伴随 Ingest 002）

- **PDF 与条目一致性**：`MIBCPDF2` 19 页，与条目投影 item.md 的「19 pages」及 DOI `10.1038/s41467-023-37568-9` 一致，无版本错配。
- **原文内部不一致（1 处）**：S1 的 2 年复发率正文作 27%、Fig 7 作 26%（7/26=26.9%），属四舍五入，已在页面并列标注。
- **跨文献矛盾（3 主 + 2 附，已建立汇总页）**：TMB 权重、FGFR3 关联、免疫浸润亚型应答方向（主）；CCND1 证据类型、PD-L1 在不同 assay/队列下的方向（附）。
- **未校正 p 值提示**：Robertson Fig 1b/1d（Fisher 未校正）、IMvigor010（p=0.046 未校正）；已在概念页引用纪律第 6 条固化。
- **索引完整性**：`wiki/` 现有 3 篇页面（2 篇知识页 + 1 篇概念页 + index + log），索引已全部覆盖，无遗漏。
- **新发现缺口**：工作区 `archive/sources/library-1/000000000001-noncs20261208/` 下存在 `NEOAG2022`/`NEOAGPDF`（Holm 2022，新抗原特异性外周血 CD8 应答，**此处误记为 19 页，实为 17 页，已在 Lint 003 修正**），尚未编入任何知识页 → 已写入 index 待办作为最高优先级下一篇 Ingest。
- **本次未执行**：未刷新工作区快照（未调用 `zotwiki_refresh_workspace`；本轮所有证据来自当前已导出的 `000000000001-noncs20261208` 代）。

## Ingest 003 — 治疗后外周血新抗原 CD8 T 细胞动态（跨文献复利第三轮）

- **对象**：Zotero `libraryID 1 / itemKey NEOAG2022` — Holm JS, Funt SA, Hadrup SR 等. *Neoantigen-specific CD8 T cell responses in the peripheral blood following PD-L1 blockade might predict therapy outcome in metastatic urothelial carcinoma.* Nature Communications 2022;13:1935. DOI 10.1038/s41467-022-29342-0.
- **附件**：`NEOAGPDF`（`neoantigen-cd8-muc-2022.pdf`，**17 页**）。
- **前置读取**：本轮先读 [index.md](index.md)（`sha256:1e9621…`）、[concept-urothelial-ici-biomarkers.md](concept-urothelial-ici-biomarkers.md)（`sha256:c16e93…`）、[log.md](log.md)，以及两篇既有知识页（用于跨文对照），再据 index 的补读优先级执行本次 Ingest。
- **证据范围**：`zotwiki_read_attachment(libraryID=1, attachmentKey=NEOAGPDF)`，PDF contentHash `sha256:74f313ccceb251d08570285717cc1f419f682726421b22da250bb0e858782134`；text 模式 pages 1–5、6–9（逐页文本，合计 **text_pages 1–9**）；images 模式 pages 6、7（核对 Fig 3 的 NART 动力学折线与 ΔNART 箱线图（DC vs PD p=0.012、CR vs PD p=0.022、3 周绝对数 p=0.067、SEF/ΔSEF 全 NS）、Fig 4 的三阳 Ki67⁺PD-1⁺CD39⁺ 面板与 CD39 组间比较）。**p10–17 未读**（Discussion 后半、Methods 细节、参考文献、致谢、利益声明）；Supplementary Fig 1–6、Table 1、Source Data 不在该 PDF 内。
- **产出 1**：新建 [neoantigen-cd8-peripheral-muc-2022.md](neoantigen-cd8-peripheral-muc-2022.md)（含 `> [!summary]` 五条核心主张、队列与技术链、TMB/新抗原「第一次落空」表、ΔNART 主结果与阴性边界表、NART 表型表（Ki67/PD-1/CD39/CD57/CD27/CD45RA/三阳缺失/231+ 周回落）、新肽可识别性 8 项检验表、预处理 TME 基因程序节、**与 Boll 2025 / Robertson 2023 的 9 维三方对照表**、`> [!warning]` 版本与口径边界 5 条、覆盖度表）。
- **产出 2**：**CAS 覆写**概念页 [concept-urothelial-ici-biomarkers.md](concept-urothelial-ici-biomarkers.md)（`expectedHash: sha256:c16e93…` → 新 `sha256:63f04b…`）：改为**三维度对比矩阵**（A 基线肿瘤 DNA/RNA vs B 新辅助表达亚型 vs C 治疗后外周血功能性 NART，11 行比较维度）、新增「同一标志物三读数」8 行表、「四条轴」表加维度 C 列、亚型字典保留并加「维度 C 为何不能进表」段、**Mermaid 升级为三 subgraph + 判定门**（A1–A4/B1–B3/C0–C4 → 结局，含两处虚线阴性边界与三维度判定结论）、引用纪律扩至 8 条（新增克隆性、频率 vs 广度、队列同源性）。
- **关键结论摘要**：24 例 atezolizumab mUC（PD 13 / SD 4 / PR 2 / CR 5）；每人 200–587 条 neopeptide 文库、合计 6,237 条 HLA-feasible 新肽、148 个 NART 应答（**143 个来自克隆突变，其中 2 个来自经典驱动基因 GPC3/MAML2，其余散布于约 120 个非经典基因**）；tetramer 复核 65 → 50 确证 / 9 边界；TMB p=0.21、预测新肽数 p=0.12 均不预测 RECIST；**ΔNART DC vs PD p=0.012、CR vs PD p=0.022**，3 周绝对数 p=0.067，SEF/ΔSEF 全 NS，DCB（PFS>6 月）分组 NS，PFS/OS 仅趋势；控制者 NART 富集 Ki67⁺/PD-1⁺/CD39⁺（NART vs VART CD39 p=0.007 预处理、p=0.018 治疗后），三阳细胞在 PD 组完全缺失；EL%Rank（p=0.0016）与 BA%Rank（p<0.0001）可预测免疫原性，表达水平单独 p=0.73，克隆性 p=0.4，突变类型 NS；预处理 CD3D/PPARG/TNFSF15 高 → 更多 NART，FN1/ITGA5/COL3A1/CXCL5 高 → 更少。
- **跨文献判定（新增 3 条口径冲突）**：① TMB 出现第三种读数（n=24 时 p=0.21），现解释为功效/代理量精度差异而非互斥真相；② **克隆性直接对立**（Boll 亚克隆 OR 1.55 vs Holm p=0.4，受 92% 克隆文库限制）；③ 新抗原「供给 vs 识别」不可互换，且 Holm 的阳性读数为**广度**（ΔNART 数目）、阴性读数为**频率**（SEF/ΔSEF）与 DCB 分组。
- **索引动作**：index.md 新增 Holm 行、「三维度速查」表、更新概念页摘要、清除 NEOAG2022 未编入条目、新增 Holm 补读清单与队列同源性待核项、扩充跨文冲突段（三点读数 TMB、克隆性、供给 vs 识别、频率 vs 广度）、修正 19→17 页笔误。
- **Zotero 标签动作**：读取 live metadata（clientVersion 1，原标签 `immunotherapy`、`urothelial-carcinoma`、`neoantigen`）后追加 `已编入Wiki`、`跨文献主线`、`含关键图表`、`外周血动态标志物`（保留原有三枚），更新后 clientVersion 为 2。

## Lint 003 — 账实核验与三维度一致性检查（伴随 Ingest 003）

- **账实不符（已修正 1 处）**：`NEOAGPDF` 实际 **totalPages 17**，与此前 index.md / 概念页 / Lint 002 记录的「19 页」不符（条目投影 item.md 一直写作 17 pages）。已在 index.md、概念页、两份页面正文与 Lint 002 条目中以注明方式修正（append-only 原则下不改历史结论，仅加修正注）。
- **PDF 与条目一致性**：`NEOAGPDF` 17 页与 NEOAG2022 DOI `10.1038/s41467-022-29342-0`、期刊卷期 13:1935 一致，无版本错配。
- **原文内部不一致（2 处，已标注）**：(a) NART 应答判定正文「Log2FC > 2 且 FDR < 0.1」vs Fig 2b 图注「Log2FC > 2、count fraction > 0.1%、p < 0.001」；(b) 「pre-treatment PBMC … n = 85 samples, median = 3 per patient」与 Table 1 预处理列合计 24 例次矛盾（句子表述含混）。
- **未校正 p / 功效提示**：Holm 全文未见多重校正声明，CR/PR/SD 亚组 n = 5/2/4，第 3 周与后续时点比较因 PD 组 20 周后无样本而不可解释（原文自陈）。
- **队列同源性风险**：Holm 队列来自 NCT02108652（atezolizumab mUC），与 Boll 六队列中的 atezolizumab 队列高度可能同源（推断，ref 19 未读）→ 概念页已把「维度 C 独立验证维度 A」的表述降级为待核。
- **索引完整性**：`wiki/` 现有 5 个文件（3 篇知识页 + 1 篇概念页 + index + log），索引已覆盖全部页面，无遗漏；概念页已链接三篇知识页，知识页互相链接（Boll↔Robertson↔Holm）全部可达。
- **本次未执行**：未调用 `zotwiki_refresh_workspace`；本轮全部证据来自当前已导出的 `000000000001-noncs20261208` 代（archive/sources 快照）。

## 更正 001 — Ingest 003 / 概念页数值订正（append-only 更正记录）

- **对象 1**：[concept-urothelial-ici-biomarkers.md](concept-urothelial-ici-biomarkers.md)「同一标志物三读数」表的 IFN-γ 行原写作「29.7 vs 52.4 之差」，实为 **CD8 高/TGF-β 高 39.7% vs CD8 高/TGF-β 低 52.4%（p=0.0479）**；已按 CAS（`expectedHash: sha256:63f04b…` → 新 `sha256:2532b7…`）订正，其余内容未变。
- **对象 2**：本日志 Ingest 003 摘要原写作「148 个 NART 应答（142 克隆 + 2 驱动基因）」，与该页原文（148 个应答中 **143 个来自克隆突变**，其中 2 个来自经典驱动基因 GPC3/MAML2）不符；已在该条内改为准确表述（属本轮新增条目的笔误修正，不涉及历史条目）。
- **教训**：跨页复述数值时必须回读源页原句，避免在二次摘要里做未经核对的算术。

## Query 004 — 跨文献综合问答（格局分叉 + 静态 TMB 与 ΔNART 互补）

- **前置读取（本上下文全部读取成功）**：[index.md](index.md)（`sha256:6f09db97…`）、[log.md](log.md)（`sha256:8729ab17…`）、[bladder-cancer-immunotherapy-meta-2025.md](bladder-cancer-immunotherapy-meta-2025.md)（`sha256:7d26f6bd…`）、[mibc-neoadjuvant-ici-subtypes-2023.md](mibc-neoadjuvant-ici-subtypes-2023.md)（`sha256:52dc5957…`）、[neoantigen-cd8-peripheral-muc-2022.md](neoantigen-cd8-peripheral-muc-2022.md)（`sha256:f8c40178…`）、[concept-urothelial-ici-biomarkers.md](concept-urothelial-ici-biomarkers.md)（`sha256:2532b773…`）。
- **本轮直读证据（新增，非转引）**：`zotwiki_read_attachment` text 模式 —— `BLADPDF1` **p1–2**（contentHash `sha256:262a9acf…561b93f`，totalPages 15）、`MIBCPDF2` **p2–3**（`sha256:7e88b661…4baac4b3a1`，19 页）、`NEOAGPDF` **p2–3**（`sha256:74f313cc…782134`，17 页）；均未渲染图像。另读六份 item.json 元数据（`BLADDER1`、`MIBC2023`、`NEOAG2022` + 三个附件）。
- **来源清点**：`sources/library-1/` 与 `archive/sources/library-1/000000000001-noncs20261208/` 均只有 6 个目录（3 条目 + 3 附件 PDF），**无未编入条目**。
- **Q1 结论（为何"浸润高/亚型预测"在两队列格局不同）**：五层解释 —— ①**终点**（Boll RECIST CR+PR、SD/NE 排除 vs Robertson 病理 pCR）；②**聚合粒度**（Boll 连续变量层显著、TCGA 标签层归零；Robertson 把免疫类别列为一等维度，同属 luminal 谱系的 S1 15% vs S2 47%）；③**抑制共程序**（CD8 高+TGF-β 高 39.7% vs 52.4%；S5 排斥；S2 内 IDO1 耗竭）；④**样本量**（≤26 例/格；neuronal 10/16 vs S4 2/8）；⑤**治疗背景与取样**（3 周期新辅助 vs 持续用药、跨药 ABACUS 应答下降）。定性为「同一信号在两种聚合粒度与两种终点下的读数」，非互斥真相。
- **Q2 结论（TMB 与 ΔNART 互补）**：TMB = **供给上限**（亚克隆 OR 1.55 > 克隆 1.24）；ΔNART 广度 = **识别兑现**（DC vs PD p=0.012、CR vs PD p=0.022）。决定性内部对照：Holm 中**预处理 NART 数与最佳 RECIST 无关**、3 周绝对数 p=0.067，仅"变化量"携带信号 → 动态属另一层信息。不可互补处：Boll 的 R=CR+PR 是 Holm 疾病控制（SD+PR+CR）的真子集；三文均无"标志物—OS"阳性证据；两样本独立性待核。
- **产出**：新建 [synthesis-ici-divergences-and-lint.md](synthesis-ici-divergences-and-lint.md)（`sha256:7e3ec3e9…`，已回读校验一致）：2 个 `> [!summary]`、3 个 `> [!warning]`、1 个 `> [!note]`、**12 维三文献口径冲突表**、未读补证缺口表、index 一致性表、**2 张 Mermaid**（证据链「供给→过滤→点燃→终点翻译」+ 决策门「按临床问题选层」）。

## Lint 004 — 全库体检（伴随 Query 004）

- **PDF 版本核验**：三份 PDF 实测 contentHash 与 index「PDF 版本核验」段记录**逐字一致**；`totalPages` 实测 **15 / 19 / 17** 与 index 及三篇知识页一致 → **无版本漂移、无附件错配**；此前「19→17 页」笔误订正复核通过。
- **终点与口径冲突（逐条登记）**：①**终点** RECIST（Boll）vs 病理 pCR（Robertson）vs 疾病控制/DCB（Holm）不可换算；②**OS/PFS**：Boll 正文 p1–2 未见生存分析、Holm DCB 分组无差异、唯一显著生存关联（Robertson RFS p=0.026）与 pCR 绑定 → 本库无标志物—OS 阳性证据；③**基线组织 vs 治疗后外周血**（肿瘤 DNA/RNA、肿瘤 RNA+DSP、PBMC 功能性 multimer 三种基质）；④**入组 N vs 可评估 N**（707→466 可判 RECIST、143→82 预处理可评估、24 例→3 周仅 22 例有样本/85 例次/148 应答）；⑤**分析单位**（患者 / 肿瘤样本 / 患者-时点）不可通约；⑥**p 值性质**（Robertson Fig 1 明示 Uncorrected，含 CPS p=6.9×10⁻⁴；Holm 未见校正声明；Boll 仅部分校正）。**新发现：Boll 的阳性组（CR+PR）是 Holm 阳性组（SD+PR+CR）的真子集**，任何"两文都在预测应答"的合述需注明。
- **未读补证缺口（逐条）**：Boll 补充 18 图/5 表/Data 1（重点 Supp Fig 4、13–14）；Robertson **p13–19** + Supp Fig 1–11/Data 1–19（重点 Supp Data 1/3、Supp Fig 2e、5–6）；Holm **p10–17** + Supp Fig 1–6（重点 **p9 被页界截断的 MCP-counter**、**p13–17 的 ref 19**、Supp Fig 4e–h）；全库缺双终点同队列对照、EV-pembro 背景、静态+动态联合模型、FFPE 前瞻可行性。
- **index 一致性**：7 项检查 —— 无遗漏页面、无残留未编入条目、版本一致、19→17 页订正复核通过；**4 项结构缺陷已在本轮修正/记录**：(a) 冲突段原缺「p 值性质」一条 → 已补入（条目数由 7 增至 8+）；(b) 三维度速查混用 707/466 → 已标注「466/707 可判 RECIST」「24 例 / 3 周 22 例有样本」；(c) 未标注概念页 `sources_meta` 只覆盖 NEOAG 两文件 → 已在索引条目注明；(d) 队列同源性待办未闭环 → **已直读 Holm p2，该处仅写 "previously reported cohort … (ref 19)"、未复述注册号，缺口仍未闭环**（需 p1 摘要或 p13–17 参考文献）。
- **索引动作**：CAS 覆写 [index.md](index.md)（`expectedHash: sha256:6f09db97…` → 新 `sha256:04a9493c…`）：更新规模行、新增综合页条目与「口径四问」、更新三篇「已读范围」列、补入 p 值性质冲突条与本节 4 项 Lint 004 新发现、更新同源性待办与 OS 缺口。
- **Zotero 标签动作**：`zotwiki_read_item_metadata(BLADDER1)`（clientVersion 2，原标签 `immunotherapy`、`bladder-cancer`、`已编入Wiki`、`含关键图表`）→ 追加 **`跨文献主线`、`口径冲突`**（保留原有四枚），更新后 clientVersion 3、标签 6 枚。
- **本次未执行**：未调用 `zotwiki_refresh_workspace`；本轮全部证据来自当前已导出的 `000000000001-noncs20261208` 代。
