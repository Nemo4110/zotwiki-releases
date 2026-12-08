# ZotWiki

把 Karpathy 的 **LLM Wiki** 搬进 Zotero。免 API Key、看得懂论文图表，面向同主题多篇文献持续做**跨文献知识连接、概念复利与口径体检**，把 Zotero 文献库整理成 Obsidian 兼容的本地 Markdown 知识库，并自动双向镜像与维护 Zotero 标签。

![ZotWiki 与普通 AI 聊天插件对比](assets/gif1-llm-wiki-flow.gif)

> 本仓库为 **ZotWiki 客户端官方发布仓库**，仅用于分发 `.xpi` 安装包、`SHA256SUMS` 校验文件、更新说明和使用文档。ZotWiki 为独立开发者维护的闭源商业托管插件，源码不公开。关于本地权限与数据流向，请先阅读 [隐私与安全边界说明](PRIVACY-AND-SECURITY.md)。

## ZotWiki 解决什么问题

多数 Zotero AI 插件停留在“单篇 PDF 侧栏聊天框”：问完一篇论文，窗口一关知识就散了；论文之间的方法演进、样本重叠和指标口径分歧依然靠人脑硬记；模型只扫摘要或纯文本，写进笔记的结论常常没有可靠页码出处，图表和公式也容易看错。

受 Andrej Karpathy 的 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 范式启发，ZotWiki 把“围绕只读原始文献持续编译与复利本地 Markdown 知识库”的 **Ingest → Query → Lint** 闭环直接放进 Zotero 侧栏，并加上科研精读需要的硬约束：

1. **跨文献复利，而不是孤立单篇总结**：
   - **`Ingest`（编入复利）**：每编入一篇新论文，不只是写单篇笔记，还可以联动新建或迭代更新跨文献概念/综述页、`wiki/index.md` 总索引与 `wiki/log.md` 时间线日志，并由 Agent 自动维护 Zotero 语义彩色标签。
   - **`Query`（跨页综合与回写）**：先查 `wiki/index.md` 与已有知识页做跨文献综合回答，把有价值的横向对比和结论直接编译回写进 `wiki/`。
   - **`Lint`（知识库体检）**：持续核查多篇论文之间的终点口径冲突、样本队列重叠、PDF 版本漂移与未读页补证缺口。
2. **读过才准写，强证据防幻觉**：服务端按本轮实际执行的读取工具校验来源。只读了元数据或摘要只能标 `metadata` 或 `abstract`，不能冒充全文；实际读过的文字页和图表页分别写入 frontmatter 的 `text_pages` 与 `image_pages`，未读页码必须如实说明。
3. **看得懂 PDF 图表与公式**：默认 `auto` 模式下，纯文字页直接提文本；包含位图、表格、公式或扫描内容的页面在本地 PDF.js Worker 中渲染成页图交给多模态模型阅读。
4. **直通 Obsidian，同时双向镜像回 Zotero**：本地工作区分为 `sources/`、不可变快照 `archive/sources/` 和 `wiki/`。生成的 Markdown 知识页支持 `[[wikilink]]`、Mermaid 图与 Obsidian Properties / Bases 视图，同时自动在 Zotero 资料库中创建镜像条目、挂接本地 Markdown 附件并建立来源关系。
5. **对话中直接改 Zotero 元数据与彩色标签**：可以直接让侧栏 Agent 修改 Zotero 条目的标题、DOI、语义标签等实时元数据，并在同一轮对话里刷新工作区核对新快照。
6. **免 API Key、无自动续费**：侧栏直接用邮箱 8 位验证码登录，不需要自己配 API Key 或代理。

## 系统要求与当前边界

在安装前请先核对以下范围：

