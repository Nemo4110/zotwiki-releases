# ZotWiki

把 Karpathy 的 LLM Wiki 搬进 Zotero。免 API Key、看得懂论文图表，把 Zotero 文献持续整理成 Obsidian 兼容的本地 Markdown 知识页，并自动镜像回 Zotero。

![ZotWiki 与普通 AI 聊天插件对比](assets/gif1-llm-wiki-flow.gif)

> 本仓库为 **ZotWiki 客户端官方发布仓库**，仅用于分发 `.xpi` 安装包、`SHA256SUMS` 校验文件、更新说明和使用文档。ZotWiki 为独立开发者维护的闭源商业托管插件，源码不公开。关于本地权限与数据流向，请先阅读 [隐私与安全边界说明](PRIVACY-AND-SECURITY.md)。

## ZotWiki 解决什么问题

多数 Zotero AI 插件是临时侧栏聊天框：问完一篇论文，窗口一关知识就散了；模型只扫摘要或纯文本，写进笔记的结论常常没有可靠页码出处，图表和公式也容易看错。

受 Andrej Karpathy 的 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 思路启发，ZotWiki 把“围绕只读原始资料持续编译本地 Markdown 知识库”的工作流直接放进 Zotero 侧栏，并加上科研精读需要的硬约束：

1. **读过才准写，强证据防幻觉**：服务端按本轮实际执行的读取工具校验来源。只读了元数据或摘要只能标 `metadata` 或 `abstract`，不能冒充全文；实际读过的文字页和图表页分别写入 frontmatter 的 `text_pages` 与 `image_pages`。每篇知识页包含“证据与推理”“范围与局限”“覆盖情况”和“来源链接”，未读页码必须如实说明。
2. **看得懂 PDF 图表与公式**：默认 `auto` 模式下，纯文字页直接提文本；包含位图、表格、公式或扫描内容的页面在本地 PDF.js Worker 中渲染成页图交给多模态模型阅读。
3. **直通 Obsidian，同时双向镜像回 Zotero**：本地工作区分为 `sources/`、不可变快照 `archive/sources/` 和 `wiki/`。生成的 Markdown 知识页已实测兼容 Obsidian 的 Properties 和 Bases 视图，同时自动在 Zotero 资料库中创建镜像条目、挂接本地 Markdown 附件并建立来源关系。
4. **对话中直接改 Zotero 元数据并同轮核对**：可以直接让侧栏 Agent 修改 Zotero 条目的标题、DOI、标签等实时元数据，并在同一轮对话里按需刷新工作区核对新快照。
5. **免 API Key、无自动续费**：侧栏直接用邮箱 8 位验证码登录，不需要自己配 API Key 或代理。

## 系统要求与当前边界

在安装前请先核对以下范围：

- **支持环境**：目前仅完成 **Windows 版 Zotero `10.0.x`** 实机验收，macOS 和 Linux 暂未验收。
- **精读节奏**：PDF 按批读取（默认 5 页，单次最多 10 页，单文件上限 64 MiB）。视觉读图并生成带证据的知识页通常需要几十秒到几分钟，面向精读和写综述前的扎实整理，不适合一次批量扫上百篇。
- **知识页范围**：当前生成单页 `draft` Markdown 草稿与标准相对路径链接，暂不自动维护跨页 `[[wikilink]]` 重命名。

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
4. 在 `Redeem a code` 中填入已购买的卡密或内测码，点击 `Redeem` 激活 30 天 Pass。

### 第 3 步：生成你的第一篇可溯源知识页

1. 在 Zotero 主列表选中一个资料库，切到侧栏 `Workspace`，点击顶部 `↻`（`Refresh workspace`）完成首次来源导出。
2. 切回 `Chat`，点击 `@ Reference` 选中一篇带 PDF 附件的论文，发送例如：“请读这篇论文前 5 页（含图表），在 `wiki/` 写一篇中文精读知识页，重点整理研究问题、方法和主要实验表格。”
3. 本轮完成后，直接在本地 `wiki/` 或 Obsidian 中查看生成的知识页，也可以回 Zotero 查看自动创建的镜像条目。

