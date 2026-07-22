# Marginalia

> **读论文，让 Claude Code 或 Codex 当你的研究助理 —— 帮你读，也帮你管。**

Marginalia 把 Claude Code / OpenAI Codex 接进 macOS 阅读器，让当前选择的
AI 助手同时扮演两个角色：

- 📖 **阅读伙伴** — AI 默认就知道你在读哪篇论文、刚刚划选的段落、画过的高亮、过往的对话。
  直接问「这段公式怎么理解」「§3 总结一下」「这个 claim 之前有人做过吗」——
  **零复制粘贴、零上下文重述**。
- 📚 **文献库管家** — Library chat 让 AI 看到**整个文献库**。
  问「我之前哪篇论文用过 contrastive loss？」「对比这三篇 diffusion 方法的区别」
  「找出所有讨论 MoE 的论文」—— AI 助手用自带工具在
  你的本地文献库 + MinerU 解析出的全文里搜，无需 MCP server、无需自定义工具。
- 🖍 **批注本地化** — 7 色高亮 + 行内备注、每篇论文独立 AI 会话历史、
  一键 zip 备份。**文件全在本地磁盘**，不上云、不锁定。

[**⬇ 下载 v0.9.1**](https://github.com/chenhaoqcdyq/marginalia-releases/releases/latest) ·  macOS · Apple Silicon + Intel · [English README](README_EN.md)

---

## 🆕 News — v0.9.1（2026-07-22）

修复 Claude 在包含 thinking / tool block 时可能把同一回答显示两遍的问题，
并为 My Library 增加可搜索、可同步、可备份的自定义论文备注。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.9.1)

- 🔁 **Claude 流式去重**：完整 `assistant` 快照绑定到真实 SSE block index，
  覆盖已经生成的 token，而不是创建第二份正文。
- 🧵 **监听与发送竞态保护**：过期的重叠监听不会再次消费 token；快速双击或
  Enter 连发不会启动两条相同 Agent 流。
- 📝 **My Library 论文备注**：表格新增备注列，支持多行编辑、清空和
  `⌘/Ctrl + Enter` 保存；也可从论文右键菜单进入。
- 🔍 **备注可搜索**：文献库搜索同时匹配标题、作者、摘要和备注。
- ☁️ **同步与备份**：备注通过数据库 v8 迁移进入 `papers.note`，沿用 libSQL
  云同步并进入 zip 导出/恢复；旧备份保持兼容。

---

## 🆕 News — v0.9.0（2026-07-21）

新增**原生长期记忆**和默认关闭的**用户知识画像**，同时修复 Codex 内置论文
搜索 skill 因沙箱禁止联网而无法访问公开 API 的问题。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.9.0)

- 🧠 **Claude / Codex 共用 Memory Core**：经过用户批准的偏好、事实、决策、
  纠错和工作流跨 Agent、跨会话保留；候选未经审核绝不会进入 prompt。
- 🔎 **可选知识画像**：用 L0–L4 表示概念掌握程度；介绍论文时，熟悉内容简写、
  部分掌握内容先复习、陌生内容先补直觉和先修知识。
- 🛡 **默认关闭、随时退出**：知识画像升级后保持关闭；关闭立即停止捕获、检索
  和注入，并清理派生上下文。原始聊天 JSONL 和敏感凭证不会进入画像。
- 🧾 **完整审核 UI**：可手动添加，也可审核 `我熟悉 X / 我不懂 Y` 产生的候选；
  支持编辑、批准、拒绝、归档、恢复、删除、来源证据和置信度。
- 🌐 **Codex 论文搜索联网**：在保持 `workspace-write` 文件边界的同时开放出站
  网络，arXiv / OpenAlex / Semantic Scholar / HF Daily skills 可正常查询。
- 💾 **同步与备份**：Memory 和 Knowledge Profile 进入 libSQL 云同步与 zip
  备份；旧备份仍可导入，知识画像恢复后仍默认关闭。

---

## 🆕 News — v0.8.1（2026-07-20）

Claude 与 Codex 现在可以在同一个 Marginalia 窗口里**同时存在、同时运行**，
并修复新建 Agent 卡顿和工具卡片顺序错误。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.8.1)

- 🤖 **每个标签独立选择 Agent**：`＋` 使用 Settings 中的默认后端，右侧小箭头
  可明确选择 Claude 或 Codex，不再需要为了新对话切换全局后端。
