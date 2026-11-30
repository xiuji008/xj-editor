# 修改日志

> 每次修改记录一行：二级标题日期    内容：改了啥 。


## 2026-11-30

-   插入附件的文件选择弹框不再限制文件类型：新增主进程 IPC `dialog:selectAttachment`（showOpenDialog 不带 filters，任意文件均可选中，安装包 exe/msi 等不再需要手动切换「所有文件」过滤器），preload / env.d.ts 暴露 selectAttachment，「插入附件」改用该接口；「打开文件」(dialog:open) 原有类型过滤不受影响

-   目录树拖拽语义调整：树内从一个文件夹拖到另一个文件夹由「复制」改为「移动」（悬停时鼠标显示移动光标，源目录节点随之消失），拖到电脑上其它文件夹 / 桌面仍是复制。实现：树节点 dragstart 时记录拖拽源路径，放置时用拖入文件路径集合与记录比对区分「树内拖拽（移动）」与「外部拖入（复制）」，不一致自动清除记录防误判；按住 Alt 树内拖拽可强制复制。主进程新增 `file:move` IPC（fsp.rename，跨盘 EXDEV 自动回退复制后删源；目标存在同名报错；目录禁止移入自身/子目录；原地放置视为无操作），preload / env.d.ts 同步 movePath；移动成功同时刷新源目录与目标目录，若移动的是当前打开文件同步更新路径与标题。vue-tsc 0 新错

-   Markdown 支持嵌入附件（安装包等任意文件可在预览页下载）：工具栏新增「附件」按钮——选择任意文件后复制到当前文档同级 `attachments/` 文件夹（重名自动加副本后缀），光标处插入 `attachments/文件名` 相对链接；预览中指向本地非文本文件（pdf / office / 压缩包 / 安装包等，md/txt/html/json 及图片保持原行为）的链接渲染为附件卡片：fileIcons 品牌色类型图标 + 文件名 + 类型与文件大小（statPath 异步补齐）+「下载 / 打开」按钮，点击卡片主体或「打开」进应用内预览，「下载」经主进程新 IPC `attachment:saveAs` 弹保存对话框后 `copyFile` 流式复制（大文件不读入内存）。改动：main.cjs / preload.cjs / env.d.ts 新增 saveAttachmentAs，MarkdownEditor.vue 新增 insertAttachment / buildAttachmentCards / downloadAttachment 与全局卡片样式（明暗主题变量适配）；浏览器预览端无 mdAPI 时保持普通链接形态。vue-tsc 0 新错

-   修复目录树右键「新建文件」弹框中文件名无法修改（输入/删除无反应）：根因是 `ElMessageBox` 的 `message` 为一次性 VNode，`h(ElInput, { modelValue: state.name })` 把初始字符串固化进 props，输入虽更新了 reactive 状态但 VNode 不重渲染。改为用函数式组件 `h(() => h('div', ...))` 包裹整个弹框内容，输入框与文件类型下拉的 modelValue 随状态重渲染；附带修复切换文件类型时同步替换扩展名不回显的问题。vue-tsc 0 新错；dev 浏览器端到端验证：输入、Backspace 删除、切换 .txt 自动补扩展名、空名校验均正常

-   Markdown 预览图片支持点击放大查看：点击预览区内的图片（非链接内）弹出 Element Plus `el-image-viewer` 全屏查看器，工具栏支持放大/缩小、顺/逆时针旋转、上/下切换（预览内全部图片构成切换列表，从被点击那张开始）、全屏，滚轮缩放、Esc 或点击遮罩关闭；点击光标 zoom-in 提示（链接内图片保持 pointer 原有跳转行为不受影响）。实现：MarkdownEditor.vue 新增 imageViewer 状态与 openImageViewer（遍历 previewInner img 取 currentSrc/src 收集列表），onPreviewClick 在无 anchor 分支拦截 img 点击（含 PlantUML 等生成图），模板在预览右键菜单旁挂 `<el-image-viewer :url-list :initial-index :hide-on-click-modal @close>`；read_lints 0 错 + @babel/parser(script, typescript) / vue compiler-sfc compileTemplate 校验 OK

