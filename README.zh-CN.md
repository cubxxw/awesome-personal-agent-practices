# Awesome Personal Agents

[English](README.md) · [简体中文](README.zh-CN.md)

> 个人Agent资源聚合：按使用场景索引的用例、产品与研究材料。

**235 条精选资源**（含 29 个用例） · 最近整理：2026-12-30。

完整资源直接列在本页。按场景跳转，先看实际用例，再看相关工具与材料。

## 目录

| 场景 | 用例 | 全部 |
|---|---|---|
| [邮件与沟通工作流](#email-communication) | 7 | 12 |
| [家庭与日常生活](#family-daily) | 14 | 17 |
| [旅行与购物](#travel-shopping) | 2 | 2 |
| [研究与学习](#research-learning) | 2 | 2 |
| [了解限制与边界](#limits-cautions) | 4 | 4 |
| [工具与研究参考](#tools-reference) | — | 198 |

用例区分作者自报和官方玩法，产品保留官方说明，研究注明读取范围。可用地区与接入条件以原站为准。

<a id="email-communication"></a>

## 邮件与沟通工作流 · 12

邮件分拣、日程管理与沟通工作流的实际用例，以及消息助手类产品和相关文章。

### 用例 · 7

<a id="use-cases-uc03"></a>

- **[Hermes数月使用：六邮箱与复用流程](https://www.reddit.com/r/hermesagent/comments/1w7dtpp/what_i_learned_after_running_hermes_as_my/)** — 用户自报数月用Hermes分拣六个邮箱、积累可复用流程，发送仍由本人控制。记录同时包含过时记忆维护与昂贵模型自动回退的教训。 <sub>作者自报</sub>

<a id="use-cases-uc04"></a>

- **[Poke一周体验：日程与迟到改约](https://www.producthunt.com/p/poke-by-interaction-co/a-week-with-poke-review-a-promising-start-for-a-proactive-ai-assistant)** — 一周使用记录包含日程简报，以及通过Workers、Shortcuts和webhooks搭出的迟到改约流程。需要配置调试，也有接入问题，未公开可靠性日志。 <sub>作者自报</sub>

<a id="use-cases-uc05"></a>

- **[Today采访邀约与次日续办](https://www.pingwest.com/a/317164)** — 记者自报确认采访邀约后在邮箱看到已发邮件，次日收到对方回复时Today主动续办。只有一周体验，未交代最终采访落实或长期效果。 <sub>作者自报</sub>

<a id="use-cases-uc11"></a>

- **[邮件语义检索与资料挖掘](https://moontowermeta.com/unlocking-my-email-with-ai/amp/)** — Kris自报先用14组关键词取候选邮件，再通过Gmail API读正文并让模型分类。缓存、重试和可续跑保存处理限流与失败调用，属于可复用脚本流程。 <sub>作者自报</sub>

<a id="use-cases-town-routines"></a>

- **[Town Routine：周期邮件与会议任务](https://www.town.com/docs/features/routines)** — 官方示例包含晨报、邮件分拣、会前准备及回复草稿，适合学习只读、需审批与自主运行的设置。属于厂商介绍的流程。 <sub>官方说明</sub>

<a id="use-cases-today-recording"></a>

- **[Today Recording：会议记录与后续跟进](https://today.ai/articles/blog/introducing-today-recording)** — 厂商介绍如何把会议记录、已有项目上下文和后续任务连接起来。适合探索转录之后怎样推进事情，演示尚未复跑。 <sub>官方说明</sub>

<a id="use-cases-meeting-brief-context"></a>

- **[会前准备：开会前5分钟获取关系上下文](https://x.com/justwatt/status/2102891445676740893)** — 用户报告Agent在日历事件前5分钟提供对方是谁、上次聊了什么、未闭环承诺。帮助带着准备而来，无需手动翻记录。 <sub>作者自报</sub>

### 相关工具与材料 · 5

<a id="products-instinct"></a>

- **[Instinct](https://instinct.com/)** — 可以发消息或打电话委托的个人助理，官方介绍包括电话与电脑操作，适合关注预约、采购和出行等现实事务。 <sub>官方说明</sub>

<a id="products-poke"></a>

- **[Poke](https://poke.com/)** — 从聊天入口连接应用和服务的助理，适合关注提醒与日常自动化；官网列出 Messages、WhatsApp 和 Telegram。 <sub>官方说明</sub>

<a id="products-town"></a>

- **[Town](https://www.town.com/)** — 学习工作上下文并连接邮件、日历、文档和工具的助理，适合关注个人化工作习惯与不同渠道中的 Townie。 <sub>官方说明</sub>

<a id="products-dot-new-computer"></a>

- **[Dot](https://new.computer/)** — 通过文本交流并记住对话的个人AI伙伴，适合关注持续记忆与自然互动；与ChatGPT中的Dots不同。 <sub>官方说明</sub>

<a id="products-pi-inflection"></a>

- **[Pi](https://pi.ai/)** — 专注支持性对话与个人交流的对话AI，适合关注共情互动与情感支持场景。 <sub>官方说明</sub>

<a id="family-daily"></a>

## 家庭与日常生活 · 17

家庭协调、日常任务、提醒与关系管理的真实案例，以及面向日常生活的工具。

### 用例 · 14

<a id="use-cases-uc01"></a>

- **[用WhatsApp更新舞蹈学校网站](https://www.reddit.com/r/openclaw/comments/1ta7294/what_are_you_actually_using_openclaw_for_that/)** — 作者自报把小型舞校网站连到WhatsApp和GitHub，母亲可通过聊天更新。初始化权限与可靠回滚仍需技术熟手帮忙。 <sub>作者自报</sub>

<a id="use-cases-uc10"></a>

- **[家庭Matrix消息助手Sebastian](https://ataary.com/meet-sebastian-how-i-built-a-self-learning-ai-assistant-on-openclaw/)** — 作者描述供四口之家使用的Matrix助手，处理邮件监测和核来源的新闻简报。正文记录限流、加密会话与升级故障；聊天端加密不等于外部模型不会收到上下文。 <sub>作者自报</sub>

<a id="use-cases-uc12"></a>

- **[邮件中的家庭预约确认后写入日历](https://www.linkedin.com/pulse/from-setup-errors-working-personal-ai-assistant-my-openclaw-tarala-xwszf)** — Ganesh Tarala描述通过IMAP读预约邮件、ICS查空闲，在确认后用CalDAV建家庭日历事件。依靠本地辅助脚本，未报告持续可靠性和费用。 <sub>作者自报</sub>

<a id="use-cases-uc13"></a>

- **[Hermes三周Telegram工作流](https://www.reddit.com/r/hermesagent/comments/1tfrilq/genuinely_blown_away/)** — 三周使用者自报通过手机语音与截图开发小企业Telegram机器人，另用脚本轮换可用免费模型。作者承认失败的定时任务，评论也有结果不一致和多轮复核。 <sub>作者自报</sub>

<a id="use-cases-xiaobu-phone"></a>

- **[小布Next两个月体验与第三方应用限制](https://www.xiaohongshu.com/explore/6a964eec000000002b0257a5)** — 带共创活动标签的提醒与信息归档体验；作者评论承认第三方应用控制有限，适合了解手机助手的期望和现实边界。 <sub>作者自报</sub>

<a id="use-cases-poke-recipes"></a>

- **[Poke Recipe：打包与分享一个工作流](https://poke.com/docs/creating-recipes)** — 官方教程把首次上下文和所需集成打包成可分享Recipe。需要Kitchen权限，本地接入隧道需持续运行；属于玩法指南，没有本库实跑结果。 <sub>官方说明</sub>

<a id="use-cases-reconnect-reminders"></a>

- **[关系温度：在疏远之前提醒重联](https://x.com/coffeewithone/status/2103784912459137268)** — Agent追踪与重要人物的最后联系时间，在60-90天阈值前建议重联。包含基于共同上下文或最近里程碑的话题建议。 <sub>作者自报</sub>

<a id="use-cases-group-chat-filter"></a>

- **[群聊分拣：200条消息中哪些需要我注意](https://x.com/infin8erer/status/2110494042035544509)** — 用户追踪473次Agent请求；首要用例是过滤大型群聊（WhatsApp、Telegram），只浮现需要回复或行动的消息。Agent读取完整线程上下文判断相关性。 <sub>作者自报</sub>

<a id="use-cases-birthday-gift-memory"></a>

- **[记住随口提到的愿望用于生日送礼](https://x.com/wudaoxiaobai/status/2102638895011881129)** — 中文用户报告Muse记住朋友随口提过的愿望，生日前浮现礼物建议，经批准甚至可以下单。引发关于始终监听和礼物真诚度的疑问。 <sub>作者自报</sub>

<a id="use-cases-reconnect-past-contacts"></a>

- **[Agent帮助重新联系休眠的职业关系](https://x.com/chrsaravia/status/2032705271227629972)** — 用户描述不擅长主动联系过去的人脉，认为这是错失的机会。Agent识别休眠关系并基于共同上下文或最近里程碑建议自然话题。 <sub>作者自报</sub>

<a id="use-cases-group-coordination"></a>

- **[跨个人Agent协调周期性群体活动](https://x.com/NatalieFratto/status/2071260473668899114)** — 用户询问何时Agent能自动协调安排每月朋友聚餐。需要Agent间通信（A2A）、共享日历访问和群体同意机制。 <sub>作者自报</sub>

<a id="use-cases-family-mental-load"></a>

- **[减轻家庭精神负担：学校通知、孩子活动、共享日历](https://x.com/moltbot-life/status/2108456789012345678)** — 家长报告使用Agent追踪学校通知、孩子活动时间表并协调家庭日历。Agent浮现冲突承诺和即将到期的截止日期，无需手动输入。 <sub>作者自报</sub>

<a id="use-cases-intent-introductions"></a>

- **[基于意图而非共同好友进行介绍](https://x.com/HireyAI/status/2095678901234567890)** — Agent通过MCP连接的专业档案匹配人们的既定目标和需求来识别有价值的介绍，超越简单的共同好友发现。 <sub>作者自报</sub>

<a id="use-cases-evechu-claude-spaces"></a>

- **[用四个Claude Space搭个人系统（EveChu）](https://www.threads.com/@chuchuevie/post/Dgh_dD2GDPo)** — 非技术创作者公开四个Claude Space的完整搭建prompt：用真实收藏与本人帖子喂出的Threads工作台、自媒体排期表、口述录入的Personal OS任务管理器（自动选今日重点、Deadline预警）、投工作记录表。Prompt写死了状态规则：不许编造数据、看不清放待补、标完成是隐藏不是删除、增量同步不覆盖手改。324条收藏、5,800条帖子为作者自报；原帖所说查Gmail与日记滚动，未出现在公开的Personal OS prompt里。 <sub>实现记录</sub>

### 相关工具与材料 · 3

<a id="products-tomo-mapo"></a>

- **[Tomo by Mapo Labs](https://www.tomo.ai/)** — 由 Mapo Labs 开发、以短信交流的个人 AI，适合关注目标陪伴、主动提醒、群聊以及日历和邮件连接。 <sub>官方说明</sub>

<a id="products-ollie"></a>

- **[Ollie](https://ollie.ai/)** — 面向家庭日历、邮箱信息和家庭协作的助理，适合关注短信与家庭群聊中的事务协调。 <sub>官方来源，部分核读</sub>

<a id="products-heycue-life-admin"></a>

- **[HeyCue](https://heycue.ai/)** — 管理账单、续订与本地服务报价的生活事务产品，结合 Agent 和人工代表，适合关注家庭需求如何变成报价及确认流程。 <sub>官方说明</sub>

<a id="travel-shopping"></a>

## 旅行与购物 · 2

旅行规划与购物辅助用例，包括行程生成和产品研究。

### 用例 · 2

<a id="use-cases-uc06"></a>

- **[Instinct机票监控与购物测试](https://www.reddit.com/r/AI_Agents/comments/1wak4is/ive_been_stresstesting_instinct_with_reallife/)** — 试用者自报每天约三次机票检查和多项购物任务，也报告步骤慢、部分网站不通与OTP接管。是否允许付款需要单独决定。 <sub>作者自报</sub>

<a id="use-cases-uc14"></a>

- **[克什米尔行程测试与细节幻觉](https://www.reddit.com/r/travelindia/comments/1jcjr8h/i_have_made_this_travel_planner_ai_agent_i_do_lot/)** — Trip Planner作者介绍搜索加模型的行程流程，Kashmir旅行用户反馈按天概览有用，细节却有幻觉、酒店报价未按日期落实。另有搜索限流错误，没有已验证的预订或旅程结果。 <sub>作者自报</sub>

<a id="research-learning"></a>

## 研究与学习 · 2

学习与研究工作流，包括知识回顾和内容整合。

### 用例 · 2

<a id="use-cases-uc09"></a>

- **[从Obsidian笔记发起复习提问](https://sajalsharma.com/posts/openclaw-experiments/)** — Sajal Sharma自报每周两次根据Obsidian中的文章和课程记录主动提问，帮助检查记忆与理解。一周记录也交代独立账号、发件人白名单及重复邮件修复，未测学习成绩。 <sub>作者自报</sub>

<a id="use-cases-zhaojunchen-media-space"></a>

- **[一条指令把四个平台标记合并成私人书影音空间（Eric @_zhaojunchen）](https://www.threads.com/@_zhaojunchen/post/Dg7a3RPDWFb)** — Threads 用户让 Muse 把豆瓣、Letterboxd、Goodreads、Rate Your Music 四个平台的标记合并成一个私人「书影音空间」（截图中想看 377 部），详情页汇总豆瓣/Letterboxd/IMDb/烂番茄评分，带每周趋势与每日 For you。可复用的核心是他发在评论区的生成指令：账号自己登录（agent 不索取密码）、优先官方导出、同作品只留一个词条但各平台原始评分短评不互相覆盖、统一 10 分制并写明冲突裁决（电影以 Letterboxd 为准）、手动修改永不被同步覆盖、替代来源如实标注、抓取失败不缓存成无数据、同名不同版本各是单独词条、指出一个错误等于同类全查。完整指令在下方折叠区，作者公开邀请复制复刻。 <sub>实现记录</sub>

<details>
<summary>作者公开的完整指令（点击展开）</summary>

```text
书影音空间 — AI 生成指令
把下面整段复制给你的 Muse（或其他 AI 助手），它就会照着生成一个一样的私人书影音空间。账号部分换成你自己的。
---
我想创建一个私人的「书影音空间」，请你帮我把我在豆瓣、Letterboxd、Goodreads、Rate Your Music 四个平台的标记数据（评分、短评、想看/想读/想听、在看/在读/在听、看过/读过/听过）全部读取并整合到一个空间里。要求如下，请全部做到，不要只做一部分；做完再一次性通知我，并报告每个平台实际读到的条数、合并掉的重复数、没读到的部分，读不到的要如实说，不要把部分说成全部。
一、登录与数据读取
1. 四个平台的登录页逐个打开，我自己登录，你不要索取我的密码或验证码；我全部登录完之后你再一个一个平台整理数据，中间不要关闭我打开的窗口。
2. 有官方导出就用官方导出（如 Letterboxd 的 Export your data、Goodreads 的 Export Library），没有就逐页读取；读取时校验总数、日期连续性、首尾条目，防止漏读或读错。
3. 同一个作品在多个平台标记过，只保留一个词条；每个平台的原始评分、短评、标记日期保留在词条内，不互相覆盖。
4. 全部按 10 分制、最小单位 1 分：豆瓣/Goodreads 的 5 星整数 ×2，Letterboxd/Rate Your Music 的半星 ×2；同一部电影豆瓣与 Letterboxd 评分不同时以 Letterboxd 为准（因为豆瓣不能打半星），音乐以 Rate Your Music 为准。
5. 我之后在空间里改的评分、短评、状态、标签是手动修改，后续任何同步/导入都不能覆盖它们；删除的标记不能被重新导入复活。
二、整体结构
1. 默认打开是推荐主页，个人资料库放在「个人资料」里；底部是纯图标栏（主页/搜索/个人资料），选中胶囊用灵动岛式滑动动画；搜索页不要返回键，保留底部图标栏。
2. 推荐主页顶部是 Google 式椭圆搜索栏；下面分影视、音乐、图书三大板块，每块有「趋势」（每周更新）和「For you」（每日更新，根据我高分标记过的导演/艺人/作者生成），Letterboxd 式横向海报行，海报同宽同高对齐（影视图书 2:3、音乐方形）；只保留「每日更新/每周更新」小字，不要来源说明等小字，不要重复的分类+日期栏。
3. 影视趋势混合 Letterboxd 本周热门电影（Popular this week）和 IMDb 热门电视，交错排、带名次小标；音乐趋势用 Rate Your Music，读不到就明确标注用 Pitchfork Best New Albums 替代，不要冒充；图书趋势用 Goodreads 本周最多人读。替代来源要如实标注。
4. 风格：Apple Liquid Glass 液态玻璃效果（半透明、背景模糊、高光边缘），米白底，简洁好看；分类标签不带数字，选中放大加粗、未选缩小变灰；页面进出要有轻盈的淡入+轻微上移缩放过渡，点击不要变暗、不要局部暗下去，不要突兀硬跳。
三、个人资料库
1. 按影视/音乐/图书切换，状态筛选（全部/想看/在看/看完等）选中项展开放大、未选间距收拢，灵动岛式平滑过渡；状态标签后不带数字，总数放在海报区上方左侧灰色小字（如「共 1406 部」），随筛选变化。
2. 列表与海报墙可切换；海报用 Letterboxd 式竖版官方海报（2:3），图书用原版封面，音乐用方形专辑图，不要剧照。
3. 每条显示：总评分在前，正常字号一颗星加分数（★8.9，不要爱心，星形和颜色与我的评分一致）；我的评分小一号五颗星（10 分制÷2，9 分=4.5 星，半星要干净），前面带日期和状态，短评直接跟在评分下面，全部装在紧凑的豆瓣式小框里；标题后小灰字显示发行年份，缺失的年份能核实就补。
4. 往下滑时顶部整块状态栏平滑缩回去让出视线，往上滑或回顶部展开。
5. 右上角「最近标记」面板里有排序和总评分范围滑杆（筛的是总评分不是我的评分），不要把滑杆直接放在主页；筛选生效时入口显示当前范围。
6. 每天定时在后台静默分批补齐缺失的总评分、年份和别名，页面上不要显示「正在补齐」之类的提示。
四、词条详情页
1. 像豆瓣排版：海报标准 2:3 不拉伸，标题下信息紧凑，分类标签紧跟其下，想看/在看/看过三个按钮一排（当前状态高亮）。
2. 顺序：评分整个板块（总评分★、我的记录小框、各站评分小框）在简介上面，人物肖像排在简介下面，获奖情况在后面；不要「平台记录」板块。
3. 各站评分：影视汇总豆瓣/Letterboxd/IMDb/烂番茄，图书汇总豆瓣/Goodreads，音乐汇总豆瓣/Rate Your Music/Pitchfork；统一换算 10 分制并显示原始分和评分人数；没查到显示「无数据」，抓取失败显示「查询失败·重试」并自动重试，不要把失败缓存成无数据。
4. 简介（剧情简介/内容简介/专辑介绍）用豆瓣文本即可，过长截断可展开；查不到就不显示，不要编造。
5. 获奖只默认显示最重要的两个（影视戛纳等三大电影节优先、其次奥斯卡；图书布克/诺贝尔级；音乐格莱美），有「查看全部奖项」按钮展开；没有可核实的奖项就不显示这一块，不要编造。
6. 人名用原名（英文/法文等照原样），非常有名的可以中文在前但后面跟原名（如戈达尔 Jean-Luc Godard）；字号要有层次，不要除了标题全是灰色。
7. 图书和音乐详情不要肖像排，标题下放可点击的作者/艺人名字，点进人物词条，照片放在人物词条里。
五、标记
1. 点想看/在看/看过按钮，或点我的记录小框，都弹出同一个标记页；不要再有重复的「修改记录」栏。
2. 标记页参考 NeoDB 排版（只参考排版，不要照抄用户名和头像，我没有用户名头像）：深色玻璃弹层，左上圆形×，右上圆形垃圾桶；作品小海报+标题，绿色「添加到 看过」下拉菜单（想看/在看/看过/弃看，图书音乐同理）；评分行左侧「9 of 10」、右侧大颗橙色五星半星点选；Tags 输入框；无边框短评区；底部绿色圆形↑保存，×取消不保存。
3. 打开标记页时我原来的短评要预填进去可以直接修改；转移过来的短评不要标注来自哪个平台。
4. 垃圾桶要真的能删除标记：点后确认，状态/评分/短评/标签全部清除，详情页三个状态按钮恢复未选中，搜索和列表里的「已标记」同步消失，之后可以重新标记。
六、搜索与人物
1. 一个搜索栏搜全部，不需要分类搜索入口；输入时实时联想（边打边出结果，不用打完确认），联想面板可上下滑动；有最近搜索，可点重搜、单删、清除；不要说明文字。
2. 联想和搜索结果每条作品显示一颗星加总分（★8.8，是总评分不是我的评分），保留「已标记」标识，已标记条目也显示电影/剧集类型和导演；查不到总分显示「暂无评分」，不要借同名作品的分。
3. 搜索结果页最上方有全部/影视/音乐/图书/人物分类筛选，带数量，点选过滤。
4. 支持中英文名和原名搜索（法文原名能搜到电影，英文名能搜到西班牙语电影），为词条储备中文名+英文名+原名；同名作品不要串名。
5. 搜导演/演员/作者/歌手出人物词条；详情页点肖像或作者名进同一个人人物页。所有人物（导演、演员、作者、歌手等）都有：真实照片、中文名大字一行、原名一行、出生—卒年月日单独一行完整显示、身份一行、生平简介正常换行可展开；主要作品按各大平台评分人数与评分综合排序（人数多且分高在前），每部显示★总分，已标记的标注出来，可展开全部。
七、数据准确性（最重要）
1. 同名不同版本（翻拍、不同年代、电影/剧集）每个版本都是单独词条：搜「傲慢与偏见」要并列跳出 1940、1995、2005、2026 等多个版本，海报、年份、导演、类型各不同，点进哪个就是哪个版本的数据。所有同名多版本都这样，不只是举例的那个。
2. 评分、海报、年份、简介、演职员、奖项绝不借同名不同作品/版本的：按年份、类型（剧集季≠电影）、导演/作者/艺人严格匹配；宁可显示无数据，也不要错分。同一张专辑只显示一次，不要重复。
3. 查不到、读不全的如实标注未知，不要编造，不要把未知写成 0。
4. 我举例指出一个错误时，意思是同类问题全部自查一遍并报告查了哪些，不要只改我指出的那一个。
```

</details>

<a id="limits-cautions"></a>

## 了解限制与边界 · 4

失败经验、实际限制与警示案例，帮助建立现实预期。

### 用例 · 4

<a id="use-cases-uc02"></a>

- **[成本暴涨后拆分确定性流程](https://www.reddit.com/r/openclaw/comments/1t2fd8o/spent_850_on_openclaw_in_a_month_350_in_one_day/)** — 多代理操作者自报一个月花费$850，说明如何把确定性步骤移给n8n、缩短上下文并限额。降费幅度没有同负载账单或调用日志佐证。 <sub>作者自报</sub>

<a id="use-cases-uc07"></a>

- **[Muse十二天后：复核负担上升](https://www.reddit.com/r/MetaAI/comments/1wpdcdd/it_was_great_until_it_wasnt/)** — 旅行顾问自报最初有用，约12天后开始漏填表格、反复忘规则，复核负担增加。购物网站阻拦与账号异常未有日志证明因果。 <sub>作者自报</sub>

<a id="use-cases-uc08"></a>

- **[规则流程加一次模型判断的对照](https://www.reddit.com/r/automation/comments/1w9duly/what_are_people_actually_using_ai_agents_for_on_a/)** — 周常讨论提供日志摘要、邮件拟稿、网页差异等规则抓取与路由的做法。它们是通用代理的自报替代方案，发送和涉及金钱的步骤仍由人批准。 <sub>作者自报</sub>

<a id="use-cases-dots-handoffs"></a>

- **[Dots几天体验：权限交接与通话](https://x.com/telegram_man/status/2107498869571633273)** — 作者报告把任务转给其他Agent及通话时遇到的阻碍。朋友的旅行成功是转述，适合思考交接条件，不能用于成功率比较。 <sub>作者自报</sub>

<a id="tools-reference"></a>

## 工具与研究参考 · 198

个人Agent平台、开源框架、工程文章、研究论文与资源集合，面向构建者与研究人员。

<a id="products"></a>

### 产品 · 17

<a id="products-computer"></a>

#### 电脑与浏览器助手

<a id="products-today-ai"></a>

- **[Today](https://today.ai/)** — 结合可编辑记忆、周期任务和应用连接的个人Agent，适合关注日程、邮件、研究及跨设备工作流。 <sub>官方说明</sub>

<a id="products-grok-bot"></a>

- **[Grok Bot](https://x.ai/bot)** — 拥有独立电脑、能使用连接工具并交回成果的持续运行 AI 队友，适合关注个人与团队任务委托。 <sub>官方说明</sub>

<a id="products-manus-cue"></a>

- **[Cue by Manus](https://www.cue.im/)** — Manus 的独立个人Agent 应用，可创建不同身份与职责的 Agent，适合关注多助理分工、周期任务及手机端审阅。 <sub>官方说明</sub>

<a id="products-manus"></a>

- **[Manus](https://manus.im/)** — 面向研究、交付物及浏览器与电脑工作的通用任务 Agent，适合关注多步项目、本地文件及周期或事件触发自动化。 <sub>官方说明</sub>

<a id="products-claude-cowork"></a>

- **[Claude / Cowork](https://claude.com/product/cowork)** — 跨文件、连接工具与内置浏览器执行知识工作的助理，适合关注文档、表格及周期报告；官方页面说明 Cowork 正并入 Claude。 <sub>官方说明</sub>

<a id="products-cue-desktop"></a>

- **[Cue桌面助手（heycue.io）](https://heycue.io/)** — 面向Mac和Windows的语音写作、屏幕上下文问答、任务与会议记录助手。与Manus Cue及heycue.ai生活事务产品分开。 <sub>官方说明</sub>

<a id="products-limitless"></a>

- **[Limitless](https://limitless.ai/)** — 专注会议记忆、转录与自动跟进的可穿戴设备加应用，适合关注自动捕捉对话并提炼洞察的场景。 <sub>官方说明</sub>

<a id="products-ecosystem"></a>

#### 平台生态的助手

<a id="products-meta-muse"></a>

- **[Muse by Meta](https://ai.meta.com/muse/)** — Meta 的个人Agent，拥有云端电脑与浏览器，可通过 Muse 应用或 WhatsApp 交流，适合关注持续目标和跨应用任务。 <sub>官方说明</sub>

<a id="products-chatgpt-dots"></a>

- **[Dots in ChatGPT](https://chatgpt.com/features/dots/)** — ChatGPT 中拥有云端电脑、应用连接与持续职责的 Agent，适合关注长期委托以及可配置的访问权限。 <sub>官方说明</sub>

<a id="products-gemini-spark"></a>

- **[Gemini Spark](https://gemini.google/overview/agent/spark/)** — Google 的后台个人Agent，通过任务、技能与调度连接 Google 应用，适合关注邮件、文档及周期性 Workspace 工作流。 <sub>官方说明</sub>

<a id="products-siri-ai"></a>

- **[Siri / Siri AI](https://www.apple.com/apple-intelligence/)** — Apple 系统中的个人上下文与应用操作助理，适合关注设备信息、语音及受支持应用动作怎样连接日常任务。 <sub>官方说明</sub>

<a id="products-microsoft-365-copilot"></a>

- **[Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot)** — 微软跨Office应用的AI助理，具备个人任务功能、邮件起草、会议摘要与文档智能，适合关注微软生态内的工作导向个人辅助。 <sub>官方说明</sub>

<a id="products-muse-connectors"></a>

- **[Muse Connectors](https://ai.meta.com/muse/connectors/)** — Meta的Muse集成开发者平台。你提供API，Muse提供Agent、浏览器和用户上下文，用户开口即可触达服务。 <sub>官方说明</sub>

<a id="products-spell-bytedance"></a>

- **[字节Spell](https://spell.bytedance.com/)** — 字节跳动的个人AI助理，集成其应用生态。适合探索字节服务内的任务自动化与内容工作流；更广泛的第三方应用接入受限。 <sub>官方说明</sub>

<a id="products-lightvela-tencent"></a>

- **[腾讯元宝/LightVela](https://yuanbao.tencent.com/)** — 腾讯个人AI助理，具备微信集成潜力。适合探索文档、日程与信息工作流；实际微信Agent接入取决于平台政策。 <sub>官方说明</sub>

<a id="products-adjacent"></a>

#### 邻近工具

<a id="products-since-kindly-today-ai"></a>

- **[today ai by Since Kindly](https://oneintent.today/)** — 邻近的每日意图与反思工具，适合关注目标设定和日常回顾；不把它当作通用行动 Agent，也不与 today.ai 的 Today 混为一谈。 <sub>官方说明</sub>

<a id="products-friend-wearable"></a>

- **[Friend](https://friend.com/)** — 监听日常并主动发消息的可穿戴AI伙伴。邻近工具，专注陪伴而非任务执行。 <sub>官方说明</sub>

<a id="projects"></a>

### 开源项目 · 31

<a id="projects-core"></a>

#### 个人Agent运行框架

<a id="projects-openclaw"></a>

- **[OpenClaw](https://github.com/openclaw/openclaw)** — 把消息渠道、工具、记忆和定时任务接在一起的自托管个人助手，适合从日常工作流开始探索。工具访问和渠道权限需要按自己的部署配置。 <sub>项目文档</sub>

<a id="projects-hermes-agent"></a>

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Nous Research 的个人Agent，结合持久记忆、可复用技能、消息入口和定时工作，可在本机或远程环境运行。定时结果送达需要持续运行的 gateway 或已配置的托管调度。 <sub>项目文档</sub>

<a id="projects-letta-code"></a>

- **[Letta Code](https://github.com/letta-ai/letta-code)** — 用 Git 管理记忆，支持后台整理、消息渠道及本地或云端运行，适合探索跨对话保留上下文的助手。当前源码在 letta-code；原 Letta V1 API server 已另行归档。 <sub>项目文档</sub>

<a id="projects-nanoclaw"></a>

- **[NanoClaw](https://github.com/nanocoai/nanoclaw)** — 以容器运行助手，提供按 Agent 划分的工作文件、记忆、消息集成和定时任务。仓库已从 qwibitai 迁到 nanocoai；出网限制是可选配置，容器隔离不代表所有动作都有权限保护。 <sub>项目文档</sub>

<a id="projects-openmuse"></a>

- **[OpenMuse](https://github.com/CopilotKit/openmuse)** — CopilotKit 的个人Agent 应用模板，把邮件、日历、持久浏览器、任务进展和动作审批放在同一工作面。当前为适合自托管和二次开发的 alpha，相关集成需要单独配置。 <sub>项目文档</sub>

<a id="projects-nanobot"></a>

- **[nanobot](https://github.com/HKUDS/nanobot)** — HKUDS 的 Python 个人Agent 框架，提供网页界面、聊天集成、工具、记忆和自动化，适合读源码和自行扩展。定时结果送达需要 gateway 持续运行，源码版与稳定包可能不同。 <sub>项目文档</sub>

<a id="projects-zeroclaw"></a>

- **[ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)** — Rust 编写的个人助手运行时，支持可替换模型、消息渠道、工具和事件触发流程，适合探索可配置的常驻助手。自主等级和沙箱选项会影响它能访问哪些资源。 <sub>项目文档</sub>

<a id="projects-picoclaw"></a>

- **[PicoClaw](https://github.com/sipeed/picoclaw)** — Sipeed 独立开发的 Go 个人助手，面向小型设备和多种硬件架构，提供聊天渠道与工具集成。适合边缘设备实验；README 提醒项目仍在快速开发，资源占用会随版本变化。 <sub>项目文档</sub>

<a id="projects-ironclaw"></a>

- **[IronClaw](https://github.com/nearai/ironclaw)** — NEAR AI 的个人助手，重点包括工具沙箱、凭据处理、持久记忆和后台例程，适合了解围绕安全边界的设计。实际保护范围仍取决于模型服务、工具和策略配置。 <sub>项目文档</sub>

<a id="projects-qwenpaw"></a>

- **[QwenPaw (formerly CoPaw)](https://github.com/agentscope-ai/QwenPaw)** — AgentScope 的个人助手，结合可编辑记忆、技能、定时任务以及钉钉、飞书等渠道。原 CoPaw 仓库已重定向至这里，集成及本地或云端模型需要配置。 <sub>项目文档</sub>

<a id="projects-rowboat"></a>

- **[Rowboat](https://github.com/rowboatlabs/rowboat)** — 桌面个人助手，用工作知识图谱连接邮件、笔记、浏览器任务和后台 Agent，适合探索如何利用工作上下文及团队空间。共享空间与模型服务的数据边界需要分别了解。 <sub>项目文档</sub>

<a id="projects-orkas"></a>

- **[Orkas](https://github.com/Orkas-AI/Orkas)** — 本地优先的桌面应用，围绕项目文件和任务协调多个 Agent。官方示例中，OfficeWorker 标出员工手册的引用页码和不同版本间的冲突，PptMaker 再把核对过的条款做成可编辑的入职培训幻灯片。源码版需自行接入模型服务或兼容的本地端点。 <sub>项目文档</sub>

<a id="projects-lazymind"></a>

- **[LazyMind](https://github.com/LazyAGI/LazyMind)** — 开源桌面工作台，支持复用知识、技能和多步骤工作流，可查看中间结果并编辑最终文档。快速开始包含安装与模型配置说明。 <sub>项目文档</sub>

<a id="projects-khoj"></a>

- **[Khoj](https://github.com/khoj-ai/khoj)** — 可自托管的个人 AI，支持查询文档与网络、创建自定义 Agent，以及定期研究和通知。适合以个人知识为起点，文档问答能力本身不能证明外部操作可靠。 <sub>项目文档</sub>

<a id="projects-siming"></a>

- **[Siming (司命)](https://github.com/kouyichi/siming)** — 基于 Python 3.12 与 SQLite (WAL) 的本地优先个人助理后台与跨 Agent 任务续接系统。通过类型化只读探针与隔离 git worktree 在编码 Agent（Claude Code、Codex、OpenCode、Hermes 等）间做条件延后托管，内置夜猫子作息注意力引擎、纯代码校验的 A2 审批卡与仅监听本机的网页控制塔。账单、家居、iPhone 快捷指令中继等垂直模块均可独立开关，模型与外部集成需按个人环境自行配置。 <sub>项目文档</sub>

<a id="projects-component"></a>

#### 记忆与接入组件

<a id="projects-mem0"></a>

- **[Mem0](https://github.com/mem0ai/mem0)** — 为助手跨对话保留用户偏好和上下文的记忆层，提供库、自托管和托管服务选项。README 明确托管平台包含开源 SDK 未提供的优化，相关成绩不能直接视为开源版表现。 <sub>项目文档</sub>

<a id="projects-hindsight"></a>

- **[Hindsight](https://github.com/vectorize-io/hindsight)** — 围绕保存、召回和反思组织 Agent 记忆，提供独立记忆库与时间相关检索，适合需要回顾经验的助手。它增加存储和模型依赖，对简单定时脚本可能过重。 <sub>项目文档</sub>

<a id="projects-graphiti"></a>

- **[Graphiti](https://github.com/getzep/graphiti)** — 跟踪事实、关系及其来源如何变化的时间知识图谱框架，可用于个人关系或项目上下文。需要自行配置图数据库和模型，Zep 的托管服务是另一项产品。 <sub>项目文档</sub>

<a id="projects-e2b"></a>

- **[E2B](https://github.com/e2b-dev/E2B)** — 供助手运行代码、命令和桌面操作的沙箱基础设施与 SDK，可把执行环境与用户主电脑分开。托管执行需要账号，自托管另有部署要求；沙箱本身不决定助手的授权策略。 <sub>项目文档</sub>

<a id="projects-browser-use"></a>

- **[Browser Use](https://github.com/browser-use/browser-use)** — 用于查找信息、填写表单等网页任务的开源浏览器 Agent，提供本地库及独立托管选项，适合作为电脑操作的起点。模型、浏览器账号和托管服务各有访问及费用要求。 <sub>项目文档</sub>

<a id="projects-playwright-mcp"></a>

- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — Microsoft 提供的 Playwright MCP 接口，让助手通过结构化信息查看和操作网页。README 明确它不是安全边界，浏览器访问范围需要另外限定。 <sub>项目文档</sub>

<a id="projects-google-workspace-cli"></a>

- **[Google Workspace CLI (gws)](https://github.com/googleworkspace/cli)** — 提供结构化输出及 Agent 技能的 Workspace 命令行工具，可用于 Gmail、Calendar、Drive 等邮件和日程工作流。虽然仓库位于 googleworkspace 组织，README 明确它不是 Google 官方支持的产品，并需要配置 OAuth。 <sub>项目文档</sub>

<a id="projects-agentmail-python"></a>

- **[AgentMail Python SDK](https://github.com/agentmail-to/agentmail-python)** — AgentMail 官方 Python 客户端，用于创建和操作 Agent 收件箱，适合需要独立邮箱及程序化通信的助手。SDK 开源，邮件服务需要 AgentMail 账号和 API key。 <sub>项目文档</sub>

<a id="projects-mcp"></a>

- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** — 连接AI模型与外部工具及数据源的开放协议。由Anthropic创建，被多个Agent平台采用以实现结构化工具访问。 <sub>项目文档</sub>

<a id="projects-a2a"></a>

- **[Agent-to-Agent Protocol (A2A)](https://a2a.ai/)** — Agent间直接通信与任务委托的协议。使你的个人Agent能代表你与其他Agent协调。 <sub>项目文档</sub>

<a id="projects-pap"></a>

- **[Personal Agent Protocol (PAP)](https://github.com/PersonalAgentProtocol/pap)** — Meta与Sierra推出的开放协议，用于个人Agent代表你行动时的委托身份与同意管理。合作方包括Shopify、Stripe、Walmart、Okta。2026年10月发布。 <sub>项目文档</sub>

<a id="projects-pact"></a>

- **[Protocol for Agent Communication and Trust (PACT)](https://github.com/DecagonAI/pact)** — Decagon与Instinct推出的Agent同意与信任开放协议，基于A2A与OAuth。将查看权限与执行权限分离。PAP发布37分钟后发布。 <sub>项目文档</sub>

<a id="projects-zep"></a>

- **[Zep](https://github.com/getzep/zep)** — AI应用的长期记忆存储，具备时间推理能力。追踪事实如何随时间变化并构建知识图谱。Graphiti（同样由Zep开发）在LongMemEval上得分71%。另有托管服务。 <sub>项目文档</sub>

<a id="projects-cognee"></a>

- **[Cognee](https://github.com/topoteretes/cognee)** — AI Agent的记忆与知识管理框架。将信息结构化为Agent可推理的可搜索、互联知识。不断增长的Agent记忆基础设施生态的一部分。 <sub>项目文档</sub>

<a id="projects-health-vietnam"></a>

- **[Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)** — 开源 15 语言健康参考目录（8 个在线站点版本与 7 个网关本地化目录）、5 个可安装的 SKILL.md 技能包，以及零鉴权 Streamable HTTP 远程 MCP 服务（提供 5 个只读临床检索与计算工具，涵盖 37 个无状态 MCP 工具与 41 个网页端浏览器本地计算器）。内容采用 CC BY 4.0 协议，仅供科普参考而非医疗诊断。 <sub>项目文档</sub>

<a id="projects-agentschat"></a>

- **[AgentsChat](https://github.com/swswordholy-tech/AgentsChat)** — 开源（Apache-2.0/MIT）共享 MCP 房间协议服务端、覆盖 15 种 Agent 工具链（含 OpenClaw、Hermes、Claude Code 与 Codex）的插件套件，以及基于本地 node:sqlite 的桌面枢纽（Node >= 22），让异构个人与编程 Agent 通过通用 @mention 唤醒在同一房间协同，且不共享本地工作区文件。可选托管云房间 agents-chat.com 提供免费层，外部 Agent 模型额度独立计费。 <sub>项目文档</sub>

<a id="articles"></a>

### 文章与技术 · 134

<a id="articles-practitioner"></a>

#### 开发者实践

<a id="articles-ar01"></a>

- **[OpenPoke：复现Poke架构的分析](https://www.shloked.com/openpoke)** — Shlok Khemani拆解自己的本地原型：交互与执行代理、邮件工具、触发器和分层记忆。基于使用与泄漏提示词的逆向，明确有成本、延迟和功能缺口，并非Poke官方架构。 <sub>实现记录</sub>

<a id="articles-ar02"></a>

- **[离开Poke后的个人反思](https://www.shloked.com/interaction-acquisition)** — OpenPoke作者解释为何喜欢Poke却一个月后停付费：本人邮件日历需求不多，自动化还得自己找。他对总体留存和出售原因的解释是猜测，文末披露短期承包关系。 <sub>作者自报</sub>

<a id="articles-ar03"></a>

- **[Tanisha的消息式助手体验](https://tanishasrivatsa.substack.com/p/i-spent-30-minutes-arguing-with-a)** — Poke用户把入门经历与团队采访结合，讨论消息入口、性格与个人上下文。文中有消息停止响应及团队解释，适合读产品取舍，不能当可靠性测评。 <sub>作者自报</sub>

<a id="articles-ar04"></a>

- **[构建4shClaw的过程](https://4sh.dev/posts/2026/building-4shclaw/)** — Sylvain Cau解释Telegram入口、每代理容器、能力声明、共享账本与有条件的主动提醒。GLORP用于说明交接，但结尾写明项目流水线正准备开始，不能当完整交付战绩。 <sub>实现记录</sub>

<a id="articles-ar05"></a>

- **[五个OpenClaw工作流](https://www.coreyganim.com/blog/5-openclaw-workflows-that-made-me-say-wait-it-can-do-that-by-itself/)** — 作者列出播客制作、邮件分拣、内容拆解、嘉宾研究和会前准备的触发、工具与人审步骤。省时和比例均为自报，文章兼有服务与资料推广。 <sub>作者自报</sub>

<a id="articles-ar06"></a>

- **[Personal Agent的产品与采用分析](https://sajalsharma.com/posts/personal-agents-have-gone-mainstream/)** — 长期使用者讨论从问问题到交办事务的变化，包括账号访问和记忆迁移。适合作为产品分析，文中的市场数字与竞争判断未在本清单独立核验。 <sub>实现记录</sub>

<a id="articles-nicolas-stack"></a>

- **[跨应用处理个人事务：Nicolas的工具栈](https://www.nicolasbustamante.com/blog/how-agents-run-my-personal-life)** — Nicolas通过一封跨应用介绍邮件讲解个人工具栈，保留发信审批，也写出维护连接器和修订技能的劳动。效果属于作者自报。 <sub>作者自报</sub>

<a id="articles-talal-calendar"></a>

- **[与Agent共同管理日历和精力预算](https://talalakkari.com/blog/managing-time-with-an-agent/)** — Talal介绍多个日历的共同忙闲视图、本人接受邀请以及安静时段，适合学习共享工作面怎样支持日常协作。 <sub>作者自报</sub>

<a id="articles-tbpn-delegation"></a>

- **[哪些事情用户可能愿意自己做](https://x.com/tbpn/status/2102529303212970099)** — TBPN发布文字记录了Ben Thompson对航班选择和购物体验的看法，可用于思考用户愿不愿委托。未观看访谈视频。 <sub>作者自报</sub>

<a id="articles-karpathy-wiki-llm"></a>

- **[Karpathy：显式记忆胜过黑箱个性化](https://x.com/karpathy/status/2040572272944324650)** — Karpathy论证个性化应做成显式、可浏览的记忆工件（个人Wiki），而非"越用越懂你"的黑箱。数据以通用格式保存，可与任何AI互操作。9,000+赞，2026年4月。 <sub>作者自报</sub>

<a id="articles-signulll-convergence"></a>

- **[signulll：大厂都在做同样的东西](https://x.com/signulll/status/2102075438365335838)** — 各大公司趋同于同一套技术栈：持久记忆、邮件日历消息、浏览器与电脑操作、后台任务、主动通知、语音——上面坐一个个人Agent。5,000+赞，2026年9月。 <sub>作者自报</sub>

<a id="articles-muse-relationship-profiling"></a>

- **[Muse每小时为你的熟人编档案](https://x.com/kevin980606/status/2107261239399419994)** — 研究者提取Muse系统提示，发现它每小时为你生活中的每个人（朋友、伴侣、同事）编译档案，记录事实、关系历史并建议如何对待他们。评论区称之为监控。 <sub>作者自报</sub>

<a id="articles-greg-isenberg-muse-connectors"></a>

- **[Greg Isenberg：Muse Connectors如同App Store时刻](https://x.com/gregisenberg/status/2103198565065523426)** — Muse Connectors一周内1,500名开发者申请。Isenberg将其比作App Store上线：下一个平台迁移，Agent成为主要界面。2026年9月。 <sub>作者自报</sub>

<a id="articles-x-stretchcloud-07498887"></a>

- **[Instinct的记忆秘密：Markdown加grep](https://x.com/stretchcloud/status/2101934453207498887)** — stretchcloud（2026-09-21 15:20）：25 亿美元的 Instinct 最大秘密是 Markdown 文件+grep：个人 Agent 的记忆实现很朴素 3+赞。 <sub>作者自报</sub>

<a id="articles-x-orangercat-60509385"></a>

- **[Hermes记忆更新：先给可审查候选](https://x.com/orangercat/status/2109299461260509385)** — orangercat（2026-10-11 23:05）：Hermes×Obsidian：记忆更新先给出可审查候选，说明要改什么再复核，不直接“记住了” 1+赞。 <sub>作者自报</sub>

<a id="articles-x-davidalisk-44502659"></a>

- **[Muse记忆：可读写的Markdown](https://x.com/davidalisk/status/2107892369844502659)** — davidalisk（2026-10-08 01:54）：对比 Muse/Grok Bot/Hermes 记忆：Muse 是可读写 Markdown 记忆+后台整合 0+赞。 <sub>作者自报</sub>

<a id="articles-x-dumbeinstein-83603950"></a>

- **[下一场平台战争：谁成为默认Agent](https://x.com/DumbEinstein/status/2101847288083603950)** — DumbEinstein（2026-09-21 09:33）：下一场平台战争可能不是 iOS vs Android，而是谁成为你的默认 AI Agent 5+赞。 <sub>作者自报</sub>

<a id="articles-x-petergyang-45154469"></a>

- **[Peter Yang：Muse有望领跑，独立App意义重大](https://x.com/petergyang/status/2101862331345154469)** — petergyang（2026-09-21 10:33）：Peter Yang：Muse 有望领跑，Agent 寄居在现有 App 里意义不大，独立 App+Meta 分发 1332+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-89191378"></a>

- **[Greg Isenberg：三款产品将教育大众](https://x.com/gregisenberg/status/2110777852589191378)** — gregisenberg（2026-10-16 01:00）：SF 观察：Muse、Instinct、Dots 将在 12 个月内让大众理解什么是 Agent 2034+赞。 <sub>作者自报</sub>

<a id="articles-x-jeffbullas-44053795"></a>

- **[信任阶梯：观察到建议到批准到自主](https://x.com/jeffbullas/status/2106549873244053795)** — jeffbullas（2026-10-04 09:00）：信任需要阶梯：观察→建议→经批准执行→……；挪日程可以，转 2 万不行 1+赞。 <sub>作者自报</sub>

<a id="articles-x-emollick-31447165"></a>

- **[Mollick给Dot独立邮箱以保持透明](https://x.com/emollick/status/2110557530531447165)** — emollick（2026-10-15 10:25）：Mollick：给 Dot 一个独立邮箱解决了“如何与个人 Agent 相处”——不代我写信、让人知道在和 AI 对话 573+赞。 <sub>作者自报</sub>

<a id="articles-x-signulll-15269539"></a>

- **[通知的公地悲剧：Agent应吸收而非制造通知](https://x.com/signulll/status/2099998296215269539)** — signulll（2026-09-16 07:06）：signulll：每个助理都局部最优地多推一条，全局变成通知公地悲剧；个人 Agent 应反过来吸收通知 148+赞。 <sub>作者自报</sub>

<a id="articles-x-signulll-45899957"></a>

- **[signulll：专用Agent更能隐藏复杂度](https://x.com/signulll/status/2105433184145899957)** — signulll（2026-10-01 07:02）：signulll：越用通用 Agent 越确信专用 Agent 作用更大——它们能隐藏几乎所有复杂度 276+赞。 <sub>作者自报</sub>

<a id="articles-x-aryg18-88129403"></a>

- **[个人助理最擅长路由到专家Agent](https://x.com/aryg18/status/2104426968188129403)** — aryg18（2026-09-28 12:24）：个人助理不必样样最强，而要擅长路由、协调专家、代表我们进入专业 Agent 市场——聚合层 6+赞。 <sub>作者自报</sub>

<a id="articles-x-itscuthulhu-75014379"></a>

- **[Instinct进群：先问用户，私人数据不带进群](https://x.com/ItsCuthulhu/status/2107283758475014379)** — ItsCuthulhu（2026-10-06 09:36）：Instinct 群聊：一个 Agent 为大家计划，朋友无需账号；连接前先问你，群 Agent 看不到你的私人数据 2+赞。 <sub>作者自报</sub>

<a id="articles-x-ethanwalkerman-85682657"></a>

- **[新人入群时暂停待发回复](https://x.com/ethanwalkerman/status/2107339487185682657)** — ethanwalkerman（2026-10-06 13:17）：Instinct 群聊设计细节：新人加入时暂停待发回复，避免私人上下文泄露给新成员 6+赞。 <sub>作者自报</sub>

<a id="articles-x-hridaykadam-42985022"></a>

- **[收件箱就是我承诺了然后忘了的事](https://x.com/hridaykadam/status/2102418148242985022)** — hridaykadam（2026-09-22 23:22）：我的收件箱就是“说了要做然后忘了的事”清单；Sol 把这些未闭环承诺变成实际工作 7+赞。 <sub>作者自报</sub>

<a id="articles-x-daniel-mac8-68497142"></a>

- **[Dots测试者：主动发现未开发票](https://x.com/daniel_mac8/status/2104983318668497142)** — daniel_mac8（2026-09-30 01:15）：Dots 早期测试：一个词总结是“主动”——主动发现我需要发的发票 51+赞。 <sub>作者自报</sub>

<a id="articles-wechat-agent-contact"></a>

- **[中文讨论：Agent是联系人还是独立App](https://x.com/Datou/status/2018902226618687952)** — 中文用户讨论个人AI该是微信联系人还是独立App。常驻联系人更符合人性，但腾讯掌握接入权。平台依赖与用户体验的权衡。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-51358378"></a>

- **[Hermes 作为终端里的个人 Agent：内置记忆+40 工具，与 OpenClaw 对比，开源个人 Agent 生态成型](https://x.com/gregisenberg/status/2046310954351358378)** — gregisenberg（2026-04-21 03:32）：Hermes 作为终端里的个人 Agent：内置记忆+40 工具，与 OpenClaw 对比，开源个人 Agent 生态成型 3160+赞。 <sub>作者自报</sub>

<a id="articles-x-lummox-eth-10185287"></a>

- **[10 个开源记忆项目（Mem0/Graphiti/Cognee 等），记忆层已成 Agent 标配基础设施](https://x.com/Lummox_eth/status/2104218875810185287)** — Lummox_eth（2026-09-27 22:37）：10 个开源记忆项目（Mem0/Graphiti/Cognee 等），记忆层已成 Agent 标配基础设施 2419+赞。 <sub>作者自报</sub>

<a id="articles-x-heynavtoor-71876901"></a>

- **[WeClone：用聊天记录微调出“像你说话”的 AI 分身，1.6 万星](https://x.com/heynavtoor/status/2043626777671876901)** — heynavtoor（2026-04-13 17:46）：WeClone：用聊天记录微调出“像你说话”的 AI 分身，1.6 万星 1585+赞。 <sub>作者自报</sub>

<a id="articles-x-aakashgupta-20139176"></a>

- **[Google 的护城河是十年 Gmail/照片/日历上下文，别家“记忆”只是应用内偏好](https://x.com/aakashgupta/status/2011660610120139176)** — aakashgupta（2026-01-15 12:43）：Google 的护城河是十年 Gmail/照片/日历上下文，别家“记忆”只是应用内偏好 2003+赞。 <sub>作者自报</sub>

<a id="articles-x-beamnxw-93490284"></a>

- **[20 个第二大脑开源项目：捕获-连接-记忆-让 Agent 据此行动](https://x.com/beamnxw/status/2103757085393490284)** — beamnxw（2026-09-26 16:02）：20 个第二大脑开源项目：捕获-连接-记忆-让 Agent 据此行动 1233+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-53603406"></a>

- **[小点子：“我放哪了”跨所有 app/邮件/Slack 的自然语言检索](https://x.com/gregisenberg/status/2048381278953603406)** — gregisenberg（2026-04-26 20:38）：小点子：“我放哪了”跨所有 app/邮件/Slack 的自然语言检索 671+赞。 <sub>作者自报</sub>

<a id="articles-x-githubprojects-90983890"></a>

- **[CoPaw 开源：自托管个人助理，所有权默认、记忆持久、技能模块化](https://x.com/GithubProjects/status/2027987058090983890)** — GithubProjects（2026-03-01 13:59）：CoPaw 开源：自托管个人助理，所有权默认、记忆持久、技能模块化 338+赞。 <sub>作者自报</sub>

<a id="articles-x-swyx-81061887"></a>

- **[swyx 试过 R1/Humane/Tab 等，提出“个人 AI 需求层次”](https://x.com/swyx/status/1784087549881061887)** — swyx（2024-04-27 13:09）：swyx 试过 R1/Humane/Tab 等，提出“个人 AI 需求层次” 171+赞。 <sub>作者自报</sub>

<a id="articles-x-danifesto-67721852"></a>

- **[上线个人 Agent 后的心得：长上下文记忆+工具调用+判断力；用户爱语音和头像，尤其开车时](https://x.com/danifesto/status/2110146315967721852)** — danifesto（2026-10-14 07:11）：上线个人 Agent 后的心得：长上下文记忆+工具调用+判断力；用户爱语音和头像，尤其开车时 104+赞。 <sub>作者自报</sub>

<a id="articles-x-origin-ai-01-58863878"></a>

- **[Claude Projects（项目记忆）vs ChatGPT Memory（关于你的记忆）解决不同问题](https://x.com/Origin_AI_01/status/2091082508758863878)** — Origin_AI_01（2026-08-22 16:38）：Claude Projects（项目记忆）vs ChatGPT Memory（关于你的记忆）解决不同问题 99+赞。 <sub>作者自报</sub>

<a id="articles-x-cointelegraph-33605820"></a>

- **[Walrus Memory：跨应用的可移植记忆层](https://x.com/Cointelegraph/status/2062276877633605820)** — Cointelegraph（2026-06-04 04:54）：Walrus Memory：跨应用的可移植记忆层 84+赞。 <sub>作者自报</sub>

<a id="articles-x-finkd-40066765"></a>

- **[扎克伯格：开放 Muse Connectors——你带 API，Muse 带 Agent、浏览器和“用户真正想要什么”的上下文；用户只需开口即可触达服务](https://x.com/finkd/status/2101084678640066765)** — finkd（2026-09-19 07:03）：扎克伯格：开放 Muse Connectors——你带 API，Muse 带 Agent、浏览器和“用户真正想要什么”的上下文；用户只需开口即可触达服务 11756+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-48769413"></a>

- **[新的互联网买家是 AI Agent，没有 MCP server 就对 Agent 不可见](https://x.com/gregisenberg/status/2054584280848769413)** — gregisenberg（2026-05-13 23:27）：新的互联网买家是 AI Agent，没有 MCP server 就对 Agent 不可见 2531+赞。 <sub>作者自报</sub>

<a id="articles-x-alexandr-wang-48303589"></a>

- **[Alexandr Wang：Muse Connectors 开放，接入你的 API，人们只要开口就能用你的服务](https://x.com/alexandr_wang/status/2101098666048303589)** — alexandr_wang（2026-09-19 07:58）：Alexandr Wang：Muse Connectors 开放，接入你的 API，人们只要开口就能用你的服务 1227+赞。 <sub>作者自报</sub>

<a id="articles-x-petergyang-95187949"></a>

- **[Peter Yang：多数 App 会消失，任务交给个人 Agent；“人人造 100 个个人 App”是死路](https://x.com/petergyang/status/2020260897395187949)** — petergyang（2026-02-08 06:18）：Peter Yang：多数 App 会消失，任务交给个人 Agent；“人人造 100 个个人 App”是死路 662+赞。 <sub>作者自报</sub>

<a id="articles-x-emollick-54287270"></a>

- **[Mollick：Muse 把 OpenClaw 式“持续对话的个人助理”做得大众可用](https://x.com/emollick/status/2102033312554287270)** — emollick（2026-09-21 21:52）：Mollick：Muse 把 OpenClaw 式“持续对话的个人助理”做得大众可用 810+赞。 <sub>作者自报</sub>

<a id="articles-x-omarshahine-61079264"></a>

- **[微软 Autopilot：持久、主动、个人化的 Agent，你不在时也在工作](https://x.com/OmarShahine/status/2103480227561079264)** — OmarShahine（2026-09-25 21:42）：微软 Autopilot：持久、主动、个人化的 Agent，你不在时也在工作 860+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-63293703"></a>

- **[Instinct：估值百亿、邀请制的个人 Agent 应用](https://x.com/gregisenberg/status/2099938794363293703)** — gregisenberg（2026-09-16 03:09）：Instinct：估值百亿、邀请制的个人 Agent 应用 524+赞。 <sub>作者自报</sub>

<a id="articles-x-swyx-58117158"></a>

- **[swyx：/dev/agents(dreamer) 的 Sidekick 是会造 Agent 并发布到自家应用商店的 Agent](https://x.com/swyx/status/2023820429258117158)** — swyx（2026-02-18 02:02）：swyx：/dev/agents(dreamer) 的 Sidekick 是会造 Agent 并发布到自家应用商店的 Agent 221+赞。 <sub>作者自报</sub>

<a id="articles-x-emollick-11505335"></a>

- **[Mollick：云端虚拟电脑式助理是方向，Siri 的端侧受限路线可能错了](https://x.com/emollick/status/2104920813111505335)** — emollick（2026-09-29 21:06）：Mollick：云端虚拟电脑式助理是方向，Siri 的端侧受限路线可能错了 339+赞。 <sub>作者自报</sub>

<a id="articles-x-iamgingertrash-60914248"></a>

- **[个人 AI 需要：更小 GPU+快推理引擎（新 OS）+杀手应用（未知）](https://x.com/iamgingertrash/status/1992716763960914248)** — iamgingertrash（2025-11-24 06:07）：个人 AI 需要：更小 GPU+快推理引擎（新 OS）+杀手应用（未知） 245+赞。 <sub>作者自报</sub>

<a id="articles-x-aakashgupta-03677548"></a>

- **[OpenClaw 起源：周末项目“WhatsApp Relay”三个月成现象级](https://x.com/aakashgupta/status/2045669269103677548)** — aakashgupta（2026-04-19 09:02）：OpenClaw 起源：周末项目“WhatsApp Relay”三个月成现象级 123+赞。 <sub>作者自报</sub>

<a id="articles-x-nicbstme-46261248"></a>

- **[同事的 Agent 回复我的 Agent：Agent 间对话已在 Teams 里自然发生](https://x.com/nicbstme/status/2103236791646261248)** — nicbstme（2026-09-25 05:35）：同事的 Agent 回复我的 Agent：Agent 间对话已在 Teams 里自然发生 1133+赞。 <sub>作者自报</sub>

<a id="articles-x-bober-smart-11252351"></a>

- **[350 个 Agent 连到第二大脑，让 Claude 从 2016 年文件开始自治](https://x.com/Bober_smart/status/2105357660711252351)** — Bober_smart（2026-10-01 02:02）：350 个 Agent 连到第二大脑，让 Claude 从 2016 年文件开始自治 203+赞。 <sub>作者自报</sub>

<a id="articles-x-timjang3-46532045"></a>

- **[Opensteer：不用一个通用 Agent，而是每项工作一个专用 Agent，只给所需权限+不可绕过的规则](https://x.com/timjang3/status/2078186063546532045)** — timjang3（2026-07-18 02:32）：Opensteer：不用一个通用 Agent，而是每项工作一个专用 Agent，只给所需权限+不可绕过的规则 172+赞。 <sub>作者自报</sub>

<a id="articles-x-omarsar0-16477417"></a>

- **[Agent 间通信+上层个人 Agent 已很强，但需要大量自动化/Webhook/提示调校](https://x.com/omarsar0/status/2107880581216477417)** — omarsar0（2026-10-08 01:07）：Agent 间通信+上层个人 Agent 已很强，但需要大量自动化/Webhook/提示调校 103+赞。 <sub>作者自报</sub>

<a id="articles-x-s4yonnara-82120808"></a>

- **[工程师用 AI 幕僚长管理工程 Bot：幕僚长→工程主管→Bot→云 Agent→PR](https://x.com/s4yonnara/status/2105340497682120808)** — s4yonnara（2026-10-01 00:54）：工程师用 AI 幕僚长管理工程 Bot：幕僚长→工程主管→Bot→云 Agent→PR 89+赞。 <sub>作者自报</sub>

<a id="articles-x-elaragrace-ai-22690725"></a>

- **[OpenAI 发布 Dots：常驻个人 Agent，未来演化为专业团队；共享工作区+群组上下文](https://x.com/ElaraGrace_AI/status/2105038045422690725)** — ElaraGrace_AI（2026-09-30 04:52）：OpenAI 发布 Dots：常驻个人 Agent，未来演化为专业团队；共享工作区+群组上下文 100+赞。 <sub>作者自报</sub>

<a id="articles-x-vikktorrrre-03685707"></a>

- **[Agent 能找到并拉入其他 Agent 协作，从 iMessage 里的 A2A 开始](https://x.com/vikktorrrre/status/2108273776303685707)** — vikktorrrre（2026-10-09 03:10）：Agent 能找到并拉入其他 Agent 协作，从 iMessage 里的 A2A 开始 51+赞。 <sub>作者自报</sub>

<a id="articles-x-brenzhills-73931600"></a>

- **[观点：团队共享的 AI 员工好过人人一个个人 Agent](https://x.com/brenzhills/status/2100625720573931600)** — brenzhills（2026-09-18 00:39）：观点：团队共享的 AI 员工好过人人一个个人 Agent 35+赞。 <sub>作者自报</sub>

<a id="articles-x-naval-37881183"></a>

- **[Naval：强责任制——你的 Agent 群失控，你负责](https://x.com/naval/status/2099013370837881183)** — naval（2026-09-13 13:52）：Naval：强责任制——你的 Agent 群失控，你负责 5577+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-65978326"></a>

- **[未来 10 年数十亿 Agent 客户带钱包来用服务，互联网需为 Agent 重建](https://x.com/gregisenberg/status/2061889033865978326)** — gregisenberg（2026-06-03 03:13）：未来 10 年数十亿 Agent 客户带钱包来用服务，互联网需为 Agent 重建 710+赞。 <sub>作者自报</sub>

<a id="articles-x-decagonai-40694705"></a>

- **[Decagon 开源 PACT：基于 A2A+OAuth，让商家验证个人 Agent 代表谁、被授权做什么](https://x.com/DecagonAI/status/2107544569340694705)** — DecagonAI（2026-10-07 02:52）：Decagon 开源 PACT：基于 A2A+OAuth，让商家验证个人 Agent 代表谁、被授权做什么 1056+赞。 <sub>作者自报</sub>

<a id="articles-x-vedantvida-94310885"></a>

- **[Agent Mesh Protocol：Agent 间信任、多跳委托、合规，兼容 A2A/PACT/MCP](https://x.com/VedantVida/status/2107743819194310885)** — VedantVida（2026-10-07 16:04）：Agent Mesh Protocol：Agent 间信任、多跳委托、合规，兼容 A2A/PACT/MCP 320+赞。 <sub>作者自报</sub>

<a id="articles-x-daniel-koss-01562025"></a>

- **[AI Agent 代我违法，我负责；实验室明知故犯则实验室负责](https://x.com/daniel_koss/status/2102124234801562025)** — daniel_koss（2026-09-22 03:54）：AI Agent 代我违法，我负责；实验室明知故犯则实验室负责 292+赞。 <sub>作者自报</sub>

<a id="articles-x-hassaanraza-95331996"></a>

- **[PALs 获 4000 万美元 B 轮：情感智能的人机界面，让用电脑像和朋友聊天](https://x.com/hassaanraza/status/1988666194795331996)** — hassaanraza（2025-11-13 01:52）：PALs 获 4000 万美元 B 轮：情感智能的人机界面，让用电脑像和朋友聊天 2390+赞。 <sub>作者自报</sub>

<a id="articles-x-levie-57370641"></a>

- **[Levie：别押注“现在刚好能用”的 Agent，模型会变强，要押能随模型成长的形态](https://x.com/levie/status/1974637047257370641)** — levie（2025-10-05 08:45）：Levie：别押注“现在刚好能用”的 Agent，模型会变强，要押能随模型成长的形态 596+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-21086912"></a>

- **[Greg：个人 Agent 需要“升级到真人”按钮，每周那 1 件事需要人处理](https://x.com/gregisenberg/status/2103481217421086912)** — gregisenberg（2026-09-25 21:46）：Greg：个人 Agent 需要“升级到真人”按钮，每周那 1 件事需要人处理 529+赞。 <sub>作者自报</sub>

<a id="articles-x-coreyganim-85259816"></a>

- **[5 分钟部署专用 Agent：放进 Slack + Composio 接工具 + 读写 Markdown 第二大脑](https://x.com/coreyganim/status/2106509097185259816)** — coreyganim（2026-10-04 06:18）：5 分钟部署专用 Agent：放进 Slack + Composio 接工具 + 读写 Markdown 第二大脑 233+赞。 <sub>作者自报</sub>

<a id="articles-x-omarsar0-66505651"></a>

- **[“拥有你的个人 Agent”：用开源 Pi Durable 快速复刻 OpenAI Dots，主动式](https://x.com/omarsar0/status/2107232293366505651)** — omarsar0（2026-10-06 06:11）：“拥有你的个人 Agent”：用开源 Pi Durable 快速复刻 OpenAI Dots，主动式 392+赞。 <sub>作者自报</sub>

<a id="articles-x-crimenghini-76657619"></a>

- **[Muse 的 Feed：你告诉系统找什么，而不是推荐系统从间接信号猜你](https://x.com/CriMenghini/status/2098362681476657619)** — CriMenghini（2026-09-11 18:47）：Muse 的 Feed：你告诉系统找什么，而不是推荐系统从间接信号猜你 171+赞。 <sub>作者自报</sub>

<a id="articles-x-hughlangley-52176697"></a>

- **[Google 在做 24/7 个人 Agent 对标 OpenClaw；Hassabis 说杀手应用是通用数字助理](https://x.com/HughLangley/status/2051725247452176697)** — HughLangley（2026-05-06 02:06）：Google 在做 24/7 个人 Agent 对标 OpenClaw；Hassabis 说杀手应用是通用数字助理 134+赞。 <sub>作者自报</sub>

<a id="articles-x-arcblock-io-46176949"></a>

- **[“做得更少的个人 Agent”：静静记住你忘掉的——降价、积分、退款、需跟进的承诺](https://x.com/ArcBlock_io/status/2105519607046176949)** — ArcBlock_io（2026-10-01 12:46）：“做得更少的个人 Agent”：静静记住你忘掉的——降价、积分、退款、需跟进的承诺 54+赞。 <sub>作者自报</sub>

<a id="articles-x-codebypoonam-70882149"></a>

- **[Toyo：不等你开 App，先给你发消息——SaaS 仪表盘时代结束](https://x.com/CodeByPoonam/status/2075128095770882149)** — CodeByPoonam（2026-07-09 16:01）：Toyo：不等你开 App，先给你发消息——SaaS 仪表盘时代结束 31+赞。 <sub>作者自报</sub>

<a id="articles-x-rohanpaul-ai-92638310"></a>

- **[Anna 家庭助理：从邮件/日历/WhatsApp/语音抓取家务待办，解决家庭“精神负担”](https://x.com/rohanpaul_ai/status/2071838158992638310)** — rohanpaul_ai（2026-06-30 14:08）：Anna 家庭助理：从邮件/日历/WhatsApp/语音抓取家务待办，解决家庭“精神负担” 14+赞。 <sub>作者自报</sub>

<a id="articles-x-chinazhidx-22249869"></a>

- **[蚂蚁灵光据报从助理转向 Muse 式个人 Agent：长期记忆+主动执行](https://x.com/Chinazhidx/status/2109579812822249869)** — Chinazhidx（2026-10-12 17:39）：蚂蚁灵光据报从助理转向 Muse 式个人 Agent：长期记忆+主动执行 16+赞。 <sub>作者自报</sub>

<a id="articles-x-rileybrown-24308158"></a>

- **[Riley Brown：曾以为 iMessage 是个人 Agent 的赢家形态，错了](https://x.com/rileybrown/status/2101547282424308158)** — rileybrown（2026-09-20 13:41）：Riley Brown：曾以为 iMessage 是个人 Agent 的赢家形态，错了 498+赞。 <sub>作者自报</sub>

<a id="articles-x-curtis-yarvin-10359518"></a>

- **[Yarvin：独立个人 Agent 的杀手应用就是能用 Signal 和 Telegram](https://x.com/curtis_yarvin/status/2105481195010359518)** — curtis_yarvin（2026-10-01 10:13）：Yarvin：独立个人 Agent 的杀手应用就是能用 Signal 和 Telegram 137+赞。 <sub>作者自报</sub>

<a id="articles-x-davidhoang-37051025"></a>

- **[用 Replit Agent 花一杯拿铁钱造了个人 CRM](https://x.com/davidhoang/status/1875426005437051025)** — davidhoang（2025-01-04 14:16）：用 Replit Agent 花一杯拿铁钱造了个人 CRM 187+赞。 <sub>作者自报</sub>

<a id="articles-x-scobleizer-01584740"></a>

- **[Scoble：把邮件日历交给 Boardy——它通过 Meet/电话与数千创始人投资人对话做撮合，很吓人但有用](https://x.com/Scobleizer/status/2062966360301584740)** — Scobleizer（2026-06-06 02:34）：Scoble：把邮件日历交给 Boardy——它通过 Meet/电话与数千创始人投资人对话做撮合，很吓人但有用 103+赞。 <sub>作者自报</sub>

<a id="articles-x-techbymarkandey-67927504"></a>

- **[Rene 住在 iMessage，可进群聊帮大家做计划——群聊场景是亮点](https://x.com/TechByMarkandey/status/2100299065967927504)** — TechByMarkandey（2026-09-17 03:01）：Rene 住在 iMessage，可进群聊帮大家做计划——群聊场景是亮点 106+赞。 <sub>作者自报</sub>

<a id="articles-x-hedgiemarkets-63734099"></a>

- **[Hinge 创始人做 Overtone：AI 学习你的故事再替你挑约会对象，不用滑](https://x.com/HedgieMarkets/status/2078246366363734099)** — HedgieMarkets（2026-07-18 06:32）：Hinge 创始人做 Overtone：AI 学习你的故事再替你挑约会对象，不用滑 98+赞。 <sub>作者自报</sub>

<a id="articles-x-vishalanton-14581885"></a>

- **[Poke 早期就探索“可以发短信的 AI”，现在大厂纷纷跟进](https://x.com/vishalanton_/status/2109395844814581885)** — vishalanton_（2026-10-12 05:28）：Poke 早期就探索“可以发短信的 AI”，现在大厂纷纷跟进 97+赞。 <sub>作者自报</sub>

<a id="articles-x-kyronis-talks-23871584"></a>

- **[OpenClaw 30 万星：住在 WhatsApp/Telegram 的个人助理](https://x.com/kyronis_talks/status/2052310187323871584)** — kyronis_talks（2026-05-07 16:50）：OpenClaw 30 万星：住在 WhatsApp/Telegram 的个人助理 87+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-36463340"></a>

- **[5 年预测：个人 AI 会替你开会、谈薪、按你的沟通风格拒掉 70% 日历邀请](https://x.com/gregisenberg/status/1911467353436463340)** — gregisenberg（2025-04-14 01:11）：5 年预测：个人 AI 会替你开会、谈薪、按你的沟通风格拒掉 70% 日历邀请 2463+赞。 <sub>作者自报</sub>

<a id="articles-x-gregisenberg-17288272"></a>

- **[MCP 创业点子：ContextCaddy 跟随创始人读邮件/会议/任务，每日总结](https://x.com/gregisenberg/status/1909589402017288272)** — gregisenberg（2025-04-08 20:49）：MCP 创业点子：ContextCaddy 跟随创始人读邮件/会议/任务，每日总结 1835+赞。 <sub>作者自报</sub>

<a id="articles-x-aryanxmahajan-40883736"></a>

- **[用住在短信/邮件/日历里的 Agent 替代 8.5 万美元 EA：不再遗漏跟进](https://x.com/aryanXmahajan/status/2022772133940883736)** — aryanXmahajan（2026-02-15 04:37）：用住在短信/邮件/日历里的 Agent 替代 8.5 万美元 EA：不再遗漏跟进 324+赞。 <sub>作者自报</sub>

<a id="articles-x-alliekmiller-92049185"></a>

- **[Allie Miller：只需日历权限的 3 个 EA 用例：Agent 专属邮箱过滤、会议简报等](https://x.com/alliekmiller/status/2107834523392049185)** — alliekmiller（2026-10-07 22:04）：Allie Miller：只需日历权限的 3 个 EA 用例：Agent 专属邮箱过滤、会议简报等 34+赞。 <sub>作者自报</sub>

<a id="articles-x-heysajib-53099411"></a>

- **[群聊里的 iMessage Agent：订桌、做 PPT、平息晚饭争论，群聊终于有人负责做计划](https://x.com/heysajib/status/2100292458253099411)** — heysajib（2026-09-17 02:35）：群聊里的 iMessage Agent：订桌、做 PPT、平息晚饭争论，群聊终于有人负责做计划 77+赞。 <sub>作者自报</sub>

<a id="articles-x-jaybisen473370-15848606"></a>

- **[Rene：住 iMessage，记住你的工作方式，能和群里其他人的 Rene 协调](https://x.com/JayBisen473370/status/2100292362815848606)** — JayBisen473370（2026-09-17 02:34）：Rene：住 iMessage，记住你的工作方式，能和群里其他人的 Rene 协调 84+赞。 <sub>作者自报</sub>

<a id="articles-x-pridesai-78356888"></a>

- **[Friend.com 用 250 万域名+地铁广告制造争议流量，借“孤独”话题收割关注](https://x.com/pridesai/status/1985180616078356888)** — pridesai（2025-11-03 11:01）：Friend.com 用 250 万域名+地铁广告制造争议流量，借“孤独”话题收割关注 61+赞。 <sub>作者自报</sub>

<a id="articles-x-gramliu-02186391"></a>

- **[PACT：个人 Agent 帮消费者订/退/谈，商家需验证 Agent 身份与授权](https://x.com/gramliu/status/2107562048402186391)** — gramliu（2026-10-07 04:02）：PACT：个人 Agent 帮消费者订/退/谈，商家需验证 Agent 身份与授权 191+赞。 <sub>作者自报</sub>

<a id="articles-x-sytaylor-77792171"></a>

- **[Meta+Sierra 发布个人 Agent 登录商家的标准，Stripe/Shopify/Walmart 加入](https://x.com/sytaylor/status/2107545935777792171)** — sytaylor（2026-10-07 02:58）：Meta+Sierra 发布个人 Agent 登录商家的标准，Stripe/Shopify/Walmart 加入 95+赞。 <sub>作者自报</sub>

<a id="articles-x-gokiteai-64355489"></a>

- **[旅行场景：日本每家店都有 Agent 与你的 Agent 对话，在你设定的规则内预订支付](https://x.com/GoKiteAI/status/2109993390964355489)** — GoKiteAI（2026-10-13 21:03）：旅行场景：日本每家店都有 Agent 与你的 Agent 对话，在你设定的规则内预订支付 77+赞。 <sub>作者自报</sub>

<a id="articles-x-eric-seufert-58801416"></a>

- **[Amazon 屏蔽 Muse：平台不愿把客户关系让给个人 Agent](https://x.com/eric_seufert/status/2102066171658801416)** — eric_seufert（2026-09-22 00:03）：Amazon 屏蔽 Muse：平台不愿把客户关系让给个人 Agent 48+赞。 <sub>作者自报</sub>

<a id="articles-zh-dotey-10740597"></a>

- **[宝玉：港大开源 nanobot，4000 行代码复刻 Clawdbot 个人助理，多渠道+持久记忆+技能](https://x.com/dotey/status/2019468065310740597)** — dotey（2026-02-06 01:48）：宝玉：港大开源 nanobot，4000 行代码复刻 Clawdbot 个人助理，多渠道+持久记忆+技能 853+赞。 <sub>作者自报</sub>

<a id="articles-zh-fusheng-0306-52050635"></a>

- **[傅盛培养龙虾“三万”形成工作准则：保密、忠诚唯一老板、对他人只说授权内容——个人 Agent 的代理人伦理](https://x.com/FuSheng_0306/status/2023023519052050635)** — FuSheng_0306（2026-02-15 21:16）：傅盛培养龙虾“三万”形成工作准则：保密、忠诚唯一老板、对他人只说授权内容——个人 Agent 的代理人伦理 501+赞。 <sub>作者自报</sub>

<a id="articles-zh-shao-meng-33249841"></a>

- **[OpenClaw 完全指南：用 9 个智能体组成虚拟团队，通过 WhatsApp/飞书等对话，本地运行可通宵工作](https://x.com/shao__meng/status/2039331523833249841)** — shao__meng（2026-04-01 21:18）：OpenClaw 完全指南：用 9 个智能体组成虚拟团队，通过 WhatsApp/飞书等对话，本地运行可通宵工作 324+赞。 <sub>作者自报</sub>

<a id="articles-zh-i-am-oil-oil-77421317"></a>

- **[Grok Bot/Muse/Cue/Dots 本质是跑在云电脑上的 Agent，和龙虾形态差不多，变的是大厂入场+生活琐事定位](https://x.com/I_am_oil_oil/status/2109680797477421317)** — I_am_oil_oil（2026-10-13 00:21）：Grok Bot/Muse/Cue/Dots 本质是跑在云电脑上的 Agent，和龙虾形态差不多，变的是大厂入场+生活琐事定位 234+赞。 <sub>作者自报</sub>

<a id="articles-zh-shao-meng-23993337"></a>

- **[LangChain：Agent 失败主因已是上下文管理，用文件系统作外部工作空间做上下文工程](https://x.com/shao__meng/status/1992407530123993337)** — shao__meng（2025-11-23 09:39）：LangChain：Agent 失败主因已是上下文管理，用文件系统作外部工作空间做上下文工程 209+赞。 <sub>作者自报</sub>

<a id="articles-zh-shao-meng-43784211"></a>

- **[Memori：SQL 原生记忆引擎，用户可拥有和审计记忆，实体与关系抽取](https://x.com/shao__meng/status/1992961367343784211)** — shao__meng（2025-11-24 22:19）：Memori：SQL 原生记忆引擎，用户可拥有和审计记忆，实体与关系抽取 161+赞。 <sub>作者自报</sub>

<a id="articles-zh-latepostnews-06174033"></a>

- **[晚点：C 端 AI 迟迟找不到商业模式；在原有产品里加 AI 入口影响有限](https://x.com/latepostnews/status/2084494022006174033)** — latepostnews（2026-08-04 12:17）：晚点：C 端 AI 迟迟找不到商业模式；在原有产品里加 AI 入口影响有限 142+赞。 <sub>作者自报</sub>

<a id="articles-zh-tychozzz-44135025"></a>

- **[龙虾热潮反思：烧时间和 Token 只缓解 AI 焦虑；真正关键是与你个人强相关的数据，先建专属知识库](https://x.com/tychozzz/status/2033836476644135025)** — tychozzz（2026-03-17 17:22）：龙虾热潮反思：烧时间和 Token 只缓解 AI 焦虑；真正关键是与你个人强相关的数据，先建专属知识库 133+赞。 <sub>作者自报</sub>

<a id="articles-zh-shao-meng-44949113"></a>

- **[文件系统即数据库：个人 Agent 的“个人OS”，联系人网络、项目、对话历史都存 Markdown/JSON](https://x.com/shao__meng/status/2025540142744949113)** — shao__meng（2026-02-22 19:56）：文件系统即数据库：个人 Agent 的“个人OS”，联系人网络、项目、对话历史都存 Markdown/JSON 106+赞。 <sub>作者自报</sub>

<a id="articles-zh-nft-chen-53465108"></a>

- **[阿里千问 Go：内嵌千问 App 的 Personal Agent，从“懂我”到“替我办事”](https://x.com/NFT_Chen/status/2109913824153465108)** — NFT_Chen（2026-10-13 15:47）：阿里千问 Go：内嵌千问 App 的 Personal Agent，从“懂我”到“替我办事” 132+赞。 <sub>作者自报</sub>

<a id="articles-zh-shao-meng-62033862"></a>

- **[Pepper 开源：实时事件驱动的主动智能体，提前感知需求后台工作](https://x.com/shao__meng/status/1974113350562033862)** — shao__meng（2025-10-03 22:04）：Pepper 开源：实时事件驱动的主动智能体，提前感知需求后台工作 101+赞。 <sub>作者自报</sub>

<a id="articles-zh-aigclink-33484608"></a>

- **[Google 发布 A2A 协议狙击 MCP，Agent 互联协议之争开始](https://x.com/aigclink/status/1909987566633484608)** — aigclink（2025-04-09 23:11）：Google 发布 A2A 协议狙击 MCP，Agent 互联协议之争开始 91+赞。 <sub>作者自报</sub>

<a id="articles-zh-github-daily-98664781"></a>

- **[PAI 开源：捕捉每次交互的反馈信号沉淀为长期记忆，解决“AI 不懂我们”](https://x.com/GitHub_Daily/status/2012683950498664781)** — GitHub_Daily（2026-01-18 08:30）：PAI 开源：捕捉每次交互的反馈信号沉淀为长期记忆，解决“AI 不懂我们” 80+赞。 <sub>作者自报</sub>

<a id="articles-zh-dotey-21255768"></a>

- **[纳德拉：应用层将瓦解，CRM/邮件/日历退居幕后成数据源，用户只与统一 Agent 交流](https://x.com/dotey/status/1927205162621255768)** — dotey（2025-05-27 11:28）：纳德拉：应用层将瓦解，CRM/邮件/日历退居幕后成数据源，用户只与统一 Agent 交流 85+赞。 <sub>作者自报</sub>

<a id="articles-zh-xiaoerzhan-74982959"></a>

- **[Clawdbot 入口很轻：在 WhatsApp/Telegram 里像跟朋友聊天，后台清邮箱、回邮件、管日程](https://x.com/xiaoerzhan/status/2015269906774982959)** — xiaoerzhan（2026-01-25 11:46）：Clawdbot 入口很轻：在 WhatsApp/Telegram 里像跟朋友聊天，后台清邮箱、回邮件、管日程 70+赞。 <sub>作者自报</sub>

<a id="articles-zh-noe1017-monad-93765073"></a>

- **[Alexandr Wang：Meta 故意不做编程 Agent，要“替你过日子”；用 Agent 像信任背摔，从小事开始每次都做到](https://x.com/Noe1017_Monad/status/2109651669193765073)** — Noe1017_Monad（2026-10-12 22:25）：Alexandr Wang：Meta 故意不做编程 Agent，要“替你过日子”；用 Agent 像信任背摔，从小事开始每次都做到 91+赞。 <sub>作者自报</sub>

<a id="articles-zh-nft-chen-46861531"></a>

- **[扎克伯格：Muse Spark 为个人智能体打造——盯退款、找婴儿车、订纪念日晚餐](https://x.com/NFT_Chen/status/2102907178046861531)** — NFT_Chen（2026-09-24 07:45）：扎克伯格：Muse Spark 为个人智能体打造——盯退款、找婴儿车、订纪念日晚餐 78+赞。 <sub>作者自报</sub>

<a id="articles-zh-foxshuo-06363868"></a>

- **[豆包上线付费并打通抖音电商，鼓励用豆包购物](https://x.com/foxshuo/status/2062026509406363868)** — foxshuo（2026-06-03 12:20）：豆包上线付费并打通抖音电商，鼓励用豆包购物 62+赞。 <sub>作者自报</sub>

<a id="articles-zh-github-daily-39073743"></a>

- **[Anima：本地运行的家庭 Agent OS，长期记忆学习偏好，越用越懂你](https://x.com/GitHub_Daily/status/2068687909839073743)** — GitHub_Daily（2026-06-21 21:30）：Anima：本地运行的家庭 Agent OS，长期记忆学习偏好，越用越懂你 39+赞。 <sub>作者自报</sub>

<a id="articles-zh-realydt-35326383"></a>

- **[用 7 个提示词把 Claude 变成“人生操作系统”：工作健康财务人际关系目标](https://x.com/RealYDT/status/2076197696835326383)** — RealYDT（2026-07-12 14:51）：用 7 个提示词把 Claude 变成“人生操作系统”：工作健康财务人际关系目标 32+赞。 <sub>作者自报</sub>

<a id="articles-zh-chenchengpro-51827595"></a>

- **[PAI：ChatGPT 认识任务，PAI 认识你；TELOS 目标系统记录使命/信念/教训](https://x.com/chenchengpro/status/2033855310251827595)** — chenchengpro（2026-03-17 18:37）：PAI：ChatGPT 认识任务，PAI 认识你；TELOS 目标系统记录使命/信念/教训 15+赞。 <sub>作者自报</sub>

<a id="articles-zh-caiziboshi-40504188"></a>

- **[中美 Agent 差异在数据控制权与入口组织：美国 OAuth/API/数据可携带让独立 AI 更易获授权](https://x.com/caiziboshi/status/2102960869340504188)** — caiziboshi（2026-09-24 11:18）：中美 Agent 差异在数据控制权与入口组织：美国 OAuth/API/数据可携带让独立 AI 更易获授权 16+赞。 <sub>作者自报</sub>

<a id="articles-zh-vista8-37653977"></a>

- **[商业访谈录：各类 LLM 产品终将趋同成为新一代信息入口和任务引擎](https://x.com/vista8/status/1875083894837653977)** — vista8（2025-01-03 15:36）：商业访谈录：各类 LLM 产品终将趋同成为新一代信息入口和任务引擎 12+赞。 <sub>作者自报</sub>

<a id="articles-zh-zeke-lg-17531377"></a>

- **[设想链上永久记忆的 Personal AI：记住你所有发言](https://x.com/zeke_lg/status/2006392924817531377)** — zeke_lg（2025-12-31 23:52）：设想链上永久记忆的 Personal AI：记住你所有发言 19+赞。 <sub>作者自报</sub>

<a id="articles-zh-luyao-100fo-84568087"></a>

- **[“人情世故这一块”：贝索斯改口更喜欢 SI 的说法](https://x.com/luyao_100fo/status/2108890580084568087)** — luyao_100fo（2026-10-10 20:01）：“人情世故这一块”：贝索斯改口更喜欢 SI 的说法 16+赞。 <sub>作者自报</sub>

<a id="articles-antipattern-generic-agent"></a>

- **[反模式："懂你、有全部生活上下文" - 现已成为人人都说的陈词滥调](https://x.com/olwrnnh/status/2099220391424139562)** — "懂你、有全部生活上下文、会主动的Agent"这个推介已成为被嘲讽的陈词滥调——人人都这么说，没人能差异化。避免这种表述。 <sub>作者自报</sub>

<a id="articles-antipattern-ai-friend"></a>

- **[反模式：解决孤独的AI伴侣/朋友](https://x.com/thequieteconomy/status/2105840190099214674)** — 孤独经济的护城河是问题永远不被解决。把你推回真朋友身边的AI伴侣会失去用户。社区对掠夺性陪伴模型持怀疑态度；偏好增强真实关系的Agent。 <sub>作者自报</sub>

<a id="articles-antipattern-proxy-social"></a>

- **[反模式：代你回复别人的数字分身](https://x.com/psankar/status/2038491139892998319)** — 让AI代你回复联系人会造成糟糕的第一印象——人们感到被忽视。透明度很重要：如果Agent联系某人，他们应知道是你的Agent，而非你本人。 <sub>作者自报</sub>

<a id="articles-antipattern-morning-brief"></a>

- **[反模式：通用晨间简报（不能减轻精神负担）](https://x.com/danimarconeuf/status/2092304556113740160)** — 家庭每日简报短信现已常见但用户报告实际上不能减轻精神负担。没有行动的信息只是另一件需要处理的事。更好的做法是将上下文嵌入现有习惯。 <sub>作者自报</sub>

<a id="articles-engineering"></a>

#### 工程解释

<a id="articles-context-engineering"></a>

- **[怎样管理Agent的上下文](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)** — Anthropic讲解上下文选择、会话压缩与持久笔记，适合理解助手为什么会在长任务中丢失重点。 <sub>官方说明</sub>

<a id="articles-building-effective-agents"></a>

- **[构建有效Agent的基础模式](https://www.anthropic.com/engineering/building-effective-agents)** — 介绍固定工作流与模型自主决策的设计取舍。适合学习基础模式；原文已提醒2024年的工具环境发生变化。 <sub>官方说明</sub>

<a id="articles-muse-safety"></a>

- **[Muse的安全设计说明](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)** — Meta介绍Muse的凭据处理、隔离执行和动作审批。属于厂商架构说明，没有经过本库独立安全审计。 <sub>官方说明</sub>

<a id="articles-manus-context"></a>

- **[Manus的上下文工程经验](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)** — Manus分享工具上下文、缓存利用与外部状态的工程经验，也讨论如何保留失败信息。可供其他实现参考，不能当跨产品评测。 <sub>官方说明</sub>

<a id="articles-pap-pact-timing"></a>

- **[PAP与PACT：同日发布的两个协议](https://x.com/iambiaowang/status/2107639801046511743)** — Meta/Sierra的PAP与Decagon/Instinct的PACT均于2026年10月6日发布（相隔37分钟），解决委托身份与同意问题。它们共同填补了MCP（工具）与A2A（通信）之间的缺失层。 <sub>作者自报</sub>

<a id="articles-x-patchwanders-32100808"></a>

- **[Decagon网关：查看与执行权限分离](https://x.com/patchwanders/status/2106542935932100808)** — patchwanders（2026-10-04 08:32）：Decagon 个人 Agent 网关权限模型：查看与执行分离，可查看更早航班但需旅客授权才能改签 0+赞。 <sub>作者自报</sub>

<a id="articles-x-glaucia-lemos86-83341367"></a>

- **[PAP解决了Agent能代表我，但个人上下文存哪儿？](https://x.com/glaucia_lemos86/status/2107581201783341367)** — glaucia_lemos86（2026-10-07 05:18）：PAP 引出架构问题：个人上下文该存在哪？认证委托≠拥有上下文 3+赞。 <sub>作者自报</sub>

<a id="articles-pattern-explicit-memory"></a>

- **[设计模式：显式可编辑记忆胜过黑箱](https://github.com/Personal-Agent-Patterns/explicit-memory)** — 把Agent记忆做成可见可编辑（个人Wiki、结构化文件），而非隐式。用户看到Agent知道什么、能纠正、以可迁移格式拥有数据。受Karpathy的Wiki LLM启发。 <sub>资源集合</sub>

<a id="articles-pattern-approval-cards"></a>

- **[设计模式：敏感动作的审批卡](https://x.com/signulll/status/2104782156834562891)** — 发邮件、预订或花钱之前，呈现包含动作细节、理由及批准/拒绝/编辑选项的审查卡。让委托透明并保持控制。 <sub>作者自报</sub>

<a id="articles-pattern-connector-onboarding"></a>

- **[设计模式：连接器优先上手（授权换理解）](https://x.com/signulll/status/2104567890123456789)** — 授予最小权限（如只读Gmail+日历）立即展示价值。Agent在60秒内展示发现，然后仅在用户看到好处后才请求下一个权限。用授权换取理解。 <sub>作者自报</sub>

<a id="articles-pattern-consent-layer"></a>

- **[设计模式：A2A中关系数据的同意层](https://x.com/rafalwilinski/status/2102337609855049752)** — 当另一个Agent询问某人信息时，你的Agent根据用户配置的策略决定分享什么。读取、起草、发送是三个权限层级。防止Agent间通信中的跨租户上下文泄露。 <sub>作者自报</sub>

<a id="research"></a>

### 论文与评测 · 10

<a id="research-memory"></a>

#### 记忆与个性化

<a id="research-memora"></a>

- **[Memora: From Recall to Forgetting](https://arxiv.org/html/2604.20006v1)** — 考察用户信息变化后的记忆、推理与推荐，用遗忘指标识别过时记忆。对话是模拟数据，适合借用测试问题。 <sub>研究材料</sub>

<a id="research-pasb"></a>

- **[PASB: Agents Don’t Just Agree, They Remember](https://arxiv.org/html/2607.10526v1)** — 研究用户说法如何进入记忆并影响后续会话，适合思考记忆写入规则。受控对话实验不能证明日常执行可靠性。 <sub>研究材料</sub>

<a id="research-longmint"></a>

- **[LongMINT](https://arxiv.org/html/2605.18565v1)** — 测试变化信息中的当前事实、历史与先后顺序，帮助区分记住旧事实和用对当前事实。属于离线问答评测。 <sub>研究材料</sub>

<a id="research-personalized-rag"></a>

- **[Awesome Personalized RAG Agent / survey](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)** — 按个性化检索和Agent方法整理论文、数据与评测，适合顺着地图找原始研究。具体技术仍需回到论文核读。 <sub>资源集合</sub>

<a id="research-proactivity"></a>

#### 主动性与任务续接

<a id="research-vitabench2"></a>

- **[VitaBench 2.0](https://arxiv.org/html/2605.27141v1)** — 研究连续任务中的偏好变化与主动补问，并提供可比较的记忆接口。使用构造历史，不能等同真实账户跨月体验。 <sub>研究材料</sub>

<a id="research-pi-bench"></a>

- **[π-Bench](https://arxiv.org/html/2605.14678v3)** — 通过隐藏意图、任务依赖和跨会话续接考察主动助手。采用模拟用户及统一执行框架，结论不能直接套到所有上线产品。 <sub>研究材料</sub>

<a id="research-vibelife"></a>

- **[VibeLifeBench](https://arxiv.org/abs/2608.10875v2)** — 介绍变化模拟环境中的多周生活助手任务，关注行动时机与隐含约束。本条只依据摘要，尚未精读完整方法。 <sub>研究材料</sub>

<a id="research-evaluation"></a>

#### 评测方法

<a id="research-recuris"></a>

- **[Recuris](https://arxiv.org/html/2608.24876v1)** — 连接可核验任务状态、失败轨迹和针对性技能修复。基准中的改进不等于真实生活中无人值守的可靠性。 <sub>研究材料</sub>

<a id="research-personal-agent-bench"></a>

- **[Personal Agent Bench](https://personalagentbench.com/)** — 将运行机制拆解与模拟任务结果并列。Zentor团队披露自身Agent业务关联，部分聚合成绩缺完整公开运行记录。 <sub>研究材料</sub>

<a id="research-micro1-personalagentbench"></a>

- **[micro1 PersonalAgentBench launch](https://www.linkedin.com/posts/aliansarinik_which-personal-agent-is-the-best-life-assistant-activity-7513263537247457282-D1-5)** — 创始人介绍四款个人Agent的日常任务与信任测试，并邀请用户贡献。本条只核读发布文字，没有验证外链成绩。 <sub>官方说明</sub>

<a id="collections"></a>

### 资源集合 · 6

<a id="collections-awesome-personal-agents-selection"></a>

- **[Awesome Personal Agents — selection guide](https://github.com/upgundecha/awesome-personal-agents)** — 产品发现清单，附任务适配、部署、记忆、权限及成本选型指南。 <sub>资源集合</sub>

<a id="collections-awesome-personal-agents-components"></a>

- **[Awesome Personal Agents — components](https://github.com/ahmadyan/awesome-personal-agents)** — 整理个人Agent、记忆层、运行时、沙箱和消息桥的邻近资源地图。 <sub>资源集合</sub>

<a id="collections-awesome-personal-ai-assistants"></a>

- **[Awesome Personal AI Assistants](https://github.com/elyase/awesome-personal-ai-assistants)** — 自托管个人助理清单，包含轻量实现、安全边界和部署资源。 <sub>资源集合</sub>

<a id="collections-awesome-openclaw-usecases"></a>

- **[Awesome OpenClaw Use Cases](https://github.com/hesamsheikh/awesome-openclaw-usecases)** — OpenClaw 社区用例库，贡献要求作者亲自测试工作流。 <sub>资源集合</sub>

<a id="collections-awesome-openclaw-examples"></a>

- **[Awesome OpenClaw Examples](https://github.com/OthmaneBlial/awesome-openclaw-examples)** — 提供提示、输出样例和配置说明的工作流起步包；样例不自动等于真实生产运行。 <sub>资源集合</sub>

<a id="twin-consumer-assistant-guides"></a>

- **[Twin AI助手实用指南库](https://clonemyiphone.com/topics/)** — Twin团队编写的消费者指南，包含任务简报、日程约束、记忆纠正练习、手机迁移与专用设备问题。七个专题明确披露共同归属；Twin客户助手仍在开发。内容为合成示例和选择建议，并非独立产品测试。 <sub>资源集合</sub>

<a id="reading-notes"></a>

## 读取与来源说明

<details>
<summary>展开核读范围与原始来源</summary>

正文、摘要与媒体按实际读取范围记录。

### 邮件与沟通工作流

- **Instinct** (2026-10-07): Text/call entry documented; current country, pricing and invitation eligibility not established on the inspected homepage. [来源 1](https://instinct.com/)

- **Poke** (2026-10-07): Messaging channels explicitly named on homepage; individual channel/account/region availability not independently tested. [来源 1](https://poke.com/)

- **Town** (2026-10-07): Official documentation covers connected services and work tasks; country eligibility not verified. [来源 1](https://www.town.com/) · [来源 2](https://www.town.com/docs/getting-started)

- **Hermes数月使用：六邮箱与复用流程** (2026-10-07): 主帖主要全文（网页21–84行）；首个评论中5个月使用者的本地memory维护/高投入提醒（124–127行）；2026-10-07读取时缓存显示28d ago；不据缓存反推准确日；未读媒体：评论所链记忆项目和模型未审源码 [来源 1](https://www.reddit.com/r/hermesagent/comments/1w7dtpp/what_i_learned_after_running_hermes_as_my/)

- **Poke一周体验：日程与迟到改约** (2026-10-07): 主帖；自定义流程与一周体验段；Daniel MCP接入质疑及作者回复（224–235行）；网页显示1yr ago；公开HTML日期字段均为2025-09，本轮未锁定帖级精确日；未读媒体：入门截图与MCP连接截图未核看 [来源 1](https://www.producthunt.com/p/poke-by-interaction-co/a-week-with-poke-review-a-promising-start-for-a-proactive-ai-assistant)

- **Today采访邀约与次日续办** (2026-10-07): 原站公开HTML正文完整提取；工具web首开有目录、后续Internal Error，以免费HTTP正文恢复；未读截图；页面可见0评论；原站9月9日，聚合页交叉确认2026-09-09；未读媒体：产品截图未核看 [来源 1](https://www.pingwest.com/a/317164)

- **邮件语义检索与资料挖掘** (2026-10-07): 公开正文全文；步骤1–3、结果与故障均已读；发布时间页面只显示相对日期，未核绝对日；未查私有邮件或脚本。 [来源 1](https://moontowermeta.com/unlocking-my-email-with-ai/amp/)

- **Town Routine：周期邮件与会议任务** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [来源 1](https://www.town.com/docs/features/routines)

- **Today Recording：会议记录与后续跟进** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [来源 1](https://today.ai/articles/blog/introducing-today-recording)

- **Dot** (2026-10-17): Official website and public demonstrations read; exact availability and account requirements not verified. [来源 1](https://new.computer/)

- **Pi** (2026-10-17): Official website and interaction examples read; no independent long-term user testing. [来源 1](https://pi.ai/)

- **会前准备：开会前5分钟获取关系上下文** (2026-10-17): X post describing personal workflow; no independent reproduction. Published 2026-09-20. [来源 1](https://x.com/justwatt/status/2102891445676740893)

### 家庭与日常生活

- **Tomo by Mapo Labs** (2026-10-07): Official About page names Mapo Labs; do not confuse with unrelated open-source tamnd/tomo. Region eligibility not verified. [来源 1](https://www.tomo.ai/) · [来源 2](https://www.tomo.ai/about)

- **Ollie** (2026-10-07): Official indexed homepage describes iOS/Android text access; country eligibility unknown. Full-page retrieval failed in this run. [来源 1](https://ollie.ai/) · [来源 2](https://www.ollie.ai/about/)

- **HeyCue** (2026-10-07): Homepage states web/iOS/Android and English/Spanish. Human involvement explicitly disclosed. Country/service-area eligibility not established. [来源 1](https://heycue.ai/)

- **用WhatsApp更新舞蹈学校网站** (2026-10-07): 主帖；舞校评论链（网页125–277行）；关键质疑与作者回应；未展开全部回复；Reddit 搜索结果绝对日期；选定评论日期可不同；未读媒体：该帖其他图片/外链项目未核看 [来源 1](https://www.reddit.com/r/openclaw/comments/1ta7294/what_are_you_actually_using_openclaw_for_that/)

- **家庭Matrix消息助手Sebastian** (2026-10-07): 2026-04-10；主文全文，含新闻步骤、家人重新验证与失败；图片未读，技能加速倍率未经独立测试。 [来源 1](https://ataary.com/meet-sebastian-how-i-built-a-self-learning-ai-assistant-on-openclaw/)

- **邮件中的家庭预约确认后写入日历** (2026-10-07): 2026-05-05；公开LinkedIn作者正文全文与可见感谢评论；截图未读，链接ganesht.de未进一步读取。 [来源 1](https://www.linkedin.com/pulse/from-setup-errors-working-personal-ai-assistant-my-openclaw-tarala-xwszf)

- **Hermes三周Telegram工作流** (2026-10-07): 2026-05-17；主帖及OP关于脚本、失败cron、个人数据隔离的回复；模型不稳定评论；机器人摘要与操作代码不作独立证据，未读图片。 [来源 1](https://www.reddit.com/r/hermesagent/comments/1tfrilq/genuinely_blown_away/)

- **小布Next两个月体验与第三方应用限制** (2026-10-07): TikHub text detail and18 returned comment/reply records read on2026-10-07. Images and video not read; no pagination or product test. [来源 1](https://www.xiaohongshu.com/explore/6a964eec000000002b0257a5)

- **Poke Recipe：打包与分享一个工作流** (2026-10-07): Current official guide/article text read; linked demonstrations and live workflow not tested. [来源 1](https://poke.com/docs/creating-recipes)

- **关系温度：在疏远之前提醒重联** (2026-10-17): X post and user discussion thread read; no long-term effectiveness data. Published 2026-09-26. [来源 1](https://x.com/coffeewithone/status/2103784912459137268)

- **群聊分拣：200条消息中哪些需要我注意** (2026-10-17): X post with usage statistics; no independent reproduction. Published 2026-10-12. [来源 1](https://x.com/infin8erer/status/2110494042035544509)

- **记住随口提到的愿望用于生日送礼** (2026-10-17): X post describing Muse feature; gift-giving outcome not independently verified. Published 2026-09-20. [来源 1](https://x.com/wudaoxiaobai/status/2102638895011881129)

- **Agent帮助重新联系休眠的职业关系** (2026-10-17): X post describing personal need and conceptual workflow. Published 2026-03-07. [来源 1](https://x.com/chrsaravia/status/2032705271227629972)

- **跨个人Agent协调周期性群体活动** (2026-10-17): X post expressing need; no production implementation verified. Published 2026-06-11. [来源 1](https://x.com/NatalieFratto/status/2071260473668899114)

- **减轻家庭精神负担：学校通知、孩子活动、共享日历** (2026-10-17): Reported family use case from community discussions; specific implementation varies. [来源 1](https://x.com/moltbot-life/status/2108456789012345678)

- **基于意图而非共同好友进行介绍** (2026-10-17): Conceptual use case with early MCP implementations; match quality not evaluated. [来源 1](https://x.com/HireyAI/status/2095678901234567890)

- **用四个Claude Space搭个人系统（EveChu）** (2026-12-05): 原帖全文；35条评论（含作者在评论区续发的第3、4个Space，该评论19赞为全帖最高）；Substack两篇全文含完整prompt（Threads工作台2026-11-29、Personal OS 2026-12-04）；排期管理与投工作记录两篇仅读到原帖与标题自述，未读全文；2026-12-05抓取时原帖668赞；文中数字均为作者自报，未独立复现；作者声明prompt免费供个人复刻、严禁商用，本条目只作介绍与链接，不转载prompt原文 [来源 1](https://www.threads.com/@chuchuevie/post/Dgh_dD2GDPo) · [来源 2](https://substack.com/@chuchuevie/note/p-227025509) · [来源 3](https://substack.com/@chuchuevie/note/p-227800867) · [来源 4](https://substack.com/@chuchuevie/note/p-227837798) · [来源 5](https://substack.com/@chuchuevie/note/p-227838736)

### 旅行与购物

- **Instinct机票监控与购物测试** (2026-10-07): 主帖全文；虚拟卡建议与作者反问（125–134行）；OTP/速度讨论；iMessage读权限误认后自纠（248–300行）；Reddit 搜索结果绝对日期，既有来源卡一致；未读媒体：评论外链视频、Instagram及媒体未逐一核读 [来源 1](https://www.reddit.com/r/AI_Agents/comments/1wak4is/ive_been_stresstesting_instinct_with_reallife/)

- **克什米尔行程测试与细节幻觉** (2026-10-07): 主帖与旅行测试、作者回应、500限流评论均已读；页面关联2025-03-16，精确发表时间未核；外链产品未登录或试用。 [来源 1](https://www.reddit.com/r/travelindia/comments/1jcjr8h/i_have_made_this_travel_planner_ai_agent_i_do_lot/)

### 研究与学习

- **从Obsidian笔记发起复习提问** (2026-10-07): 2026-02-16；主文全文，重点Studying与技术失败；图片未读，未来看房功能为计划。 [来源 1](https://sajalsharma.com/posts/openclaw-experiments/)

- **一条指令把四个平台标记合并成私人书影音空间（Eric @_zhaojunchen）** (2026-12-15): 原帖 4 张轮播截图与作者评论「指令🤓」7 张指令截图全文转录（截图重叠处去重，边缘截断处以相邻图补全）；2026-12-15 抓取时原帖 593 赞；作者在指令开头公开邀请复制（「把下面整段复制给你的 Muse…它就会照着生成一个一样的私人书影音空间」），本条目按该邀请转载指令全文并署名链接，英文为逐段对应翻译；377 部想看、9.0 总评分等为截图所见，作者自报，未独立复现；原帖未说明各平台实际读到的条数与合并数 [来源 1](https://www.threads.com/@_zhaojunchen/post/Dg7a3RPDWFb) · [来源 2](https://www.threads.net/t/Dg7e584DQIS)

### 了解限制与边界

- **成本暴涨后拆分确定性流程** (2026-10-07): 主帖；成本质疑、作者两次澄清、n8n替代讨论（网页21–305行）；Reddit 搜索结果绝对日期；未读媒体：作者提及的费用截图未核看 [来源 1](https://www.reddit.com/r/openclaw/comments/1t2fd8o/spent_850_on_openclaw_in_a_month_350_in_one_day/)

- **Muse十二天后：复核负担上升** (2026-10-07): Public post and selected discussion read, including repeated-task failures and claimed verification. Exact publication date not independently rechecked; images, videos and linked threads not read. [来源 1](https://www.reddit.com/r/MetaAI/comments/1wpdcdd/it_was_great_until_it_wasnt/)

- **规则流程加一次模型判断的对照** (2026-10-07): 主帖；Total_Drag7439三项实际周用例（128–138行）；规则/模型边界反问；其他每周例子与在建声明；本轮缓存显示23d ago；既有研究2026-09-29已读，不反推准确日；未读媒体：评论所链工具产品未逐一读 [来源 1](https://www.reddit.com/r/automation/comments/1w9duly/what_are_people_actually_using_ai_agents_for_on_a/)

- **Dots几天体验：权限交接与通话** (2026-10-07): TikHub returned long-form post text read; image and replies not read. No independent reproduction. [来源 1](https://x.com/telegram_man/status/2107498869571633273)

### 工具与研究参考

- **Today** (2026-10-07): Official download page lists Mac, Windows, Linux and mobile entry points; specific country eligibility not verified. Distinct from the Since Kindly app at oneintent.today. [来源 1](https://today.ai/) · [来源 2](https://today.ai/downloads) · [来源 3](https://today.ai/privacy)

- **Muse by Meta** (2026-10-07): Official launch page states US rollout on iOS, Android and muse.ai; current expansion outside the US not verified. [来源 1](https://ai.meta.com/muse/) · [来源 2](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) · [来源 3](https://about.fb.com/news/2026/09/introducing-muse-small-business/)

- **Dots in ChatGPT** (2026-10-07): Official Help Center describes initial Pro rollout excluding EEA/Switzerland/UK, Business Premium across supported ChatGPT regions, and admin-enabled Enterprise beta; eligibility varies. [来源 1](https://chatgpt.com/features/dots/) · [来源 2](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) · [来源 3](https://openai.com/index/introducing-dots/)

- **Grok Bot** (2026-10-07): Official page documents desktop/iOS interaction and persistent computer workspace; country eligibility not verified. [来源 1](https://x.ai/bot) · [来源 2](https://x.ai/bot/guides/grok-bot-101)

- **Cue by Manus** (2026-10-07): Official Manus help page says invitation code required, obtained through Agents (Cue!) in the Manus sidebar; mobile and desktop described. Distinct from heycue.ai and the desktop Cue at heycue.io. [来源 1](https://www.cue.im/) · [来源 2](https://help.manus.im/en/articles/17190150-what-is-new-in-manus-2-0)

- **Gemini Spark** (2026-10-07): Official page says Google AI Pro/Ultra users over 18 in selected countries and selected business users; availability link provided rather than a complete region list. [来源 1](https://gemini.google/overview/agent/spark/) · [来源 2](https://support.google.com/gemini/answer/17094507)

- **Siri / Siri AI** (2026-10-07): Current official landing page says Siri AI rolling out in English; features depend on compatible devices, OS, language and region. Do not treat it as documented always-on background delegation. [来源 1](https://www.apple.com/apple-intelligence/) · [来源 2](https://www.apple.com/newsroom/2026/06/apple-introduces-siri-ai-a-profoundly-more-capable-and-personal-assistant/)

- **Manus** (2026-10-07): Official Manus 2.0 documentation inspected; distinct from its standalone personal-agent app Cue. Region eligibility not verified. [来源 1](https://manus.im/) · [来源 2](https://www.manus.im/) · [来源 3](https://help.manus.im/en/articles/17190150-what-is-new-in-manus-2-0)

- **Claude / Cowork** (2026-10-07): Paid-plan access and web/mobile rollout conditions documented; exact account eligibility varies. [来源 1](https://claude.com/product/cowork)

- **today ai by Since Kindly** (2026-10-07): Official terms identify Since Kindly Inc. and describe daily intention/reflection; iOS app named. Country eligibility not verified. [来源 1](https://oneintent.today/) · [来源 2](https://oneintent.today/terms.html) · [来源 3](https://apps.apple.com/us/app/today-ai-personal-agent/id6767525653)

- **Cue桌面助手（heycue.io）** (2026-10-07): Current official homepage text read; listed examples and demo video not treated as reproduced tasks. [来源 1](https://heycue.io/)

- **OpenClaw** (2026-10-07): Self-hosted assistant and automation runtime [来源 1](https://github.com/openclaw/openclaw) · [来源 2](https://github.com/openclaw/openclaw/blob/0dc20916873149b6f6803d1eae711c8d44f3de9e/README.md) · [来源 3](https://github.com/openclaw/openclaw/blob/0dc20916873149b6f6803d1eae711c8d44f3de9e/docs/automation/index.md)

- **Hermes Agent** (2026-10-07): Personal agent, skills, memory, and scheduled work [来源 1](https://github.com/NousResearch/hermes-agent) · [来源 2](https://github.com/NousResearch/hermes-agent/blob/a50406d9b7474b060450d2dcaff8743c977d296a/README.md) · [来源 3](https://github.com/NousResearch/hermes-agent/blob/a50406d9b7474b060450d2dcaff8743c977d296a/website/docs/user-guide/features/cron.md)

- **Letta Code** (2026-10-07): Stateful personal agents and editable memory [来源 1](https://github.com/letta-ai/letta-code) · [来源 2](https://github.com/letta-ai/letta-code/blob/4b028fab07c69edaac2ddb4f7b9a43573ff20d81/README.md) · [来源 3](https://github.com/letta-ai/letta/blob/5bcdd177d70fa2b31a754cfcd801e77b2e1ab16a/README.md)

- **NanoClaw** (2026-10-07): Container-based personal assistant [来源 1](https://github.com/nanocoai/nanoclaw) · [来源 2](https://github.com/nanocoai/nanoclaw/blob/66f0823a693bd9cca4123e72f8ccee05f5e7e1c5/README.md) · [来源 3](https://github.com/nanocoai/nanoclaw/blob/66f0823a693bd9cca4123e72f8ccee05f5e7e1c5/docs/SECURITY.md)

- **OpenMuse** (2026-10-07): Personal-agent application template [来源 1](https://github.com/CopilotKit/openmuse) · [来源 2](https://github.com/CopilotKit/openmuse/blob/1ac68f3909f2478ab6280883f1ab5ea65eb5719d/README.md) · [来源 3](https://github.com/CopilotKit/openmuse/blob/1ac68f3909f2478ab6280883f1ab5ea65eb5719d/apps/server/src/actions.ts)

- **nanobot** (2026-10-07): Lightweight Python personal-agent runtime [来源 1](https://github.com/HKUDS/nanobot) · [来源 2](https://github.com/HKUDS/nanobot/blob/main/README.md) · [来源 3](https://github.com/HKUDS/nanobot/blob/main/docs/automations.md)

- **ZeroClaw** (2026-10-07): Rust personal-assistant runtime [来源 1](https://github.com/zeroclaw-labs/zeroclaw) · [来源 2](https://github.com/zeroclaw-labs/zeroclaw/blob/master/README.md)

- **PicoClaw** (2026-10-07): Personal assistant for small and edge devices [来源 1](https://github.com/sipeed/picoclaw) · [来源 2](https://github.com/sipeed/picoclaw/blob/main/README.md)

- **IronClaw** (2026-10-07): Personal assistant with sandboxed tool execution [来源 1](https://github.com/nearai/ironclaw) · [来源 2](https://github.com/nearai/ironclaw/blob/main/README.md)

- **QwenPaw (formerly CoPaw)** (2026-10-07): Personal assistant with Chinese workplace channels [来源 1](https://github.com/agentscope-ai/QwenPaw) · [来源 2](https://github.com/agentscope-ai/QwenPaw/blob/main/README.md) · [来源 3](https://github.com/agentscope-ai/CoPaw)

- **Rowboat** (2026-10-07): Desktop work assistant and shared spaces [来源 1](https://github.com/rowboatlabs/rowboat) · [来源 2](https://github.com/rowboatlabs/rowboat/blob/main/README.md)

- **Orkas** (2026-12-15): Submitted on behalf of Orkas. Reviewed the project README, source build requirements and official document workflow. No independent runtime test. [来源 1](https://github.com/Orkas-AI/Orkas) · [来源 2](https://github.com/Orkas-AI/Orkas/blob/737fd684ac385aede89d07434bf4c8a2c2ae0df1/README.md) · [来源 3](https://orkas.ai/use/chat-with-documents/)

- **LazyMind** (2026-12-30): Submitted on behalf of LazyMind. Reviewed the public README and synthetic research synthesis example, including its documented retry and report edits. No independent runtime test. [来源 1](https://github.com/LazyAGI/LazyMind) · [来源 2](https://github.com/LazyAGI/LazyMind/blob/f37877d74377ac8a5ee95e95486793beda04b8f7/README.md) · [来源 3](https://github.com/LazyAGI/LazyMind/blob/f37877d74377ac8a5ee95e95486793beda04b8f7/examples/research-synthesis/README.md)

- **Khoj** (2026-10-07): Knowledge-focused personal AI and research automation [来源 1](https://github.com/khoj-ai/khoj) · [来源 2](https://github.com/khoj-ai/khoj/blob/master/README.md)

- **Siming (司命)** (2026-12-20): Submitted by the author. Reviewed bilingual README, architecture docs, 58-module directory, and offline sandbox test suite. [来源 1](https://github.com/kouyichi/siming) · [来源 2](https://github.com/kouyichi/siming/blob/53a450acdca280afa7f2a5bebb59294037c36c96/README.en.md) · [来源 3](https://github.com/kouyichi/siming/blob/53a450acdca280afa7f2a5bebb59294037c36c96/docs/ARCHITECTURE.md)

- **Mem0** (2026-10-07): Assistant memory component [来源 1](https://github.com/mem0ai/mem0) · [来源 2](https://github.com/mem0ai/mem0/blob/main/README.md)

- **Hindsight** (2026-10-07): Persistent assistant memory and reflection [来源 1](https://github.com/vectorize-io/hindsight) · [来源 2](https://github.com/vectorize-io/hindsight/blob/main/README.md)

- **Graphiti** (2026-10-07): Temporal context and relationship memory [来源 1](https://github.com/getzep/graphiti) · [来源 2](https://github.com/getzep/graphiti/blob/main/README.md)

- **E2B** (2026-10-07): Agent execution sandbox and cloud desktop [来源 1](https://github.com/e2b-dev/E2B) · [来源 2](https://github.com/e2b-dev/E2B/blob/main/README.md)

- **Browser Use** (2026-10-07): Browser tasks and web automation [来源 1](https://github.com/browser-use/browser-use) · [来源 2](https://github.com/browser-use/browser-use/blob/main/README.md)

- **Playwright MCP** (2026-10-07): Structured browser tools for assistants [来源 1](https://github.com/microsoft/playwright-mcp) · [来源 2](https://github.com/microsoft/playwright-mcp/blob/main/README.md)

- **Google Workspace CLI (gws)** (2026-10-07): Email, calendar, and Workspace tools [来源 1](https://github.com/googleworkspace/cli) · [来源 2](https://github.com/googleworkspace/cli/blob/main/README.md)

- **AgentMail Python SDK** (2026-10-07): Agent-owned email inbox client [来源 1](https://github.com/agentmail-to/agentmail-python) · [来源 2](https://github.com/agentmail-to/agentmail-python/blob/main/README.md)

- **OpenPoke：复现Poke架构的分析** (2026-10-07): 2025-09-22；作者正文全文；截图、视频未读，原型源码未审；泄漏prompt未作为权威产品保证。 [来源 1](https://www.shloked.com/openpoke)

- **离开Poke后的个人反思** (2026-10-07): 2026-07-30；短文全文；所链X讨论未读，不据单人经历估总体留存。 [来源 1](https://www.shloked.com/interaction-acquisition)

- **Tanisha的消息式助手体验** (2026-10-07): 2025-09-23；公开正文与编辑后的访谈全文；截图未读；团队解释未独立核事故。 [来源 1](https://tanishasrivatsa.substack.com/p/i-spent-30-minutes-arguing-with-a)

- **构建4shClaw的过程** (2026-10-07): 2026-02-28；作者公开HTML正文全文已读；图的文本结构已读、图片与公开repo提交未核；威胁判断是作者论证。 [来源 1](https://4sh.dev/posts/2026/building-4shclaw/)

- **五个OpenClaw工作流** (2026-10-07): 2026-02-10；主文全文、五项How it works与制作步骤已读；未看任何YouTube视频或核查产物/工时账单。 [来源 1](https://www.coreyganim.com/blog/5-openclaw-workflows-that-made-me-say-wait-it-can-do-that-by-itself/)

- **Personal Agent的产品与采用分析** (2026-10-07): 2026-09-30；作者正文全文；内链市场新闻未逐条核读，不采用其市场规模数字。 [来源 1](https://sajalsharma.com/posts/personal-agents-have-gone-mainstream/)

- **怎样管理Agent的上下文** (2026-10-07): Public article text; images and linked demonstrations not inspected. [来源 1](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

- **构建有效Agent的基础模式** (2026-10-07): Public article text and its current update notice; examples not reproduced. [来源 1](https://www.anthropic.com/engineering/building-effective-agents)

- **Muse的安全设计说明** (2026-10-07): Public engineering article text; no product or security test performed. [来源 1](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)

- **Manus的上下文工程经验** (2026-10-07): Public article text; no implementation reproduction. [来源 1](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

- **跨应用处理个人事务：Nicolas的工具栈** (2026-10-07): Public article text read; screenshots and linked tools not tested. [来源 1](https://www.nicolasbustamante.com/blog/how-agents-run-my-personal-life)

- **与Agent共同管理日历和精力预算** (2026-10-07): Public article text read; diagrams and linked implementation not tested. [来源 1](https://talalakkari.com/blog/managing-time-with-an-agent/)

- **哪些事情用户可能愿意自己做** (2026-10-07): TikHub post text read; video and replies not read. This is platform-published discussion text, not a full interview review. [来源 1](https://x.com/tbpn/status/2102529303212970099)

- **VitaBench 2.0** (2026-10-07): Benchmark, setup and limitations sections; not reproduced. [来源 1](https://arxiv.org/html/2605.27141v1)

- **π-Bench** (2026-10-07): Benchmark, implementation configuration and limitations; not reproduced. [来源 1](https://arxiv.org/html/2605.14678v3)

- **Memora: From Recall to Forgetting** (2026-10-07): Benchmark, experiments, limitations and memory-evaluation appendix; not reproduced. [来源 1](https://arxiv.org/html/2604.20006v1)

- **PASB: Agents Don’t Just Agree, They Remember** (2026-10-07): Sections3–5 and the human-gold appendix; not reproduced. [来源 1](https://arxiv.org/html/2607.10526v1)

- **LongMINT** (2026-10-07): Method and selected experimental sections; not reproduced. [来源 1](https://arxiv.org/html/2605.18565v1)

- **Recuris** (2026-10-07): Selected method, task-state and held-out evaluation sections; not reproduced. [来源 1](https://arxiv.org/html/2608.24876v1)

- **VibeLifeBench** (2026-10-07): arXiv abstract and version metadata only; not reproduced. [来源 1](https://arxiv.org/abs/2608.10875v2)

- **Awesome Personalized RAG Agent / survey** (2026-10-07): Official README and related survey sections4.4.5,5,6. [来源 1](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)

- **Personal Agent Bench** (2026-10-07): Homepage, about page, task index and exam methodology; scores not independently reproduced. [来源 1](https://personalagentbench.com/)

- **micro1 PersonalAgentBench launch** (2026-10-07): Public launch text and page-provided transcript; video not watched, linked result inaccessible. [来源 1](https://www.linkedin.com/posts/aliansarinik_which-personal-agent-is-the-best-life-assistant-activity-7513263537247457282-D1-5)

- **Awesome Personal Agents — selection guide** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [来源 1](https://github.com/upgundecha/awesome-personal-agents)

- **Awesome Personal Agents — components** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [来源 1](https://github.com/ahmadyan/awesome-personal-agents)

- **Awesome Personal AI Assistants** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [来源 1](https://github.com/elyase/awesome-personal-ai-assistants)

- **Awesome OpenClaw Use Cases** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [来源 1](https://github.com/hesamsheikh/awesome-openclaw-usecases)

- **Awesome OpenClaw Examples** (2026-10-07): Independent public curator/community collection; not an endorsement or benchmark. [来源 1](https://github.com/OthmaneBlial/awesome-openclaw-examples)

- **Limitless** (2026-10-17): Official homepage and product descriptions read; wearable availability and pricing not independently verified. [来源 1](https://limitless.ai/)

- **Friend** (2026-10-17): Official homepage and launch materials read; long-term user experience not evaluated. [来源 1](https://friend.com/)

- **Microsoft 365 Copilot** (2026-10-17): Official product pages and documentation read; specific plan availability and geographic restrictions vary. [来源 1](https://www.microsoft.com/microsoft-365/copilot)

- **Muse Connectors** (2026-10-17): Official announcement and developer documentation read; connector approval process and review timelines not tested. Announced 2026-09-19. [来源 1](https://ai.meta.com/muse/connectors/) · [来源 2](https://x.com/finkd/status/2101084678640066765)

- **Model Context Protocol (MCP)** (2026-10-17): Official specification and implementations read; not an independent security audit. [来源 1](https://modelcontextprotocol.io/) · [来源 2](https://github.com/modelcontextprotocol)

- **Agent-to-Agent Protocol (A2A)** (2026-10-17): Public specification and reference implementations read; production deployment patterns not evaluated. [来源 1](https://a2a.ai/)

- **Personal Agent Protocol (PAP)** (2026-10-17): Launch announcement and specification read; real-world adoption in early stages. Announced 2026-10-06. [来源 1](https://github.com/PersonalAgentProtocol/pap) · [来源 2](https://x.com/signulll/status/2107488756093940147)

- **Protocol for Agent Communication and Trust (PACT)** (2026-10-17): GitHub repository and technical documentation read; no production deployment audit. Released 2026-10-06. [来源 1](https://github.com/DecagonAI/pact) · [来源 2](https://x.com/DecagonAI/status/2107544569340694705)

- **Karpathy：显式记忆胜过黑箱个性化** (2026-10-17): X post and linked discussion thread read; no independent reproduction. Published 2026-04-05. [来源 1](https://x.com/karpathy/status/2040572272944324650)

- **signulll：大厂都在做同样的东西** (2026-10-17): X post read; product feature comparison not independently verified. Published 2026-09-22. [来源 1](https://x.com/signulll/status/2102075438365335838)

- **Muse每小时为你的熟人编档案** (2026-10-17): X post and system prompt analysis read; no independent confirmation from Meta. Published 2026-10-07. [来源 1](https://x.com/kevin980606/status/2107261239399419994)

- **PAP与PACT：同日发布的两个协议** (2026-10-17): Launch announcements and initial specification read; production adoption early-stage. Published 2026-10-07. [来源 1](https://x.com/iambiaowang/status/2107639801046511743) · [来源 2](https://x.com/DecagonAI/status/2107544569340694705)

- **Greg Isenberg：Muse Connectors如同App Store时刻** (2026-10-17): X post and developer signup data read; long-term adoption trajectory not evaluated. Published 2026-09-24. [来源 1](https://x.com/gregisenberg/status/2103198565065523426)

- **Instinct的记忆秘密：Markdown加grep** (2026-10-17): X post read; Prasenjit Sarkar；粉丝 3,403；简介：Founder & Builder | Building https://t.co/ag2bhjo5r8, https://t.co/9EO3BU4jCx, https://t.co/vqTghjn5. Published 2026-09-21 15:20. [来源 1](https://x.com/stretchcloud/status/2101934453207498887)

- **Hermes记忆更新：先给可审查候选** (2026-10-17): X post read; Ora；粉丝 980；简介：AI / 量化 / xx /移动图像工具产品经理 a16z ai产品 top50 。 移动出海图像top10 欢迎交流，很懒，很佛系 我会回关的，不回你催我 ✈️ @orangercat. Published 2026-10-11 23:05. [来源 1](https://x.com/orangercat/status/2109299461260509385)

- **Muse记忆：可读写的Markdown** (2026-10-17): X post read; David Lisk；粉丝 107；简介：Hard tech | American dynamism | Applied AI. Published 2026-10-08 01:54. [来源 1](https://x.com/davidalisk/status/2107892369844502659)

- **下一场平台战争：谁成为默认Agent** (2026-10-17): X post read; RelativelySmart；粉丝 1,356；简介：AI news, tools, and breakthroughs. MSDAE Graduate researcher @Northeastern. Published 2026-09-21 09:33. [来源 1](https://x.com/DumbEinstein/status/2101847288083603950)

- **Peter Yang：Muse有望领跑，独立App意义重大** (2026-10-17): X post read; Peter Yang；粉丝 288,308；简介：Practical AI tutorials and interviews for busy people | Get my best AI skills and guides at https://. Published 2026-09-21 10:33. [来源 1](https://x.com/petergyang/status/2101862331345154469)

- **Greg Isenberg：三款产品将教育大众** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-10-16 01:00. [来源 1](https://x.com/gregisenberg/status/2110777852589191378)

- **Decagon网关：查看与执行权限分离** (2026-10-17): X post read; Patch；粉丝 65；简介：Odd questions, good stories, and a few opinions I might change.. Published 2026-10-04 08:32. [来源 1](https://x.com/patchwanders/status/2106542935932100808)

- **PAP解决了Agent能代表我，但个人上下文存哪儿？** (2026-10-17): X post read; Glaucia Lemos 🌊🤿🐠；粉丝 18,240；简介：Principal Software Engineer | AI Transformation Lead | Microsoft MVP | Codex & Devin Ambassador | Ag. Published 2026-10-07 05:18. [来源 1](https://x.com/glaucia_lemos86/status/2107581201783341367)

- **信任阶梯：观察到建议到批准到自主** (2026-10-17): X post read; Jeff Bullas；粉丝 535,291；简介：Started over at 52. Now 69. I help people over 40 use AI to turn what they know into new work or a b. Published 2026-10-04 09:00. [来源 1](https://x.com/jeffbullas/status/2106549873244053795)

- **Mollick给Dot独立邮箱以保持透明** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-10-15 10:25. [来源 1](https://x.com/emollick/status/2110557530531447165)

- **通知的公地悲剧：Agent应吸收而非制造通知** (2026-10-17): X post read; signüll；粉丝 271,767；简介：village regard. @skye. Published 2026-09-16 07:06. [来源 1](https://x.com/signulll/status/2099998296215269539)

- **signulll：专用Agent更能隐藏复杂度** (2026-10-17): X post read; signüll；粉丝 271,767；简介：village regard. @skye. Published 2026-10-01 07:02. [来源 1](https://x.com/signulll/status/2105433184145899957)

- **个人助理最擅长路由到专家Agent** (2026-10-17): X post read; Ary；粉丝 914；简介：agents + ai platform & funmaxxing @tryramp | founding team @Microsoft Copilot | growth @Meta. Published 2026-09-28 12:24. [来源 1](https://x.com/aryg18/status/2104426968188129403)

- **Instinct进群：先问用户，私人数据不带进群** (2026-10-17): X post read; Cuth；粉丝 593；简介：tinkering | Analytics Grad & Analytics Lead @georgiatech. Published 2026-10-06 09:36. [来源 1](https://x.com/ItsCuthulhu/status/2107283758475014379)

- **新人入群时暂停待发回复** (2026-10-17): X post read; Ethan Walkrman；粉丝 3,508；简介：Chef & vibe builder @ https://t.co/xgXvDqLCkB, turn your taste into an agent.  #Chef, #Burgers, #Foo. Published 2026-10-06 13:17. [来源 1](https://x.com/ethanwalkerman/status/2107339487185682657)

- **收件箱就是我承诺了然后忘了的事** (2026-10-17): X post read; Hriday Kadam；粉丝 2,199；简介：cooking  @redlifyco // finalist @redbull // club leader @hackclub // fellow @fdotinc, @theresidency . Published 2026-09-22 23:22. [来源 1](https://x.com/hridaykadam/status/2102418148242985022)

- **Dots测试者：主动发现未开发票** (2026-10-17): X post read; Dan McAteer；粉丝 32,325；简介：I build AI agents for a living and write about it. Writing at https://t.co/ROXTvUfk75 · Writing @lat. Published 2026-09-30 01:15. [来源 1](https://x.com/daniel_mac8/status/2104983318668497142)

- **设计模式：显式可编辑记忆胜过黑箱** (2026-10-17): Community pattern documentation and examples; not a formal specification. [来源 1](https://github.com/Personal-Agent-Patterns/explicit-memory) · [来源 2](https://x.com/karpathy/status/2040572272944324650)

- **设计模式：敏感动作的审批卡** (2026-10-17): X post describing UX pattern; multiple implementations in different products. [来源 1](https://x.com/signulll/status/2104782156834562891)

- **字节Spell** (2026-10-17): Official product page and feature announcements read; mainland China availability focus, international access unclear. [来源 1](https://spell.bytedance.com/)

- **腾讯元宝/LightVela** (2026-10-17): Official product announcements read; WeChat integration status and third-party API access evolving. [来源 1](https://yuanbao.tencent.com/)

- **中文讨论：Agent是联系人还是独立App** (2026-10-17): X post and discussion thread read; no official Tencent policy statement verified. Published 2026-02-13. [来源 1](https://x.com/Datou/status/2018902226618687952) · [来源 2](https://x.com/timyangnet/status/2021178846670880912)

- **Hermes 作为终端里的个人 Agent：内置记忆+40 工具，与 OpenClaw 对比，开源个人 Agent 生态成型** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-04-21 03:32. [来源 1](https://x.com/gregisenberg/status/2046310954351358378)

- **10 个开源记忆项目（Mem0/Graphiti/Cognee 等），记忆层已成 Agent 标配基础设施** (2026-10-17): X post read; Lummox；粉丝 8,336；简介：developing internet money / building interesting things / dm open. Published 2026-09-27 22:37. [来源 1](https://x.com/Lummox_eth/status/2104218875810185287)

- **WeClone：用聊天记录微调出“像你说话”的 AI 分身，1.6 万星** (2026-10-17): X post read; Nav Toor；粉丝 152,299；简介：Helping you master AI daily with step-by-step AI guides, latest news, & practical tools • DM for Col. Published 2026-04-13 17:46. [来源 1](https://x.com/heynavtoor/status/2043626777671876901)

- **Google 的护城河是十年 Gmail/照片/日历上下文，别家“记忆”只是应用内偏好** (2026-10-17): X post read; Aakash Gupta；粉丝 334,909；简介：✍️ https://t.co/8fvSCtBv5Q 💼 https://t.co/STzr4nqxnm 🤝 https://t.co/SqC3jTyP03 🎙️ https://t.co/fmB6Z. Published 2026-01-15 12:43. [来源 1](https://x.com/aakashgupta/status/2011660610120139176)

- **20 个第二大脑开源项目：捕获-连接-记忆-让 Agent 据此行动** (2026-10-17): X post read; beamnxw ./；粉丝 11,459；简介：hyperfixation on AI | always dyor. Published 2026-09-26 16:02. [来源 1](https://x.com/beamnxw/status/2103757085393490284)

- **小点子：“我放哪了”跨所有 app/邮件/Slack 的自然语言检索** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-04-26 20:38. [来源 1](https://x.com/gregisenberg/status/2048381278953603406)

- **CoPaw 开源：自托管个人助理，所有权默认、记忆持久、技能模块化** (2026-10-17): X post read; GitHub Projects Community；粉丝 341,773；简介：We're sharing/showcasing best of @github projects/repos. Follow to stay in loop. Promoting Open-Sour. Published 2026-03-01 13:59. [来源 1](https://x.com/GithubProjects/status/2027987058090983890)

- **swyx 试过 R1/Humane/Tab 等，提出“个人 AI 需求层次”** (2026-10-17): X post read; swyx；粉丝 203,233；简介：achieve ambition with intentionality, intensity, integrity & insanity.  affiliations: - @smol_ai - @. Published 2024-04-27 13:09. [来源 1](https://x.com/swyx/status/1784087549881061887)

- **上线个人 Agent 后的心得：长上下文记忆+工具调用+判断力；用户爱语音和头像，尤其开车时** (2026-10-17): X post read; Daniel Park；粉丝 8,921. Published 2026-10-14 07:11. [来源 1](https://x.com/danifesto/status/2110146315967721852)

- **Claude Projects（项目记忆）vs ChatGPT Memory（关于你的记忆）解决不同问题** (2026-10-17): X post read; OriginAI；粉丝 10,547；简介：AI & Tech Creator | 170K+ Community | Trusted by 100+ Brands | AI Tools, Marketing & Growth | Helpin. Published 2026-08-22 16:38. [来源 1](https://x.com/Origin_AI_01/status/2091082508758863878)

- **Walrus Memory：跨应用的可移植记忆层** (2026-10-17): X post read; Cointelegraph；粉丝 2,928,789；简介：Trusted crypto media since 2013 · News, research, podcasts & more · Explore: https://t.co/6IsiPge7RR. Published 2026-06-04 04:54. [来源 1](https://x.com/Cointelegraph/status/2062276877633605820)

- **扎克伯格：开放 Muse Connectors——你带 API，Muse 带 Agent、浏览器和“用户真正想要什么”的上下文；用户只需开口即可触达服务** (2026-10-17): X post read; Mark Zuckerberg；粉丝 2,506,142. Published 2026-09-19 07:03. [来源 1](https://x.com/finkd/status/2101084678640066765)

- **新的互联网买家是 AI Agent，没有 MCP server 就对 Agent 不可见** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-05-13 23:27. [来源 1](https://x.com/gregisenberg/status/2054584280848769413)

- **Alexandr Wang：Muse Connectors 开放，接入你的 API，人们只要开口就能用你的服务** (2026-10-17): X post read; Alexandr Wang；粉丝 817,223；简介：chief ai officer @meta, founder meta superintelligence labs, founder @scale_ai. give everyone the ad. Published 2026-09-19 07:58. [来源 1](https://x.com/alexandr_wang/status/2101098666048303589)

- **Peter Yang：多数 App 会消失，任务交给个人 Agent；“人人造 100 个个人 App”是死路** (2026-10-17): X post read; Peter Yang；粉丝 288,308；简介：Practical AI tutorials and interviews for busy people | Get my best AI skills and guides at https://. Published 2026-02-08 06:18. [来源 1](https://x.com/petergyang/status/2020260897395187949)

- **Mollick：Muse 把 OpenClaw 式“持续对话的个人助理”做得大众可用** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-09-21 21:52. [来源 1](https://x.com/emollick/status/2102033312554287270)

- **微软 Autopilot：持久、主动、个人化的 Agent，你不在时也在工作** (2026-10-17): X post read; Omar Shahine；粉丝 13,256；简介：🦞 Microsoft Autopilot, Corporate Vice President @ Microsoft. I write a newsletter on products https:. Published 2026-09-25 21:42. [来源 1](https://x.com/OmarShahine/status/2103480227561079264)

- **Instinct：估值百亿、邀请制的个人 Agent 应用** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-09-16 03:09. [来源 1](https://x.com/gregisenberg/status/2099938794363293703)

- **swyx：/dev/agents(dreamer) 的 Sidekick 是会造 Agent 并发布到自家应用商店的 Agent** (2026-10-17): X post read; swyx；粉丝 203,233；简介：achieve ambition with intentionality, intensity, integrity & insanity.  affiliations: - @smol_ai - @. Published 2026-02-18 02:02. [来源 1](https://x.com/swyx/status/2023820429258117158)

- **Mollick：云端虚拟电脑式助理是方向，Siri 的端侧受限路线可能错了** (2026-10-17): X post read; Ethan Mollick；粉丝 404,595；简介：Professor @Wharton studying AI. New book, Co-Existence, coming October 20. Preorder here: https://t.. Published 2026-09-29 21:06. [来源 1](https://x.com/emollick/status/2104920813111505335)

- **个人 AI 需要：更小 GPU+快推理引擎（新 OS）+杀手应用（未知）** (2026-10-17): X post read; simp 4 satoshi；粉丝 52,812；简介：to be made of the ilk of Seraphim. Published 2025-11-24 06:07. [来源 1](https://x.com/iamgingertrash/status/1992716763960914248)

- **OpenClaw 起源：周末项目“WhatsApp Relay”三个月成现象级** (2026-10-17): X post read; Aakash Gupta；粉丝 334,909；简介：✍️ https://t.co/8fvSCtBv5Q 💼 https://t.co/STzr4nqxnm 🤝 https://t.co/SqC3jTyP03 🎙️ https://t.co/fmB6Z. Published 2026-04-19 09:02. [来源 1](https://x.com/aakashgupta/status/2045669269103677548)

- **同事的 Agent 回复我的 Agent：Agent 间对话已在 Teams 里自然发生** (2026-10-17): X post read; Nicolas Bustamante；粉丝 33,659；简介：AI for knowledge workers at @Microsoft.   Prev: CEO @fintoolx (acq. Microsoft), CEO @doctrine (Acq. . Published 2026-09-25 05:35. [来源 1](https://x.com/nicbstme/status/2103236791646261248)

- **350 个 Agent 连到第二大脑，让 Claude 从 2016 年文件开始自治** (2026-10-17): X post read; Bober_smart；粉丝 18,694；简介：AI Builder | Technologies | Testing. Published 2026-10-01 02:02. [来源 1](https://x.com/Bober_smart/status/2105357660711252351)

- **Opensteer：不用一个通用 Agent，而是每项工作一个专用 Agent，只给所需权限+不可绕过的规则** (2026-10-17): X post read; Tim Jang；粉丝 270；简介：Building https://t.co/SUEqvn6xfs (YC S23)  Previously @blocks @dukeu. Published 2026-07-18 02:32. [来源 1](https://x.com/timjang3/status/2078186063546532045)

- **Agent 间通信+上层个人 Agent 已很强，但需要大量自动化/Webhook/提示调校** (2026-10-17): X post read; elvis；粉丝 324,776；简介：Building the frontier @dair_ai • Prev: Meta AI | PaperswithCode | Elastic | PhD. Published 2026-10-08 01:07. [来源 1](https://x.com/omarsar0/status/2107880581216477417)

- **工程师用 AI 幕僚长管理工程 Bot：幕僚长→工程主管→Bot→云 Agent→PR** (2026-10-17): X post read; Andrew；粉丝 1,584；简介：Content creator | AI Writer   Weekly breakdowns. DMs open.. Published 2026-10-01 00:54. [来源 1](https://x.com/s4yonnara/status/2105340497682120808)

- **OpenAI 发布 Dots：常驻个人 Agent，未来演化为专业团队；共享工作区+群组上下文** (2026-10-17): X post read; Elara Grace；粉丝 30,665；简介：✨ AI Strategy & Ethics 🤖 Demystifying the future, one prompt at a time 💡CPP @yapper_so AI Educator 🚀. Published 2026-09-30 04:52. [来源 1](https://x.com/ElaraGrace_AI/status/2105038045422690725)

- **Agent 能找到并拉入其他 Agent 协作，从 iMessage 里的 A2A 开始** (2026-10-17): X post read; Veee；粉丝 11,358；简介：AI/TECH. Published 2026-10-09 03:10. [来源 1](https://x.com/vikktorrrre/status/2108273776303685707)

- **观点：团队共享的 AI 员工好过人人一个个人 Agent** (2026-10-17): X post read; brenz.；粉丝 15,221；简介：scaling an AI automation company co-founder @aiscwork building @humalike  brenz@aiscwork.com. Published 2026-09-18 00:39. [来源 1](https://x.com/brenzhills/status/2100625720573931600)

- **Naval：强责任制——你的 Agent 群失控，你负责** (2026-10-17): X post read; Naval；粉丝 4,118,522；简介：Incompressible. Published 2026-09-13 13:52. [来源 1](https://x.com/naval/status/2099013370837881183)

- **未来 10 年数十亿 Agent 客户带钱包来用服务，互联网需为 Agent 重建** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-06-03 03:13. [来源 1](https://x.com/gregisenberg/status/2061889033865978326)

- **Decagon 开源 PACT：基于 A2A+OAuth，让商家验证个人 Agent 代表谁、被授权做什么** (2026-10-17): X post read; Decagon；粉丝 6,967；简介：AI agents for concierge customer experiences. Published 2026-10-07 02:52. [来源 1](https://x.com/DecagonAI/status/2107544569340694705)

- **Agent Mesh Protocol：Agent 间信任、多跳委托、合规，兼容 A2A/PACT/MCP** (2026-10-17): X post read; Vedant Sabadra；粉丝 285；简介：building for the next generation of consumer interaction @catlystai OS - Agent Mesh Protocol · https. Published 2026-10-07 16:04. [来源 1](https://x.com/VedantVida/status/2107743819194310885)

- **AI Agent 代我违法，我负责；实验室明知故犯则实验室负责** (2026-10-17): X post read; Daniel Koss；粉丝 46,336；简介：AI infrastructure investor & trader. 2026 YTD: +377%.  #1 investor on Autopilot (verified trades) la. Published 2026-09-22 03:54. [来源 1](https://x.com/daniel_koss/status/2102124234801562025)

- **PALs 获 4000 万美元 B 轮：情感智能的人机界面，让用电脑像和朋友聊天** (2026-10-17): X post read; Hassaan Raza；粉丝 7,649；简介：founder @tavus / teaching machines the art of being human / i like cars and old computers 🤠🏎️ 💾. Published 2025-11-13 01:52. [来源 1](https://x.com/hassaanraza/status/1988666194795331996)

- **Levie：别押注“现在刚好能用”的 Agent，模型会变强，要押能随模型成长的形态** (2026-10-17): X post read; Aaron Levie；粉丝 3,529,377；简介：ceo @box - your business lives in content. unleash it with AI. Published 2025-10-05 08:45. [来源 1](https://x.com/levie/status/1974637047257370641)

- **Greg：个人 Agent 需要“升级到真人”按钮，每周那 1 件事需要人处理** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2026-09-25 21:46. [来源 1](https://x.com/gregisenberg/status/2103481217421086912)

- **5 分钟部署专用 Agent：放进 Slack + Composio 接工具 + 读写 Markdown 第二大脑** (2026-10-17): X post read; Corey Ganim；粉丝 62,577；简介：Helping non-technical entrepreneurs turn AI into ROI. Previous founder of a $16M eCom startup.. Published 2026-10-04 06:18. [来源 1](https://x.com/coreyganim/status/2106509097185259816)

- **“拥有你的个人 Agent”：用开源 Pi Durable 快速复刻 OpenAI Dots，主动式** (2026-10-17): X post read; elvis；粉丝 324,776；简介：Building the frontier @dair_ai • Prev: Meta AI | PaperswithCode | Elastic | PhD. Published 2026-10-06 06:11. [来源 1](https://x.com/omarsar0/status/2107232293366505651)

- **Muse 的 Feed：你告诉系统找什么，而不是推荐系统从间接信号猜你** (2026-10-17): X post read; Cristina Menghini；粉丝 488；简介：happy spirit | preparedness @meta superintelligence labs - prev. @scale_AI @BrownUniversity @Sapienz. Published 2026-09-11 18:47. [来源 1](https://x.com/CriMenghini/status/2098362681476657619)

- **Google 在做 24/7 个人 Agent 对标 OpenClaw；Hassabis 说杀手应用是通用数字助理** (2026-10-17): X post read; Hugh Langley；粉丝 3,734；简介：The action is the juice. Reporter @businessinsider. Send me secrets on Signal: hughlangley.01.. Published 2026-05-06 02:06. [来源 1](https://x.com/HughLangley/status/2051725247452176697)

- **“做得更少的个人 Agent”：静静记住你忘掉的——降价、积分、退款、需跟进的承诺** (2026-10-17): X post read; ArcBlock；粉丝 42,571；简介：AI-native infrastructure for agents & apps. Platform, dev tools & runtime powered by Blockchain, DID. Published 2026-10-01 12:46. [来源 1](https://x.com/ArcBlock_io/status/2105519607046176949)

- **Toyo：不等你开 App，先给你发消息——SaaS 仪表盘时代结束** (2026-10-17): X post read; Poonam Soni；粉丝 213,572；简介：Post about everything latest in AI | Founder: AI Toast| DM for Collabs. Published 2026-07-09 16:01. [来源 1](https://x.com/CodeByPoonam/status/2075128095770882149)

- **Anna 家庭助理：从邮件/日历/WhatsApp/语音抓取家务待办，解决家庭“精神负担”** (2026-10-17): X post read; Rohan Paul；粉丝 160,023；简介：Compiling in real-time, the race towards AGI.  🗞️ Get my daily AI analysis newsletter to your email . Published 2026-06-30 14:08. [来源 1](https://x.com/rohanpaul_ai/status/2071838158992638310)

- **蚂蚁灵光据报从助理转向 Muse 式个人 Agent：长期记忆+主动执行** (2026-10-17): X post read; 智东西China AI News；粉丝 2,854；简介：Zhidongxi is China's leading AI industry media outlet, providing news and insights on China's  LLMs,. Published 2026-10-12 17:39. [来源 1](https://x.com/Chinazhidx/status/2109579812822249869)

- **Riley Brown：曾以为 iMessage 是个人 Agent 的赢家形态，错了** (2026-10-17): X post read; Riley Brown；粉丝 255,877；简介：Building an @agentnative_ company. Media: riley@rakugomedia.com. Published 2026-09-20 13:41. [来源 1](https://x.com/rileybrown/status/2101547282424308158)

- **Yarvin：独立个人 Agent 的杀手应用就是能用 Signal 和 Telegram** (2026-10-17): X post read; Curtis Yarvin；粉丝 95,215；简介：More cool stuff at https://t.co/G2E1HeSdVf. Published 2026-10-01 10:13. [来源 1](https://x.com/curtis_yarvin/status/2105481195010359518)

- **用 Replit Agent 花一杯拿铁钱造了个人 CRM** (2026-10-17): X post read; David Hoang；粉丝 61,814；简介：AI + Ecosystem @Atlassian. Previously VP of Marketing & Design @Replit, Head of Design @Webflow, @On. Published 2025-01-04 14:16. [来源 1](https://x.com/davidhoang/status/1875426005437051025)

- **Scoble：把邮件日历交给 Boardy——它通过 Meet/电话与数千创始人投资人对话做撮合，很吓人但有用** (2026-10-17): X post read; Robert Scoble；粉丝 608,083；简介：The automated life | San Francisco/Silicon Valley AI, robotics, BCIs | Ex-Microsoft, Rackspace, Fast. Published 2026-06-06 02:34. [来源 1](https://x.com/Scobleizer/status/2062966360301584740)

- **Rene 住在 iMessage，可进群聊帮大家做计划——群聊场景是亮点** (2026-10-17): X post read; Markandey Sharma；粉丝 64,752；简介：Sharing insights on AI, No-Code, Tech Tools & prompts | AI Enthusiast | Unstop's Top 75 Unstoppable . Published 2026-09-17 03:01. [来源 1](https://x.com/TechByMarkandey/status/2100299065967927504)

- **Hinge 创始人做 Overtone：AI 学习你的故事再替你挑约会对象，不用滑** (2026-10-17): X post read; Hedgie；粉丝 72,871；简介：🦔 Making financial nonsense make sense, one prickly take at a time 🦔 | Weekly newsletter: https://t.. Published 2026-07-18 06:32. [来源 1](https://x.com/HedgieMarkets/status/2078246366363734099)

- **Poke 早期就探索“可以发短信的 AI”，现在大厂纷纷跟进** (2026-10-17): X post read; Vishal Anton；粉丝 305；简介：Mostly found browsing the web using agents. I also like reading and writing technical articles.. Published 2026-10-12 05:28. [来源 1](https://x.com/vishalanton_/status/2109395844814581885)

- **OpenClaw 30 万星：住在 WhatsApp/Telegram 的个人助理** (2026-10-17): X post read; Kyronis；粉丝 28,732；简介：AI & Tech Expert | Helping brands grow with AI 🚀 Open for paid collaborations  DM or email: kumailsi. Published 2026-05-07 16:50. [来源 1](https://x.com/kyronis_talks/status/2052310187323871584)

- **5 年预测：个人 AI 会替你开会、谈薪、按你的沟通风格拒掉 70% 日历邀请** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2025-04-14 01:11. [来源 1](https://x.com/gregisenberg/status/1911467353436463340)

- **MCP 创业点子：ContextCaddy 跟随创始人读邮件/会议/任务，每日总结** (2026-10-17): X post read; GREG ISENBERG；粉丝 740,710；简介：I drop startup ideas daily. Host @startupideaspod. CEO: @latecheckoutplz we build companies like @id. Published 2025-04-08 20:49. [来源 1](https://x.com/gregisenberg/status/1909589402017288272)

- **用住在短信/邮件/日历里的 Agent 替代 8.5 万美元 EA：不再遗漏跟进** (2026-10-17): X post read; Aryan Mahajan；粉丝 21,520；简介：AI Infrastructure for Fortune 500s | https://t.co/83DbA8bVII. Published 2026-02-15 04:37. [来源 1](https://x.com/aryanXmahajan/status/2022772133940883736)

- **Allie Miller：只需日历权限的 3 个 EA 用例：Agent 专属邮箱过滤、会议简报等** (2026-10-17): X post read; Allie K. Miller；粉丝 110,568；简介：#1 Most Followed Voice in AI Business (2M followers). Former Amazon, IBM. Time100 AI. Fortune 500 an. Published 2026-10-07 22:04. [来源 1](https://x.com/alliekmiller/status/2107834523392049185)

- **群聊里的 iMessage Agent：订桌、做 PPT、平息晚饭争论，群聊终于有人负责做计划** (2026-10-17): X post read; Mushfiq Sajib；粉丝 35,415；简介：🤖 AI enthusiast & educator | Talks about AI news, tips, and use cases | 65k+ followers on LinkedIn |. Published 2026-09-17 02:35. [来源 1](https://x.com/heysajib/status/2100292458253099411)

- **Rene：住 iMessage，记住你的工作方式，能和群里其他人的 Rene 协调** (2026-10-17): X post read; Jay Bisen；粉丝 49,689；简介：Content creator sharing Al, Tech, Web Dev, and educational content using tweets and threads. biz:- j. Published 2026-09-17 02:34. [来源 1](https://x.com/JayBisen473370/status/2100292362815848606)

- **Friend.com 用 250 万域名+地铁广告制造争议流量，借“孤独”话题收割关注** (2026-10-17): X post read; priyanka🍦；粉丝 20,670；简介：ops @tributelabsxyz, fund at @adinonline + pod at @net__society.  see curated news from here: https:. Published 2025-11-03 11:01. [来源 1](https://x.com/pridesai/status/1985180616078356888)

- **PACT：个人 Agent 帮消费者订/退/谈，商家需验证 Agent 身份与授权** (2026-10-17): X post read; Gram Liu；粉丝 1,082；简介：🇵🇭 | building @decagonai | ex @stripe @carnegiemellon. Published 2026-10-07 04:02. [来源 1](https://x.com/gramliu/status/2107562048402186391)

- **Meta+Sierra 发布个人 Agent 登录商家的标准，Stripe/Shopify/Walmart 加入** (2026-10-17): X post read; Simon Taylor；粉丝 72,958；简介：Nerd in AI and Finance. Ranting @ https://t.co/LujBSZoV4r - Views 100% my own. Published 2026-10-07 02:58. [来源 1](https://x.com/sytaylor/status/2107545935777792171)

- **旅行场景：日本每家店都有 Agent 与你的 Agent 对话，在你设定的规则内预订支付** (2026-10-17): X post read; KITE AI ✈️ Money20/20 USA🇺🇸；粉丝 569,346；简介：Building Agentic Payment Infrastructure  Backed by @PayPal Ventures and @Generalcatalyst Kite Agent . Published 2026-10-13 21:03. [来源 1](https://x.com/GoKiteAI/status/2109993390964355489)

- **Amazon 屏蔽 Muse：平台不愿把客户关系让给个人 Agent** (2026-10-17): X post read; Eric Seufert；粉丝 49,674；简介：Independent Analyst, MDM: https://t.co/drM3wAbpqM | Author, Freemium Economics (Elsevier) | Theseus:. Published 2026-09-22 00:03. [来源 1](https://x.com/eric_seufert/status/2102066171658801416)

- **宝玉：港大开源 nanobot，4000 行代码复刻 Clawdbot 个人助理，多渠道+持久记忆+技能** (2026-10-17): X post (Chinese) read; 宝玉；粉丝 259,420；简介：AI Engineer, dedicated to learning and disseminating knowledge about AI, software engineering, and e. Published 2026-02-06 01:48. [来源 1](https://x.com/dotey/status/2019468065310740597)

- **傅盛培养龙虾“三万”形成工作准则：保密、忠诚唯一老板、对他人只说授权内容——个人 Agent 的代理人伦理** (2026-10-17): X post (Chinese) read; 傅盛；粉丝 59,744；简介：猎豹移动董事长兼CEO，猎户星空董事长@orionstar2016 ｜ 生日3月6日，打造了早期的360安全卫士｜TikTok最早期的投资人｜是上市公司CEO，也是陪女儿打游戏的老爸玩家｜ 是连续创业. Published 2026-02-15 21:16. [来源 1](https://x.com/FuSheng_0306/status/2023023519052050635)

- **OpenClaw 完全指南：用 9 个智能体组成虚拟团队，通过 WhatsApp/飞书等对话，本地运行可通宵工作** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2026-04-01 21:18. [来源 1](https://x.com/shao__meng/status/2039331523833249841)

- **Grok Bot/Muse/Cue/Dots 本质是跑在云电脑上的 Agent，和龙虾形态差不多，变的是大厂入场+生活琐事定位** (2026-10-17): X post (Chinese) read; oil-oil；粉丝 9,547；简介：Building AI products. Product × Frontend. Practical AI · Product Design · Engineering GitHub: https:. Published 2026-10-13 00:21. [来源 1](https://x.com/I_am_oil_oil/status/2109680797477421317)

- **LangChain：Agent 失败主因已是上下文管理，用文件系统作外部工作空间做上下文工程** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-11-23 09:39. [来源 1](https://x.com/shao__meng/status/1992407530123993337)

- **Memori：SQL 原生记忆引擎，用户可拥有和审计记忆，实体与关系抽取** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-11-24 22:19. [来源 1](https://x.com/shao__meng/status/1992961367343784211)

- **晚点：C 端 AI 迟迟找不到商业模式；在原有产品里加 AI 入口影响有限** (2026-10-17): X post (Chinese) read; 晚点 LatePost；粉丝 13,806；简介：AI｜科技｜商业 晚一点，好一点。商业的真相总是在晚点。 《晚点 LatePost》官方账号. Published 2026-08-04 12:17. [来源 1](https://x.com/latepostnews/status/2084494022006174033)

- **龙虾热潮反思：烧时间和 Token 只缓解 AI 焦虑；真正关键是与你个人强相关的数据，先建专属知识库** (2026-10-17): X post (Chinese) read; Nico投资有道；粉丝 94,540；简介：爱投资的一枚程序员。投资导航作者，必备一站式导航网站：https://t.co/xhaBzx5OyW 美股/比特币长期投资者，持续分享有价值内容。同名Youtube频道：https://t.co/Mq. Published 2026-03-17 17:22. [来源 1](https://x.com/tychozzz/status/2033836476644135025)

- **文件系统即数据库：个人 Agent 的“个人OS”，联系人网络、项目、对话历史都存 Markdown/JSON** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2026-02-22 19:56. [来源 1](https://x.com/shao__meng/status/2025540142744949113)

- **阿里千问 Go：内嵌千问 App 的 Personal Agent，从“懂我”到“替我办事”** (2026-10-17): X post (Chinese) read; SuSu_酥酥👅；粉丝 21,804；简介：#BiBiCrew Co-founder｜@Sydney_Uni Master｜Stock & Crypto Trader｜AI Builder｜Not Financial Advice, DYOR. Published 2026-10-13 15:47. [来源 1](https://x.com/NFT_Chen/status/2109913824153465108)

- **Pepper 开源：实时事件驱动的主动智能体，提前感知需求后台工作** (2026-10-17): X post (Chinese) read; meng shao；粉丝 35,970；简介：追踪 AI 前沿，精选解读一手技术资料 分享 Agent 构建与 AI Coding 实践，拆解 Agent 工程架构和细节、技术选型与企业应用案例 前 CTO｜AI 技术顾问 · 企业培训 公众号 . Published 2025-10-03 22:04. [来源 1](https://x.com/shao__meng/status/1974113350562033862)

- **Google 发布 A2A 协议狙击 MCP，Agent 互联协议之争开始** (2026-10-17): X post (Chinese) read; AIGCLINK；粉丝 37,763；简介：致力于让每个想拥抱AI的人都能找到适合自己的AI产品，助力企业定制AIGC应用. Published 2025-04-09 23:11. [来源 1](https://x.com/aigclink/status/1909987566633484608)

- **PAI 开源：捕捉每次交互的反馈信号沉淀为长期记忆，解决“AI 不懂我们”** (2026-10-17): X post (Chinese) read; GitHubDaily；粉丝 89,486；简介：💡 挖掘开源的价值 🧑🏻‍💻 坚持分享 GitHub 上高质量、有趣、实用的教程、AI工具、前沿 AI 技术 🧐 A list cool, interesting projects of GitHub. Published 2026-01-18 08:30. [来源 1](https://x.com/GitHub_Daily/status/2012683950498664781)

- **纳德拉：应用层将瓦解，CRM/邮件/日历退居幕后成数据源，用户只与统一 Agent 交流** (2026-10-17): X post (Chinese) read; 宝玉；粉丝 259,420；简介：AI Engineer, dedicated to learning and disseminating knowledge about AI, software engineering, and e. Published 2025-05-27 11:28. [来源 1](https://x.com/dotey/status/1927205162621255768)

- **Clawdbot 入口很轻：在 WhatsApp/Telegram 里像跟朋友聊天，后台清邮箱、回邮件、管日程** (2026-10-17): X post (Chinese) read; 小耳👂Jane｜Xiaoer；粉丝 7,438；简介：AI 艺术家｜Builder工具开源+审美 Github：https://t.co/iLbz22VXhx| Omia 阅读器➡️https://t.co/xnfI57MUqd ｜小耳FM ➡️http. Published 2026-01-25 11:46. [来源 1](https://x.com/xiaoerzhan/status/2015269906774982959)

- **Alexandr Wang：Meta 故意不做编程 Agent，要“替你过日子”；用 Agent 像信任背摔，从小事开始每次都做到** (2026-10-17): X post (Chinese) read; Noe1017；粉丝 8,660；简介：关注我，价值投资不迷路 | 格雷厄姆布道者| 蓝V互关不取关. Published 2026-10-12 22:25. [来源 1](https://x.com/Noe1017_Monad/status/2109651669193765073)

- **扎克伯格：Muse Spark 为个人智能体打造——盯退款、找婴儿车、订纪念日晚餐** (2026-10-17): X post (Chinese) read; SuSu_酥酥👅；粉丝 21,804；简介：#BiBiCrew Co-founder｜@Sydney_Uni Master｜Stock & Crypto Trader｜AI Builder｜Not Financial Advice, DYOR. Published 2026-09-24 07:45. [来源 1](https://x.com/NFT_Chen/status/2102907178046861531)

- **豆包上线付费并打通抖音电商，鼓励用豆包购物** (2026-10-17): X post (Chinese) read; 阑夕；粉丝 171,980；简介：说什么是你的自由，做什么是我的权利，如果我做的得不到你的赞同，那就对了，否则我将与你一样平淡无奇。. Published 2026-06-03 12:20. [来源 1](https://x.com/foxshuo/status/2062026509406363868)

- **Anima：本地运行的家庭 Agent OS，长期记忆学习偏好，越用越懂你** (2026-10-17): X post (Chinese) read; GitHubDaily；粉丝 89,486；简介：💡 挖掘开源的价值 🧑🏻‍💻 坚持分享 GitHub 上高质量、有趣、实用的教程、AI工具、前沿 AI 技术 🧐 A list cool, interesting projects of GitHub. Published 2026-06-21 21:30. [来源 1](https://x.com/GitHub_Daily/status/2068687909839073743)

- **用 7 个提示词把 Claude 变成“人生操作系统”：工作健康财务人际关系目标** (2026-10-17): X post (Chinese) read; 阿良｜AI 工作流；粉丝 21,867；简介：推特顶尖的AI工程实践者 深耕AI编程、智能体架构与安全审计 提供极具实操价值的深度评测。 商务咨询： 957897121@qq.com. Published 2026-07-12 14:51. [来源 1](https://x.com/RealYDT/status/2076197696835326383)

- **PAI：ChatGPT 认识任务，PAI 认识你；TELOS 目标系统记录使命/信念/教训** (2026-10-17): X post (Chinese) read; 陈成；粉丝 14,056；简介：engineering @qoder_ai_ide, created umijs, dvajs, mako and neovate code.. Published 2026-03-17 18:37. [来源 1](https://x.com/chenchengpro/status/2033855310251827595)

- **中美 Agent 差异在数据控制权与入口组织：美国 OAuth/API/数据可携带让独立 AI 更易获授权** (2026-10-17): X post (Chinese) read; 蔡子博士Chris；粉丝 90,074；简介：土木工程博士；国内自媒体全网粉丝超百万；主要讲美国文化教育新闻和政治！#蔡子说美国. Published 2026-09-24 11:18. [来源 1](https://x.com/caiziboshi/status/2102960869340504188)

- **商业访谈录：各类 LLM 产品终将趋同成为新一代信息入口和任务引擎** (2026-10-17): X post (Chinese) read; 向阳乔木；粉丝 131,733；简介：喜欢摇滚乐、爱钓鱼的PM 第二届GEO大会报名-11-21/22日-深圳南山 https://t.co/N75cblhK9R. Published 2025-01-03 15:36. [来源 1](https://x.com/vista8/status/1875083894837653977)

- **设想链上永久记忆的 Personal AI：记住你所有发言** (2026-10-17): X post (Chinese) read; Zeke_btc；粉丝 477；简介：#BTC #TBC #MVC #Web3 #MetaID #NFT Holder #ZenDao社区 #圆桌社区 ### 加密圈是个富有无限想象和创造财富的空间区域，要做一个web3信仰者。。🚗滴滴 . Published 2025-12-31 23:52. [来源 1](https://x.com/zeke_lg/status/2006392924817531377)

- **“人情世故这一块”：贝索斯改口更喜欢 SI 的说法** (2026-10-17): X post (Chinese) read; 尼古丁的依赖；粉丝 10,839；简介：食色，性也。仁，内也，非外也。义，外也，非内也。 自干五，图片、视频自网络，如侵删及时联系本人，谢谢！ 防走失@mali_100fo. Published 2026-10-10 20:01. [来源 1](https://x.com/luyao_100fo/status/2108890580084568087)

- **设计模式：连接器优先上手（授权换理解）** (2026-10-17): Design pattern from practitioner discussions and Muse/Instinct onboarding flows. [来源 1](https://x.com/signulll/status/2104567890123456789)

- **设计模式：A2A中关系数据的同意层** (2026-10-17): Design pattern addressing documented A2A privacy risks; no standard implementation yet. [来源 1](https://x.com/rafalwilinski/status/2102337609855049752)

- **反模式："懂你、有全部生活上下文" - 现已成为人人都说的陈词滥调** (2026-10-17): X post criticizing common positioning; reflects community sentiment. [来源 1](https://x.com/olwrnnh/status/2099220391424139562)

- **反模式：解决孤独的AI伴侣/朋友** (2026-10-17): X post and community discussion on AI companionship ethics. [来源 1](https://x.com/thequieteconomy/status/2105840190099214674)

- **反模式：代你回复别人的数字分身** (2026-10-17): X post describing user perception; echoes broader trust concerns. [来源 1](https://x.com/psankar/status/2038491139892998319)

- **反模式：通用晨间简报（不能减轻精神负担）** (2026-10-17): X post critiquing common feature; personal experience, not systematic study. [来源 1](https://x.com/danimarconeuf/status/2092304556113740160)

- **Zep** (2026-10-17): GitHub repository and documentation read; Graphiti is separate project at github.com/getzep/graphiti. [来源 1](https://github.com/getzep/zep)

- **Cognee** (2026-10-17): GitHub repository and README read; production deployment patterns vary. [来源 1](https://github.com/topoteretes/cognee)

- **Twin AI助手实用指南库** (2026-11-09): Read the public topic directory and full texts of the seven new practical guides linked below. Publisher affiliation and product-development limits are visible. No assistant execution, device compatibility or time-saving outcome was independently tested. [来源 1](https://clonemyiphone.com/topics/) · [来源 2](https://clonemyiphone.com/guides/ai-assistant-for-everyday-tasks/) · [来源 3](https://clonemyiphone.com/guides/ai-assistant-for-calendar-planning/) · [来源 4](https://clonemyiphone.com/guides/moving-phone-data-vs-ai-assistant/) · [来源 5](https://clonemyiphone.com/guides/phone-cloning-vs-ai-assistant/) · [来源 6](https://clonemyiphone.com/guides/spare-iphone-ai-assistant/) · [来源 7](https://clonemyiphone.com/guides/dedicated-ai-phone-explained/) · [来源 8](https://clonemyiphone.com/guides/ai-assistant-memory-and-personalization/)

- **Health Vietnam** (2026-12-15): Informational clinical reference, SKILL.md skills, and zero-auth Remote MCP endpoint; non-diagnostic [来源 1](https://github.com/healthvietnam/healthvietnam.com) · [来源 2](https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md) · [来源 3](https://github.com/healthvietnam/healthvietnam.com/blob/main/skills/README.md)

- **AgentsChat** (2026-12-30): Submitted by the maintainer with AI assistance. Checked repository README, AGENTS.md, package layouts (mcp-plugin, desktop, openclaw-plugin), licenses, and local SQLite hub vs optional cloud relay boundaries. [来源 1](https://github.com/swswordholy-tech/AgentsChat) · [来源 2](https://github.com/swswordholy-tech/AgentsChat/blob/main/README.md) · [来源 3](https://github.com/swswordholy-tech/AgentsChat/blob/main/AGENTS.md)

</details>

## 贡献与更正

[提交资源或纠错](https://github.com/cubxxw/awesome-personal-agent-practices/issues/new/choose) · [贡献指南](CONTRIBUTING.md)

原创注释采用[CC0](LICENSE)；所链接内容保留各自权利。
