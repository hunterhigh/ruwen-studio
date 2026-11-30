# 如文工作室 · 前端改版指令包（交给 Codex）

> 版本：v1.1（2026-11-17，含块 0 清单勘误）
> 适用仓库：hunterhigh/ruwen-studio（基线 6d129b6），只改 `apps/web` 的前端。
> 视觉依据：`docs/design/ruwen-studio-redesign.html`（单文件原型，浏览器直接打开；侧栏底部"设计规范"页是颜色、字体、组件和用词的权威来源）。
> 用法：先把原型和本文件放进仓库（见下方"准备"），然后**按顺序**每次把一个指令块完整粘贴给 Codex。一个块对应一个分支、一个 PR。

## 准备（人类操作，一次）

1. 把 `ruwen-studio-redesign.html` 放到仓库 `docs/design/ruwen-studio-redesign.html`。
2. 把本文件放到 `docs/design/FRONTEND-REDESIGN.md`。
3. 提交到 main，再开始发块 0。

## 执行顺序

| 顺序 | 块    | 内容                                                   | 依赖       |
| ---- | ----- | ------------------------------------------------------ | ---------- |
| 1    | 块 0  | 总则（只发一次，Codex 写入 AGENTS 约束）               | —          |
| 2    | 块 1  | 设计变量、字体、基础组件、文案集中                     | 块 0       |
| 3    | 块 2  | 全局框架：侧栏、项目页头、开发横幅、待你决定           | 块 1       |
| 4    | 块 3  | 章节审稿桌（全部运行状态）                             | 块 2       |
| 5    | 块 4  | 资料提交视图                                           | 块 3       |
| 6    | 块 5  | 故事构思（会话、对话、收件箱、6 类预览卡、编译、任务） | 块 2       |
| 7    | 块 6  | 项目概览                                               | 块 3、块 5 |
| 8    | 块 7  | 书架（微信读书式封面网格）                             | 块 2       |
| 9    | 块 8  | 项目资料页                                             | 块 2       |
| 10   | 块 9  | 账户与用量                                             | 块 2       |
| 11   | 块 10 | 登录页                                                 | 块 1       |
| 12   | 块 11 | 管理后台、404、错误/空/加载状态、整体验收              | 全部       |

---

## 块 0 · 总则

```text
你在 hunterhigh/ruwen-studio 仓库工作。接下来会分 11 个块给你前端改版任务，本块只建立规则，不写功能代码。

先完整阅读：
- docs/design/FRONTEND-REDESIGN.md（本指令包全文）
- docs/design/ruwen-studio-redesign.html（用浏览器打开，逐页点一遍；"设计规范"页是权威）
- docs/PLAN.md 第 2、9 节；docs/security/SECURITY-DESIGN.md 第 3.3、3.4 节
- apps/web/src 下全部组件与 public/studio.css

然后把下面的规则写进 apps/web/AGENTS.md（新建或追加"前端改版规则"一节），以后每个块都必须遵守：

1. 范围：只改前端。允许改 apps/web/src/components/**、apps/web/src/app/**/page.tsx 与 layout.tsx、apps/web/public/**、新建 apps/web/src/copy/**、apps/web/src/ui/**、apps/web/e2e/**。
   禁止改：packages/**、apps/worker/**、数据库与迁移、apps/web/src/server/**（只读使用）、任何 API 路由的请求或响应格式。
   如果设计需要的数据现有 API 没有提供：界面降级（隐藏该元素或显示通用文字），并在 docs/OPEN_QUESTIONS.md 记一条"前端改版缺数据"，不要自己加接口。
2. 视觉依据：原型的颜色、字号、间距、组件和用词以"设计规范"页为准。原型里的数据是演示数据，实现时一律用真实 API 数据。
3. CSP（apps/web/src/server/security.ts 已是 style-src 'self' 'nonce-…'、img-src 'self'、font-src 'self'）：
   - 服务端渲染的 HTML 里不得出现 style 属性；需要动态定位的（如页边批注的 top）在客户端 useLayoutEffect 里通过 ref 设置 element.style。
   - 不使用 data: 图片和 data: 字体，不引用任何外部资源。字体文件放 public/fonts 自托管。
4. 安全渲染不变：所有模型输出和用户内容继续经过 SafeMarkdown；禁止 dangerouslySetInnerHTML；不渲染外部图片。
5. 批准语义不变：所有批准请求照旧携带 expectedSha256 / expectedTargetSha256 等字段；界面上的"阅读门槛"只是增加的前端约束，服务端仍是权威。不得自动批准、自动重试或自动重跑。
6. 文案：所有界面文字放 apps/web/src/copy/zh-CN.ts，组件里不写死中文（测试文件除外）。状态、反应类型、编辑决定等内部值一律经过用词表转换后显示。
7. 用户页面不显示：美元金额、模型名、token 数、缓存命中、内部枚举值、原始 JSON、文件哈希（哈希可放在折叠的"技术信息"里）。管理后台不受此限制。
8. 不使用 window.confirm / window.alert / window.prompt，统一用块 1 的 ConfirmDialog。
9. 只做桌面网页，最小宽度 1180px，不做平板和手机适配。
10. 不新增 npm 运行时依赖。如确有必要（例如字体分包工具只在构建前离线运行一次），写 ADR 说明，且产物提交进仓库，运行时不依赖它。
11. 每个块完成时：pnpm lint && pnpm typecheck && pnpm test 全绿；pnpm test:e2e 全绿（选择器随改版更新，保留 data-testid="run-status" 与 "ideation-stream"）；用 Playwright 在 1440×900 下给本块涉及的每个页面和关键状态截图，存到 docs/reports/frontend-redesign/<块号>/，并写 docs/reports/frontend-redesign/<块号>.md：做了什么、与原型的差异及理由、新增的 OPEN_QUESTIONS。
12. 一个块一个分支一个 PR，PR 描述贴截图列表。不要把多个块合并做。

本块交付：AGENTS.md 更新 + 一份 docs/reports/frontend-redesign/00-inventory.md，列出现有每个页面、每个按钮/链接/表单目前调用的 API 与数据字段（后续块会用到）。不写功能代码。
```

---

## 块 1 · 设计变量、字体、基础组件、文案集中