## 2026-11-13

-   修复拖入 md 文档点生成报「An object could not be cloned」：根因=agent.run 的 provider 参数直接传了 Vue reactive Proxy（ref 包装的厂商配置对象），Electron IPC 结构化克隆不支持 Proxy，任何一次生成都必挂（与是否拖材料无关）。修复=发送前 JSON.parse(JSON.stringify()) 拷成纯对象再过 IPC；排查其余 IPC 调用点（messages 历史、toolResult.data、skills 参数）均为新建纯对象无泄漏

-   白板 AI 面板新增「新对话」与「拖入材料」：头部清空按钮改为 Plus 图标的「新对话」（清空会话历史与材料）；输入区支持拖入 .md/.markdown/.txt/.json 文档或整个文件夹作为画图材料——渲染进程 webkitGetAsEntry 递归收集（目录深度≤3、跳过 node_modules/.git/.xj/.claude/dist 等、最多 10 个文件、单文件 12000 字符截断、总字符 60k 上限，File.text() 直接读无需 IPC），材料以附件 chip 展示（可删除、悬浮预览前 200 字），发送时以「【材料：文件名】」分节注入用户消息（气泡只显示 📎N 个材料文件 摘要），多轮会话保留材料可继续追问；vue-tsc 变更文件 0 错 + read_lints 0 错

-   修复白板 AI 面板「已配置 AI 仍显示未配置」：根因=provider 存在普通 let 变量上（非响应式），providerName/providerTip computed 读它时无依赖追踪，加载成功后模板永远停留在初始的「未配置 AI」徽标。改为 ref<AiProvider|null> 并兜底 activeProviderId 匹配不到时取第一个厂商；同时初始化拆分——aiGetConfig 失败不再被 skills.list 的 Promise.all 连带吞掉（各自 try/catch）。对话区重做为多轮消息列表：用户消息气泡 + 助手消息卡片（内嵌技能归属角标「技能 excalidraw-diagram（内置/工作区）」、思考过程折叠（流式中无正文时自动展开）、逐条工具调用进度（调用中 Loading/完成 CircleCheckFilled）、错误行），消息按次保留形成可回看的历史（agent.run messages 带上此前完成的 user/assistant 文本实现多轮上下文），新增清空对话按钮与消息区自动滚底；vue-tsc 变更文件 0 错 + read_lints 0 错