- 🟡 **后台持续运行**：切到另一个聊天标签、My Library、Search arXiv 或
  Trending 都不会终止任务。Ask Claude 右侧黄点表示运行中，完成后变绿。
- ⚡ **新建对话更快**：提示词建议立即出现；历史 prompt 扫描使用请求合并、
  前后端缓存和后台阻塞线程；隐藏标签页减少无意义渲染。
- 🧩 **文字/工具严格按事件顺序穿插**：工具卡在实际调用位置出现，完成结果
  回填原卡片，不再把所有工具堆到回答正文上方。
- 🧵 **Claude/Codex 会话互相隔离**：每个标签固定自己的 backend 和 session，
  两种 Agent 可以同时流式输出、分别恢复历史。

---

## 🆕 News — v0.8.0（2026-07-15）

新增 **Claude Code / OpenAI Codex 双聊天后端**，并改进文献库排序与
HuggingFace Trending 日期体验。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.8.0)

- 🤖 **双后端切换**：Settings → Chat backend 全局选择 Claude 或 Codex，
  同时作用于单篇论文聊天和 Library chat；可单独指定 Codex 模型。
- 🧰 **Codex 原生流式 UI**：`codex exec --json` 的回答、reasoning、命令、
  文件修改、MCP 调用和 web search 都显示在现有聊天界面，支持停止生成。
- 🕘 **Codex 历史完整接入**：支持 thread 续接、⌛ 历史列表、🔍 跨会话搜索，
  直接读取 `~/.codex/sessions`；Claude/Codex 会话互不串线。
- 📄 **论文上下文自动注入**：每篇工作目录安装 `AGENTS.md`，论文元信息、
  当前 PDF 选区与全文位置自动进入 Codex prompt，体验与 Claude 保持一致。
- 📚 **Library 双排序**：可选“加入时间”或“发布时间”倒序并记住选择；新导入
  arXiv/HF 论文保存精确发布日期，旧 arXiv 论文可从 id 推断年月。
- 🤗 **Trending 日期修复**：每次打开默认当天；日期不能超过今天，到今天后
  下一天按钮自动禁用，Weekly / Monthly 请求也不会越过当天。

---

## 🆕 News — v0.6.0（2026-05-24）

新增**文献库级 Claude 聊天**+ 论文范围选择器 + 浏览器式聊天标签页 + 弹出聊天窗口。
现在可以同时跑多个 Claude 会话在不同 scope 上 —— 一个聊单篇论文细节，一个聊
整个 V2A 文件夹的综述，互不打扰。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.6.0)

- 💬 **Ask Claude 标签**：文献库新增第四个顶级 tab，直接和 Claude 聊**整个库**
  而不是单篇论文。后台合成一个 `library-index` 工作目录（`INDEX.md` + 每篇
  `meta.json` + MinerU markdown 软链），Claude 自带的 `Read` / `Glob` / `Grep`
  就能用 —— 不需要任何 MCP server。
- 🎯 **Scope 选择器**：聊天 header 上的红色 pill `📚 N papers ▾` 打开 popover，
  三种预设：
  - **自定义选择**（默认）：选文件夹 + 单篇，可搜索；popover 底边可拖拽调高。
  - **整个文献库**：v0.5.x 旧行为。
  - **最近 N 篇**：默认 20 篇最近打开。
  只 materialize 选中的子集到工作目录。`INDEX.md` 自带 `_Scope:_` 行让 Claude
  自己知道当前看的是哪个子集。
- 🗂 **浏览器式聊天标签页**：聊天 header 的 `+` 按钮像浏览器一样开一个新 tab。
  每个 tab 有独立 session id 和持久化、后台保持运行（mounted + CSS 隐藏，流式
  消息继续接收）、tab 标题自动用最近一句问题填充。`×` 关掉任一 tab，最后一个
  关掉后自动新开空 tab。
- 🪟 **弹出聊天窗口**：新增 `open_chat_window` 命令，把任意聊天独立成一个 macOS
  窗口，可以 library chat + paper chat 同屏并排，reader 不挤。
- 🛠 修复：library SQL `archived_at` 判断写反（把"临时预览"当成已入库），
  现在 library chat 终于看得到真实的文件夹分组；聊天滚动两个父容器漏了
  `min-h-0` 导致 composer 跑出去，已修。

---

## 🆕 News — v0.5.0（2026-05-24）

PDF 内**引用卡片**+ 对话 **Preview 重设计**。点 `[N]` 就地浮出论文卡片
（标题、参考文献全文、首页缩略图、Jump、Bookmark、应用内打开）；点
`Figure 3` / `Table 2` 直接跳图体，自带"← 返回上一位置" pill。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.5.0)