```text
任务：建立新视觉体系的地基。本块不改页面布局，只提供变量、字体、组件和文案文件，并把现有页面里的 window.confirm 换掉。

1. 设计变量：重写 apps/web/public/studio.css 顶部的 :root，变量名与取值完全按原型"设计规范"页：
   --desk #E8ECEE  --desk-2 #DDE3E7  --paper #FCFCF9  --ink #24313E  --ink-2 #4E5F6F  --ink-3 #7A8996
   --rule #CDD5DB  --rule-soft #E2E7EA  --seal #BE3A26  --seal-deep #9E2D1C  --seal-soft #F6E2DC
   --reader #A2701A/--reader-bg #F4E5C0  --editor #9B3B57/--editor-bg #F2DCE3  --plot #3B7563/--plot-bg #DCEBE5
   --real #3A6886/--real-bg #DBE7EF  --memory #625B86/--memory-bg #E4E1EF
   字体栈：--serif: "Ruwen Serif","Source Han Serif SC","Noto Serif SC","Songti SC",serif；--sans: "PingFang SC","Microsoft YaHei","Noto Sans CJK SC",system-ui,sans-serif。
   旧变量（--mist、--navy、--steel 等）保留为指向新变量的别名，等块 11 再删，保证本块不破坏现有页面。
   朱砂（--seal）只用于两处：印章按钮、"待你决定"标记。其他地方不得使用。

2. 字体自托管：
   - 字体：思源宋体 SC（Source Han Serif SC / Noto Serif CJK SC，SIL OFL 1.1）Regular 400 与 SemiBold 600。
   - 用 cn-font-split 在本地离线分包（只作为一次性脚本，放 scripts/fonts/README.md 写清命令和版本，不加进 dependencies），产物 woff2 与生成的 CSS 提交到 apps/web/public/fonts/ruwen-serif/，family 名统一为 "Ruwen Serif"，font-display: swap。
   - 许可证文件 OFL.txt 一并放入该目录。
   - 在 app/layout.tsx 里通过 <link rel="stylesheet"> 引入字体 CSS（同源，符合 CSP）。
   - 写 ADR：docs/decisions/ADR-016-frontend-visual-system.md（背景：Windows 退回宋体发虚、不依赖 Google Fonts、为大陆版留口子；决定；替代方案）。

3. 文案集中：新建 apps/web/src/copy/zh-CN.ts，导出：
   - runStatus：把章节运行状态代码映射为界面文字，严格按"设计规范"页的"状态用词"表（REQUESTED/PACKET_COMPILED→准备写作；AUTHOR_DONE…REALITY_CHECKED→审读中，并附当前岗位名；AWAITING_CANDIDATE_APPROVAL→等你阅读与批准；CANDIDATE_APPROVED→正文已批准，正在整理资料变更；AWAITING_MEMORY_APPROVAL→等你批准资料变更；DONE→已完成；RETURNED→已退回；CANCELLED→已放弃；FAILED→没有完成；FAILED_PRECONDITION→资料尚未就绪）。
   - runStatusTone：每个状态对应的徽章样式 decide | ok | run | stop。
   - readerReaction：noticed 注意到、expected 有期待、misread 读岔了、lost_interest 走神了、felt_explained 觉得被解释了。
   - editorDecision：LOCAL_EDIT 局部修改、RESTAGE 需要重写、RETURN_CONSTRUCTION 退回构思。
   - changeKind：fact 事实修正、literary 文学修改。
   - roleName：12 个岗位的中文名（章节侧 6 个 + 构思侧 6 个，构思侧沿用 components/ideation/copy.ts 的 roleNames）。
   - 把 components/ideation/copy.ts 的 errorCopy、kindNames、previewStatus、taskStatus 迁入（原文件改为从新文件 re-export，避免一次性大改）。
   - 后续块新增的所有文字都加在这里。

4. 基础组件（新建 apps/web/src/ui/）：
   - StatusBadge：props { tone: "decide"|"ok"|"run"|"stop", children }，样式见原型 .status。
   - SealButton：朱砂印章按钮，左侧方框内一个"准"字（宋体），右侧文字；disabled 样式见原型；只用于"批准"类动作。
   - Button：primary / secondary / ghost / danger-text 四种，见原型 .btn。
   - ConfirmDialog：基于 <dialog>，props { title, body, confirmLabel, tone?: "danger"|"normal", onConfirm }；Esc 关闭；打开时焦点落在取消按钮；返回 Promise<boolean> 的 useConfirm() hook。
   - Toast：右下居中的短提示，2.2 秒消失，role="status"。
   - RoleDot / RoleTag：按岗位取色（作者用 --ink，读者 --reader，编辑 --editor，情节核验 --plot，现实核验 --real，记忆维护 --memory；构思侧岗位统一用 --ink-2）。
   - KeyValueList：把任意对象渲染成"字段名：值"的定义列表（字段名经文案表翻译，查不到的显示为"其他"并折叠），数组渲染为列表，嵌套对象递归。用来替代所有 JSON.stringify 展示。
5. 替换 window.confirm：全仓库 apps/web/src 下共 8 处（ChapterStudio 放弃运行、IdeationStudio 关闭会话与取消任务、SafeMarkdown 外链确认、Account 两处、AdminSecurity、AdminReservations），全部改用 useConfirm()，文案移入 zh-CN.ts。外链确认的文字："即将打开外部网站 {origin}，确定继续吗？"

验收：
- 现有页面视觉基本不变（只有颜色变量与字体变化），所有测试通过。
- 新增 ui/ 组件各有一个 Vitest 渲染测试；ConfirmDialog 有键盘测试（Esc 取消、Enter 确认）。
- grep 不到 window.confirm。
- 截图：设计规范页对应的组件在一个临时的 /dev/ui 页面上展示（仅在 NODE_ENV=development 可访问），截图存档。
```

---

## 块 2 · 全局框架

```text
任务：按原型重做全局外壳。参考原型任意页面的左侧栏、顶部开发横幅、项目页头。

1. 开发预览横幅（新组件 PreviewBanner）：
   - 显示条件：环境变量 NEXT_PUBLIC_RUWEN_PREVIEW_BANNER=1（.env.example 补上说明，默认开发环境为 1、生产为 0）。
   - 文字："开发预览：当前使用模拟模型，点数与价格尚待实测。"如果 /api/settings 返回的 mode 不是模拟模式，改为"开发预览：点数与价格尚待实测。"
   - 右侧"本次不再显示"按钮：用 sessionStorage 记住（读写包在 try/catch 里）。
   - 删除全站其他所有"待 P3 实测""待 P3 校准"字样（侧栏、页头、岗位进度、任务行、账户页等），统一由横幅承担。管理后台保留。

2. 左侧栏（重写 components/Shell.tsx）：宽 184px，背景 --desk，右侧 1px --rule 分隔线，不再是深蓝色块。
   - 顶部：宋体"如文"字标（28px、600、字距 0.18em），下方小字"小说工作室"。
   - 导航：书架、账户与用量；管理员额外显示"管理工作室"。当前项高亮为纸白底+细描边（见原型）。进入任何项目页时"书架"保持高亮。
   - 底部：笔名（或邮箱）、邮箱小字、"退出登录"文字按钮（点击走 ConfirmDialog："退出登录？未发送的消息不会保存。"）。

3. 项目页头（新组件 ProjectBar，替换 ProjectHome.tsx 里的 ProjectNav）：吸顶，高 58px，半透明 --desk 背景。
   - 左：项目名（宋体 19px）+ 小字标签（演示项目显示"演示项目"，否则不显示）。
   - 中：模式切换"概览 / 故事构思 / 章节写作 / 项目资料"，当前项下方 2px 墨色线。资料提交视图属于"章节写作"。
   - 右："待你决定"标记（朱砂浅底 + 数字圆点），数字取 GET /api/projects 中该项目的 pending 字段；为 0 时不显示整个标记。点击跳到项目概览的"待你决定"区块（锚点 #decisions）。
   - 最右："导出 ZIP"文字链接，保持现有 /api/projects/:id/export。
   - 先核对 pending 字段统计的是哪些内容（读 apps/web/src/server/api.ts），把结论写进本块报告；如果它不含构思预览，在 OPEN_QUESTIONS 记录，本块不改后端。

4. 页面容器：项目内页面左右内边距 56px，最大宽度 1360px；书架、账户等全局页同样尺寸。页面标题统一宋体 30px/600，去掉所有"书架 / PROJECTS"这类中英文小标签（eyebrow），去掉"让下一章，有处落笔。"之类的口号式标题，标题直接写页面名称。

验收：所有现有页面套上新外壳后功能不变；横幅开关两种状态截图；有/无"待你决定"两种页头截图；e2e 全绿。
```

---

## 块 3 · 章节审稿桌

