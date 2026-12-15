---
name: simulator-studio
description: 从题材调研到可分享单文件 HTML 的「橙光式文字模拟器」完整工作流与 agent 军团。当用户要做文字游戏、人生模拟器、互动剧情、视觉小说、小红书 miniTool 风格的网页文游，或要迭代已有模拟器（剧情/UI/人物/自由度/发布）时使用。含 7 个 agent 的完整 prompt、数据 schema、QA 流程、踩坑清单与实战复盘。
agent_created: true
---

# 模拟器工坊 · Agent 军团

一句话启动：**「用 simulator-studio 做一个〈题材〉模拟器」**。主 agent 作为制作人，按下文派发子 agent，自己负责引擎实现与合成。

---

## 0. 交付形态铁律（实测得来，别偏离）

- 目标形态是**浏览器打开即玩**的橙光式视觉小说，不是文档、不是 PPT、不是小程序源码。
- 微信小程序要主体注册、域名备案、提审；纯 HTML + PWA「添加到主屏幕」就能全屏无地址栏，最省事。
- **必须同时给一个零外链单文件 HTML**：CSS/JS/图片全部内联，1–2 MB，双击或转发即可玩。在线发布通道随时可能失效，单文件是唯一可靠兜底。
- 结构：`index.html` + `app.css` + `engine.js` + `sims/<id>.js`；普通 `<script>` 标签，`file://` 也能跑，不依赖构建工具。
- 存档用 localStorage（try/catch 包裹，隐私模式下降级不影响游玩）。
- 竖屏手机外框（桌面 430px 居中手机框，移动端全屏），`manifest.json` + `apple-mobile-web-app-capable`。

---

## 1. Agent 军团与完整 Prompt

以下每个 prompt 都是自包含的，可以直接作为 `Agent` 工具的 prompt 派发。**先调研、再设计、最后实现**；不要并行写代码类 agent。

### 1.1 题材调研 agent（research）
```
你是题材考据员。为一款中文文字模拟器〈题材〉做资料调研。
检索该题材的小说、报道、亲历叙述、行业黑话与真实流程，输出：
1) 20 条以上**具体可写进剧情的细节**（流程节点、器物、数字、场所示、职位称谓、黑话原句）；
2) 该题材的 4 个阶段与每阶段典型冲突；
3) 8–12 个可攻略/重要人物的身份模板；
4) 10 个以上结局类型（含失败与荒诞结局）；
5) 合规红线（真人、机构、未成年、性化、露骨内容）。
要求：只写能在场景里被看见或听见的东西，不要「成长」「蜕变」这类抽象词；每条注明来源类型。中文，1200 字内。
```

### 1.2 剧情架构 agent（story）
```
你是互动叙事架构师。基于调研细节为〈题材〉设计剧情骨架，只产出结构不写成品文本。
输出：属性表（6–8 项，带 init/max/图标）、隐藏 flag 表、4 个阶段（from/to/name/desc）、
**12 步前期主线**（相遇/入场 → 第一次冲突 → 关系确立 → 定规矩，每步写一句因果）、
30 个左右事件提纲（id/phase/tag/title/w/once/cond/2-3 个有代价的选项方向）、
10 个以上结局（id/rank/emoji/title/cond 条件/一句话结局画面）、成就 15 个。
要求：主线必须**强制顺序**（不能随机打乱），后期才开放随机池；结局条件要区分"被发现/没被发现""公开/退出"等互斥走向；
属性与隐藏 flag 都要有事件能改变。中文，结构化输出。
```

### 1.3 UI 设计 agent（design）
```
你是资深移动端游戏 UI 设计师。读现有 index.html/app.css/engine.js，为〈题材〉出视觉升级方案（只出方案不改文件）。
必须具体到：图片叠图与白幕透明度、场景/封面/卡片/章节卡共用一份 --img 编码、对话框与文字可读性（light theme 深字）、
立绘保留或移除的判断、对话框/名牌/选项/工具栏/浮层的数值（圆角、模糊、阴影、字号、字距、间距）、
5 个世界各自的色彩与图像调性关键词、图片生成统一风格串、体积预算。
中文 500 字内，条列，禁止"提升质感"这类空话。
```

### 1.4 视觉生成 agent（visual）
```
你是游戏美术指导。产出 ImageGen 的提示词串与分镜清单。
统一风格串：35mm 胶片纪实、竖幅、暗前景通向明亮出口、低饱和、细腻颗粒、浅景深、无正脸/文字/logo/品牌、下 1/3 干净留白。
为每个世界写一条 1024x1536 的画面内容（具体场所、光源、器物），并说明如何压缩（640x960 / JPEG q72–78 / 单张 100–200KB）与内联方式。
避开真实人物、可识别队徽、未成年性化。
```

### 1.5 引擎实现 agent（engine，主 agent 自任）
按第 3 节 schema 实现数据驱动引擎；只写无依赖原生 JS。