-   新增 Agent Skill 体系（白板 AI 画图，按 docs/Agent-Skill系统设计方案.md v1.1 实现）：每个打开的目录充当 workspace，可写 skill 装在 `<workspace>/.xj/skills/`（同名覆盖内置），内置 skill 随包发布（dev 用项目 `skills/`，打包经 electron-builder extraResources 进 resources/skills）。主进程新增 skills.cjs（两级扫描 + frontmatter 解析（自研 30 行，支持 key: value 与 [a, b]），IPC：skills:list/get/readResource/import/remove/setEnabled/reveal，readResource 限 references/ 且防路径穿越，启用状态存 userData/skills-state.json）与 agent.cjs（基于 Vercel AI SDK v5（ai@5.0.289 + @ai-sdk/openai@2/anthropic@2/google@2/openai-compatible@1 + zod@3，CJS 主进程直接 require 验证通过）：createModel 按 format 映射 provider 工厂、streamText + stepCountIs(maxSteps) 多步工具循环、工具表（whiteboard_get_scene / whiteboard_apply_elements / skill_read_reference，zod schema 校验 CanvasSpec）、反向 IPC（agent:tool-call 下发 → 渲染进程执行 → agent:tool-result 回传，30s 超时，runId→webContents 映射，窗口 closed 时 disposeSender 中断）、onStepFinish 每步写 aiLogger（runId/step/skill/tools/thinking 字段，aiLogger.cjs 增量扩展 + AiLogDialog 详情新增工具调用页签与思考过程折叠块、列表 skill 角标）；厂商不支持工具调用（AI 配置新增「工具调用」开关 toolSupport，AiConfigPanel 编辑表单可切换，saveAiConfig 持久化）时 runAgent 直接报错不降级。渲染进程新增 utils/excalidraw/{specSchema,layout,sceneCompiler,agentBus}：模型只输出紧凑 DSL（CanvasSpec：layout 流程/泳道/思维导图/时序 + theme + nodes/edges/groups），本地编译 = validateSpec → canvas.measureText 中文测宽换行 → layoutSpec 排版（分层+Barycenter、横向树、泳道、时序列行）→ skeleton → convertToExcalidrawElements（0.18.1 公开 API，自动处理 text 容器绑定/箭头绑定/seed，实核 dev chunk 确认 start/end 会 bindLinearElement——时序图因此用无绑定显式 points 避免消息行塌到参与者边框）。白板接入：excalidrawBridge.ts ExcalidrawApiLike 增 getSceneElements/updateScene、模块类型增 convertToExcalidrawElements；WhiteboardView.vue mountScene 接 excalidrawAPI 存 apiRef、新增「AI 画图」按钮（wb-ai，导出下拉左侧）+ WhiteboardAiPanel.vue（360px 右侧覆盖抽屉：描述输入/布局/风格下拉、流式文本+reasoning 折叠+工具进度、exportToSvg 预览卡片、插入/替换/丢弃、撤销上次插入=自维护场景快照栈≤10；生成产物先预览不落画布，用户确认后 applyPending → updateScene + scrollToContent + saveNow；工具执行器在 WhiteboardView 经 mdAPI.agent.onToolCall 分发）；App.vue 向 WhiteboardView/SettingsDialog 传 workspace-root（openedDir）。设置页新增「技能（Agent）」分类（SkillsPanel.vue：工作区路径展示、导入 skill（dialog 选目录→复制到 .xj/skills，重名确认覆盖）、删除/启停/打开目录/重新扫描、内置只读列表、.claude/skills 只读兼容识别+一键导入）；env.d.ts 新增 SkillMeta/SkillsApi/AgentEvent/AgentToolCall/AgentApi 及 AiLogRecord/Summary 扩展字段、AiLogScene 加 'skill'（AI_SCENE_LABELS 同步「技能调用」）。内置 skill 包 skills/excalidraw-diagram（SKILL.md + references/{canvas-spec,layout-recipes,style-tokens}.md）。校验：vue-tsc 全量对变更文件 0 错（App.vue 3800 行大模板触发 vue-tsc 已知 OOM，改用 IDE lints 0 错验证）；主进程 6 个 cjs node --check 全过。端到端（dev:electron + 真实模型出图）待用户验证

-   Git 面板推送支持「远端仓库还没有该分支」场景（空仓库首推不再卡壳）：此前仅识别「从未设置上游」（status.upstream 为空）才提示设置上游，而 clone 后远端只有空项目、没建分支时 status 显示 origin/master [gone]（upstream 非空），推送既不带 --set-upstream 也没有任何提示。改动：主进程 git.cjs parseBranchLine 解析 status -b 分支行 [gone] 标记、readBranchInfo 在 rev-parse @{u} 失败但 branch.<name>.merge 配置存在时判定上游失效，status 返回体新增 upstreamGone；push() 新增 isUpstreamGone 检测，上游失效时自动补 --set-upstream 重建本地↔远端跟踪关系（显式 remote+refspec 本身就会在远端建分支），并新增游离 HEAD 守卫（refspec=HEAD 时拒绝推送，避免在远端创建名为 HEAD 的分支）；GitPanel.vue doPush 判定条件改为 !upstream || upstreamGone，确认弹窗文案区分两种情况（「远程仓库中还没有该分支，推送时自动创建远程分支并设置上游」），成功提示区分「已推送并在远程创建了分支」，推送按钮 tooltip 同步提示。env.d.ts GitStatus 补 upstreamGone 字段