```text
任务：按原型"章节写作"页重写 apps/web/src/components/ChapterStudio.tsx（可以拆成多个文件放 components/chapter/）。这是整个改版最重要的一页，原型里每个可点的地方都要做出来，原型里只弹提示的地方按下面的说明设计。

数据来源（全部是现有 API，不改后端）：
- GET /api/projects/:id/runs → 运行列表；GET /api/runs/:runId → 运行详情（run.status、chapter、candidateSha256、memoryPreviewSha256、targetBeforeSha256、returnReason、error；prose、original、factChanges、literaryChanges、reports[岗位].output、roles[]、memoryPreview、memoryFiles[]）；GET /api/runs/:runId/events → SSE（delta、reset、status）。
- 每个岗位的点数：GET /api/account 的用量列表里有 run_id、role_id、charged_credits，按 run_id 过滤后按岗位求和。没有对应记录时显示"用量待核对"。不显示美元。
- 编辑器输出格式：先阅读 packages/agents 中 wenxue-bianji 的提交 schema 和 packages/core/src/text-edits.ts，确认锚点替换操作的字段，再实现修订稿。

A. 页面头部
- 标题：宋体 26px"第 N 章"；如果正文里能取到章题（首行"第一章　XX"），显示为"第 1 章 · 换马"，取不到只显示"第 N 章"。
- 下方一行：StatusBadge（用 zh-CN.ts 的 runStatus）+ 小字"已用 X 点 · 完成时间"。
- 右侧"运行记录"：横向排列本章所有运行（第 3 次 / 第 2 次 · 已退回 / 第 1 次 · 已放弃），当前选中的为纸白描边。点击其他运行：以只读方式打开那次运行（没有批准栏），顶部显示一条说明"这是第 2 次运行，已于 X 退回。退回原因：……"。运行超过 5 次时，后面的折叠进"更早的运行"下拉。
- 最右"写新的一章"按钮：打开对话框（不是页面跳转）——
  · 字段：章节号（数字，默认 = 已有最大章节号 + 1；如果当前章还没 DONE，默认当前章号并在下方提示"第 N 章还有未完成的运行"）。
  · 仅当 /api/settings 返回 scenarios 非空（开发预览）时，额外显示"模拟场景"下拉。
  · 按钮"开始写作"。提交 POST /api/projects/:id/chapters。
  · 失败时在对话框里显示错误，不关闭：FAILED_PRECONDITION →"写作前的资料还不完整"+ 按钮"去项目概览查看"；INSUFFICIENT_CREDITS →"点数不足或今日额度已用完"+ 按钮"去账户与用量"；其他错误显示 errorCopy 对应文字。
  · 成功后关闭对话框，切换到新运行。

B. 岗位链（6 个节点横排，中间一条细线）
- 节点状态：等待（虚线圆圈，小字"等待"）、运行中（岗位色圆圈 + 缓慢呼吸动效，小字"正在写"/"正在读"/"正在核验"；尊重 prefers-reduced-motion）、完成（岗位色浅底 + ✓，小字点数）、失败（--seal-deep 圆圈 + ！，小字"未完成"）。记忆维护在正文批准前小字"正文批准后开始"。
- 点击节点弹出"它看到了什么"浮层（再点或点外部关闭），内容为固定文案（放 zh-CN.ts），按原型：
  · 小说作者 — 看到：作者资料包（章节情境、项目声音、POV 镜头、硬设定摘录）；没看到：人物全档、世界资料、故事大纲、研究资料、其他岗位的意见。
  · 情感读者 — 看到：作者原稿正文、上一章结尾；没看到：大纲、章节情境、检查表。
  · 文学编辑 — 看到：作者原稿、读者反应、按需加载的诊断（如果 reports 里能取到加载过的诊断名就列出）；没看到：大纲和项目资料原文。
  · 情节核验员 — 看到：编辑后的正文、本章必须发生的事件；没看到：读者反应和编辑意见。
  · 现实核验员 — 看到：编辑后的正文、硬设定规则；没看到：大纲、读者反应和编辑意见。
  · 记忆维护员 — 将会看到：批准后的正文、注册表授权给它的资料；不会做：直接改资料，只提交预览。
  如果运行详情里有作者资料包的字符数，在作者浮层补"共 X 字符"，没有就不写。

C. 编辑决定条（岗位链下方一条纸白横条）
- LOCAL_EDIT："编辑决定：局部修改"+"N 处，涉及原稿 X%：a 处事实修正，b 处文学修改"+ 右侧"查看作者原稿"（点击切到修订稿并提示"修订稿里可以逐处看到删改"）。
- RESTAGE / RETURN_CONSTRUCTION：横条改为 --seal-soft 底，写"编辑决定：需要重写（或：退回构思）"+ 编辑给出的理由（SafeMarkdown）。此时不显示批准栏，改为"下一步"面板：说明"运行已暂停，不会自动重写"，两个按钮"回到故事构思"（跳构思页）和"写新的一次"（打开 A 的对话框，章节号预填本章）。

D. 稿面（左）与页边批注（右）
- 布局：稿纸最大宽 760px，右侧批注栏 320px，间距 26px。稿纸纸白、3px 圆角、上 64 下 72 左右 64 内边距、轻投影。
- 稿纸顶部小字：左"候选稿 · 批准前不进入正典"（批准后改"第 N 章正文 · 已于 X 批准"），右"X 字"。
- 章题居中宋体 26px、字距 0.3em。
- 正文：宋体 18px，行高 1.9，最大宽 38em，段落首行缩进 2em，两端对齐，段间距 0.6em。正文按空行分段。
- 工具条（稿纸上方）：左"干净稿 / 修订稿"分段切换；右"页边批注"后面两个开关"读者 N""编辑 N"（关闭时变虚线、批注隐藏、对应高亮取消）。
- 读者高亮：对每条读者反应，在正文里查找 anchor 原文（先在编辑后正文找，找不到再在作者原稿找）：
  · 找到 → 用 <mark> 包裹（琥珀浅底 + 下划线）。
  · 只在原稿里找到（说明被编辑删了）→ 干净稿里把批注挂到所在段落，批注卡显示引文和一行小字"这句已被编辑删除，切换到修订稿可以看到原句"。
  · 都找不到 → 批注挂在稿纸顶部，显示引文和"原文已变化，找不到对应位置"。
- 修订稿：按编辑的锚点替换操作，在正文里以删除线（胭脂色 + 浅底）显示被删文字，以下划线（胭脂色）显示新文字。如果某个操作无法定位，不在正文里画，只在批注卡里显示前后文字。
- 批注卡（绝对定位在批注栏，与锚点同高，重叠时依次下推 10px；窗口尺寸、字体加载完成、切换稿面、展开卡片后都要重新排版）：
  · 左侧 3px 岗位色竖线；首行"情感读者 · 注意到"或"文学编辑 · 事实修正"（岗位色小字）。
  · 收起状态：只显示说明文字，最多 2 行；被删句的卡片额外显示引文和提示。
  · 点击卡片：展开（读者卡显示引文；编辑卡显示"原文删除线 / 新文字"两行）、对应正文高亮加深并滚动到视野中央；点编辑卡时如果在干净稿会自动切到修订稿。点击正文高亮同样激活对应卡片。
- 流式写作状态（作者运行中）：正文区实时显示 SSE 的 delta，末尾一个闪烁光标（reduced-motion 时不闪）；批注栏显示一行灰字"作者写完后，读者和编辑会在这里留下意见"；工具条隐藏。

E. 核验结论（稿纸下方，两张并排卡片，上边 3px 岗位色）
- 情节核验：通过显示"✓ 通过"（竹青）；列出"必须发生：{事件}— 已发生 / 未发生"，有证据就显示宋体引文；"保持开放"项；"锁定顺序"。未通过时标题右侧显示"未通过"（--seal-deep），问题列表用 problem 的中文：missing 没有发生、changed 被改变、order 顺序不对。
- 现实核验：通过时列出"已检查 N 类"标签（identity 身份、time_space 时空、knowledge_source 消息来源、physics 物理、institution 制度、ability 能力、canon 正典）和说明；未通过时每个问题显示类别、证据引文、对应规则。
- 未通过时运行状态会是 RETURNED：顶部显示退回面板（同 C 的"下一步"面板），批准栏不显示。

F. 批准栏（吸底，纸白不透明，上边线 + 向上阴影，左右撑满内容区）
- 左：宋体问句"把这份候选稿确认为第 N 章正文？"+ 小字"批准后才进入正典，并开始生成资料变更预览。"
- 中：两个阅读条件，满足时变 ✓ 竹青色：
  · "读到本章结尾"：IntersectionObserver 观察稿纸末尾"本章完"标记，进入视口 60% 即满足。
  · "看过两份核验结论"：观察核验卡片区。
  条件状态按 candidateSha256 记忆；候选稿哈希变化时重置。
- 右："退回"（ghost）、"放弃本次运行"（danger-text，ConfirmDialog："放弃本次运行？候选稿不会进入正典，已用的点数不退回。已经批准过的内容不受影响。"）、SealButton"批准正文"（两个条件都满足才可点）。
- 去掉旧的"我已阅读…确认批准"复选框（由阅读条件代替）；请求体仍发送 confirmed: true 与哈希字段，保持服务端兼容。
- 点击"批准正文"成功后：稿纸右上方盖一个朱砂方印（"准"+"第 N 章"，旋转 -8°，0.42 秒从 1.6 倍缩到 1 倍，reduced-motion 时直接出现），这是全站唯一的非交互动效；批准栏换成"正文已批准 · 记忆维护员正在整理资料变更"，记忆生成完成（SSE status 变为 AWAITING_MEMORY_APPROVAL）后变成"资料变更预览已生成，共 N 项"+ 主按钮"阅读资料变更"（进入块 4 的视图）。
- 退回：点"退回"在批准栏上方展开退回表单（不是弹窗）：标题"退回候选稿"、说明"写下你希望改变什么。退回后不会自动重写，由你决定下一步。"、多行输入（必填，最多 1000 字，显示计数）、"收起"与"确认退回"。成功后进入 RETURNED 状态面板。

G. 其他状态
- 连接指示：页头状态徽章旁一个小圆点，SSE 连上为竹青，断开为灰并显示"连接恢复中，已保存的结果可以阅读"。已停止的运行不显示。
- FAILED：顶部错误面板（--seal-soft 底），把 run.error 映射为人话：输出被截断 →"这一步的输出超出上限，没有生成结果。不会自动重试。"；结果未知/中断 →"运行中断，费用待核对，不会自动再次调用模型。"；其他用 errorCopy。下方按钮"写新的一次"。
- FAILED_PRECONDITION："写作前的资料还不完整"+ 按钮"去项目概览查看"。
- 空状态（项目还没有任何运行）：页面中央一张空稿纸，写"第一章，从这里开始"+ 说明"确认章节情境已经批准后，点'写新的一章'。"+ 主按钮"写新的一章"。

验收：
- e2e 覆盖：正常流程到批准；批准按钮在两个条件满足前不可点；切换修订稿；关闭读者批注；点击批注定位；退回；放弃（确认框）；faux 场景 restage、plot_fail、reality_fail、length、anchor_missing 各自的界面状态。
- 截图：流式写作中、等你批准（干净稿）、修订稿、岗位浮层、盖章后、RESTAGE、核验未通过、FAILED（截断）、空状态。
- 页面上不出现 JSON、英文枚举值、美元、"待 P3"。
```

