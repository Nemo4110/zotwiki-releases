# DeepSeek 技术报告系列实测知识页样例

本目录收录了 3 篇由正式版 **ZotWiki `v0.19.1`** 连接 `https://api.zotwiki.site` 在 Windows 11 + Zotero `10.0.8` 环境下生成的真实知识页。目录内 `wiki/*.md` 均为插件原始输出，**未做任何人工润色或补写**。

## 样例清单与阅读证据

三篇原始论文均为公开的 arXiv 技术报告 PDF，放在 Zotero 测试资料库的 `DeepSeek Technical Reports` 分类下。生成知识页后，ZotWiki 自动在 Zotero 的 `ZotWiki` 分类下创建了 3 条镜像文档条目，挂接对应本地 Markdown 附件，并与原论文条目建立了双向 `dc:relation` 关联。

| 论文与 arXiv 编号 | 原始知识页 | 实际读取文字页 (`text_pages`) | 实际读取页图 (`image_pages`) | Zotero 双向镜像关系 |
| --- | --- | --- | --- | --- |
| DeepSeek-V2 (`arXiv:2405.04434`, v5) | [deepseek-v2.md](wiki/deepseek-v2.md) | 8 页（第 1 至 8 页） | 4 页（第 1、5、7、8 页） | 镜像 `GSJNPT77` 与原条目 `X3RTYBMN` 互链 |
| DeepSeek-V3 (`arXiv:2412.19437`, v2) | [deepseek-v3.md](wiki/deepseek-v3.md) | 8 页（第 1 至 8 页） | 4 页（第 1、5、7、8 页） | 镜像 `NJEATDHP` 与原条目 `PDSWJLNF` 互链 |
| DeepSeek-R1 (`arXiv:2501.12948`, v2) | [deepseek-r1.md](wiki/deepseek-r1.md) | 38 页（第 1 至 16、56 至 63、66 至 70、74 至 77、80 至 84 页） | 7 页（第 1、3、4、5、6、7、9 页） | 镜像 `JTPJURD9` 与原条目 `LEBQVZY8` 互链 |

## 这些样例能看出什么

点开上面三篇 Markdown，可以重点看 ZotWiki 与普通“PDF 总结聊天框”的三处差异：

1. **未读页直接写明边界，不硬编公式与数据**
   在 [deepseek-v3.md](wiki/deepseek-v3.md) 中，本轮读取范围止于第 8 页。模型完整整理了前 8 页的路由与门控公式（公式 12 至 15），同时明确标注“核心的偏置项 `b_i` 与更新速率 `γ` 在未读的第 9 页，不能复述其精确更新算法”，并把尚未读到正文 2.2 节的 MTP 降级标为“目标声明级证据”。
2. **多模态读图并区分原文口径与目视估计**
   在 [deepseek-v2.md](wiki/deepseek-v2.md) 中，模型结合第 1、5、7、8 页渲染页图，讲清了 MLA 低秩压缩与解耦 RoPE 为什么必须拆开的因果链，同时把 Figure 1(b) 的“目视读数”和论文摘要给出的“42.5% / 93.3% / 576% 原文标注”分开列明，并注明 DeepSeekMoE 正文第 9 至 11 页未读。
3. **核对元数据与 PDF 版本差异，并按需跨页查附录**
   在 [deepseek-r1.md](wiki/deepseek-r1.md) 中，模型发现 Zotero 条目元数据记录日期为 `2025-01-22`，但本地 PDF 第 1 页印着 `arXiv:2501.12948v2 [cs.CL] 4 Jan 2026`，因此在正文开头主动提示版本差异。由于 v2 把蒸馏小节移至补充材料 F 节，模型没有停在前几页，而是继续翻读第 56 至 84 页的对应段落（累计 38 页文本、7 页页图）才补全蒸馏路线的证据。

## 在 Obsidian 中预览 Bases 视图

本目录附带了插件生成的 [Pages.base](Pages.base) 视图文件：

1. 将 `examples/deepseek-series/` 文件夹复制到本地，在 Obsidian 中作为 Vault 打开（或直接放进现有 Vault）。
2. 打开 `Pages.base`，即可在 Obsidian Bases 表格视图中看到 3 篇知识页自动识别出的 `Title`、`Status` 和 `Sources` 计数。
3. 说明：知识页正文中的 `../archive/sources/...` 相对链接指向本地工作区的只读来源快照（Zotero 元数据与 PDF 归档）。为控制公开仓库体积且避免二次分发原始 PDF，本示例目录未附带 `archive/sources/` 归档文件。
