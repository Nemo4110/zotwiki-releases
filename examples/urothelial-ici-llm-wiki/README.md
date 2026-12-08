# 非 CS 跨文献 LLM Wiki 实测样板：尿路上皮癌 / 膀胱癌免疫治疗（3 篇 *Nature Communications* 复利集群）

本目录保存一组**未经人工改写正文**的 ZotWiki 真实模型运行产物（客户端 `0.20.0` 协议 2 + 线上托管 `https://api.zotwiki.site` `b15f35d`，模型 `deepseek-v4.1-flash`，服务端强证据校验全程开启，零错误）。

它展示的不是“把单篇 PDF 扔进聊天框总结”，而是 Andrej Karpathy 的 **LLM Wiki** 范式在真实生医科研场景中的完整闭环：**连续编入 3 篇同主题文献 → 自动织成跨文献概念页与指标字典 → 跨页 Query 综合问答并编译回写 → Wiki Lint 抓出论文之间的终点与样本口径冲突 → Agent 自动维护 Zotero 彩色语义标签**。

## 选用的 3 篇公开获取（Gold OA, CC-BY）论文

| 编入顺序 | 文献与来源 | 研究设置与终点 | 本轮实际阅读覆盖 |
| --- | --- | --- | --- |
| 1 | Boll et al., *Nature Communications* 16:1213 (2025), DOI `10.1038/s41467-025-56462-0` | 晚期膀胱癌 6 个独立队列 Meta 分析（707 入组 / 466 可判 **RECIST**），基线肿瘤 DNA/RNA 静态组学 | 文字 p.1–15；页图 p.3, 7, 9 |
| 2 | Robertson, Meghani et al., *Nature Communications* 14 (2023), DOI `10.1038/s41467-023-37568-9` | 新辅助 MIBC（PURE01 队列，82 例），5 类表达亚型 + 空间蛋白，终点为 **pCR 与 2 年 RFS** | 文字 p.1–12；页图 p.3, 4, 6, 12 |
| 3 | Holm, Funt et al., *Nature Communications* 13 (2022), DOI `10.1038/s41467-022-29342-0` | 转移性尿路上皮癌（24 例 atezolizumab），治疗后第 3 周**外周血功能性新抗原 CD8⁺ T 细胞（ΔNART）**动态与疾病控制（SD+PR+CR） | 文字 p.1–9；页图 p.6, 7 |

## 知识库复利产物（7 份互链 Obsidian Markdown）

- **总索引与时间线日志**：[wiki/index.md](wiki/index.md) · [wiki/log.md](wiki/log.md)
- **3 篇带页码证据的单源知识页**：
  - [wiki/bladder-cancer-immunotherapy-meta-2025.md](wiki/bladder-cancer-immunotherapy-meta-2025.md)（22 KB）
  - [wiki/mibc-neoadjuvant-ici-subtypes-2023.md](wiki/mibc-neoadjuvant-ici-subtypes-2023.md)（32 KB）
  - [wiki/neoantigen-cd8-peripheral-muc-2022.md](wiki/neoantigen-cd8-peripheral-muc-2022.md)（18 KB）
- **跨 3 篇迭代复利的概念总览页**：[wiki/concept-urothelial-ici-biomarkers.md](wiki/concept-urothelial-ici-biomarkers.md)（21 KB — 第 2 篇初建，第 3 篇以 CAS 覆写迭代融合为三维度矩阵、亚型换算字典与 Mermaid 机制图）
- **跨文献 Query + Wiki Lint 编译回写页**：[wiki/synthesis-ici-divergences-and-lint.md](wiki/synthesis-ici-divergences-and-lint.md)（34 KB — 综合回答跨队列分歧并逐条列出口径冲突与补读缺口）

## 跨文献复利抓出的典型真实发现（单篇摘要看不到）

1. **定量拆解“高免疫浸润亚型悖论”**：Boll 2025 中 TCGA `LumP` 应答率 `35.6%` 恰好落在 Robertson 2023 的 `S1`（免疫沙漠 `15% CR`）与 `S2`（激活态浸润 `47% CR`）之间；标签层把两类肿瘤混在一起稀释了信号，而连续变量层与一等免疫分类重新拉开了梯度。
2. **抓出“阳性组口径冲突”**：Boll 2025 的阳性组是 `CR + PR`（明确剔除 `SD` 与 `NE`，707 例降至 466 例）；Holm 2022 的阳性组是疾病控制 `SD + PR + CR`（包含 `SD`），且只有治疗后第 3 周动态变化 `ΔNART` 广度显著（`p = 0.012`），基线 `TMB` 在 `n = 24` 中不显著（`p = 0.21`）。
3. **自动预警潜在队列同源性与无 OS 证据边界**：Wiki Lint 主动提示 Holm 2022（`NCT02108652`）与 Boll 2025 所含 IMvigor210 可能存在患者重叠，并明确标注三篇文献中没有任何一篇给出标志物与 OS 显著关联的阳性证据。
4. **Agent 自动同步 Zotero 语义彩色标签（零手工打标）**：
   - `BLADDER1`：`已编入Wiki`、`含关键图表`、`跨文献主线`、`口径冲突`
   - `MIBC2023`：`已编入Wiki`、`跨文献主线`、`含关键图表`、`口径冲突`
   - `NEOAG2022`：`已编入Wiki`、`跨文献主线`、`含关键图表`、`外周血动态标志物`

## 实测耗时与 Usage Credits 消耗

整套 4 轮完整复利工作流（3 篇 *Nature Communications* 精读看图 + 跨文献概念页初建与复利更新 + 跨文献 Query/Lint 编译回写 + 索引/日志/Zotero 标签自动维护）在 `https://api.zotwiki.site` 上共计消耗 **`1,094.93 Credits`**，仅占单张 30 天 Pass（`100,000 Credits`）的 **`1.09%`**。详细拆解见 [实测额度参考表](../../CREDIT-USAGE-GUIDE.md)。

> 注：为控制仓库体积并尊重原刊分发规范，本目录仅保留生成的 Markdown 知识页与对应的不可变条目元数据 JSON/MD（`archive/sources/`），未打包原始 PDF 文件；如需对照原刊，可凭上述 DOI 直接从 *Nature Communications* 开放获取页面下载。