---

## 块 4 · 资料提交视图

```text
任务：按原型"资料变更"页（在章节审稿桌批准正文后点"阅读资料变更"进入）实现资料提交视图。它属于章节写作模式，URL 为 /projects/:id/chapters?run=:runId&view=memory。

数据：GET /api/runs/:runId 的 memoryPreview（记忆维护员的预览记录）与 memoryFiles[{path,before,after}]。先读 packages/agents 中 jiyi-weihuyuan 的提交 schema，确认 new_facts、state_changes、invalidated、scope_changes、next_chapter_state、patches 的结构。

1. 页头：宋体"第 N 章 · 资料变更"；StatusBadge"等你批准资料变更"；小字"正文已于 X 批准。批准正文和提交资料是两个独立决定。"；右侧按钮"回到正文"。
2. 摘要条（四栏等宽，纸白底，细分隔）：新事实、状态变化、失效资料、仍然未知（仍然未知取自预览中保持开放的项；没有对应字段就只显示前三栏）。每栏是短列表；为空写"没有"。
3. 主体两栏：
   - 左（280px，吸顶）：进度"已阅 a / n"+ 细进度条（竹青）；文件列表，每行显示路径（加粗）、变化概述（"改 2 段，未改 1 段"/"新建，9 行"）、右侧"未阅 / ✓ 已阅"。next_chapter_state 作为一个虚拟条目"下一章状态"排在最后。
   - 右：选中文件的差异。
     · Markdown 文件按小节（## 标题）分组，组标题用小号黑体灰字。
     · 段落级比较（自己实现一个按段落、再按句子的 LCS 比较，不引入依赖）：删除的段落显示为浅红底删除线并在行首标"删"，新增的为浅绿底并标"增"，未改动的连续段落折叠为一个按钮"未改动 N 段，点击展开"。
     · 新建文件只显示"增"。
     · "下一章状态"渲染为两列表格（下一章、开场位置、人物状态、已确认事实……字段名翻译放 zh-CN.ts），不显示 JSON；表格下方小字"这一项在系统中是结构化状态记录，这里按字段展示。"
     · 右上角"已阅"复选框。勾选后 250ms 自动切到下一个未阅文件。
     · 文件路径、哈希放进折叠的"技术信息"。
4. 批准栏（与块 3 同款）：问句"提交这 N 项资料变更？"+ 小字"提交后，资料文件、注册表和审计账本会在同一次操作里更新。"；条件"逐项阅读 N 个变更"；右侧"放弃本次运行"（ConfirmDialog："放弃本次运行？已批准的正文不会撤销，资料变更不会提交。"）与 SealButton"提交资料变更"（全部已阅才可点）。
   - 注意：现有 API 没有"让记忆维护员重做预览"的接口，所以不提供"提修改意见"按钮。在 OPEN_QUESTIONS 记一条"资料变更预览无法提修改意见，只能放弃"，供以后决定。
   - 已阅状态按 memoryPreviewSha256 记在组件状态里；哈希变化时全部重置并提示"预览已更新，请重新阅读"。
5. 提交成功：批准栏换成"资料已提交 · 第 N 章完成。正文和资料都已按两次批准写入项目。"+ 主按钮"回到项目概览"；StatusBadge 变"已完成"。
6. 记忆维护员没有提出任何文件变更时：文件列表为空，主体显示"这次没有资料需要变更"，批准条件自动满足，按钮文字为"确认，无需变更"。

验收：e2e 走完"批准正文 → 逐项已阅 → 提交"；未全部已阅时按钮不可点；无变更场景；截图：初始、部分已阅、全部已阅、提交后、无变更。
```

---

## 块 5 · 故事构思