-   修复「资源管理器 Ctrl+C 复制文件/文件夹后，在目录树选中目录按 Ctrl+V 无反应」：原粘贴只消费应用内剪贴板 clipNode（目录树内复制才有值），外部复制的文件路径完全没读取。新增主进程 readFilesFromClipboard（Windows 读 clipboard.readBuffer('FileNameW')（CF_HDROP 的 UTF-16 视图）按 \0 拆分、macOS 读 NSFilenamesPboardType plist 提取 string、Linux 读 gnome-copied-files / uri-list 解析 file:// URL，统一 normalizeExistingPaths 过滤有效路径）+ IPC clipboard:readFiles + preload mdAPI.readFilesFromClipboard；App.vue pasteTreeFile 改为应用内剪贴板优先、为空时回读系统剪贴板（支持多个文件逐个 copyPath 粘贴），Ctrl+V 分支去掉 clipNode 空值守卫

-   修复 HTML 预览相对路径图片/资源全部失效问题（如 `<img src="images/side.png">` 不显示）。两个根因都在 HtmlEditor 的 `<base>` 注入逻辑：① toFileUrl 在 Windows 下生成 file:////D:/xj/site（4 个斜杠，会被当 UNC 路径）且目录基准缺结尾斜杠（相对路径会丢最后一段目录，层级越深偏得越多），现统一生成 file:///D:/xj/site/ 并对 # ? 做转义；② 完整 HTML 文档（带 DOCTYPE/html 标签）原来原样返回不注入 base，现会向 head（无 head 则 html 标签后、再兜底文档开头）注入 base href，文档自带 base 或无文件目录时不注入。Node WHATWG URL 实测多层级目录下 images/xxx、../xxx、css/xxx 均解析到正确绝对路径

## 2026-11-12

-   富文本复制改为单通道语义（对齐 markdown-nice）：剪贴板里就是 HTML 本身——text/html 与 text/plain 均放 HTML 字符串，不再放 Markdown 源码。粘到公众号/知乎/掘金得到排版，粘到 txt/记事本得到 HTML 源文本，任何目标都不会再出现 Markdown 源码；copyRichHtml 签名收敛为 (html)，最坏兜底（只能写纯文本）也写 HTML 源文本

-   排查「复制后粘贴出来全是 Markdown 源码」：端到端复现验证（dev http:// 与生产 file:// 构建、真实 UI 点击、主进程 clipboard.readHTML + 外部 PowerShell Get-Clipboard 读 CF_HTML）证明当前代码每个富文本菜单项都会把合法 CF_HTML 写进系统剪贴板，外部应用可正常读取——代码链路无问题。防御性增强：copyRichHtml 返回 {ok, mode}，最坏兜底（IPC+execCommand+ClipboardItem 全部失败只能写纯文本）不再静默报「复制成功」，而是弹「剪贴板写入受限，本次只复制了 Markdown 源码」警告（CopyMenu/CopyThemeDialog 同步适配），便于定位这类环境问题
-   复制到公众号/知乎/掘金样式丢失错乱修复（参考 markdown-nice 方案重做样式内联）：原自研 cssInline 内联器会跳过伪元素、把 `>` 降级成后代选择器（pre code 被行内 code 样式误覆盖）、不做属性继承与选择器优先级排序，粘贴到公众号/知乎后样式大量缺失。改为：新增依赖 juice（markdown-nice 同款 CSS 内联库），复制管线 = DOM 清理（canvas 转 PNG / 去装饰 / checkbox 转对勾，不变）→ resolveCssVars 先把 CSS 变量解析成字面值（新增 utils/cssInline.ts#resolveCssVars，juice 不解析 var() 且公众号不支持）→ juice.inlineContent(html, css, {inlinePseudoElements: true, preserveImportant: true}) 压成 style 属性 → 平台处理。掘金格式从「复制 Markdown 源码」改为复制富文本（对齐 markdown-nice：掘金编辑器粘贴 HTML 保留排版），并新增 solveJuejinCode 修正代码块换行（pre 内 `<br>`→`\n<span/>`、`&nbsp;`→空格）。长图 PNG 同步改用 juice 内联结果重写舞台 DOM（html-to-image 读计算样式）。juice 失败时退回原始 DOM 序列化不中断复制。vite build 通过；浏览器内冒烟（dev + eval buildCopyHtml）：公众号/知乎/掘金三平台产物样式全内联、无 var() 残留、代码块背景色正确