- **支持环境**：目前仅完成 **Windows 版 Zotero `10.0.x`** 实机验收，macOS 和 Linux 暂未验收。
- **精读节奏**：PDF 按批读取（默认 5 页，单次最多 10 页，单文件上限 64 MiB）。视觉读图并编译带强证据的跨文献知识页通常需要几十秒到几分钟，面向精读、课题积累和写综述前的扎实整理，不适合一次批量粗扫上百篇。
- **知识页组织范围**：支持在 `wiki/` 下创建单源知识页、跨文献概念/综述页、`wiki/index.md` 与 `wiki/log.md`，并以 `[[wikilink]]` 和不可变归档相对链接互链；当前 `wiki/` 采用扁平文件名（多级子目录规划中），跨页重命名链接暂需手动同步。

## 三步开始使用

![ZotWiki 免 API Key 邮箱登录与对话直改 Zotero 元数据](assets/gif3-login-and-metadata.gif)

### 第 1 步：下载并安装插件

1. 打开本仓库右侧 [Releases](../../releases) 页面，下载最新版的 `zotwiki-<版本号>.xpi` 与 `SHA256SUMS`。
2. 建议先在 PowerShell 核对文件哈希：
   ```powershell
   Get-FileHash .\zotwiki-<版本号>.xpi -Algorithm SHA256
   ```
3. 打开 Zotero 10，进入 `工具 -> 插件`，点击右上角齿轮选择 `Install Add-on From File`，选中下载的 `.xpi` 完成安装。

### 第 2 步：选本地工作区并邮箱登录

1. 在 Zotero 右侧栏打开 ZotWiki，点击最左侧导航栏的 `Settings`。
2. 在 `Workspace` 中填写本地空目录作为 `Workspace folder`（可以直接填你的 Obsidian Vault 路径，或单独建一个文件夹）。正式版默认服务地址已预填为 `https://api.zotwiki.site`，核对无误后点击 `Save settings`。
3. 切到 `Account`，输入邮箱点击 `Send code`，把邮件收到的 8 位数字验证码填入 `Email verification code` 并点击 `Sign in`。
4. 在 `Redeem a code` 中填入已购买的卡密或体验码，点击 `Redeem` 激活 30 天 Pass。

### 第 3 步：跑通你的第一个跨文献 LLM Wiki 复利闭环

1. 在 Zotero 主列表选中一个资料库，切到侧栏 `Workspace`，点击顶部 `↻`（`Refresh workspace`）完成首次来源导出。
2. 切回 `Chat`，点击 `@ Reference` 选中同主题的**第 1 篇**论文，先执行 **`Ingest`**：
   > “请读这篇论文正文和关键图表，在 `wiki/` 写一篇可溯源知识页，初始化 `wiki/index.md` 和 `wiki/log.md`，并为这条 Zotero 文献打上语义标签。”
3. 继续 `@ Reference` 同主题的**第 2、3 篇**论文，让 Agent 把新证据融合进**跨文献概念页**并更新索引与标签；随后直接发起 **`Query` + `Lint`**：
   > “先读 `wiki/index.md` 和已有知识页，对比这几篇论文的核心结论分歧、阳性终点口径差异与样本重叠风险，把综合结论和补读缺口回写成一份新页面。”
4. 本轮完成后，直接在本地 `wiki/` 或 Obsidian 中查看互链知识图谱与表格，也可以回 Zotero 查看自动创建的镜像条目和语义标签。

## 套餐、额度与实测消耗参考

ZotWiki 采用 **单次 30 天 Pass**，到期即止，**没有自动续费**：