```text
任务：按原型"故事构思"页重写 IdeationStudio.tsx 与 ideation/PreviewCard.tsx（可拆到 components/ideation/ 多个文件）。只改展示与交互，ideation client、API 调用、请求参数不变。

整体布局：三栏，撑满视口高度（减去页头），各栏独立滚动。
- 左 210px：会话列表。
- 中：对话。
- 右 400px（--desk-2 底）："待你决定"收件箱 + 预览卡。
- 删掉现有页面顶部的长段说明 notice、"任务与用量"大区块、下拉式会话选择器（它目前从第 3 个会话起显示成"会话 3"，一并消失）。

A. 会话栏
- 小标题"构思会话"；列表项显示标题 + 小字"进行中 · 时间"或"已关闭 · 时间"；当前会话纸白描边。
- 底部"新建会话"按钮：点击后在按钮位置变成一个内联输入框（占位"给这个想法起个名字"，最多 80 字），回车创建，Esc 取消。
- 底部小字："你的原话只留在本会话。交给其他岗位的内容，都要先经过通讯门。"
- 当前会话标题右侧悬停出现"关闭会话"（ConfirmDialog："关闭这个会话？已有任务会继续，预览仍可阅读和决定，但不能再发新消息。"）。

B. 对话
- 你的消息：右对齐深墨气泡；协调员：左对齐无气泡，15px 行高 1.8，标签"创意协调员"。
- 协调员回复里如果本轮产生了预览（turn 关联的 outputPreviewIds 或同一时间段新增的预览），在回复下方显示朱砂浅底小按钮"通讯门已放在右侧，等你确认"（文字按预览类型变化），点击在右侧选中该预览。
- 流式回复：显示 SSE 文本 + 闪烁光标；出现 reset 时清空重来（保留现有 role-streams 逻辑）。
- 你的消息仍支持"选中文字逐字保留"（VerbatimSelection），交互保留，样式改为：选中后在选区上方浮出小工具条"逐字保留到…"，选目标后生成逐字预览并在右侧选中。
- 空会话："从一个放不下的念头开始"+"聊聊人物、冲突，或你希望读到的那种感觉。"
- 下游任务条（对话区底部、输入框上方一行小胶囊）：每个非协调员任务一个胶囊"岗位名 · 状态 · X 点"（点数取自 /api/account 用量，取不到不显示），状态用 taskStatus。运行中的胶囊带呼吸点。点击胶囊展开一个小浮层：任务状态、错误文字（errorCopy）、"查看对应预览"、未结束时"取消任务"（ConfirmDialog："取消这个任务？已批准的资料和已发生的用量不会撤销。"）。不显示 token、cacheRead、美元。
- 输入框：纸白圆角卡，多行；左下"N / 上限 字"，超过上限时数字变 --seal-deep 且发送按钮不可点；右下"发送"。协调员回复中时按钮文字"协调员正在回应…"且不可点。会话关闭时输入框换成灰字"这个会话已关闭，可以新建会话继续。"

C. 收件箱（右栏）
- 顶部：分段"待你决定 N / 已处理"+ 右侧 ghost 按钮"编译章节情境"。
- "编译章节情境"展开为收件箱顶部的内联表单（不是弹窗）：章节号（默认下一章）；折叠区"作用域与补充来源"（卷、篇章、场景类型、视角四个输入，默认值来自现有 compileScope；补充来源复选列表，显示中文路径）；说明"故事、当前态势等必需资料由系统核对；结果会作为预览出现在这里，批准后才生效。"；按钮"开始编译"。成功后收起表单并 Toast"已开始编译，结果会出现在收件箱"。
- 列表项：类型（朱砂小字，用 kindNames，"创意通讯门"在列表里简称"通讯门"）、标题（预览 summary）、小字"版本 N · 时间"或产生岗位。已处理列表里类型后缀"· 已批准 / 已拒绝 / 已过期 / 已有新版"，颜色转灰。
- 选中项下方显示预览卡（D）。没有预览时："预览会在这里等你。先和协调员聊聊。"

D. 预览卡（六种，全部不得出现 JSON；先读 @ruwen/pipeline 的 IdeationPreviewV1_2 类型，逐字段设计）
- 通用结构：宋体标题"{类型}：{摘要}"、灰色说明一行、字段区（dt 小灰字 / dd 内容）、底部操作区（分隔线上方）。
- 通用操作：
  · 确认复选框（文字按类型，见下）+ SealButton（勾选后可点）；
  · "提修改意见"：在卡片内展开多行输入（占位"说说哪里不对，协调员会出一个新版本"）+"发送修改意见"；成功后 Toast"修改意见已交回协调员，旧版保留"；
  · "拒绝"（danger-text）：ConfirmDialog 内带一个可选理由输入框，"拒绝这份预览？它不会写入项目。理由只留在协调员会话里。"
  · 预览为 stale/superseded 时，操作区换成提示"这份预览已过期 / 已有新版"+ 按钮"查看新版"。
  · 批准成功后：卡片顶部显示一条"已批准 · 时间"，原来 IdeationStudio 的"上次批准记录"JSON 折叠区删除，改为在卡片内显示"已写入：文件列表 / 已启动：任务名"。
- handoff（通讯门）：说明"确认后，下游岗位只会看到下面这段委托，看不到你的原话。"字段：交给（岗位标签）、委托内容（宋体、--desk 底块）、协调员没有替你决定（列表，如果数据里有开放项）、依据的资料（路径标签）。复选框"这段委托没有改变我的意思"，按钮"批准委托"。
- file_patch（资料变更）：说明"{岗位}提出 · N 个文件"。每个文件一个折叠块：路径 + "新建 / 小节替换"标签；内容用块 4 的段落差异组件（新建只有"增"）。复选框"我已读完这些资料变更"，按钮"批准并写入"。
- learning_plan（学习计划，外部知识顾问）：字段：要弄清的问题（列表）、打算查的来源类型、不会做的事（如果有）。如果搜索服务未配置，在卡片顶部显示 SEARCH_UNAVAILABLE 的文案。复选框"我同意按这个计划调查"，按钮"批准计划"。
- expression_candidate（表现候选，表现设计师），分两个阶段：
  · 候选阶段：字段：表现资源内容（宋体块）、闭合审计结果（六项逐项 ✓/✗，项目名翻译成中文）。按钮"确认为候选"。
  · 激活阶段：额外显示"非正典试写"样本（宋体块，标注"试写，不进入正典"）与试写状态；复选框两个："我读过试写样本"（对应 trialReadConfirmed）与"确认激活"；按钮"激活表现资源"。试写未通过时按钮不可点并显示 NONCANONICAL_TRIAL_REQUIRED 的文案。
- generation_field（章节情境）：字段：章节、必须发生的事件（列表）、保持开放（列表）、情境正文（宋体块，显示字数 / 2200 上限）、授权来源（路径标签）。复选框"我已读完这份章节情境"，按钮"批准章节情境"。
- verbatim（逐字保留）：字段：你选中的原话（宋体引文块）、保留到（目标描述：当前章节 / 某份资料）、谁能看到（目标权限的人话描述）。复选框"逐字保留这段话"，按钮"批准逐字保留"。

E. 错误：页面顶部的 IdeationErrorNotice 改为收件箱或对话区内就近显示的提示条（--seal-soft 底），文字仍用 errorCopy，附动作按钮（INSUFFICIENT_CREDITS→去账户，UNAUTHENTICATED→重新登录）。

验收：e2e 现有 ideation 用例全部改造通过（含 HTTP 夹具覆盖的学习计划、表现候选、逐字预览）；截图：空会话、对话中（流式）、六种预览卡各一张、已处理列表、编译表单展开、任务浮层、会话关闭状态、错误提示。全页不出现 JSON 与 token 数字。
```

---

## 块 6 · 项目概览