-   修复富文本复制粘贴出来是 Markdown 源码的问题：桌面端富文本复制（公众号/知乎/纯 HTML）改为优先走主进程 IPC 直写系统剪贴板——新增 ipcMain.handle('clipboard:writeRich')（clipboard.write({html,text})，主进程无 DOM 用正则剥标签生成 text/plain 兜底）+ preload 暴露 mdAPI.writeRichHtml；渲染进程 copyRichHtml 在有 mdAPI 时直接 IPC，不再依赖 execCommand('copy') 的文档焦点/用户手势（此前任一不满足就退化成纯文本=Markdown 源码）。Electron 冒烟实测（smoke 脚本 executeJavaScript + 主进程 clipboard.readHTML）：剪贴板 text/html 为完整内联样式 <section id="md-root">，text/plain 为 Markdown 源码。同时重排复制菜单：第一项改为「复制为公众号格式」（按记住的主题一键直复制，不弹窗），「公众号主题设置…」单独成项，Markdown 源码移到最后一项，避免误复制成 md

-   预览区右上角新增「复制」入口（CopyMenu.vue），支持一键复制为多平台格式：复制 Markdown 源码 / 复制为公众号格式（可选排版主题）/ 复制为知乎格式 / 复制为掘金格式（Markdown，编辑器自动识别）/ 复制为纯 HTML / 复制为长图 PNG。公众号主题选择弹窗（CopyThemeDialog.vue）内置 12 套主题（默认 / 橄榄绿 / 橙心 / 暗夜 / 樱花粉 / 海盐蓝 / 葡萄紫 / 森林绿 / 赤霞红 / 暖阳黄 / 极简灰 / 靛青），选择记忆在 localStorage（键 md-copy-theme）。技术实现：新增 utils/copyThemes.ts（主题基线 + 12 套主题样式，全部 #md-root 前缀 + CSS 变量）、utils/cssInline.ts（自研迷你 CSS 内联器，把主题样式压成 style 属性以适配微信编辑器只认内联样式的限制，自动解析 var()、跳过伪类伪元素）、utils/clipboardCopy.ts（隐藏容器 + 选区 + execCommand('copy') 主路径，ClipboardItem 兜底）、utils/copyExport.ts（复制管线：克隆预览 DOM（canvas 转 PNG 防图表空白）→ 清理交互装饰（代码块按钮 / 语言栏 / 任务列表 checkbox 转对勾字符）→ 内联样式 → 平台适配；长图走 html-to-image 截图（新增依赖 html-to-image@1.11.13，pixelRatio 2、750px 宽），剪贴板写图失败时兜底弹系统保存对话框）。掘金/知乎/HTML 复制与公众号共用同一条管线，知乎格式用中性样式弱化主题装饰。本地图片不做处理（原样保留 src，粘贴到公众号后需重新上传）