| 项目 | 说明 |
| --- | --- |
| 商品形式 | 30 天 Pass（一次性卡密兑换，不自动续费，不叠加生效） |
| 有效期限 | 兑换成功后 `30 × 24` 小时 |
| 包含额度 | `100,000 Usage Credits`（`1 Credit = 4,000 tokens`，合计 4 亿 tokens，按实际模型输入、缓存与输出结算） |
| 购买方式 | 通过 [链动小铺官方商品页](https://wzyp.cn/item/6enhk3) 下单自动发卡（`ZW30-` 开头卡密），回到 Zotero 插件 `Settings -> Account` 兑换 |
| 参考价格 | 标准价 ¥99 / 30 天；当前种子期早鸟价与限量体验活动以 [商品页](https://wzyp.cn/item/6enhk3) 实时标注为准 |

### 实测额度参考（基于 `https://api.zotwiki.site` 真实结算）

本地浏览、预览和同步不扣减额度，仅模型推理结算。以最新实测的 **3 篇 *Nature Communications* 跨文献 LLM Wiki 完整复利集群**（4 轮 107 次工具调用，含 9 页图表视觉读图、7 份共 161 KB 互链 Markdown 与 Zotero 标签同步）为例，总计仅消耗 **`1,094.93 Credits`**（仅占 1 张 Pass 的 **`1.09%`**）：

| 使用方式 | 实测消耗区间 | 一张 100,000 Credits Pass 估算可覆盖量 |
| --- | --- | --- |
| 日常问答 / 查摘要 / 批量维护 Zotero 元数据与标签 | 5 – 30 Credits / 次 | **3,000+ 次** |
| 单篇论文精读（文字 + 2–4 页图表视觉核对 + 写知识页） | 150 – 280 Credits / 篇 | **约 350 – 650 篇** |
| **完整 3 篇同主题跨文献复利集群**（3 篇精读看图 + 跨文献概念页 + Query/Lint 回写） | **约 1,100 Credits / 组** | **约 90 组（约 270 篇深度互联文献）** |
| 超长 PDF（50–120 页综述/学位论文）多批看图重度精读 | 500 – 1,500 Credits / 篇 | **约 65 – 200 篇** |

完整分阶段耗时、token 折算与省额度技巧见 [Usage Credits 实测参考表](CREDIT-USAGE-GUIDE.md)。

**售后与退款规则**：付款与发卡由合作发卡平台处理，ZotWiki 不在插件内直接扣款。未兑换卡密在兑换前不记名且不会随时间过期；如遇发卡异常、重复下单或使用障碍，请通过下方反馈渠道提供订单号与排查信息，经人工复核确认退款后会撤销未兑换卡密或停用对应 Pass。

## 真实论文知识库示例

### 1. 非 CS 跨文献 LLM Wiki 复利样板：尿路上皮癌免疫治疗（3 篇 *Nature Communications*，`v0.20.0`）

![3 篇 Nature Communications 跨文献复利集群与 Obsidian 预览](assets/showcase-llm-wiki-cluster.png)

这套样板由正式版 `v0.20.0` 直连线上 `https://api.zotwiki.site` 跑出，**7 份知识页正文未经任何人工改写**。它完整演示了连续编入 3 篇同主题开放获取论文后，知识库如何产生单篇摘要看不到的复利洞察：

- **定量拆解“高免疫浸润亚型悖论”**：对照 Boll 2025（TCGA `LumP` 35.6% 应答率）与 Robertson 2023（`S1` 免疫沙漠 15% CR vs `S2` 激活浸润 47% CR），定位标签层混杂如何稀释信号；
- **自动揪出跨论文阳性终点口径冲突**：Boll 2025 仅以 `CR + PR` 为应答（剔除 `SD` 与 `NE`），而 Holm 2022 将 `SD` 计入疾病控制 `SD + PR + CR`，且治疗第 3 周外周血 `ΔNART` 显著（`p = 0.012`）而基线 `TMB` 不显著（`p = 0.21`）；
- **自动预警队列同源性并同步 Zotero 彩色标签**：提示 `NCT02108652` 与 `IMvigor210` 潜在患者重叠、三篇均缺 OS 阳性证据，并自动为三条 Zotero 文献维护 `已编入Wiki`、`跨文献主线`、`含关键图表`、`口径冲突`、`外周血动态标志物` 标签。

![跨文献 Query 综合与 Wiki Lint 口径冲突核查](assets/showcase-lint-conflicts.png)

- 样板总览与复利发现说明：[examples/urothelial-ici-llm-wiki/README.md](examples/urothelial-ici-llm-wiki/README.md)
- 总索引与时间线日志：[index.md](examples/urothelial-ici-llm-wiki/wiki/index.md) · [log.md](examples/urothelial-ici-llm-wiki/wiki/log.md)
- 跨 3 篇迭代复利的概念总览页：[concept-urothelial-ici-biomarkers.md](examples/urothelial-ici-llm-wiki/wiki/concept-urothelial-ici-biomarkers.md)
- 跨文献 Query 综合与 Wiki Lint 体检页：[synthesis-ici-divergences-and-lint.md](examples/urothelial-ici-llm-wiki/wiki/synthesis-ici-divergences-and-lint.md)
- 3 篇单源知识页：[Boll 2025](examples/urothelial-ici-llm-wiki/wiki/bladder-cancer-immunotherapy-meta-2025.md) · [Robertson 2023](examples/urothelial-ici-llm-wiki/wiki/mibc-neoadjuvant-ici-subtypes-2023.md) · [Holm 2022](examples/urothelial-ici-llm-wiki/wiki/neoantigen-cd8-peripheral-muc-2022.md)

### 2. CS 领域单源精读与 Bases 视图示例：DeepSeek 技术报告系列（V2 / V3 / R1，`v0.19.1`）

![ZotWiki 视觉读图、Obsidian Bases 与 Zotero 双向镜像](assets/gif2-visual-wiki.gif)

- 系列总览与阅读证据说明：[examples/deepseek-series/README.md](examples/deepseek-series/README.md)
- DeepSeek-V2（`text_pages`: 8 页，`image_pages`: 4 页）：[deepseek-v2.md](examples/deepseek-series/wiki/deepseek-v2.md)
- DeepSeek-V3（`text_pages`: 8 页，`image_pages`: 4 页，含未读页边界声明）：[deepseek-v3.md](examples/deepseek-series/wiki/deepseek-v3.md)
- DeepSeek-R1（`text_pages`: 38 页，`image_pages`: 7 页，含 v2 版本差异核对与附录 F 翻查）：[deepseek-r1.md](examples/deepseek-series/wiki/deepseek-r1.md)
- Obsidian Bases 视图配置：[Pages.base](examples/deepseek-series/Pages.base)

## 反馈与联系

- 问题反馈与功能建议：在本仓库提交 [Issues](../../issues)（请勿在公开 Issue 中粘贴邮箱验证码、完整卡密、私人 PDF 或本机敏感路径）。
- 联系邮箱：`support@zotwiki.site`

## English Summary

ZotWiki is a closed-source, local-first **LLM Wiki** workbench for **Zotero 10 on Windows**, inspired by Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Instead of isolated single-PDF sidebar chats, ZotWiki runs a full **Ingest → Query → Lint** compounding loop across related papers: it reads both extracted PDF text and rendered page images for figures/tables, enforces server-side reading evidence (`text_pages` and `image_pages`), compiles interlinked Obsidian-compatible Markdown pages (`wiki/index.md`, `wiki/log.md`, source pages, and cross-paper concept/synthesis pages), audits cross-study endpoint discrepancies, mirrors pages back into Zotero, and maintains live Zotero semantic tags in the same turn. Sign in inside the sidebar with an 8-digit email code (no API key setup) and redeem a one-time 30-day Pass (`100,000 Usage Credits`, no auto-renewal — a full 3-paper *Nature Communications* compounding cluster uses ~`1,095 Credits`, ~`1.09%` of one Pass). See [PRIVACY-AND-SECURITY.md](PRIVACY-AND-SECURITY.md) for local permission and data boundaries and [CREDIT-USAGE-GUIDE.md](CREDIT-USAGE-GUIDE.md) for measured credit consumption.