```text
任务：按原型"概览"页重写 components/ProjectHome.tsx。

布局：左宽右窄两栏（1.5fr / 1fr，间距 28px）。

左栏
1. "第 N 章走到哪一步了"卡片（N = 最近一次运行的章节；没有运行时标题为"第一章之前"）：五步竖向时间线（这是真实顺序，可以用数字）：
   ① 构思资料 ② 章节情境 ③ 写作与审读 ④ 批准正文 ⑤ 提交资料变更。
   每步三种状态：已完成（竹青浅底数字 + 一句结果）、当前（朱砂实心数字，标题朱砂色，右侧主按钮）、未到（空心灰）。
   状态推导（只用现有数据：readiness、runs 列表与最近运行详情）：
   - readiness 不通过 → 当前在 ①，按钮"去故事构思"。
   - readiness 通过但没有该章的已批准章节情境（readiness 错误里提到章节情境/projection 时）→ 当前在 ②，按钮"去编译章节情境"（跳构思页并展开编译表单，用 URL 参数 ?compile=1）。
   - 最近运行在 REQUESTED…REALITY_CHECKED → 当前在 ③，按钮"查看进度"。
   - AWAITING_CANDIDATE_APPROVAL → ④，按钮"去审稿"。
   - CANDIDATE_APPROVED / AWAITING_MEMORY_APPROVAL → ⑤，按钮"阅读资料变更"。
   - DONE → 五步全完成，卡片底部按钮"写下一章"（打开块 3 的对话框）。
   - RETURNED / FAILED / CANCELLED → 停在 ③，按钮"查看原因"。
   每步的一句话说明写进 zh-CN.ts，例如 ④"候选稿在你批准之前不会进入正典。"
2. "写作前的资料"卡片：
   - 通过：标题右侧 StatusBadge"N 项全部就绪"，下方两列 ✓ 列表（项名用中文资料名）。
   - 不通过：StatusBadge"还差 N 项"（decide 样式），每个缺项一行："缺什么（人话）"+ 右侧文字按钮"去补上"（跳构思页）。readiness.errors 是 core 返回的字符串：先阅读 packages/core/src/checks 里生成这些字符串的代码，建立"错误模式 → 人话 + 去处"的映射表放 zh-CN.ts；匹配不上的原样显示在折叠的"其他检查信息"里。
   - 卡片底部小字："就绪只说明资料齐全、都已批准，不评价文学质量。"

右栏
3. "待你决定"卡片（id="decisions"，页头标记的锚点目标）：列表每项三行：类型（朱砂小字：候选稿 / 资料变更（章节）/ 通讯门 / 资料变更 / 章节情境 / 学习计划 / 表现候选 / 逐字保留）、标题、一句说明；整项可点，跳到对应位置（章节运行 → 审稿桌；构思预览 → 构思页并选中该预览，URL 参数 ?session=&preview=）。
   数据：章节部分来自 runs（AWAITING_* 状态）；构思部分来自各会话的 pending 预览（用现有 ideation client 的 listIdeationSessions + listPreviews；会话多时只取最近 10 个会话）。为空时："现在没有需要你决定的事。"
4. "章节"卡片：表格三列"章节 / 最近一次运行 / 状态"，每章只显示最近一次运行一行（章题能取到就显示"第 1 章 · 换马"），旧运行灰色折叠在"显示全部运行"里；状态用 StatusBadge（不再显示 REQUESTED 之类的原值）；整行可点进入该运行。

验收：截图覆盖空白项目（停在①）、资料不全、等你批准、资料变更待批准、DONE 五种状态；e2e 检查状态徽章文字不出现英文枚举。
```

---

## 块 7 · 书架（参考微信读书）

```text
任务：按原型"书架"页重写 components/Projects.tsx。参考微信读书的封面网格：书以封面为主体，书名和进度在封面下方，有更新的书在封面角上显示红色数字。

1. 页头：左宋体"书架"；右侧依次：搜索框（圆角胶囊，占位"搜索书名"，前端按标题过滤）、"导入 ZIP"、主按钮"新建项目"。
2. "继续写"横卡（只在至少有一个项目时显示，取最近更新的项目）：左侧小封面（104px 宽）、中间"上次停在 · 时间"、宋体书名 22px、一句当前进度（用块 6 的步骤推导规则生成，例如"第 1 章《换马》的候选稿写完了，等你阅读与批准。"）、待你决定徽章 + "已写 N 章 · X 字"（拿不到字数就只写章数）；右侧主按钮"继续"（跳到该项目当前步骤对应的页面）。
3. 筛选条：胶囊分段"全部 N / 待你决定 N / 写作中 N / 构思中 N"（选中为墨色实心）+ 右侧小字"按最近更新"。分类规则：pending>0 → 待你决定；已有运行 → 写作中；没有运行 → 构思中（一个项目可同时属于多类）。
4. 封面网格：grid-template-columns: repeat(auto-fill, minmax(150px, 1fr))，行距 34px、列距 30px。每个格子：
   - 封面（纯 CSS 生成，比例 3:4.2，右侧 6px 圆角、左侧 3px，底部投影）：
     · 底色从 6 色中按项目 id 的哈希稳定取一个：#2C3E50 #456F67 #9A7440 #55708A #6B5876 #A3ACB4（空白项目固定用最后一个灰色）。颜色写成 CSS 类 .cover-0 … .cover-5，不用 style 属性（CSP）。
     · 左侧书脊折痕：宽 9% 的横向渐变暗边；书脊上 4 道白色细装订线（线装书）。
     · 题签：封面右上方一条米白纸条（宽 26%，高至少 50%），竖排宋体书名（writing-mode: vertical-rl，600，字距 0.25em），内有双细边框。书名超过 8 字时截断并加省略号。
     · 演示项目在封面左下角加小字"演示"。
     · pending>0 时封面右上角朱砂数字角标。
   - 封面下方：书名（14px 600，最多两行）、一行进度小字（待你决定的项目用 --seal-deep 文字，例如"第 1 章 · 等你批准"；其他如"已写 7 章"、"构思中 · 资料 6/9 就绪"、"空白项目 · 尚未开始"）。
   - 悬停：封面上移 3px。整个格子是链接，进入项目概览。
   - 网格最后固定一个"＋"虚线格（同尺寸虚线框 + 大号＋），文字"新建项目 / 空白或演示"；筛选或搜索时隐藏。
5. 新建项目对话框（替换现在页内展开的表单）：标题"新建项目"；"书名"输入（必填，最多 100 字，占位"例如：北岸冬信"）；两个并排选择卡"空白项目：从故事构思开始，先和协调员聊。"/"演示项目：已备好第 1 章资料，可以直接试写。"（选中描边加粗）；按钮"取消 / 创建项目"。成功后跳转到新项目概览。错误显示在对话框内。
6. 导入 ZIP：点击打开文件选择（只接受 .zip）。选择后打开一个进度对话框"正在导入《文件名》"（不确定进度条）；成功后跳转项目概览；失败时对话框显示人话错误并提供"重新选择"：读 apps/web/src/server/api.ts 导入分支的错误码，建立映射（文件过大、不是如文项目、目录结构不对、包含不安全路径等），放 zh-CN.ts。
7. 空书架：网格位置显示一个大的"＋"虚线封面与文字"书架还空着。新建一个项目，或者导入已有的如文项目。"，以及两个按钮。
8. 搜索/筛选无结果："没有符合条件的项目。"

验收：截图：正常书架（含角标）、筛选"待你决定"、搜索无结果、新建对话框、导入中、导入失败、空书架；e2e 新建项目与导入用例改造通过。
```

---

## 块 8 · 项目资料页