- 🎯 **点 [N] 浮出卡片**：不再跳走、不再丢上下文。卡片随 PDF 滚动/
  缩放跟随，ESC 或点外部消失。
- 🧠 **智能识别 Figure / Table / Section / Algorithm / Theorem**：
  非参考文献的跨页链接直接跳目标（且自动上移 ~320pt 让图体进入视口，
  而不是只看到 caption），并在右上角浮一个 ← Back to page N pill。
- 🖼 **卡片左侧首页缩略图**：本地库命中秒出，未命中走 arXiv 下载（流式
  进度条），结果磁盘缓存。
- ➡ **红色 → 按钮：应用内打开**这篇引用论文（已在库 → 聚焦旧窗口；
  不在库 → 下载 + 入库 + 开新 reader 窗口）。Loading overlay 带真实
  进度条和取消按钮，10MB 下载也不会把你卡死。
- 🔖 **卡片内 Bookmark**：选已有文件夹或现场新建一个，原子化入库 + 关联
  文件夹。
- 📚 **引用解析**：MinerU 的 paper.md 被解析成有编号的参考文献表；卡片
  通过目标位置文本反查 `[N]` 条目（避开了源文本 `[9, 10, 11]` 簇的
  误判）。
- 💬 **Preview 重设计**：用户问题改成右对齐玫红色聊天气泡 `Q1 / Q2`
  编号，与 markdown assistant 回答有明显视觉区分；导航按钮换成
  `« ‹ › »` 图标，`‹ Prev Q` 智能两段式（先回到当前问题开头，已在
  开头则跳上一问题）；自动过滤 `<system-reminder>` / tool_result /
  hook 注入的"伪用户消息"。
- 🛠 **PDFView 生命周期修复**：返回文献库现在原子从视图树移除 PDFView
  （之前某些合成路径下会残留上一篇论文的页面），再次打开论文时
  pending frame 也会重新应用。
- ⚙ **Tauri 多 webview 适配**：所有可能在卡片浮层出现后被主 reader 调
  到的命令统一换成 `tauri::Webview` 参数（`WebviewWindow` 在多 webview
  窗口上会报 "current webview is not a WebviewWindow"）。

---

## 🆕 News — v0.4.0（2026-05-22）

macOS 原生 **PDFKit 渲染器**成为默认，附带完整标注层。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.4.0)

- 🖥 **PDFKit 默认开启**：丝滑捏合 / 滚动、原生选区、内存更低、各缩放
  级别都清晰；PDF.js 作为跨平台后备。
- 🖍 **标注**：选区 → 7 色调色板 → 可选笔记 → Highlight，存到
  `~/.alphaxiv++/papers/<id>/annotations.json`，下次打开真·PDFAnnotation
  重绘。点击已有 highlight 加载回 ribbon 编辑/删除，⌘↵ 保存。
- 🎈 **Hover marginalia 气泡**：鼠标停留 highlight 时在 PDF 列右侧弹出
  小气泡显示页码、选区预览、笔记。
- 💡 **Ask AI 按钮**：标注 ribbon 上一键把选区 + 笔记写入
  `current_selection.md`，让下一条 Claude prompt 自动带上下文。
- 🧰 修复：PDFView 不再遮 React header（contentLayoutRect Y 翻转 bug）；
  objc2 0.6 NSString 转换 panic；"返回文献库"后点同篇论文重新进 reader。

---

## 🆕 News — v0.3.0（2026-05-21）