-   关于弹窗 logo 确认使用品牌 B 方案（brand/icons/B/xj-b-icon-light.svg，与打包 build/icon.ico=xj-b-icon.ico 同方案）
-   新增「帮助」体系（工具栏 ? 下拉：帮助文档 F1 / 检查更新 / 关于 XJ-Editor）：帮助文档弹窗（HelpDialog.vue）左侧章节导航 + 复用应用自身 Markdown 渲染器（renderMarkdown + enhanceRenderedDom）渲染内置 md 文档（src/components/help/ 下 4 个文件：功能介绍 / 快捷键 / Markdown 语法 / 代码块语言，其中 mermaid、chart 示例为真实渲染演示）；「关于」弹窗（AboutDialog.vue）展示当前版本（app.getVersion）+ 检查更新按钮（autoCheck 属性支持菜单直达自动检查）；检查更新走主进程 net.fetch 请求 GitHub Releases latest API（12s 超时，点分版本号比较），发现新版本可一键跳转发布页（shell.openExternal，仅 http/https）。新增 IPC：app:getVersion / app:checkUpdate / app:openExternal，preload 暴露 appVersion / checkUpdate / openExternalUrl
-   修复覆盖安装必失败问题：安装包 artifactName 由 xj-editor.exe 改为 xj-editor-setup.exe。根因＝安装包与主程序（executableName xj-editor.exe）同名，升级安装时旧版卸载器静默执行 taskkill /im "xj-editor.exe"（本意杀旧版主程序），把 PID 不同的新安装器一并强杀，导致「卸载完旧版后窗口自动关闭、需第二次安装才能成功」；旧包内卸载器无法修补，只能让新安装包与主程序不同名以避开映像名匹配
-   明亮模式下 Markdown 编辑区（源码面板 + 文本框）底色改为与白板一致的浅灰页面底色，并做成可配置：「设置 → 外观 → 编辑区底色」内置 6 种浅色底（浅灰 / 纯白 / 米白 / 豆绿 / 淡蓝 / 暖黄），色块选择即时生效并记忆（localStorage 键 md-editor-bg，经 CSS 变量 --md-editor-bg 下发，新增 utils/editorBackground.ts）；仅浅色模式生效，深色模式保持原有深色底
-   目录树右键「新建文件」弹窗新增文件类型下拉：默认 Markdown，可选 txt/json/白板(.board)/sql/html/xml/yaml/csv；切换类型自动同步文件名扩展名，手动输入带扩展名的名字则尊重输入
-   Markdown 工具栏顺序调整：「更多」下拉箭头移到「表情」按钮右侧；表情面板移除会显示成方框的 🥲（U+1F972，本机 emoji 字体不含该字形）
-   新增英文版 README（README.en.md，与中文版内容对齐），中文 README 顶部互链

## 2026-11-11

-   Markdown 内嵌白板支持自动缩放适配：挂载后 zoom-to-fit 把全部内容缩小到展示框大小（scrollToContent fitToViewport，留 15% 边距）
-   修复白板打开报「Excalidraw 组件加载失败」：组件经 React.memo 包装后是对象而非函数，桥接层校验误判；同时 React 渲染原语改存模块级变量，不再挂载到冻结的 ESM 命名空间上

-   Markdown 工具栏新增「表情」按钮：弹出分类表情面板（最近/笑脸/手势/人物/动物/自然/食物/活动/旅行/物品/符号），点击插入光标处并记忆最近使用（localStorage）

- 打包产物统一命名为 xj-editor.exe（安装包 artifactName + 应用主程序 executableName）

-  白板功能 P0+P1：新增 .board 白板文件类型（Excalidraw 编辑/主题跟随/Ctrl+S+自动保存/导出 PNG·SVG），支持 Markdown ```whiteboard 块内嵌只读渲染



## 2026-11-10

- 新增目录树搜索：侧边栏搜索框输入关键字后，文件名或文本内容命中的文件 / 文件夹会高亮并自动展开，内容命中项带「内容 N」徽标与上下文片段提示（主进程 `dir:searchText` 单次遍历实现，仅搜文本类文件，跳过 node_modules / .git 等重型目录）。

-  Word 预览搜索框增加上下箭头，可在匹配项间循环切换（Enter/Shift+Enter 同步支持），当前匹配橙色高亮、计数显示为「当前/总数」 