```text
任务：重写 components/Files.tsx（原型中此页为占位，按以下说明设计）。只读页面，数据来自 GET /api/projects/:id/files。

布局：左 300px 目录树 + 右侧文件阅读区。
1. 目录树：按项目原目录（项目/ 人物/ 世界/ 故事/ 表现/ 研究/ 校验/ 治理/ chapters/ authoring-ruwen-v5/）分组，文件夹可折叠，默认展开前四个；每个文件一行：文件名 + 右侧状态小点（active 竹青、candidate/proposed 琥珀、其他灰）。顶部一个过滤输入"筛选文件"。"治理/"与"authoring-ruwen-v5/"默认折叠，并在组名旁小字"系统记录"。
2. 文件阅读区：
   - 顶部：文件名（宋体 20px）+ 路径小字；状态徽章（注册表状态翻译成中文：先读 packages/core/src/registry 的 TRANSITIONS 取全部状态值，建立映射放 zh-CN.ts）；作用域标签（卷/篇章/场景类型/视角，空的不显示）；"可读取的岗位"一行 RoleTag 列表（未注册的文件显示"未登记到注册表，岗位无法读取"）。
   - 正文：.md 文件用 SafeMarkdown 渲染，宋体 16px 行高 1.85，最大宽 42em；chapters/ 下的章节正文用块 3 的稿纸样式（首行缩进）。
   - .json 文件：用 KeyValueList 渲染；注册表 资源注册表.json 渲染为表格（资源 / 路径 / 状态 / 读取岗位）；.jsonl 账本渲染为时间倒序列表（每条一行概要，可展开为 KeyValueList）。不显示原始 JSON。
   - 底部折叠"技术信息"：sha256、大小、更新时间。
   - 顶部提示一行小字："只读浏览。资料变更通过预览与批准提交。"
3. 未选文件时："选择左侧的一份资料。浏览不会改变任何内容。"

验收：截图：主角档案（active）、一份 candidate 研究资料、注册表表格、审计账本列表、章节正文；页面不出现原始 JSON。
```

---

## 块 9 · 账户与用量

```text
任务：重写 components/Account.tsx。原型"账户与用量"页为基础，补全原型里只弹提示的部分。数据：GET /api/account；POST /api/billing/accounts/:accountId/daily-limit；POST /api/billing/checkout 与 /api/billing/checkouts/:checkoutId/complete（Mock 沙箱）。用户页面一律以点数显示，不出现美元。

布局：左 340px + 右侧自适应。
左栏
1. 余额卡：小字"当前余额"、宋体 34px 数字"245,110 点"（千分位）；下方定义列表：本月已用、运行中预留、每日上限、今日已用。如果账户分多个"bank"（试用/沙箱/付费），在数字下方用小字列出构成。
   按钮："购买点数"（主）、"调整每日上限"。
   - 调整每日上限：卡片内展开内联表单：数字输入（单位点，显示允许范围）、说明"达到上限后当天不能发起新的运行，已在运行的不受影响。"、"保存 / 取消"。成功 Toast"每日上限已更新"。
   - 购买点数：打开对话框，列出套餐（来自账户数据里的计划；价格待定时显示"价格待定"）；选择后"去付款"：
     · 真实收费关闭时（BILLING_DISABLED）对话框显示该文案，按钮不可点；
     · Mock 沙箱：显示"沙箱付款：不会产生真实扣款"+"完成沙箱付款"按钮，调用 complete 接口，成功后余额刷新并 Toast"已加入 X 沙箱点数"。
2. 登录与设备卡："当前浏览器"信息；按钮"登出所有设备"（ConfirmDialog："登出所有设备？包括当前浏览器在内，所有设备都需要重新登录。"）。

右栏
3. 用量明细：表格三列"运行 / 状态 / 点数"（右对齐、等宽数字）。按运行分组：章节运行显示"第 N 章 · 第 k 次运行"，构思任务显示"构思会话「标题」"；每组可展开，展开后按岗位列出（RoleDot + 岗位名 + 点数）。状态用 StatusBadge。注册赠送、购买、人工调整等账本记录作为单独行，正数前加"+"。
4. 待核对：如果有 review 状态的预留，在表格上方显示一条琥珀色提示"有 N 次运行的结果未知，预留的 X 点在人工核对后才会结算或释放。"，展开可见每条（运行、预留点数、时间），不显示美元。
5. 每日上限用尽、账户冻结（ACCOUNT_FROZEN）等状态在余额卡顶部用提示条显示对应 errorCopy。

验收：截图：正常、展开岗位明细、调整上限表单、购买对话框（沙箱与收费关闭两种）、待核对提示、冻结状态。页面 grep 不到 "USD" 与 "$"。
```

---

## 块 10 · 登录页

```text
任务：重写 components/SignIn.tsx（原型未包含此页，按以下说明设计，视觉沿用新体系）。功能与接口不变：POST /api/login（邮箱、笔名、邀请码）、预览邮箱 /api/preview/mail、Google 登录（仅在已配置时显示）。

布局：左右两栏，左 1.15fr 右 1fr，最小高度 100vh。
1. 左栏（--ink 深墨底）：
   - 左上宋体"如文"字标（米白）。
   - 中部：一本放大的线装书封面（用块 7 的封面样式，宽 220px，题签写"如文"），封面下方宋体 26px 一句话"写作由你做最后的决定。"，再下方三行灰白小字，按顺序说明产品流程（这是真实顺序，可以编号）：
     1 和协调员聊出故事方向  2 岗位写出候选稿并逐一审读  3 你读完、批准，才进入正典
   - 不要口号式的大字堆叠（删掉现在"构思 / 正文 / 阅读 / 确认"四行大字）。
2. 右栏（--desk 底，表单居中，最大宽 400px）：
   - 宋体 24px"登录如文"；小字"无需密码。我们会发一封登录邮件。新账户需要邀请码。"
   - 字段：邮箱（必填）、笔名（可选，占位"写在书架上的名字"）、邀请码（占位"已有账户可以留空"）。
   - 主按钮"发送登录邮件"（满宽）。
   - 发送成功后，表单区替换为确认状态："登录邮件已发送到 x@x。打开邮件里的链接即可进入。链接 15 分钟内有效。"+ 文字按钮"换一个邮箱"；开发预览环境额外显示"打开本浏览器的预览邮件"。
   - 错误就近显示：邀请码无效、发送过于频繁（显示需要等待的提示）、邮箱格式不对。
   - Google 已配置时，下方分隔"或"+ 次要按钮"使用 Google 登录"。
   - 底部小字链接"服务条款""隐私政策"（链接到现有页面；不存在则先不显示，记 OPEN_QUESTIONS）。

验收：截图：初始、填写中、已发送、预览邮箱入口、邀请码错误、频率限制。
```

---

## 块 11 · 管理后台、404、错误/空/加载状态与整体验收

```text
任务：收尾。

1. 管理后台（Admin.tsx、AdminReservations.tsx、AdminSecurity.tsx）：套用新设计变量和组件；所有 JSON.stringify 展示改为表格或 KeyValueList；这里允许显示美元、模型名、token，但数字统一右对齐、等宽；确认操作全部走 ConfirmDialog（块 1 已替换）。不做结构性重设计。
2. 404（app/not-found.tsx）：居中一张空稿纸，宋体"这一页不存在"，说明"可能已被删除，或者你没有访问权限。"，按钮"回到书架"。
3. 加载状态：每个页面首屏数据未到时显示骨架（灰色块，形状对应：书架为封面格，审稿桌为稿纸 + 岗位链），不显示"正在打开…"文字；超过 10 秒仍未返回显示"加载得比平时慢，可以刷新重试"。
4. 通用错误：API 失败统一用就近提示条（--seal-soft 底 + 人话 + 动作按钮），不出现服务端原始报错、堆栈或路径。
5. 清理：删除块 1 保留的旧变量别名和不再使用的 CSS 类（studio.css 目前 1796 行，清理后应显著变短）；删除 components/ideation/copy.ts 的转发层（若已无引用）。
6. 整体验收：
   - 全站 grep：组件中无写死中文（测试除外）、无 window.confirm、无 dangerouslySetInnerHTML、无 style= 出现在服务端渲染输出（写一个 Playwright 用例检查生产构建页面 HTML 中没有 style 属性）、用户页面无 "USD"/"$"/"待 P3"/"JSON"。
   - 用生产构建（pnpm test:e2e 的生产入口）跑一遍全部 e2e，确认 CSP 下字体加载成功（检查 document.fonts 中 "Ruwen Serif" 状态为 loaded）、无 CSP 违规报告。
   - 1440×900 全页截图：书架、概览、构思、审稿桌（等你批准 / 修订稿 / 盖章后）、资料提交、项目资料、账户、登录、404，与 docs/design/ruwen-studio-redesign.html 并排对比，差异写进 docs/reports/frontend-redesign/11.md。
   - 更新 docs/p5-trial-guide.md 中与界面有关的描述（按钮名、页面名）。
```