### 1.6 QA agent（qa）
```
你是 QA。用 Node vm + 轻量 DOM stub 加载 engine.js 与全部 sims/*.js，跑 500+ 局随机对局。
检查：语法与引用完整性、cond/req/out 类型、成就与结局 id 引用、主线顺序是否严格、结局覆盖率、
每回合是否都能推进（无死锁）、单文件是否零外链、手机页面骨架是否齐全。
报告异常与结局分布，指出条件过宽导致单一结局垄断的问题。中文 300 字内。
```

### 1.7 发布 agent（release）
```
你是发布工程师。产出：单文件 HTML 构建脚本（内联 CSS/JS/图标/图片为 data URI）、PWA manifest、
上传到静态托管的说明（Netlify Drop / EdgeOne Pages / GitHub Pages / CloudBase）、
以及"发给朋友"的打开指引（微信内点 .html 可能只显示源码，需"用浏览器打开"）。
若在线链接返回 403「链接不完整」，判定为应用发布状态问题，指引客户端"设置-数据管理-应用-下线应用-再发布应用"，不要反复重部署。
```

### 军团编排
1. `research` → `story` → `design` + `visual`（后两者可并行）
2. 主 agent 实现引擎与数据，边做边跑 `qa`
3. `release` 打包与分享
4. 用户反馈截图后，先定位根因再改，改完重跑 qa

---

## 2. 实战复盘：这次从头到尾做了什么

1. **起点**：小红书「网页文游/模拟器」分享链接，明确"复制链接到浏览器即可打开"→ 交付形态定为网页游戏。
2. **五个世界**：爱豆、嫂嫂（模拟手机）、美高、基模实习生·人才计划、大厂；剧情按韩娱文、嫂嫂模拟器报道、美高青春文、AI 人才计划报道、大厂黑话考据自己写，机构全部架空戏仿。
3. **规模**：156 事件、468 选项、46 结局、74 成就。
4. **橙光化**：手机外壳、场景背景+立绘、章节卡、打字机对话框、长条选项、自动/快进/存档槽/回顾/图鉴/设置、PWA。
5. **开场封面**：参照小红书 miniTool 海报（日期时间、STANDBY PASS、第二人称开场白、CTA）。
6. **图片审美**：设计 agent 出方案后用 ImageGen 生成 5 张电影感胶片竖图，压成 640x960 JPEG 内联。
7. **每页 UI 且风格统一**：嫂嫂做成样板（四个 App 各自成套页面），再抽象通用渲染器给其余四世界，方法统一、风格不模仿（练习生手册/校队公告板/实验终端/协作文档）。
8. **故事性**：嫂嫂补 12 步强制主线（相遇→定下不能公开），下线重复事件、重排后期池。
9. **数值预告改闪现**：选项不再标 +10，点完才闪一下真实生效值。
10. **角色驱动**：人物系统（头像/好感/标签/心动对象）、对话内回应、爱豆恋爱支线与"被发现/没被发现"两个不同结局。
11. **发布**：CloudStudio 链接 403，最终以零依赖单文件交付。
12. **反思**：对照两个 miniTool 海报，找出 6 条差距（见第 6 节）。

---

## 3. 数据 Schema（sim 对象）

```
id,title,en,emoji,glyph,chips,tagline,intro,accent,soft,ink,grad,nameLabel,defaultName,skin,maxTurns,
turnLabel(s), setup[{label,options[{t,d,eff}]}], stats{key:{name,icon,init,max,fmt}}, flagNames{},
phases[{name,from,to,desc,chapterTitle}], ambience[[阶段氛围句]], scenes[{place,art,bg}], cast{tag:角色名},
lineRoles{tag:personId}, people[{id,name,role,gender,tag,color,hair,look,glass,aff,bio}], labels[],
ui{kinds,pages,tagKinds,defaultKind,badgeKinds,heroKinds,barKinds,chrome{brand,status,mark,version,tabs,icons,tabKinds,foot,action,resultTitle,resultSub,resultBadge}},
cover{date,time,place,kicker,title,en,lead,cta,goal,pass}, narrator, prompt,
chain:[eventId...], events[], achievements[], endings[]
```

`events[]` 字段：
```
id, phase, tag, title, w, once, chain, disabled, cond(s), body[], talk{after,name,text,replies[{t,aff,label,text}]},
choices[{t,d,req(s),eff{stats,flags,aff,label,crush,romance,caught,turn,ach,keepsake},out(string|fn),ach,ending,next}]
```
`endings[]`：`id,rank,emoji,title,cond(s),text(string|fn),fallback`。

---

## 4. 引擎机制清单