最新大版本带来 HF Daily 体验重做、搜索源扩展、智能缓存和论文打开零等待。
[完整 release notes →](https://github.com/chenhaoqcdyq/marginalia-releases/releases/tag/v0.3.0)

- 🤗 **HF Daily 全新面板**：Daily / Weekly / Monthly 范围切换、Top / Hot /
  Newest 排序、日期 ◀▶ 翻历史、提交人头像、💬 加入讨论、缩略图点击放大、
  摘要展开、关键词点击过滤。设置里可填可选的 HuggingFace token。
- ⚡ **按天共享缓存 + 后台预取**：跑完 Monthly 后，切到 Weekly / Daily 0 网络
  请求。HF 面板挂载时每 10 分钟静默刷新 today。
- 🔎 **OpenAlex 加入搜索（默认）**：2.5 亿篇论文，无 key，100k 次 / 天 / IP，
  比 arXiv / Semantic Scholar 都宽松。
- ⚡ **点击 trending 论文 0 等待**：reader 立即出现 + 占位"下载中"，PDF
  和数据库写入在后台跑。
- 🔄 **状态全记住**：Library / Search / Trending 三个标签页各自记滚动位置、
  上次搜索/筛选状态；侧栏 All / Inbox / 文件夹点击自动切回 My Library。
- ⚙ **设置面板重设计**：气泡式卡片，网络诊断 2 列卡片网格（绿/红状态点 +
  延迟徽章 + 可展开报错），手动代理设置即时生效。
- 🖼 **PDF 渲染清晰度可调**（默认 2× = Retina 原生，匹配 macOS 预览）；
  Intel Mac 老 Safari 用兼容模式切到 PDF.js legacy worker。
- 🆕 **新图标**：米黄 squircle + 红色 margin mark。
- 🔔 **应用内更新检查**：启动自动检测新版本，header 右上跳红色徽章；
  ETag 缓存避开 GitHub 限流。

---

## 简介

**Marginalia** 是一款 macOS 桌面应用——左边读 PDF 论文，右边运行真正的
Claude Code 或 OpenAI Codex。你在 PDF 上划选的文字、论文全文和每篇论文的
对话历史，会自动注入当前 AI 的上下文里。
不需要复制粘贴、不需要切换窗口、不需要重新讲一遍上下文。

名字来自学术传统中**写在书页边缘的批注**（marginalia）——我们把这件事自动化、规模化，然后接进 AI 对话。

---

## 截图

### 文献库 — 集中管理所有论文
![文献库](screenshots/01-library.png)

- 按文件夹组织（V2A、video、…），可嵌套展开
- 一键导入：本地 PDF / arXiv ID / PDF URL / BibTeX 批量粘贴
- MinerU 解析状态实时显示
- 可按**加入时间**或**论文发布时间**倒序排列
- 右键论文：归档 / 重命名 / 删除

### 发现 — HuggingFace Daily Papers
![Trending](screenshots/02-trending.png)

- **Daily / Weekly / Monthly** 范围切换，**Top / Hot / Newest** 排序
- ◀ ▶ 翻看今天及任意历史日期的 daily papers（禁止未来日期）
- 提交人头像（点跳 HF 主页）、💬 加入讨论按钮（深链到 paper 评论页）、
  缩略图点击放大 lightbox、AI 关键词点击过滤
- **按天共享缓存**：跑完 Monthly 切到 Weekly / Daily 0 网络请求；后台
  每 10 分钟静默刷新 today
- 一键 `+ Add to library` 或 **点 title 直接进 reader**（PDF 后台下载，
  界面不卡）
- 设置里可填可选的 **HuggingFace token** 进 polite pool 避开 Monthly 限流

### 阅读 — PDF + AI 助手并排
![阅读视图](screenshots/03-reader.png)

- 左边连续滚动 PDF，支持双指捏合缩放、文字选区高亮持久化
- 右边运行真正的 Claude Code 或 `codex exec`（不是 API 套壳）
- 当前 AI 自动看到你在读哪篇、选了哪段
- `＋` 右侧小箭头可为每个标签独立选择 Claude 或 Codex，二者可同时工作
- 回答文字、reasoning、命令、搜索和其他工具卡片按实际时间顺序穿插显示
- 切换聊天标签或返回文献库后 Agent 保持后台运行；黄点运行中、绿点已完成
- `历史` / `搜索` 管理每篇论文的多个 Claude 或 Codex 对话

---

## 功能清单

- ✅ **三栏阅读器**：文件夹侧栏 · PDF 查看器 · Claude Code / Codex 聊天
- ✅ **文献库**：SQLite 后端，支持文件夹、归档、最近阅读、临时预览，以及
  加入时间 / 发布时间双排序
- ✅ **多来源导入**：
  - 本地 PDF 拖入
  - arXiv ID / URL 一键导入
  - 任意 PDF URL 下载
  - **BibTeX 批量粘贴**（后台导入，自动按 arxiv_id 去重，归类到任意文件夹）
  - **OpenAlex（默认，无 key，100k 次/天/IP）** / Semantic Scholar / arXiv
    三选一搜索，结果按 query 缓存切换标签页秒出
  - 🤗 HuggingFace Daily Papers（Daily / Weekly / Monthly + 多种排序）
- ✅ **PDF 查看器**：连续滚动 · 双指捏合缩放（WebKit 手势）· 页面虚拟化（开 100 页论文不爆内存）· 文字选区**持久高亮**（点别处也不消失）
- ✅ **每论文独立 AI 会话**：Claude / Codex 都支持续接、开新会话、历史恢复
  与跨会话搜索；不同标签可固定不同 Agent 并在后台并行运行
- ✅ **有序流式回答**：Markdown 文字、reasoning 和工具卡片按 Claude content
  block / Codex item 的事件顺序穿插，工具结果回填原位置
- ✅ **Markdown + KaTeX preview pane**：AI 回复的公式实时渲染，不再是 `$$\sum$$` 字面字符
- ✅ **MinerU 集成**（可选）：云端解析 PDF 为结构化 markdown（LaTeX 公式 + 真表格 + 抽取图表），后台跑不阻塞
- ✅ **选区 → AI 自动注入**：PDF 上划选后，下一条 Claude / Codex prompt
  自动带上当前论文与选区上下文
- ✅ **导出 / 导入文献库**：一键打包成 zip（含 PDF、MinerU 结果和元数据），换机器或备份用
- ✅ **设置面板**：默认 Chat backend / Codex model、MinerU / Semantic Scholar / HuggingFace API key、Claude 终端
  主题（6 个预设）、PDF 渲染清晰度、PDF 渲染模式（现代/兼容）、手动代理设置、
  网络诊断（卡片网格 + 状态点）、备份恢复
- ✅ **应用内更新检查**：启动自动检测新版本，header 红色徽章 + Settings 里
  "立即检查"按钮，ETag 缓存避开 GitHub 限流

---

## 系统要求

- **macOS**（Apple Silicon 或 Intel 都可）
- 以下 CLI 至少安装并登录一个：
  - **Claude Code CLI**（默认）：[docs.claude.com/claude-code](https://docs.claude.com/claude-code)
  - **OpenAI Codex CLI**：安装后先运行 `codex login`
- （可选）MinerU API key — 注册 [mineru.net](https://mineru.net/) 拿
- （可选）Semantic Scholar API key — 申请 [semanticscholar.org/product/api](https://www.semanticscholar.org/product/api#api-key-form)

---

## 安装方式

### 1. 下载

到 [Releases](https://github.com/chenhaoqcdyq/marginalia-releases/releases/latest) 下载 **`Marginalia_<version>_universal.dmg`**。

### 2. 安装

打开 dmg → 把 **Marginalia.app** 拖到 **应用程序** 文件夹。

### 3. 首次启动（绕过 Gatekeeper）

应用**未做 Apple 代码签名**（还没买 Apple Developer 账号），所以首次双击会弹：
> *"Marginalia" 无法打开，因为 Apple 无法检查它是否包含恶意软件*

**方法 A — 右键打开（一次性放行）**
1. 打开**应用程序**文件夹
2. **右键**（或按住 Control 点击）`Marginalia` → 选 **打开**
3. 弹窗变成有 **打开** 按钮的版本 → 点 **打开**
4. 之后双击就行

**方法 B — 终端命令**
```bash
xattr -dr com.apple.quarantine /Applications/Marginalia.app
```
然后正常双击。

### 4. 配置

启动后右上角 ⚙ 打开设置 →
- 在 **Default chat backend** 选择新标签默认使用 Claude 或 Codex；也可随时从
  `＋` 右侧箭头为单个标签选择（使用 Codex 前先 `codex login`）
- （推荐）粘贴 MinerU API key + 勾"导入论文时自动用 MinerU 解析"
- （推荐）粘贴 Semantic Scholar API key（避开匿名限流）
- 关闭设置 → 可以用了

---

## 一些"暗坑"提醒

- **数据存在 `~/.alphaxiv++/`**（历史遗留名，下个大版本迁移到 `~/.marginalia/`）—— 想备份就备份这个目录，或在设置里点"导出文献库"
- **对话历史**由 CLI 自己管理：Claude 在 `~/.claude/projects/`，Codex 在
  `~/.codex/sessions/`
- **第一次解析**：导论文后 MinerU 后台跑 30 秒到几分钟，不阻塞，右下角 toast 报进度

---

## 校验下载

```bash
shasum -a 256 Marginalia_0.9.1_universal.dmg
# 期望值：5ec5004c399e63564427ab5e03a8728d96cbb7a29822f9d8a1d0131f156f7c2a
```

---

## License

MIT.

源代码在独立的私有 repo。本 repo 只托管构建产物 + 安装指南。

[English README →](README_EN.md)