## 套餐、额度与售后说明

ZotWiki 采用 **单次 30 天 Pass**，到期即止，**没有自动续费**：

| 项目 | 说明 |
| --- | --- |
| 商品形式 | 30 天 Pass（一次性卡密兑换，不自动续费，不叠加生效） |
| 有效期限 | 兑换成功后 `30 × 24` 小时 |
| 包含额度 | `100,000 Usage Credits`（内部整数用量单位，按实际模型输入、缓存与输出 token 结算） |
| 购买方式 | 通过 [链动小铺官方商品页](https://wzyp.cn/item/6enhk3) 下单自动发卡（`ZW30-` 开头卡密），回到 Zotero 插件 `Settings -> Account` 兑换 |
| 参考价格 | 标准价 ¥99 / 30 天；当前种子期早鸟价以 [商品页](https://wzyp.cn/item/6enhk3) 实时标注为准 |

*实测用量参考*：[上线前补入公开 arXiv 论文实测数据，例如单篇 5 到 10 页含图表精读大致消耗的 Credits 区间]。

**售后与退款规则**：付款与发卡由合作发卡平台处理，ZotWiki 不在插件内直接扣款。未兑换卡密在兑换前不记名且不会随时间过期；如遇发卡异常、重复下单或使用障碍，请通过下方反馈渠道提供订单号与排查信息，经人工复核确认退款后会撤销未兑换卡密或停用对应 Pass。

## 真实论文知识页示例

![ZotWiki 视觉读图、Obsidian Bases 与 Zotero 双向镜像](assets/gif2-visual-wiki.gif)

仓库已收录一套由正式版 `v0.19.1` 连接 `https://api.zotwiki.site` 跑出的 **DeepSeek 技术报告系列（V2 / V3 / R1）** 原始知识页，全部为插件直接输出、未经人工修改：

- 系列总览与阅读证据说明：[examples/deepseek-series/README.md](examples/deepseek-series/README.md)
- DeepSeek-V2（`text_pages`: 8 页，`image_pages`: 4 页）：[deepseek-v2.md](examples/deepseek-series/wiki/deepseek-v2.md)
- DeepSeek-V3（`text_pages`: 8 页，`image_pages`: 4 页，含未读页边界声明）：[deepseek-v3.md](examples/deepseek-series/wiki/deepseek-v3.md)
- DeepSeek-R1（`text_pages`: 38 页，`image_pages`: 7 页，含 v2 版本差异核对与附录 F 翻查）：[deepseek-r1.md](examples/deepseek-series/wiki/deepseek-r1.md)
- Obsidian Bases 视图配置：[Pages.base](examples/deepseek-series/Pages.base)

## 反馈与联系

- 问题反馈与功能建议：在本仓库提交 [Issues](../../issues)（请勿在公开 Issue 中粘贴邮箱验证码、完整卡密、私人 PDF 或本机敏感路径）。
- 种子用户交流与售后群：[填入微信/QQ 群入口]
- 联系邮箱：`support@zotwiki.site`

## English Summary

ZotWiki is a closed-source, local-first AI knowledge workbench for **Zotero 10 on Windows**, inspired by Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Instead of disposable sidebar chat, ZotWiki reads your PDFs (both extracted text and rendered page images for figures/tables), enforces server-side reading evidence (`text_pages` and `image_pages`), writes Obsidian-compatible Markdown pages under `wiki/`, mirrors them back into Zotero with bidirectional source relations, and lets you update live Zotero metadata in the same turn. Sign in inside the sidebar with an 8-digit email code (no API key setup) and redeem a one-time 30-day Pass with no auto-renewal. See [PRIVACY-AND-SECURITY.md](PRIVACY-AND-SECURITY.md) for local permission and data boundaries.