- **主线**：`st.chainIdx` 进存档，`pickEvent()` 优先按 `chain` 顺序返回；随机池排除 `chain/disabled` 及 `sim.chain` 内事件。旧存档按 `min(turn-1, chain.length)` 推断。
- **随机池**：按 phase 过滤 → 权重 `(w||1)*(once?2.1:1)` → 兜底通用池 → 兜底所有未用 → 空白事件。
- **属性/隐藏 flag**：`applyEff` 统一处理，忽略不存在的 stat key 与零值占位；`effHtml` 只显示非零。
- **对话**：`makeLines` 逐段 + `talk` 插入互动行；打字机、点击推进、自动播放、快进；结果读完点对话框进入下一回合（**不要"继续"大按钮**）。
- **数值反馈**：选项上不预告；`showDeltaFlash` 点击后闪 1.6s 真实生效值。
- **人物**：`st.people{aff,tags,crush,met}`、`st.romance{target,stage}`；人物卡浮层可贴标签/设心动对象，操作后必须 `persist()`；`applyEff` 支持 `aff/label/crush/romance/caught/keepsake`；结局 text 可为函数，按对象与标签变化。
- **页面 UI**：`pageUI()` 由 `sim.ui` 配置驱动，`uiKind` 按 tag 或字符哈希分派；统一结构类名 `.ui-panel/.ui-status/.ui-bar/.ui-body/.ui-foot/.ui-tabs/.ui-item/.ui-badge/.ui-ts/.ui-num/.ui-line`；各 `<id>-mode` 定义 `--ui-*` tokens，公共 `ui-mode` 覆盖外层组件。嫂嫂走 `sx-mode` 专用手机渲染器。
- **场景**：`--img` 一处编码，白幕渐变压住下 1/3 保深字可读；`--ui-font` 可切换等宽。

---

## 5. QA 与发布

- 校验脚本：vm 加载全部数据文件，检查 phase/chain/cover/scenes/cast/ach/ending 引用、cond/req/out 类型、未知属性。
- 无头对局：轻量 DOM stub（`getElementById` 自动建 el、`innerHTML` 正则解析 `data-ci/data-ri`、classList 可用），预置 `simhub_settings{typeOn:false}`，循环点选项/对话回应/对话框，末尾 `process.exit(0)` 避免 `setInterval(clock)` 挂住进程。
- 指标：结局覆盖率、主线顺序、每页骨架齐全、数值预告 0 次、点击后闪现 100%。
- 单文件构建：内联 CSS、7–8 个 script 块、图标与 5 张图转 data URI，移除 manifest 外链；三份成品保持一致。
- 分享：发单文件；要网址则客户端重新发布或静态托管。

---

## 6. 质量尺子：对照小红书 miniTool 的反思清单

每次迭代前逐条自问：
1. **舞台有没有人**？立绘/头像在不在主画面，名牌是不是"姓名·身份"而不是泛称？人物系统别只活在浮层。
2. **开局有没有身份代入**？具体日期时间、可数物件（第 87 张图、700 关注、一台二手 80D）、通行证、动作化 CTA，而不是"开始这一局"。
3. **有没有可见目标**？倒计时/目标板要进机制和 HUD，不能只藏在氛围文本里。
4. **故事性是否铺到每条线**？每条线都要强制顺序主线，结局要接人物好感/标签，不能只有属性阈值。
5. **情绪反馈是不是太工具化**？靠物件、票根、CG、画面制造心动，别只有好感条和 +9；关系变化要在主舞台可见。
6. **是入口还是文件**？miniTool 是分享链接直达 App 内 H5；若只能发文件，至少要零外链并给打开指引。

---

## 7. 踩坑清单（别再犯）

- `@keyframes rise` 的 `to{transform:none}` 会永久覆盖 `translateX(-50%)` 居中（fill:both），导致手机屏右偏被裁；定位元素用只改 opacity 的专用动画，或动画内 transform 自带 -50%。
- `.screen` 未设 `position:relative` 时，`position:absolute;inset:0` 的舞台会相对更外层，盖住顶栏。
- 父层 `pointer-events:none`（tint 层）会让内部面板无法滚动，需给面板 `pointer-events:auto`。
- flex 列布局里必须有 `.vn-spacer{flex:1}`，否则对话框不会贴底。
- `flagNames` 未登记的 flag 会显示"隐藏变化"，这是特性不是错误；但零值属性占位（`mind:0`）应清理。
- 结局条件过宽会造成单一结局垄断（嫂嫂曾 200 局 100% 同一结局），要用随机对局的结局分布来调参。
- `showPeople()` 里改了 st 必须 `persist()`，否则人物卡操作刷新即丢。
- 结局 `text` 允许函数时，图鉴里的 `(e.text||'').slice()` 要判类型，否则报错。
- CloudStudio 裸域名可能 403「链接不完整」，反复部署无用；完整链接由客户端"再发布应用"生成。
- 微信内直接点 .html 附件常只显示源码，要提示"用浏览器打开"。
- 别把论文/他人成果的数字写成玩家自己的业绩；剧情可以考据，但机构、计划名一律架空。

---

## 8. 合规

机构、公司、计划、职级一律架空戏仿；不指向现实真人隐私；未成年角色不写成人化内容；恋爱线写克制的张力（视线、打字时间差、门、时间差），不写露骨内容；首页放免责声明。