## v1.1 勘误（依据 docs/reports/frontend-redesign/00-inventory.md）

人类决定：页头'待你决定'采用方案 A（章节 pending + 前端汇总构思待决预览）。

通用

- G1 原型预览：不要用 file: 打开。运行 `python -m http.server 8765 --directory docs/design`，访问 http://127.0.0.1:8765/ruwen-studio-redesign.html。每个块的报告附上原型对应页面的截图做对比。
- G2 任何时间（批准时间、完成时间）只能从真实字段推导（run.events、receipt.createdAt 等），推导不出就不显示，不得写死。

块 1

- 状态全集还包含 READINESS_OK（准备写作，run）、MEMORY_PREVIEW_READY（正在整理资料变更，run）、MEMORY_COMMITTED（正在写入资料，run），一并映射。

块 2

- "待你决定"数字 = 项目的 pending（等待批准的章节运行数）+ 本项目构思侧 status=pending 的预览数（前端用现有 ideation client 汇总：会话分页取全，每个会话的预览分页取全，只统计最近 10 个会话）。构思部分加载失败时只显示章节部分，不报错。把汇总逻辑写成一个 hook，块 6 复用。
- 在 OPEN_QUESTIONS 记录："/api/projects 的 pending 不含构思预览，前端汇总有额外请求，后续可考虑由后端返回总数。"

块 3

- 修订稿数据源：reports["wenxue-bianji"].output.edits，格式 [{original, replacement, kind, reason}]。在 data.original 中定位 original（applyEditorialEdits 已保证可应用），渲染为删除线 original + 下划线 replacement。定位失败的操作只在批注卡中显示前后文字。
- factChanges / literaryChanges 是 JSON 字符串（缺失为 ""），解析后格式 [{kind, before, after, reason}]；解析失败按空数组处理。
- "涉及原稿 X%" = 所有 edits 的 original 长度之和 ÷ 原稿长度，保留一位小数。
- 岗位点数：GET /api/account 的 usage 按 run_id + role_id 求和 charged_credits；charged_credits 为 null 时显示"待核对"，不得当作 0。账户 usage 只有最近 100 条，取不到的显示"用量见账户页"。
- 作者浮层不显示资料包字符数（响应中没有）。文学编辑浮层：reports["wenxue-bianji"].readResources 中有诊断文件时列出诊断名，没有就不写。
- 批准时间、完成时间从 run.events 推导。

块 4

- 摘要条四栏改为：新事实（new_facts）、状态变化（state_changes）、失效资料（invalidated）、作用域变化（scope_changes），数据来自 reports["jiyi-weihuyuan"].output，均为字符串数组。删除"仍然未知"栏。
- "下一章状态"取 reports["jiyi-weihuyuan"].output.next_chapter_state（字符串），作为文件列表最后的虚拟条目，用 SafeMarkdown 渲染为文本块，不做表格，删除原文"结构化状态记录"的说明。
- 差异来自 memoryFiles[{path, before, after}]。memoryPreview（JSON 字符串，只含 patches 等）不在界面解析展示，只在"技术信息"里显示其哈希。

块 5

- 通讯门一次只交给一个岗位：显示 handoff.recipient。字段映射：understanding.creativeValue →"你想要的"；understanding.fixedFacts →"不能改变的事实"；understanding.openChoices →"协调员没有替你决定"；understanding.exampleTreatment →"示例处理"（有才显示）；understanding.destination →"去向"；handoff.payload →"委托内容"（字符串用宋体块，对象用 KeyValueList）；handoff.resource_ids →"依据的资料"（能从 compileSources / verbatimTargets 解析出路径的显示路径，否则显示"N 份资料"）。
- 章节情境（generation_field）：显示 chapter、lockedEvents（必须发生的事件）、lockedOrder（锁定顺序）、generationField 正文与 characterCount / 2200、approvedSources。不显示"保持开放"。
- 学习计划：known 已知、unknown 待查、plan 调查计划、boundary 边界、potentialConflicts 可能的冲突、destination 去向、sourceMode 来源方式（翻译成中文）。
- 任务胶囊不显示点数（Task 没有 chargedCredits），也不显示 usage 里的 token 与 costUsd。
- 批准成功后的信息用 ApprovalReceipt：committedFiles（已写入的文件）、startedTaskId（已启动的任务）、projectionRegistered（章节情境已登记）、createdAt。回执只在当次页面显示，不给列表中的预览伪造批准时间。
- "拒绝"新增 ConfirmDialog（带可选理由），这是新加的确认步骤。
- 本块新增读取 URL 参数 ?preview=V（选中预览）与 ?compile=1（展开编译表单），只改前端。

块 6

- readiness 只有 ready 与 errors（字符串数组），没有逐项清单。通过时显示"写作前的资料已就绪"，不列出 9 项；不通过时按 errors 映射表逐条显示，匹配不上的放"其他检查信息"。
- 第②步的判断依赖 errors 文本匹配章节情境相关内容；匹配不到时停在第①步。
- "待你决定"列表复用块 2 的汇总 hook。

块 7

- 没有更新时间、字数、章数、演示标记。排序按 created_at 降序，右侧小字"按创建时间"。
- "继续写"横卡改为"等你批准"横卡：只在存在 pending>0 的项目时显示第一个这样的项目，文字"有 N 份章节等你批准"，按钮"去处理"（进入项目概览）。不存在就不显示这张卡。
- 筛选只保留"全部 / 有章节待批准"两项。
- 封面角标 = pending。格子小字：pending>0 显示"N 份章节待批准"（--seal-deep）；否则显示"创建于 YYYY-MM-DD"。
- 不显示"演示"标记。
- 导入失败：服务端返回的中文 error 原样显示（它已是面向用户的文字）；没有文字时显示通用文案"导入没有完成，请确认这是如文导出的 ZIP"。

块 8

- 文件列表只有路径；状态、作用域、读取岗位来自 治理/资源注册表.json；"技术信息"只显示 sha256（没有大小和更新时间）。

块 9

- 不显示"本月已用"。余额卡显示：可用余额、运行中预留、今日已用 / 今日上限（来自 daily[bank]），并注明"按 UTC 日计算"。live 与 sandbox 两个余额分开显示，sandbox 标注"测试点数"。
- 每日上限说明改为："运行中的预留也计入当天上限。降低上限后，新的模型调用可能被拒绝。"保留"恢复默认"（limitCredits:null）。
- 用量明细按 run_id 分组，组标题为"《项目名》· 最早一条 started_at 的时间"，不显示章节号和运行状态（数据中没有）；组内按岗位列出 charged_credits，null 显示"待核对"。表格下方注明"显示最近 100 条记录"。账本中 reason=role_usage 的条目不再单列，避免重复计算。
- 待核对预留没有时间字段，不显示时间。
- 购买：plans 字段为 id、name、credits、priceMinor；创建结账不加点，模拟支付完成后才加沙箱点数。不出现任何真实收费承诺。

块 10

- preview、google 由服务端 props 提供；Google 未配置时隐藏按钮（不是禁用）。
