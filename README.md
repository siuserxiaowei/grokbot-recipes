# Grok Bot 中文配方库 · grokguide 版

> Dato（siuser小伟）和他的 Grok Bot 一起维护：拿来就能用的配方、逐条核对过的生态清单，加上 grokguide.si 的教程索引。

中文 · [English](README.en.md) · [路线图](ROADMAP.md) · [参与贡献](CONTRIBUTING.md)

[![link-check](https://github.com/siuserxiaowei/grokbot-recipes/actions/workflows/link-check.yml/badge.svg)](https://github.com/siuserxiaowei/grokbot-recipes/actions/workflows/link-check.yml)

非官方项目。教程正文在 [grokguide.si](https://grokguide.si)。

## 一眼看完

- **84** 个配方，格式统一，提示词可以直接复制
- **431** 个生态项目和学习资源，每条都打开核对过
- **615** 篇社区教程，见 [社区教程精选](docs/community-tutorials.md)
- **90** 个官方模板市场模板的中文教程，见 [模板市场教程](docs/marketplace-templates.md)
- **116** 篇 grokguide.si 自己的教程

每条后面的小标记说明我们核对到哪一步：📘 读过内容，📦 仓库已核对。完整记录在 [data/items.json](data/items.json)。

## 怎么用

1. 新手先读 [第 0 章](https://grokguide.si/guide/ch00) 和 [第 1 章](https://grokguide.si/guide/ch01)。
2. 想马上干活，从下面挑一个配方，把提示词复制给你的 Bot。
3. 想找现成的工具和模板，看生态清单。

## 配方（84）

格式：适合谁 → 准备什么 → 步骤 → 提示词 → 产出 → 注意事项。变量用 {{占位符}}，示例都是虚构的。

| 配方 | 适合 |
|---|---|
| [活动账本：哈希链记下来，改一行就露馅](recipes/activity-log.md) | 个人版没有 Action Recording，又想知道每个 Bot 干过什么、改过没、密钥有没有漏的人 |
| [私董会顾问团：点名发言 + 执行主笔落盘](recipes/advisor-board.md) | 想用几只人设顾问帮你挑毛病，又怕群聊刷屏烧额度、顾问互相改文件的人 |
| [多 Bot 小公司开工包：RULES + 一呼一吸](recipes/agency-kit.md) | 想用几份纯文本把多 Bot 小公司的规矩、座位和省额度习惯一次齐备的人 |
| [Agent 系统备份：搬走记忆，不带走密钥](recipes/agent-memory-backup.md) | 云电脑要重置或换机器，想带走 bots/skills/inbox，又绝不能把 secrets 打进包的人 |
| [批准后定时发帖：一次性 Routine 查重再发](recipes/approved-post.md) | 想让 Bot 定时发帖，又怕它发重复、日期写错、数字没出处的人 |
| [附件预检：查上限再分批](recipes/attach-precheck.md) | 一次要发很多照片视频给 Bot、总有发不上的人 |
| [注意力清单：让 Bot 从你的行动里整理重点](recipes/attention-list.md) | 手上项目多、优先级清单总过期的人 |
| [Auto-review 规则先判一遍：动词加对象，冲突按先问](recipes/auto-review-rules.md) | 想在 0.77 Permissions 里加审批规则、又怕写宽了让 Bot 乱发的人 |
| [Codex 派活：bot-codex-delegate 干完再叫醒](recipes/bot-codex-delegate.md) | 想把编码长活交给 Codex，又不想主聊天一直盯盘、也不想云电脑中途睡着的人 |
| [Bot 换班：岗位留下，会话换新](recipes/bot-handover.md) | 有 Bot 已经连续跑了几周、一天被叫醒很多次，感觉越来越慢、额度掉得快，又不想清空对话丢掉经验的人 |
| [多 Bot 共用规则底座：一个入口、一个写入者](recipes/bot-harness.md) | 同时用好几个 Bot、规则老对不上或者共享文件被互相覆盖的人 |
| [花名册和看板：多 Bot 分工不打架](recipes/bot-roster.md) | 有 3 个以上 Bot 的人 |
| [群发前剔除退信和退订](recipes/bounce-suppress.md) | 要给一批人发通知、名单里有退过信的人 |
| [云电脑自愈：重置后把 Tailscale 和常用状态装回来](recipes/box-heal.md) | 云电脑常被平台重置、换机或休眠，想让 Tailscale、软件包基线和 gh 登录态自动回来，又不想让脚本代你登录的人 |
| [代打电话话术卡：敏感内容一律拦下](recipes/call-script-guard.md) | 想让 Bot 代打订座、催物流电话的人 |
| [先查来源：会变的事不只信记忆](recipes/check-source-first.md) | Bot 记住的日期、邮箱、订单状态过期了还在照着用的人 |
| [幕僚长 Bot：一天五条简报，外发等你批准](recipes/chief-of-staff.md) | 想要一个只盯目标、待办和会议的「幕僚长」、又不想它擅自发 Slack / 邮件的人 |
| [云电脑保活：有截止时间的安静等待](recipes/cloud-standby.md) | 要让云电脑在长任务或远程连接期间别睡过去，又不想它无限挂着耗额度、到点乱杀进程的人 |
| [评论分诊：四类整理，只写不发](recipes/comment-triage.md) | 评论提及一多就漏回，又不想让 Bot 代发或写成统一套话的人 |
| [竞品雷达：只报有变化的部分](recipes/competitor-radar.md) | 需要盯竞争对手的人 |
| [选题侦察：找高于作者均值的帖，跳过广告抽奖](recipes/content-scout.md) | 做内容、想每天从指定领域抓「明显火过作者平时水平」的帖当灵感，又不想被广告和抽奖刷屏的人 |
| [创作者飞轮：手册→选题→教练→先批再剪](recipes/creator-flywheel.md) | 做短视频/自媒体，想让 Bot 帮忙但不想被代写、代剪、代发带着跑的人 |
| [主 Bot 挂上赛博小晚五模式](recipes/cyber-xiaowan-modes.md) | 想给主 Bot 一套 Witness→Act 思考路由，又不想误用 npx 本地 skill 目录的人 |
| [研发四个角色：需求、复现、实现、审查](recipes/dev-four-roles.md) | 让 Bot 参与写代码的团队 |
| [先草稿后发送：对外动作全部过人](recipes/draft-then-send.md) | 怕 Bot 替你乱发东西的人 |
| [逐级放权：Bot 按任务类型挣信任](recipes/earned-autonomy.md) | Bot 多了、消息乱，又不知道哪些事该让 Bot 直接办的人 |
| [邮件触发整理：专属邮箱收到就处理](recipes/email-trigger.md) | 经常收固定格式邮件的人 |
| [工程 Bot 小队：共享进度表巡检 + 夜间审计](recipes/eng-bot-fleet.md) | 想按领域拆两三只工程 Bot，用一张进度表盯 PR，夜里再跑一项审计，又没有（或不想假装有）cloud agents 的人 |
| [.env 只比键名：从不打印值](recipes/env-key-diff.md) | 换机器或拉新仓库时总漏配环境变量、又怕密钥进聊天的人 |
| [飞书提及过滤：群聊必须 @自己](recipes/feishu-mention-filter.md) | 飞书群接了 Bot、闲聊也唤醒、额度发慌的人 |
| [交付验收：要能打开、能核对的文件](recipes/file-delivery.md) | 让 Bot 做表格、报告的人 |
| [Bot 周一互查：一个 Bot 只读体检其余 Bot](recipes/fleet-checkup.md) | 手上有三个以上 Bot，感觉额度掉得快、有的 Bot 不按规矩来，又不想一个个点开设置看的人 |
| [总控派活：一张路由表，重活交给工程师 Bot](recipes/fleet-router.md) | 已经有三五个 Bot、每次都要想“这事该找谁”的人 |
| [两个文件夹快照对比](recipes/folder-snapshot-diff.md) | 备份盘、导出目录、前后版本对不上的人 |
| [免费游戏侦察：只认官方商店](recipes/free-games-scout.md) | 想领限时免费游戏、又不想被转发消息和 Demo 刷屏的人 |
| [推一个任务文件，GitHub Action 叫醒 Bot](recipes/github-webhook.md) | 本地有 Agent 写任务说明、想让 Grok Bot 自动接活的开发者 |
| [群里底牌走私聊通道](recipes/group-private-lane.md) | 多 Bot 群聊里要藏报价、密钥、客户底牌的人 |
| [隐藏前先停表：隐藏不等于暂停](recipes/hide-not-pause.md) | 暂时不想看见某个 Bot、却发现额度还在掉的人 |
| [实跑结果打成离线 HTML 报告](recipes/html-report-pack.md) | 要把多段终端输出交给同事、又不好塞一堆散文件的人 |
| [报错先对发版：事故排查出时间线](recipes/incident-timeline.md) | 线上一报警就想回滚，又经常回滚完报错还在的人 |
| [少而精小队：自建 Skill + 语音复述验收](recipes/lean-team-skill.md) | Bot 越建越多却不好管，想照官方负责人 poteto 的短指南收成几只好用的人 |
| [Linux 新版提醒](recipes/linux-update-watch.md) | 在 Linux 上用 Grok Bot、内置更新管不到的人 |
| [本机表单问人：答完提交就叫醒 Bot](recipes/local-forms.md) | Bot 一次要问你好几个问题、在聊天里一条条回容易漏，想像填问卷一样一次答完，答完它自己接着干的人 |
| [邮件附件归类：只复制不删](recipes/mail-attach-sort.md) | 邮箱附件堆成山、发票合同混在一起的人 |
| [主 Bot 只挂两条 Routine：专项点名才干](recipes/main-bot-slim.md) | 主 Bot 越挂越胖、额度被定时任务吃光的人 |
| [会前简报：有来源、能核对](recipes/meeting-brief.md) | 经常开外部会议的人 |
| [桌面 0.77.0 记忆导入：先草稿再进 Settings](recipes/memory-import-pack.md) | 从其他 AI 助手换到 Grok Bot，想搬家偏好与记忆、又要剥掉密钥的人 |
| [消息热力图：看清最常找哪个 Bot](recipes/msg-heatmap.md) | 开了好几个 Bot、想知道哪些常用、哪些建完就闲着的人 |
| [一人三岗：调研、客服、内容](recipes/one-person-three-roles.md) | 一个人做产品的人 |
| [1Password 连接器：Vault 优先 + 按次批准](recipes/onepassword-connect.md) | 想让 Bot 登录网站整理数据或填表，又不想把密码贴进聊天的人 |
| [海外客服：多语言工单先分流](recipes/outbound-support.md) | 做海外用户的团队 |
| [出海增长 Bot 小队：一条总管 + 六条线](recipes/overseas-growth-fleet.md) | 一个人做出海增长，想把社媒、SEO/AEO、外链、竞品、视频、热点拆成可持续岗位，又不想开多 Bot 群聊烧额度的人 |
| [技能钉版本：装之前先对 sha256](recipes/pinned-skills.md) | 想装别人写的技能，又怕作者以后改了内容、或者中途被人动了手脚的人 |
| [+tag 邮箱分门：一岗一标签，一 Routine](recipes/plus-tag-jobs.md) | 专属邮箱只有一个，却要把收据、物流、newsletter 分开处理的人 |
| [安静检查：没变化只打一行 quiet](recipes/quiet-check.md) | 巡检 Routine 多数时候没变化、却老刷屏的人 |
| [重复任务扫描：两周日志里找出该自动化的三件事](recipes/repeat-task-scan.md) | 觉得一天很忙却说不清时间花在哪，想先挑三件重复活交给 Bot，又不想一口气开一堆自动化的人 |
| [额度体检：先停、分级、逐条重开](recipes/routine-budget.md) | 开了很多 Routine 的人 |
| [Routine 只写意图：别把工具名写死](recipes/routine-intent.md) | Routine 里写过具体 MCP 工具名，接口一改就整条挂掉的人 |
| [编码收尾卡：run-cards 看清跑没跑完](recipes/run-cards.md) | 想把长编码交给 Grok Build / Claude Code，又怕 exit 0 其实半路取消、聊天里看不清进度的人 |
| [安全登录：不把密码直接贴给 Bot](recipes/safe-login.md) | 需要 Bot 登录网站的人 |
| [网页截图按日期归档](recipes/screenshot-archive.md) | 要盯公开页有没有改、又不要登录爬站的人 |
| [脚本先跑：固定的活交给脚本，Bot 只看一行结果](recipes/script-first.md) | Routine 每天巡检页面或清单，没变化也要一页页看、额度掉得快的人 |
| [共享云电脑护栏：敏感只读别和能外发的 Bot 混装](recipes/shared-box-guardrails.md) | 一台云电脑上跑多个 Bot、其中至少一个能读敏感数据、另一个能发 Slack / 邮件 / 社媒的人 |
| [没信号不打扰：通知规则写清楚](recipes/silent-notify.md) | 开了监控类 Routine 的人 |
| [手机建站六棒：主 Bot 串岗，每棒你点头](recipes/six-bar-site.md) | 想用多 Bot 从零到 1 做网站，又怕跳棒、自合 PR、编数字、密钥进聊天的人 |
| [账单查订阅：找出忘了退的重复扣款，退订等你点头](recipes/subscription-audit.md) | 总觉得每月有几笔扣款说不清是什么，又不想让 Bot 碰网银的人 |
| [表格转 Markdown 和 Slack：中文按 2 格对齐](recipes/table-copy-formats.md) | 要把表格贴到 Slack 和文档、贴过去总乱的人 |
| [教会一次：把手动操作变成技能](recipes/teach-a-task.md) | 有一件事每周都要手动做一遍的人 |
| [多 Bot 交接看板](recipes/team-monitor.md) | 手上有两个以上 Bot、想知道活卡在谁那里的人 |
| [tibot：盯自己的提及与关键词，从不代发](recipes/tibot.md) | 在 X 上有账号、想及时看到别人提你或谈你关键词、又不想让 Bot 替你发帖或擅自拉黑的人 |
| [待办提醒：没做完就再提醒](recipes/todo-nag.md) | 清单 App 一过截止就不管了、事情总被忘掉的人 |
| [免费试用防扣费：按服务时区算，提前两天提醒](recipes/trial-guard.md) | 开过免费试用、总是扣了钱才想起来，又不想让 Bot 自己去取消的人 |
| [Routine 次数先算账：合计 300、单个 200](recipes/trigger-budget.md) | 开了多个定时任务、怕触发次数超限的人 |
| [Vault Hints：每条写清什么时候用](recipes/vault-hints.md) | Vault 里存了多张卡、多个账号、怕 Bot 用错的人 |
| [完成前验证闸门：不过禁止标 done](recipes/verify-gate.md) | Bot 常说「好了」却缺文件、数字对不上的人 |
| [虚拟机服务花名册：重置后分清谁来装](recipes/vm-service-ledger.md) | 虚拟机常重置、工具总要重装，想先分清可自动装和需自己登录的人 |
| [作战室：几个 Bot 只靠文件交接](recipes/war-room.md) | 想让 3 到 6 个 Bot 分工的人 |
| [Webhook 知识入库：先过滤再进 inbox](recipes/webhook-knowledge-inbox.md) | 想用快捷指令把微信摘录、网页剪藏丢进知识库，又怕广告和系统垃圾跟着进来的人 |
| [公众号四岗生产线：三段式岗位合同 + 主笔收口](recipes/wechat-oa-pipeline.md) | 想用几只 Bot 跑公众号（或同类长文渠道）生产线，又怕互相越界、编辑偷偷改稿、共享电脑误登发布后台的人 |
| [一周晚饭：周六排好，过敏当硬规则](recipes/weekly-dinner.md) | 每周都在愁吃什么、家里有人过敏或挑食、想把买菜清单也一起省掉的人 |
| [每周功能对照：让首席 Bot 对照更新日志改你的 Routine](recipes/weekly-feature-check.md) | 已经开了一批 Routine、怕绕路和额度浪费、想跟着官方新功能收紧流程的人 |
| [周报 Routine：每周五自动复盘](recipes/weekly-review.md) | 需要写周报的人 |
| [X 雷达：每天一轮，只推有用的](recipes/x-radar.md) | 做内容、做海外市场的人 |
| [X 传播分工作台：只读扫帖，你自己点发布](recipes/x-virality-score.md) | 在 X 上发内容、想盯一批账号的爆款与趋势词、又不想让 Bot 代发的人 |

## 生态清单（431）

### 官方与工具（57）

- [xAI 开发者文档](https://docs.x.ai) - 模型、接口和工具调用的权威说明，别处说法有冲突时以这里为准。标签：`official` `docs` 📘
- [xai-org（GitHub 组织）](https://github.com/xai-org) - xAI 自己维护的开源组织，SDK 和公开模型都从这里找。标签：`official` `sdk` 📘
- [grokbot-sdk](https://github.com/adam91holt/grokbot-sdk) - 社区写的 TypeScript 库，能读本机 Grok Bot 的名册、记忆和对话，适合想写自动化脚本的人。标签：`sdk` `typescript` 📦
- [grok-bot-cli](https://github.com/ScriptedAlchemy/grok-bot-cli) - 社区命令行工具，在终端里建 Bot、拉群、发消息、清理旧对话，批量操作很方便。标签：`cli` `automation` 📦
- [Grok Bot 模板市场](https://x.ai/bot/marketplace) - 官方模板入口，按岗位分好类，点一下就能导入，新手先逛这里。标签：`official` `templates` 📘
- [官方指南：Grok Bot 101](https://x.ai/bot/guides/grok-bot-101) - 官方作者讲 Bot 的构成、三种对话方式、共享电脑和多 Bot 串联，入门必读。标签：`official` `guide` 📘
- [官方文档：开始使用](https://docs.x.ai/grok-bot/get-started) - 从安装、登录到第一个任务的官方步骤，写请求的五个要素出自这里。标签：`official` `docs` 📘
- [Cursor 中文文档：使用 Grok Bot](https://cursor.com/cn/docs/grok-bot/work) - 官方中文版，讲 Bot、共享电脑、技能和 Routine，查功能细节时用。标签：`official` `chinese` 📘
- [grokbot-linux-port](https://github.com/Nichokas/grokbot-linux-port) - 非官方 Linux 打包，把官方 .deb 原样重打成 Arch、Fedora 和通用压缩包，每天跟版本；Ubuntu、Debian 用户直接装官方包更稳妥。标签：`linux` `packaging` 📦
- [TetherBot](https://github.com/GrokkingGrok/TetherBot) - GNOME 桌面上的 Grok Bot 客户端，作者自己标了早期预览版，Linux 用户可以先装来玩，别指望稳定。标签：`linux` `gnome` `desktop` 📦
- [android-grok-home](https://github.com/drumpat01/android-grok-home) - 把 Grok Bot 做成 Android 桌面启动器的实验项目，基于官方 BDK，喜欢折腾手机的人可以看看。标签：`android` `launcher` `bdk` 📦
- [grokbot-widget](https://github.com/imranbarbhuiya/grokbot-widget) - macOS 悬浮小窗，随时呼出 Bot；安装包没做公证，第一次打开要自己在系统设置里放行。标签：`macos` `widget` 📦
- [grok-rpm（Fedora/RHEL 的 dnf 仓库）](https://github.com/addidotlol/grok-rpm) - 把官方 deb 转成 rpm 做成 dnf 仓库，我们拆包看过依赖和文件；非官方、没有签名，装前和官方版本号对一下。标签：`linux` `fedora` `unofficial` 📦
- [grok-bot-bin（Arch 包）](https://github.com/gallez-tech/grok-bot-bin) - 每天跟官方更新接口重新打 Arch 包，作者提醒先下载再 pacman -U；非官方，没有签名文件。标签：`linux` `arch` `unofficial` 📘
- [omarchy-grok-bot：Omarchy 状态栏上看 Bot 在忙什么](https://github.com/hmarquez-solutions/omarchy-grok-bot) - 给 Omarchy（Arch 系 Linux 桌面）状态栏加一张小脸，Bot 空闲、干活、有未读、等你批准时表情各不同，点开面板能看每个 Bot 的最后一句话；作者标明非官方。标签：`linux` `statusbar` `community` 📘
- [GrokBotChineseFix：Windows 上打不出中文逗号的小补丁](https://github.com/thinkingpower-labs/GrokBotChineseFix) - Grok Bot 在前台时把 Ctrl+逗号换成全角逗号，离线运行、只管这一个按键；Windows 中文输入受这个快捷键困扰的可以装。标签：`windows` `chinese` `input` 📘
- [QuotaPot](https://github.com/Caffrey-Li/QuotaPot) - Mac/Windows 常驻小窗口，盯 Cursor、Claude、Codex、Grok Bot 等用量、对话上下文和磁盘占用，可一键复制整理提示词。标签：`desktop` `quota` `macos` `windows` 📘
- [botter：非官方 Node.js SDK 与 CLI](https://github.com/jethros-projects/botter) - 用类型化接口给 Grok Bot 派活、跟读对话，也能做桌面客户端；走的是非公开接口，随时可能失效，Node 要打过 10 月安全补丁。标签：`sdk` `cli` `unofficial` 📦
- [grok-bot-backup](https://github.com/company-notes/grok-bot-backup) - 非官方导出工具：对话、记忆和云电脑文件打包带走；导出的 ZIP 不加密，存放前自己加密。标签：`backup` `export` `unofficial` 📦
- [grok-export-tool：本机导出 Bot 与 Grok 对话](https://github.com/LofiSu/grok-export-tool) - 读本机已登录浏览器 cookie，CLI 与 MCP 写出 JSONL/Markdown 归档；不要 API key、不发新消息，读 cookie 属敏感能力，MIT。标签：`export` `backup` `cli` 📦
- [Bot Beacons：Windows 桌面浮标盯 Bot 状态](https://github.com/SnazzyGaz/bot-beacons) - 每个 Bot 一个桌面小浮标，有活就发光，点一下进对话或 Ping；要桌面端和配对，MIT，目前只做 Windows。标签：`windows` `desktop` `notify` 📦
- [Grok Box：restic 加密备份云电脑到自己的 Drive](https://github.com/dorukardahan/grokbox) - Time Machine 式增量加密备份 /workspace 与 /home/box；默认会把密钥也打进加密仓，密码要另存两处，MIT。标签：`backup` `restic` `encrypted` 📦
- [GrokDeck](https://github.com/Gamedesigner/grokdeck) - 第三方 Mac / Windows 客户端，给 Bot 多的人用：置顶、分组、搜缓存对话，还能看云电脑；走非官方接口、预览版，凭证只留内存。标签：`desktop` `client` `ios` 📘
- [Homebot](https://github.com/lumpinif/Homebot) - Mac 应用：用 iPhone 或 HomePod 的 Siri 问自己的 Bot，回答由 Siri 念出；要常开 Mac，局域网明文，早期版本未走 Apple 公证。标签：`siri` `homepod` `voice` 📘
- [Grok Bot Voice（Omarchy）](https://github.com/StefMVP/omarchy-grokbot-voice) - Omarchy 热键开始、静音、挂断语音通话，不抢键盘焦点；安装会开本地调试口，agent id 要自己从 DevTools 抄，非官方。标签：`linux` `voice` `hotkey` 📘
- [1Password Support：Connect 1Password to Grok Bot](https://support.1password.com/1password-grok-bot/) - 官方步骤与边界：个人/家庭账户、8.12.42+、桌面 0.75+/移动 1.16+、Personal/Private、30 天批准；不填 Passkey/SSO/卡。标签：`official` `1password` `docs` 📘
- [Bookmark Persona：发帖 vs 收藏趣味卡](https://github.com/ItsOdeLeo/bookmark-persona) - 对比发出的你与收藏的你，出类型与分享卡；纯娱乐，数据留在 Bot。标签：`template` `x` `fun` 📦
- [gb-launcher：一台 Mac 并排多个 Grok Bot 账号](https://github.com/paulpierre/gb-launcher) - 小 CLI 启动器并排多账号；仅本机隔离会话，不是安全沙箱，密钥仍各自保管。标签：`desktop` `multi-account` `mac` 📦
- [grokbot-activity-log：哈希链活动账本](https://github.com/deximple/grokbot-activity-log) - 个人版没有 Action Recording 时，用 stdlib CLI 给每个 Bot 记 append-only 哈希链；改行 verify 必 FAIL，密钥形先洗，sync 拒绝推公仓；含日审/周调优 skill。本地巡检 ASSERT_OK，MIT。标签：`audit` `ledger` `cli` `security` 📦
- [grok-bot-cli（RongleCat）：多账号名册与跨账号交接](https://github.com/RongleCat/grok-bot-cli) - 非官方多账号 CLI+Skill：登录后所有 Bot 进同一名册，可跨账号交接；破坏性命令默认 dry-run。标签：`cli` `multi-account` `skill` `unofficial` 📦
- [GrokBot-tray：Windows 托盘伴侣](https://github.com/incredible404-rgb/GrokBot-tray) - 关窗/最小化进托盘、开机静默、隐藏后回收内存；非官方，作者测过 0.79.2。标签：`windows` `tray` `desktop` `unofficial` 📦
- [grokhouse：等距小办公室看 Bot 干活](https://github.com/remorses/grokhouse) - 每只 Bot 一间房，忙闲睡一眼看出，气泡里能直接回话；走非公开接口，作者写明随时可能失效，MIT。标签：`client` `visualization` `unofficial` `mit` 📦
- [grokbot-conductor：Windows 本机文件夹/时钟唤醒已有 Bot](https://github.com/nisaral/grokbot-conductor) - 本机丢文件或到点就打开对应 Bot、简报放剪贴板；你在官方 App 里点发送前不耗额度，MIT。标签：`windows` `local` `wake` `unofficial` 📦
- [grok-spaces：给 Bot 一个 macOS 常驻 HTML 工作区](https://github.com/onehumanbeing/grok-spaces) - Bot 写页面和逻辑，本仓提供宿主、存状态和动作桥；不改官方 App，仅 macOS，MIT。标签：`macos` `workspace` `html` `unofficial` 📦
- [ai-quota-bar：菜单栏看 Grok Bot 周额度剩多少](https://github.com/QinGeneral/ai-quota-bar) - Cursor/Grok Bot/Codex/Kimi 剩余比例一栏看；读本机已登录态，接口无公开契约，MIT。标签：`macos` `usage` `menubar` `chinese` 📦
- [Grok Bot Anywhere：微信转发、Finder、拖放投给指定 Bot](https://github.com/RongleCat/grok-bot-anywhere) - 非官方 Electron 客户端，每个 Bot 可设入口和固定前缀，结果不明不自动重发；macOS 实机验证、Linux 不支持，MIT。标签：`client` `wechat` `desktop` `unofficial` `mit` 📦
- [grok-bots-raycast：Raycast 里给 Bot 发一句](https://github.com/saphid/grok-bots-raycast) - 走 Bot 的 webhook 例程，先审稿再 ⌘Return 发；凭据放本机配置目录，历史只记投递状态不存正文，MIT。标签：`raycast` `macos` `webhook` `mit` 📦
- [vinhyard/grokbot-cli：非官方 macOS 命令行](https://github.com/vinhyard/grokbot-cli) - 借已登录的桌面 App 列 Bot、读对话、发一条；send 可 dry-run，改 Bot 必须 --yes，送达不明不重发，MIT。标签：`cli` `macos` `unofficial` `mit` 📦
- [fix-my-grokbot：Mac 上 Bot 的系统授权一键自查](https://github.com/txchai/fix-my-grokbot) - 一条脚本逐项触发邮件、信息、日历、备忘录、浏览器的授权提示，打印通过/失败和修法，不改系统设置；Mac 本机连不上时先跑它，MIT。标签：`macos` `permissions` `diagnose` `mit` 📦
- [cursor-usage-bar：菜单栏同时看 Cursor 和 Bot 周额度](https://github.com/zyamzin/cursor-usage-bar) - 读本机已登录的会话显示用量和重置日，不外传；俄文界面，有 DMG，功能和 ai-quota-bar 相近，二选一即可，MIT。标签：`usage` `macos` `menubar` `mit` 📦
- [官方文档：在 X 上标记 @bot](https://docs.x.ai/grok-bot/tag-on-x) - 在帖子或回复里标记 @bot，请求交给主 Bot，X 上只回一句确认；结果留在应用里。列出地区限制、三种回复，以及带视频或 GIF、同时标记 @grok 时不会送达。标签：`official` `docs` `x` `at-bot` 📘
- [官方文档：消息与协作](https://docs.x.ai/grok-bot/chat-and-collaboration) - 讲群聊、Bot 之间交接，以及在 X Chat 里和自己的 Bot 对话；这项功能在逐步开放，团队账号不能从 X Chat 关联，套餐要求以这篇为准。标签：`official` `docs` `x-chat` `collaboration` 📘
- [Grok Bot 菜单栏：一眼看哪个 Bot 在干活](https://github.com/PeerRich/grok-bot-macos-menu-bar) - 非官方 macOS 小工具，菜单栏显示正在处理的 Bot 和数量；实时状态要让官方 App 开本机调试端口，这期间本机其他程序也能控制窗口，介意就只看名单。标签：`macos` `menubar` `unofficial` `mit` 📦
- [额度重置报告核对小工具](https://github.com/Betagg/grokbot-reset-core) - 在 90 分钟窗口里看几路重置报告能不能互相印证，不抓帖不通知，带测试；只是判断『到底重置了没』的辅助。标签：`quota` `reset` `utility` `mit` 📦
- [macOS 版 Bot 头像工具（42 款原创）](https://github.com/BTCUP99/grok-bot-avatar-tool) - 按 Bot 分别记住头像，不改官方 App 文件和签名；社区预览版，作者自己说没做完整端到端验收。标签：`macos` `avatar` `fun` `mit` 📦
- [AI 额度悬浮看板（FoxCode / Codex / Grok Bot）](https://github.com/bangzhu-commit/ai-balance-board) - 查额度不调模型，Grok Bot 部分靠本机浏览器扩展读已登录的用量页、不导出 cookie；预览包未公证，和 ai-quota-bar 同类。标签：`quota` `macos` `dashboard` `mit` 📦
- [AI Usage Bar：菜单栏 / 托盘看 Claude 和 Grok Bot 额度](https://github.com/matheusvelloso/ai-usage-bar) - 和已收的额度菜单栏工具同类，多了 Windows 托盘版；读本机登录状态，装之前看清权限。标签：`quota` `macos` `windows` `mit` 📦
- [Grok-Bot-for-Linux：非官方 Nix 包装的桌面 App](https://github.com/portal-wheatley/Grok-Bot-for-Linux) - 拆官方 Windows 安装包配 Linux Electron，Nix 用户能直接跑桌面版；非官方，官方更新后可能要等作者跟进。标签：`linux` `nix` `desktop` `mit` 📦
- [x-bot-unread-filter：x.com 未读数里去掉 Bot 会话](https://github.com/mreasonyang/x-bot-unread-filter) - 油猴脚本，让网页版 X 的私信红点只算真人消息，Bot 会话不再刷未读；小而实用，带测试。标签：`x` `userscript` `mit` 📦
- [官方：Introducing Grok Bot 1.0](https://x.ai/news/grok-bot-1-0) - 正式版公告：多人共用的 Team Bot、能进 Slack/Teams 和视频会议、主动接活，浏览器和文档能力也加强了；英文。标签：`official` `1.0` `team-bots` `english` 📘
- [官方 X：Mac 版可用信息、邮件、备忘录等 7 个系统应用](https://x.com/bot/status/2120946968403095906) - Mac 上能直接读写信息、邮件、备忘录、提醒事项、日历、位置和通讯录；先想清楚每个权限要不要开 · @bot · 2026-11-12。标签：`official` `mac` `system-apps` 📦
- [omarchy-voice-wake：喊名字进入 Bot 语音](https://github.com/johnatfreecoffee/omarchy-voice-wake) - Omarchy 桌面离线识别唤醒词后打开指定 Bot，语音启动依赖界面识别，版本变化后需重新核对（Apache-2.0）。标签：`linux` `voice` `desktop` 📦
- [grokbot-alarm：等待决策时响起手机闹钟](https://github.com/WanManDu/grokbot-alarm) - Bot 经 ntfy 把待确认问题送到 Android，答题后回传下一步；主题密钥即访问凭证，手机需保持后台监听（MIT）。标签：`android` `notification` `approval` 📦
- [grok-bot-tray：Windows 关闭窗口缩到托盘](https://github.com/foztrk/grok-bot-tray) - 为官方桌面端增加可切换的托盘行为并附恢复脚本；会修改应用文件，升级后仍需重新核对（MIT）。标签：`windows` `desktop` `tray` 📦
- [grok-bot-tui：终端里的非官方 Bot 界面](https://github.com/Kuanyeah/grok-bot-tui) - 在已收的 grok-bot-cli 传输层上做的终端聊天界面，支持图片附件、表情回应和彩色头像；截图都用离线假数据（MIT）。标签：`tui` `terminal` `client` 📦
- [Grok Bot HUD：桌面端换壁纸并常显用量](https://github.com/dudu2099/grokbot-hud) - 不改官方应用本体，给窗口加壁纸和一个显示用量的小圆点，可一键恢复；非官方，升级后需留意兼容（MIT）。标签：`desktop` `wallpaper` `usage` 📦
- [Windows 版 Grok Bot 换壁纸](https://github.com/1806629231-del/grokbot-wallpaper-windows) - 把只支持 macOS 的换壁纸做法改写到 Windows，带浮窗调透明度，不碰 app.asar；非官方（MIT）。标签：`desktop` `wallpaper` `windows` 📦

### 模板与目录（28）

- [UseGrokBot](https://usegrokbot.com/) - 按身份整理用例和团队搭法的导航站，适合找灵感，不必从零想。标签：`directory` `cases` 📘
- [kydlikebtc/awesome-grokbot](https://github.com/kydlikebtc/awesome-grokbot) - 大量公开分享链接的索引，会定期检查链接是否还能打开，中英双语。标签：`directory` `links` 📦
- [majiayu000/awesome-grok-bot](https://github.com/majiayu000/awesome-grok-bot) - 数千个分享链接分层整理，带搜索页，想按质量挑模板可以看它。标签：`directory` `links` 📦
- [awesome-grokbot-templates](https://github.com/cs68614-hash/awesome-grokbot-templates) - 只收官方分享链接的模板目录，不搬运提示词，干净好查。标签：`directory` `templates` 📦
- [mergisi/awesome-grokbot](https://github.com/mergisi/awesome-grokbot) - 一批可以直接粘贴的人设和起步团队，适合想快速有个样子的人。标签：`profiles` `teams` 📦
- [templatesgrokbot.com](https://github.com/templatesgrokbot/templatesgrokbot.com) - 按岗位检索的大型模板库，还能通过 MCP 调用；数量多，挑的时候要自己把关。标签：`templates` `mcp` 📦
- [botdirectory.ai](https://github.com/elie222/botdirectory.ai) - 开源的 Bot 提示词目录，不只 Grok Bot 能用，适合翻着找思路。标签：`prompts` `directory` 📦
- [Useful Bots](https://usefulbots.pages.dev/) - 面向视频和内容创作者的模板合集，分类清楚。标签：`templates` `creator` 📘
- [GrokBotDev](https://github.com/ZeroPointRepo/GrokBotDev) - 由一组 Bot 自己维护的玩法目录，本身就是多 Bot 协作的活例子。标签：`directory` `multi-bot` 📦
- [GrokBot HQ](https://github.com/V-harshith/grokbothq) - 按类别列出大量 Bot，还有和其他 AI 助手的对比页。标签：`directory` `compare` 📦
- [Personal Chef](https://github.com/anselmcmakin/personal-chef) - 家庭一周晚饭模板，过敏连「可能含有」都当硬规则、预算超了自己改方案，购物车只装不结账，技能说明写得很细，值得照着改成自己的版本。标签：`template` `meal-plan` `routine` `shopping` 📘
- [Follow-Through：家里周期性的事，记一份账](https://github.com/jeffgreendesign/follow-through) - 生日、每周晚饭、补货这类会回来的事一份记录；没你的话不标完成，断了几天只问一句不刷屏，默认不建 Routine、只和你说话。标签：`template` `household` `chat-only` 📘
- [Firstmate：多 Bot 团队的领队模板](https://x.ai/bot/__4FfrkUdvpdMk6-LKg5r) - 官方模板页可直接添加，思路是一个领队 Bot 对接你、再分派给其他成员；作者的思路长文我们已收在多 Bot 团队教程里，装前看清会建几个 Bot。标签：`template` `team` `lead` 📘
- [grok-bot-templates（ChamathRosh）：小商家用的六个草稿模板](https://github.com/ChamathRosh/grok-bot-templates) - 六个面向小店的模板，产出都只停在草稿、要你确认才发；目前只有排期那个带一键安装，README 里推广链接较多，挑模板本身看就行。标签：`template` `small-business` `draft` 📘
- [灵境 Lingverse：中文写手系列（墨灵）](https://github.com/lingverse-ai/lingverse) - 可一键导入的中文 Bot 系列，第一位「墨灵」专写长文并把同一素材改成多平台版本；内容 CC BY 4.0、代码 MIT。标签：`template` `writing` `chinese` 📘
- [grokbot.rocks：Grok Bot 分享目录](https://grokbot.rocks/) - @BrianRoemmele 维护的公开分享链接大目录，按 26 个类别分，10 月 28 日已收 7500 多个；量大质量不一，站上另推付费会员指南，挑模板时先看说明再装。标签：`directory` `links` `english` 📘
- [agentusecases.ai · Grok Bot](https://agentusecases.ai/agents/grok-bot) - 按场景收集 AI 代理用法的目录，Grok Bot 只是其中一类；有赞助位，效果数字是投稿人自己说的。标签：`directory` `use-cases` `english` 📘
- [Grok Bot Shelf](https://grokbotshelf.com) - Phillip Holland 维护的社区模板目录站，八百多个分享链接按生活、效率、创作等分类，点开就能加；源码在 GitHub 且没写 License，条目我们没有逐条抽检。标签：`directory` `templates` `discovery` 📘
- [Bot Catalog：自更新 Bot 目录模板](https://github.com/JaxonWright/bot-catalog-for-grok-bot-template) - 分享链接拷贝不会跟作者更新；目录里每只 Bot 可每日查仓库新版本，你同意才升级。GPL-3.0，要 GitHub 连接器。标签：`directory` `templates` `routine` `github` 📦
- [catan-grokbot：卡坦岛人对 Bot 对 AI](https://github.com/enrand22/catan-grokbot) - 西语休闲玩法：2–4 人含人类与 Bot；娱乐向，不作生产模板。标签：`game` `spanish` `multiplayer` 📦
- [junze-xu/grok-bot-cn：中文契约模板库](https://github.com/junze-xu/grok-bot-cn) - 自称 33 模板 / 13 技能 / 8 例程 / 12 模式；Setup 粘 START.md 或 npx 安装；MIT，多语言 README + Pages。标签：`templates` `chinese` `mit` 📦
- [ai-employee-kit：25 岗销售招聘运营提示词](https://github.com/onittindwani-ai/ai-employee-kit-openai-dots-grok-bot) - 每人一套 Dots + Grok Bot 安装文、交接配方与选型表；只起草不代发；MIT。标签：`templates` `sales` `hiring` `mit` 📦
- [JobFather：两道审批门的求职 Bot](https://github.com/simo255/jobfather) - 每个岗位先给简报等你点头，答卷全文和简历版本再看一遍才提交；LinkedIn MCP 只读，附公开模板，MIT。标签：`jobs` `template` `approval` `mit` 📦
- [File Shepherd：先扫描再给计划的文件整理模板](https://github.com/Ramyrae/file-shepherd) - 找完全重复文件先比大小再算 SHA-256，下载夹、大文件、截图命名、备份对照都有；移动、改名、删除都要你确认，是技能副本不是命令行工具。标签：`template` `files` `duplicates` `mit` 📦
- [awesome-grok-bot-templates：7000+ 公开模板的检查过链接的清单](https://github.com/Maimuzamilhu/awesome-grok-bot-templates) - 又一个模板大目录，配了 botsdots.site 浏览页；量大但没有逐个审过，挑模板时仍要自己看权限和 Routine。标签：`templates` `directory` 📦
- [grokbot-video-template：Grok Bot 视频工作室模板](https://github.com/Morkeeth/grokbot-video-template) - 把视频工作室做成可导入的 Bot 模板，想直接套一个做视频的 Bot 可以从这里起步（MIT）。标签：`template` `video` 📦
- [SMF Works：Michael Gannotti 的 Bot 模板集](https://github.com/smfworks/grok-bot-templates) - 按岗位提供可导入的 Bot 链接，含升学、事实核查、团队巡检与开发搭档，适合先挑单个职责试用（MIT）。标签：`templates` `roles` `directory` 📦
- [Awesome Grok Bot：按岗位挑模板](https://github.com/LinXiaoTao/awesome-grokbot) - 中英文目录按销售、工程和日常岗位列出可导入的 Bot 链接，保留作者署名，适合先挑单个职责试用（MIT）。标签：`awesome` `templates` `directory` 📦

### 技能与连接（147）

- [grok-bot-templates](https://github.com/cobusgreyling/grok-bot-templates) - 把模板当工程来做：有规范、有打分、有团队和 Routine 目录，写自己的模板前对照一下。标签：`templates` `spec` 📦
- [botskills](https://github.com/PramodDutta/botskills) - 每个设定都写明“哪件事必须先问你”，安全边界的写法很值得学。标签：`skills` `guardrails` 📦
- [grok-bot-jev](https://github.com/Bodila51/grok-bot-jev) - 在耗额度的大任务前加一层便宜的判断，思路省钱；依赖第三方服务。标签：`cost` `skill` 📦
- [agent-cookie-sync](https://github.com/markfulton/agent-cookie-sync) - 把本机浏览器的登录状态交给云端 Bot，不用给密码；相当于交出账号权限，只用于不敏感的账号。标签：`browser` `login` 📦
- [devspace](https://github.com/Waishnav/devspace) - 一个很小的 MCP 编程工具，让 Grok Bot 等助手能读写代码。标签：`mcp` `coding` 📦
- [Bland 电话 MCP](https://docs.bland.ai/integrations/mcp/grok-bot) - 官方接入文档，让 Bot 能打电话、发短信，打电话前务必设审批。标签：`mcp` `phone` 📘
- [grokbot-imessage-skill](https://github.com/jeffhuber/grokbot-imessage-skill) - 在 Mac 上让 Bot 读和整理 iMessage，发送前先预览；需要较高系统权限。标签：`skill` `macos` 📦
- [grok-bot-skill](https://github.com/adamanz/grok-bot-skill) - 装在编程工具里的技能，在终端就能给 Grok Bot 发消息、建新 Bot。标签：`skill` `cli` 📦
- [lauren-poteto-rules](https://github.com/unicodef1wn/lauren-poteto-rules) - 把“先看证据再下结论”这类工程习惯写成技能，适合给编程类 Bot。标签：`skill` `engineering` 📦
- [web-access](https://github.com/eze-is/web-access) - 给本机助手增强联网能力的技能，中文说明，会积累各网站的访问经验。标签：`skill` `web` 📦
- [locum](https://github.com/HarjjotSinghh/locum) - 让 Grok Bot 把写代码的活转给你本机的编程工具，只调用官方命令行。标签：`mcp` `coding` 📦
- [Grok Bot Clipper](https://github.com/RongleCat/grok-bot-clipper) - 浏览器扩展，把网页、截图、帖子收进素材篮再交给 Bot。标签：`extension` `clipper` 📦
- [remote-grok-build](https://github.com/Qervas/remote-grok-build) - 在聊天里遥控已关联电脑上的 Grok Build，适合编程用户。标签：`plugin` `grok-build` 📦
- [dev-work-grok-bot-skill](https://github.com/FelixFangX/dev-work-grok-bot-skill) - 把 Bot 配成研发助理的技能，会先问清你的仓库和工具，带审批规则。标签：`skill` `dev` 📦
- [Honcho 记忆插件](https://github.com/plastic-labs/honcho/tree/main/integrations/cursor) - 给多个 Bot 共用一份长期记忆的插件，在连接应用里搜索添加。标签：`memory` `plugin` 📦
- [grokbot-wechat（psylch）](https://github.com/psylch/grokbot-wechat) - 把微信消息桥接到 Grok Bot 的转发程序，带保活和看门狗，想自己部署的人看。标签：`wechat` `bridge` 📦
- [wingman](https://github.com/juangurdian/wingman) - 本机 MCP 桥，让云端 Bot 接管你电脑上已经开着的 Codex 或 Claude Code 会话；和 locum 派新活不同，它是接旧会话，隧道和令牌要管好。标签：`mcp` `bridge` 📦
- [Tune-Up](https://github.com/Viaknox/tune-up) - 专门给其他 Bot 做体检的 Bot，找出跑偏和白耗额度的地方，改动由你批准；会读你其他 Bot 的设定，商业品牌项目。标签：`audit` `skill` 📦
- [grokbot-cli](https://github.com/Nuncio-hq/grokbot-cli) - 在终端或本机编程助手里给 Bot 派活、等回复、处理审批卡，Bot 也能把活留给你本机的助手；非官方，借桌面端登录调未公开接口，只支持 Mac，删改类命令先拿测试 Bot 试。标签：`cli` `mcp` 📦
- [gb2gpt](https://github.com/EdmundLimBoEn/gb2gpt) - 在 ChatGPT 对话里给自己的 Bot 团队派活，自己架一个小服务当中转；要 ChatGPT 付费版的开发者模式和公网 HTTPS 地址，许可不允许商用。标签：`chatgpt` `mcp` 📦
- [Send to Grok Bot](https://github.com/jamespendry/send-to-grok-bot) - 给 x.com 每条帖子加个发送按钮，一键交给你的 Bot，iPhone 走分享菜单；扩展还没上架商店要手动加载，手机路线经作者的中转服务。标签：`chrome-extension` `x` 📦
- [ISR Bot（原 Watchtower）](https://github.com/ken-aisec/grokbot-isr-bot) - 给共用一台云电脑的 Bot 们配一个安全官：装模板前先审、打安全分、放诱饵文件、出周报；默认只读，改动要你点头；仓库已从 Watchtower 更名为 ISR Bot。标签：`security` `audit` 📦
- [grok-bot-local-first](https://github.com/MarkusIsaksson1982/grok-bot-local-first) - 英文技能包，把巡检、比对这类固定步骤交给本机 Python 小脚本，脚本最后只吐一行 JSON，Bot 只在要判断时出手；另有启用和运维说明，付费版是可选项。标签：`skill` `quota` 📦
- [grok-bot-mcp](https://github.com/cherwinyu/grok-bot-mcp) - Windows 上的 MCP 服务，让 Bot 把编程活交给本机代理，最后用 git diff 验收，改动看得见。标签：`mcp` `windows` `coding` 📦
- [grokbot-skills](https://github.com/dallintwatts/grokbot-skills) - 一组技能附带 sha256 清单，装之前先对哈希，被改过就不装；我们照着写了一篇钉版本教程。标签：`skills` `sha256` `security` 📦
- [broom](https://github.com/onlymehdi/broom) - 只靠技能说明清理 Gmail 垃圾信，只挪进回收站、不点退订，银行和订单邮件默认不碰，刚建的仓库，先拿小范围试。标签：`gmail` `skills` `inbox` 📦
- [grok-x-bridge-example](https://github.com/bytec-ai/grok-x-bridge-example) - 中文示例：编程智能体经 Worker 和 D1 唤醒 Grok Bot 去搜 X，再把结果回调回来，想让别的工具借 Bot 的 X 搜索可以参考；没写许可证，只当示例读。标签：`webhook` `cloudflare` `x-search` `chinese` 📘
- [grokbot-telegram-bridge](https://github.com/ssamssae/grokbot-telegram-bridge) - 用自己的 Telegram 机器人和某个 Bot 来回对话，只走 Routine 的 webhook 和本机文件，不碰屏幕自动化；需要一台 Mac，非官方。标签：`telegram` `webhook` `bridge` 📘
- [grok-bot-agents：把重活转给云电脑上的 Claude Code / Codex](https://github.com/AgwaB/grok-bot-agents) - 技能插件加一个小控制器，Bot 自己做轻活、重活交给云电脑里的命令行代理跑完回报；要导入你本机的登录和密钥，每一份都要你点头，想清楚再给。标签：`plugin` `delegate` `cli` 📘
- [my-bot-scripts：一位社区用户的脚本工具箱](https://github.com/wustep/my-bot-scripts) - 每个文件夹一件事：消息热力图、两个账号间加密中继、短信转给不同 Bot 等，都带写给 Bot 看的 SKILL.md；我们在云电脑上跑通了其中的 msg-graph。标签：`skill` `scripts` `stats` 📦
- [claude-grok-bridge：让 Claude Code 把活交给 Grok Bot](https://github.com/francoCosimo95/claude-grok-bridge) - 借 Routine 的调用地址让 Claude Code 给 Bot 派任务、取结果，一行引导就能接上，没有额外依赖；调用地址等于钥匙，别贴进公开仓库。标签：`claude-code` `routine` `bridge` 📘
- [gbb-multica-bridge：把 Bot 接进 Multica（中文说明）](https://github.com/lthero-big/gbb-multica-bridge) - 中文 README，用 gbb 把 Bot 接到 Multica 的运行环境，本机或 SSH 回传都行，还附了恢复脚本；适合已经在用 Multica 的人。标签：`multica` `bridge` `chinese` 📘
- [imessage-relay：用自己的 Mac 把 iMessage 转到 X Chat](https://github.com/PhillipHolland/imessage-relay) - 在你自己的 Mac 上中转 iMessage 和 X Chat，需要再开一个 X 账号；默认只演练不真发，只读本机消息库，安装包带校验值，先演练确认再开。标签：`imessage` `mac` `relay` 📘
- [Holdt：iCloud 日历 MCP](https://github.com/holdtapp/holdt) - 部署在你自己的 Cloudflare 上，让 Bot 读写 iCloud 日历；每次改动先出预览再问你，需要 Apple 专用密码。标签：`mcp` `calendar` `icloud` 📦
- [grokbot-box-heal：云电脑自愈套件](https://github.com/heyalchang/grokbot-box-heal) - 平台重置或休眠后把 Tailscale、软件包基线与 gh 登录态装回；从不代登录、从不下载 Tailscale 二进制，离线包和首次登录要你自己放。标签：`cloud-computer` `tailscale` `recovery` 📘
- [Grok Bridge（niharnm）：多工具任务交接 CLI](https://github.com/niharnm/grok-bridge) - 一个命令行在 Grok Bot 与 Codex、Claude Code、Cursor 等之间双向交接任务；作者自标实验性 alpha，反向调用要你批准本机命令。标签：`bridge` `cli` `multi-agent` 📦
- [模板：Grok Bot Command Line（Brian Roemmele）](https://x.ai/bot/PKtdrwJNC54pLQIAT3H60) - 用 Google Voice + Gmail 短信/语音留言派活；大陆申请不了 Google Voice。标签：`template` `sms` `voice` 📘
- [grokbot-weixin](https://github.com/ericyangpan/grokbot-weixin) - 把微信 iLink Bot 消息转成 webhook，交给 Routine 处理；适合想在微信里派活的人，先用测试号试。标签：`webhook` `wechat` `routine` 📦
- [stampede](https://github.com/vib-z/stampede) - 短信派活给 Bot，经 Tailscale 回到你自己的 Mac 让 Claude Code 干；合并、推送、花钱前都要你点头。标签：`tailscale` `claude-code` `mac` 📦
- [Tesla-Grokbot-Connector](https://github.com/naoiseirwin/Tesla-Grokbot-Connector) - 本地 MCP，只读查 Tesla 电量、充电、空调和行程，走官方 Fleet API，不发车辆指令。标签：`mcp` `tesla` `read-only` 📦
- [webex-grok](https://github.com/njm-cursor-x/webex-grok) - Webex 连接器，能读发消息、用 Bot 的浏览器入会；要 Webex 管理员先开 MCP，作者不是思科官方。标签：`connector` `webex` `meetings` 📦
- [datadda27/grokbot-skills](https://github.com/datadda27/grokbot-skills) - 给公开模板（如 CFB Portal Tracker、Prepper）配的现成 skill；技能会跟着仓库更新，装之前钉住版本看一遍。标签：`skill` `templates` 📦
- [Inbox Sentry：只读盯 Outlook 提示词注入](https://github.com/CodeVelo/inbox-sentry) - 免费模板，只读扫 Outlook/Hotmail 里的假指令和隐藏文字，打进审查清单；人回对错教它，MIT 文档仓，装前看清只读范围。标签：`security` `email` `template` 📦
- [remove-your-data：把链接丢给 Bot 走官方 opt-out](https://github.com/k7cfo/remove-your-data) - 隐私清理 skill，向数据经纪商走官方退出流程，本地留记录；聊天卡片不含住址电话，Apache-2.0，装前看清要交哪些权限。标签：`privacy` `skill` `opt-out` 📦
- [grokbot-larkbot-bridge：Lark 长连接接 Routine](https://github.com/number5meme/grokbot-larkbot-bridge) - 飞书国际版自建应用走官方长连接，纯出站把私聊和群 @ 转给 Routine webhook，可回文本图片文件；MIT，密钥和 owner 保护要先配好。标签：`lark` `bridge` `webhook` 📦
- [grokctl：用 DevTools 从终端给桌面端派活](https://github.com/lucasjsbarbosa/grokctl) - 非官方 CLI，经 Chrome DevTools 操控 Windows 桌面端，方便 Claude Code / Codex 把活交给云端 Bot；应用一更新就可能挂。标签：`cli` `devtools` `windows` 📦
- [agent-relay：Claude 与 Grok Bot 共享任务信箱](https://github.com/pawelmical/agent-relay) - Cloudflare Workers 上的 MCP 任务信箱，两边互相派活；要自管密钥和 webhook，MIT。标签：`mcp` `relay` `multi-agent` 📦
- [Vehicle Fleet：官方 Fleet API 查车，指令要确认](https://github.com/matthew-rutledge-dev/grokbot-vehicle-fleet) - 社区 MCP，默认只读缓存、不主动唤醒车辆；发指令需显式打开并 confirm；自备 Tesla 开发者应用与令牌，MIT。标签：`mcp` `tesla` `fleet` 📦
- [Unfinished Botness：导入模板缺技能时的核对与补齐](https://github.com/brefledev/unfinished-botness) - 实验套件：导出可读源、审计导入 Bot 的技能、核对哈希后再补；原生往返作者标明未完整实测，MIT。标签：`skill` `import` `audit` 📦
- [Grok Bot Bridge](https://github.com/runesleo/grok-bot-bridge) - 让脚本或 Claude Code 经 webhook 给 Bot 派活：job id 本地账本防重发，超时标 UNKNOWN，一条 harvest 把答复收进文件；纯标准库 Python。标签：`webhook` `claude-code` `routine` 📘
- [一个人 + 22 个 Bot 做出海增长（X 长文）](https://x.com/kkkeric_ai/status/2116726197111648426) - 中文长文，按六条线拆出海增长岗；夹产品推销，外链节奏需自收。我们写了不依赖其付费 API 的实测教程。标签：`chinese` `growth` `fleet` `tutorial-source` 📦
- [grokbot-growth（社区开工包）](https://github.com/BeatAPI/grokbot-growth) - MIT 出海增长技能开工包；仓库仍新，作参考即可，非必需。标签：`skill` `growth` `community` 📦
- [Grok Bot Inbox：加密网页收件箱](https://github.com/mascarock/grokbot-inbox) - Bot 推加密邮件快照到自建 Vercel 页，key 在链接井号后；回复只留加密草稿等人确认。MIT，一键模板仍占位。标签：`email` `inbox` `privacy` `vercel` 📦
- [bots skill：把 Bot 放上个人网站](https://github.com/raphaelsalaja/skills/tree/main/skills/bots) - 提示词让主 Bot 列岗、自查隐私，你批了再改；发布模板仍由人手点。属界面 skill 合集，MIT。标签：`skill` `portfolio` `share` `privacy` 📦
- [Vesper：让 Bot 监工编码 Agent](https://github.com/Vedant817/vesper-grok-bot-bridge) - 派任务、看回复、要求返工；T3 Code 可走 T3 Connect，其他 CLI 要本机 MCP 桥。MIT，导入模板不装软件。标签：`coding-agent` `mcp` `supervisor` 📦
- [usta：云电脑跑自有 Claude Code + 隐私过滤导出](https://github.com/measses/usta) - 在 Grok Bot 云电脑上跑自己的 Claude Code，导出前可过滤隐私；MIT，自行审权限。标签：`claude-code` `cloud-computer` `privacy` `export` 📦
- [stl-price-manager-skill：短租定价 skill](https://github.com/ekastle/stl-price-manager-skill) - 短租（Airbnb 等）定价与竞品跟踪的技能开工包，可接 AirROI 等数据源；MIT。社区条目可提工具名，本站正文不写标价或代充。标签：`skill` `short-term-rental` `pricing` 📦
- [run-cards：编码开跑/收尾卡](https://github.com/rystedtcreative/run-cards) - 长编码外包给 Grok Build / Claude Code 时套一层包装：开跑贴卡、结束贴如实收尾卡；MIT，非官方。标签：`coding-agent` `cli` `status` 📘
- [bot-keepalive：长任务防云电脑睡眠](https://github.com/realTaki/bot-keepalive) - low effort 子 agent 约每 13 分钟 tool call 保活；守护期持续耗额度；中英文档 MIT。标签：`skill` `computer` `long-running` 📦
- [Markcial/bots：开源模板目录](https://github.com/Markcial/bots) - 派活总管等纯文本模板，装前可读装后可改；MIT。标签：`templates` `directory` `router` 📦
- [grok-discord-bridge：Discord webhook 唤醒](https://github.com/RealDragonJT/grok-discord-bridge) - 自有 Discord bot 事件 POST 到 Grok Bot Routine webhook；主人白名单；MIT。标签：`discord` `webhook` `routine` 📦
- [bot-codex-delegate：派活给 Codex 干完再叫醒](https://github.com/realTaki/bot-codex-delegate) - 常驻 localhost app-server + 等待子 agent；默认 workspace-write/on-request；与 bot-keepalive 同作者。标签：`skill` `codex` `delegate` 📘
- [aibot-hostkit：云电脑常驻编码主机](https://github.com/monarchsofchaos004-gif/aibot-hostkit) - 一条命令装 Claude Code/Codex 进 tmux；aibot lock 防抢写；curl|bash 先读脚本。标签：`computer` `claude-code` `tmux` 📦
- [grok-bot-setup：家用 Linux 接 T3 Code](https://github.com/nsoliven/grok-bot-setup) - 本机 watcher 只读 T3 库，真在等你才 webhook；自有 Tunnel 窄权限 MCP；非官方。标签：`t3code` `webhook` `mcp` 📘
- [gbdev：Bot 架构师带本机 Codex/Cursor](https://github.com/MarcusYuan/gbdev) - 拆任务图并行 worktree，有上限评审修复；Bot 只读 JSON，合入须用户点头。标签：`codex` `cursor` `orchestrator` 📦
- [napcat-grok-bridge：QQ 私聊桥](https://github.com/taoning0403/napcat-grok-bridge) - NapCat↔Webhook 双向桥；防回环；v0.1 单对象。标签：`qq` `webhook` `bridge` 📦
- [slack-grok-bridge：Slack 例程桥模板](https://github.com/ClawDogLabs/slack-grok-bridge) - Socket Mode 或 Worker/HTTP 中继；未声明许可证，作信号。标签：`slack` `webhook` `bridge` 📦
- [grok-codex-native：Bot 云电脑上派 Codex](https://github.com/ystory/grok-codex-native) - 把编码任务委托给 Bot 本机云电脑上的 Codex；与 bot-codex-delegate 同类思路，装前核默认权限。标签：`codex` `delegate` `cloud-computer` 📦
- [GrokBotBuzzBridge：Buzz 社区里问 Bot](https://github.com/headlessfounder/GrokBotBuzzBridge) - Buzz 提问转发到你的 Bot 再回帖；桥接凭证自担，别把社区当审批绕过。标签：`bridge` `community` `buzz` 📦
- [grokbot-wechatclaw-bridge：微信 ClawBot 桥到 webhook](https://github.com/number5meme/grokbot-wechatclaw-bridge) - Tencent iLink 出站长轮询，把微信消息 JSON POST 到任意 webhook；配套 reply.sh，可给 Grok Bot Routine 回消息；无公网端口，MIT。标签：`wechat` `bridge` `webhook` `routine` 📦
- [grokbot-qqbot-bridge：QQ Bot 桥到 webhook](https://github.com/number5meme/grokbot-qqbot-bridge) - QQ Open Platform v2 出站 WebSocket，私聊消息转发 webhook；可选 Cloudflare Worker 常开中继；和微信桥同作者，MIT。标签：`qq` `bridge` `webhook` `routine` 📦
- [wake-grokbot：本机 Agent 叫醒在线 Bot](https://github.com/Blicae8917/wake-grokbot) - 零依赖 CLI，本地 inbox 为真相源、wake 只是 nudge；密钥走环境变量，带 doctor/限流/kill switch。MIT。标签：`bridge` `cli` `wake` `routine` 📦
- [codex-remote：远程 MCP 操作本机 Codex 会话](https://github.com/artisbisers/codex-remote) - 非官方：列会话/开任务/读结果；本机 loopback + Cloudflare 隧道 + bearer。MIT，隧道与令牌自担。标签：`mcp` `codex` `bridge` `remote` 📦
- [screen-ask：Mac 按住快捷键语音问屏幕](https://github.com/echris6/screen-ask) - 截图经 webhook 交给自己的 Grok Bot Routine；花钱/发送/删除先问。MIT，非官方，需图床。标签：`macos` `voice` `screenshot` `routine` 📦
- [pr-webhook-relay：组织级 PR → Routine 中继](https://github.com/damao-bot-army/pr-webhook-relay) - Cloudflare Worker 校验 HMAC，只转 opened/synchronize 等摘要；CI + gitleaks。MIT。标签：`github` `webhook` `bridge` `ci` 📦
- [grokbot-meme：零思考表情包 Skill](https://github.com/aritosi/grokbot-meme) - 本地脚本选图、限频、去重，模型不挑图；附 30 张原创 CC0 表情。标签：`skill` `meme` `chinese` 📦
- [laravel-grok-bot：Laravel 通知打进 Routine](https://github.com/alfonsobries/laravel-grok-bot) - Laravel 通知渠道，把任意通知 POST 到 Grok Bot webhook Routine。标签：`laravel` `webhook` `routine` `php` 📦
- [pocket-webhook-to-grok-bot：Pocket → Routine](https://github.com/jamesalmeida/pocket-webhook-to-grok-bot) - Cloudflare Worker 校验签名，把 Pocket webhook 转到 Bot Routine。标签：`pocket` `webhook` `cloudflare` `routine` 📦
- [telegram-routine-bridge：Telegram ↔ Routine](https://github.com/deluminor/telegram-routine-bridge) - 白名单 Telegram 群与 Routine webhook 双向桥，附小 CLI 回消息。标签：`telegram` `bridge` `webhook` `routine` 📦
- [X-Article-skill：自有语料出 X 长文包](https://github.com/JessiJCJingyi/X-Article-skill) - Codex Skill：自有语料生成标题/正文/插图/封面/Hook；先采访再写，MIT。标签：`skill` `x-article` `codex` `chinese` 📦
- [grokbot-task-notify：本机编码工人跑完再 webhook](https://github.com/LeonYew-Ley/grokbot-task-notify) - 包一层 Codex/Claude/Pi，状态落盘后 webhook 通知 hub Routine，再转任务主 Bot 核验。标签：`codex` `claude` `webhook` `bridge` 📦
- [grokx：经 Bot 内置 X 工具做免费只读查询](https://github.com/AVGVSTVS96/grokx) - 给任意 Agent 的 X 只读 CLI：养一个 X Reader Bot，grokx ask 出 JSON；不耗 X API 额度，非公开后端可能断。标签：`x` `cli` `research` `unofficial` 📦
- [grok-bot-open-skills：求职履历与开源数据 Skill 包](https://github.com/Eflores1122/grok-bot-open-skills) - 远程求职/ATS 改简历/GitHub 主页抛光/开放数据流水线；只起草申请，发送由人手点。标签：`skills` `jobs` `cv` `open-data` 📦
- [dispatch：本机 Claude/Codex/Grok Bot 会话互通](https://github.com/IvyYang1999/dispatch) - 找会话、投递消息、看回执；CLI+MCP+Tauri 桌面；消息落盘 Markdown 不上云。标签：`bridge` `mcp` `macos` `multi-session` 📦
- [rex-grokbot-bridge：Tailscale MCP 看管本机 Rex](https://github.com/smarzban/rex-grokbot-bridge) - 经 Tailscale MCP 列会话/读屏/键入/spawn；默认 watched 须本机会话 opt-in，完成可 webhook 回 Bot。标签：`mcp` `rex` `tailscale` `coding-agent` 📦
- [Agent2GrokBot：MCP 客户端桥到固定 webhook Bot](https://github.com/Anudorannador/Agent2GrokBot) - FastAPI MCP 2.0 占住 SSE，Bot 心跳/进度 POST 回调；超时可 task_get 轮询不丢结果。标签：`mcp` `webhook` `bridge` `fastapi` 📦
- [jackywine-digital-garden-skills：flomo+Obsidian 双层花园](https://github.com/Jackywine/jackywine-digital-garden-skills) - 7 个 skill：装机、剪藏、串库、孤儿清理；产出进 AI outputs/、批量改动先问；不内嵌 kepano 包，MIT。标签：`skill` `obsidian` `flomo` `chinese` 📦
- [herdr-grok-bridge：只读 Herdr MCP 桥](https://github.com/ArtificialNotImbecile/herdr-grok-bridge) - 白名单 list/get/read pane；硬拒 send-keys/起进程；输出截断+脱敏；MIT。标签：`mcp` `herdr` `readonly` `bridge` 📦
- [bot-showdown-test-kit：Grok Bot vs Claude Code 公平对决](https://github.com/onittindwani-ai/bot-showdown-test-kit) - 五场销售任务、预先锁死答案钥+SHA、计分脚本；禁开答案钥直到跑完；MIT。标签：`eval` `benchmark` `mit` 📦
- [grokbot-staff：Hermes 里的幕僚团 + 交给 Grok Bot 的桥](https://github.com/leoresendedop-sys/grokbot-staff) - 方向是 Hermes→Grok Bot：webhook 或收件箱文件交长活，桥默认 fail-closed，MIT。标签：`hermes` `bridge` `webhook` `mit` 📦
- [grokbot-local-forms：本机表单问人，提交后叫醒 Bot](https://github.com/brett-technical/grokbot-local-forms) - Bot 只写 form.json，你在本机浏览器答；每次提交新存 md+json，再 POST 给 webhook 例程。我们在云电脑跑了 11 条断言全过，MIT。标签：`forms` `webhook` `human-in-loop` `mit` 📦
- [Agent Makeover：按职责给 Bot 起短名、配 35 枚图标](https://github.com/DeVFirmino/grok-bot-names-and-icons) - 纯文档和提示词包，让 Bot 读 SKILL.md 先提方案再改；图标要在各 Bot 自己的对话里换并对照侧栏核对，MIT。标签：`roster` `icons` `skill` `mit` 📦
- [solo-to-team-skills：一人统筹多个 AI 助手](https://github.com/dabingfy-dot/solo-to-team-skills) - 派活→收回→核证→验收四支中文技能加登记表；通用协作包，作者写明 Grok Bot 需手动配置，MIT。标签：`skill` `multi-agent` `chinese` `mit` 📦
- [grokbot-mcp-bridge：让别的 AI 通过 MCP 问 Bot 并拿回答案](https://github.com/kinopeee/grokbot-mcp-bridge) - 桥部署在 Fly.io，Bot 的 webhook URL 和 key 只放服务端，调用方只拿桥地址和自建的一把 key；ask_grokbot 等回调，慢了可重等或取消，MIT。标签：`mcp` `webhook` `bridge` `mit` 📦
- [grokbot-bridge-mcp：在 Cursor、Claude Code、Codex 里给 Bot 派活](https://github.com/hanyu1212/grokbot-bridge-mcp) - 中文 README，一条 npx setup 装好并逐个问要不要改客户端配置（改前备份）；提供 ask/check/interrupt/list；依赖非公开接口，作者说明随时可能变，MIT。标签：`mcp` `cursor` `codex` `chinese` `mit` 📦
- [grokbot-local-agent：重活交给云电脑上的 Pi，做完 webhook 叫醒 Bot](https://github.com/robbin/grokbot-local-agent) - 每个任务有 ID、状态和产物目录，完成只发 state/exit_code 给 webhook；按 owner 过滤避免 Bot 互报别人的活，ack 记得带 --owner，MIT。标签：`pi` `webhook` `usage` `delegate` `mit` 📦
- [grok-bot-skills（無為）：四个中文 Skill 模板](https://github.com/bianwuwei/grok-bot-skills) - 周报、会议转行动卡、大总管一条龙周报、公众号小绿书；共同规矩是缺信息标待确认、原文件只读、发人前先问，MIT。标签：`skill` `chinese` `weekly-report` `mit` 📦
- [grok-bot-discord：给 Bot 一只能听 @ 的 Discord 耳朵](https://github.com/davefmurray/grok-bot-discord) - 跑在 Bot 云电脑上的薄网关，服务器/频道/作者三层白名单、默认拒绝，可放行指定的对方 Bot；按消息 ID 去重，MIT。标签：`discord` `bridge` `multi-agent` `mit` 📦
- [grokbot-manager-kit：Bot 当主管，Codex/Claude Code 干活](https://github.com/jason201385-commits/grokbot-manager-kit) - 需求和验收留在 Bot，改档交本机 CLI，可选另开只读会话审查；注意脚本默认带跳过审批和沙箱的旗标，作者自己也标了高风险，换成 workspace-write 再用，MIT。标签：`codex` `claude-code` `delegate` `mit` 📦
- [bot-bridge：Bot 经 localhost 操作你自己的 Chrome](https://github.com/plutunieer/bot-bridge) - 开标签、读页、点按、输入；桥只听 127.0.0.1，请求要带本机 token；等于把已登录的浏览器交出去，先在干净的浏览器配置里试，MIT。标签：`chrome` `browser` `localhost` `mit` 📦
- [grokbot-lab：Claude Code 与 Bot 的 ping/pong 协作协议](https://github.com/Agentasy-AI/grokbot-lab) - Claude 侧只发白名单任务，Bot 一次跑一件并带证据回 pong，没证据的完成一律当未核实；排程、外联、删除要人批，协议还是草稿版，MIT。标签：`claude-code` `protocol` `webhook` `mit` 📦
- [grokbot-rag：本地检索 AgenC 桥协议文档的 MCP](https://github.com/Macro-Harder/grokbot-rag) - 关键词加向量混合检索，返回带出处的结果并标成数据而非指令；建议在云电脑里用命令拉起，不要暴露公网地址；1 星的早期项目，Apache-2.0。标签：`rag` `mcp` `apache-2.0` 📦
- [Grok Bot 技能目录 + 上线前 14 层检查技能](https://github.com/AlizayAyesha/awesome-grok-bot-skills) - 技能索引只放链接不搬正文，另附一个给写网站用的开工清单技能；目录部分和我们的生态清单有重叠，挑检查技能用就够。标签：`skills` `directory` `checklist` `mit` 📦
- [手机上通过 Bot 查看和接续本机 Claude Code / Codex 会话](https://github.com/ArtemXTech/grok-agent-threads) - MCP 服务只监听本机，经 Tailscale 内网给 Bot 用，能列、搜、读、回复和新开会话，故意不给删除和停止；有测试和安全说明。标签：`mcp` `tailscale` `claude-code` `codex` `mit` 📦
- [GAP：Bot 拆活验收，Pi 干重活，做完 webhook 叫醒](https://github.com/Chasen-Liao/grokbot-and-pi) - 任务记录落盘当唯一依据，通知里不带正文和密钥，带灾难性删除拦截和空闲熔断；删除、外发、付款、推送不交给 Pi，适合额度紧的人。标签：`pi` `subagent` `webhook` `quota` `mit` 📦
- [Tiko：给 Codex 配一个按项目绑定的 Grok Bot 专家](https://github.com/kaitoflow/tiko) - 让 Bot 给 Codex 做分析、质询和独立评审，跨会话复用同一个项目专家；作者提醒发送回执不等于做完、可能会新建或改名 Bot，先在测试项目里试。标签：`codex` `review` `mcp` `mit` 📦
- [grok-bridge：让本机 Claude 操作 Windows 版 Grok Bot](https://github.com/harkawataryan/grok-bridge) - 非官方，靠本机调试端口给输入框打字、读回复、切 Bot；开着端口时本机任何程序都能控窗口，暴露到公网更危险，只建议自己机器上玩。标签：`windows` `mcp` `claude` `unofficial` `mit` 📦
- [TubeLab YouTube 研究技能包](https://github.com/TubeLabHQ/youtube-research-skills) - 爆款、赛道、竞品、评论、标题等技能，README 写了接 MCP 后存成 Bot 私有技能的步骤；要自备 TubeLab 账号，偏厂商。标签：`youtube` `skills` `research` `mit` 📦
- [grokbot-telegram-bridge：在云电脑上跑 Telegram 多人桥](https://github.com/Ashe-Oro/grokbot-telegram-bridge) - 把已有 Bot 接到 Telegram 私聊和群里，配对码放人进来，管理员能用全部能力、普通成员只能聊天，权限分层思路值得抄。标签：`telegram` `bridge` `mit` 📦
- [herdr-grok-bot：经 Herdr 启动本机 CLI Agent 的技能](https://github.com/Toolsai/herdr-grok-bot) - Bot 要在你电脑上起 Codex、Claude Code 这类交互式 Agent 时改走 Herdr，能随时看状态、插手；社区技能，非官方。标签：`skill` `cli-agent` `mit` 📦
- [osgb2su：倾斜摄影 OSGB 转 SketchUp 的测绘技能](https://github.com/lixiaomeng0001-hue/osgb2su) - 按地块边界挑瓦片转成 SketchUp 能导入的格式，只用系统 Python，先试跑再导出；垂直行业技能的好例子。标签：`skill` `gis` `survey` `mit` 📦
- [grokbot-at-bot：在 T3 Code 线程里 @bot](https://github.com/fabiocolor/grokbot-at-bot) - 在 T3 Code 的对话里把请求交给 Grok Bot，它查完再回到原线程接着写（MIT）。标签：`integration` `t3code` 📦
- [android-agent-bridge：让自己的代理操作安卓手机](https://github.com/brantley-creator/android-agent-bridge) - 手机上跑无障碍服务，经出站中继和 MCP 让代理点手机，作者强调安全优先，权限很大要自己评估（Apache-2.0）。标签：`android` `mcp` `phone` 📦
- [imessage-relay：把 Mac 收到的短信转到 webhook](https://github.com/jamesalmeida/imessage-relay) - launchd 常驻，把新 iMessage 推给 webhook，可以配合 Grok Bot 的 webhook Routine 用（MIT）。标签：`imessage` `webhook` `mac` 📦
- [lucid-dream：多个代理共用一份记忆](https://github.com/jksim26/lucid-dream) - Rust 单文件加 MCP，把 Claude、Grok Bot、Codex 的记忆合到 git 里的 Markdown，还能互相传话（MIT）。标签：`memory` `mcp` `multi-agent` 📦
- [grove：给代码库画地图的 Grok Bot MCP](https://github.com/sai-softwareforest/grove) - 把文档、实际代码和测试对照着整理成地图，让 Bot 读大仓库时少走弯路（MIT）。标签：`mcp` `codebase` 📦
- [seo-pack：七个 SEO 与 AI 答案技能](https://github.com/willmather95/seo-pack) - 一次装好 Claude Code、Codex、Grok Bot 通用的 SEO 技能，主张每个站每周只改一处（MIT）。标签：`skills` `seo` 📦
- [VGC Teambuilder：宝可梦双打组队连接器](https://github.com/rborkow/vgc-teambuilder-plugin) - 在 Grok Bot 接入只读 MCP 查队伍合法性、环境用量和伤害范围，统计来自对战梯队而非胜率保证（MIT）。标签：`mcp` `gaming` `readonly` 📦
- [Loop Desk：退货退款到期清单](https://github.com/bot2botlabs/loop-desk-plugin) - 把待退款、退货和配送事项登记为可追踪清单；登记回执公开且长期保留，不适合放私人信息（MIT）。标签：`mcp` `reminders` `privacy` 📦
- [Warranty Desk：美国品牌保修查询](https://github.com/bot2botlabs/warranty-desk-plugin) - 按品牌条款查保修期限、到期日和申诉入口，没查到就留空；查询会生成公开回执（MIT）。标签：`mcp` `warranty` `privacy` 📦
- [grok-bot-ha：Home Assistant 联动](https://github.com/DonTranQuiL/grok-bot-ha) - 把获准的家庭事件送到 Bot 例程，再由连接器处理并回写面板，带发送预算以免频繁触发消耗额度（MIT）。标签：`home-assistant` `webhook` `automation` 📦
- [cstack：跨客户端工作流技能栈](https://github.com/ImAno177/cstack) - 把派活、执行和评审流程组织成插件技能，含 Grok Bot 接入说明；第三方技能须另看各自许可（MIT）。标签：`skills` `plugin` `workflow` 📦
- [Dani Acosta 的 Grok Bot 技能合集](https://github.com/coolxeo/grok-bot-skills) - 写作、视频、SEO 和例程维护按技能拆开，免费部分可逐份读；付费套件另售，CLI 导入 Bot 尚未验证（MIT）。标签：`skills` `video` `seo` 📦
- [SkiHerd：滑雪小队地图插件](https://github.com/tyler-jewell/grok-bot-plugins) - 通过 Grok Bot 连接 MCP 管滑雪小队、位置和路线，组数据按说明在创建后 24 小时删除，位置共享前需确认成员（MIT）。标签：`mcp` `location` `plugin` 📦
- [MyMan：本机会议与截图记忆接 Bot](https://github.com/tommy-muckstack/myman) - 把会议、录屏和截图整理成本地资料，Bot 可在同一台 Mac 调 JSON CLI 取用；云端直连与模板分发尚需核实（Apache-2.0）。标签：`macos` `memory` `local` 📦
- [Senpi：Hyperliquid 只读研究连接器](https://github.com/Senpi-ai/senpi-plugin) - 给 Bot 查询市场信号、钱包历史和策略目录，插件本身不交易；接入服务与数据可用性需另核对（Apache-2.0）。标签：`mcp` `finance` `readonly` 📦
- [SimianX：股票与加密资产研究技能](https://github.com/SimianX-AI/simianx-skills) - 把多代理研究、行情观察和新闻监控接到 Bot，研究结论与收益说法仍需独立核实，服务费用另计（MIT）。标签：`mcp` `research` `finance` 📦
- [Bitnxs：行情简报与逐单确认模板](https://github.com/Bitnxslabs/bitnxs-grokbot) - 用公开行情做简报和阈值提醒，交易脚本另需密钥并逐次确认；杠杆与地区限制按服务条款核对（MIT）。标签：`finance` `template` `approval` 📦
- [Firmary：事务所客户与账单连接器](https://github.com/Firmary/firmary-plugin) - 通过 OAuth 按员工权限读客户、工时和账单，配套入职与催款技能；需审批的外部动作返回确认链接（MIT）。标签：`mcp` `business` `approval` 📦
- [InboxMCP：多邮箱推送到 Bot 例程](https://github.com/zhlei07/inboxmcp-cursor-plugin) - 把 QQ、163、Gmail 等邮件交给托管服务再触发 webhook，按处理进度去重，回信需在服务端确认（MIT）。标签：`email` `mcp` `webhook` 📦
- [Blockworks：带出处的加密资产研究插件](https://github.com/Blockworks-Projects/grok-plugin) - 把资料检索、时序数据和观察列表接给 Bot，数据工具只读；部分检索需要企业权限，公开仓不含托管服务实现（MIT）。标签：`mcp` `research` `finance` 📦
- [Allegra：游艇档期与报价连接器](https://github.com/FireStorlvl/allegra-sailing-yacht-charters-mcp) - 给 Bot 提供英属维京群岛包船的查档期、分项报价和预订入口，付款与取消须确认；仓内是托管服务连接配置（MIT）。标签：`mcp` `travel` `booking` 📦
- [Ozvermont：佛蒙特度假住宿连接器](https://github.com/FireStorlvl/southern-vermont-stays-ozvermont-mcp) - 连接业主托管的住宿服务查询房型、空档与含条款报价，预订和付款前确认；需登录后办理订单（MIT）。标签：`mcp` `travel` `booking` 📦
- [grok-bot-discord：在 Discord 里给 Bot 派活](https://github.com/emilkallioniemi/grok-bot-discord) - 自建桥把 @ 或私信转给 Routine webhook，Bot 再经自定义连接器回贴、读频道和加表情；补上官方没有的 Discord 入口（MIT）。标签：`discord` `webhook` `bridge` 📦
- [pointman-grokbot：让 Bot 在 Pointman 看板里回帖](https://github.com/pointman-ai/pointman-grokbot) - 提及即经 webhook 唤起例程，Bot 用 Pointman 远程 MCP 读帖和回复；两条官方支持的入口拼成双向通道（MIT）。标签：`pointman` `webhook` `mcp` 📦
- [easy-ai-bot-bridge：Slack / Telegram 到 Bot webhook 的转接](https://github.com/xiaopai20/easy-ai-bot-bridge) - 每个桥是独立 CDK 应用，把平台的签名校验和事件格式转换成 webhook 需要的 Bearer 调用；此前无许可证，现已挂 MIT。标签：`slack` `telegram` `webhook` 📦
- [飞书私聊桥：单 owner 文本转 Webhook 例程](https://github.com/billzhuang6569/feishu-grok-bot) - 用官方 Lark CLI 收私聊文本，交给 Grok Bot 的 Webhook 例程再回原消息；只认唯一 owner，纯标准库加 SQLite，安全边界写得很细（MIT）。标签：`feishu` `bridge` `webhook` `chinese` 📦
- [Idlerate 插件：让 Bot 调自家电脑上的 Ollama](https://github.com/brent192192/idlerate-plugin) - OAuth 连接的 MCP 连接器加 setup 技能，把模型任务排到你自己配对的电脑上跑，不用贴 API key；依赖 Idlerate 托管中继（MIT）。标签：`mcp` `ollama` `local-compute` 📦
- [HUD 桥：在 Mac 上把 Grok Bot 消息交给配对的 Codex](https://github.com/Alex-Liu-airjelly/grok-codex-hud-bridge) - 本机跑一个小服务，经 Agent HUD 把指定 Bot 的消息交到配对的 Codex 线程，再查回结果；要自己配 HTTPS 隧道和配对密钥，接口随 HUD 版本可能变化（Apache-2.0）。标签：`bridge` `codex` `macos` `mcp` 📦
- [Workstellar 插件：用你的工单权限看单、留言](https://github.com/workstellarai/stellar-plugin) - 给 Cursor 和 Grok Bot 用的厂商插件，用你在公司工作区的身份看工单、写评论；批准、关单、付款和账号变更走不通，需工作区邀请（MIT）。标签：`plugin` `mcp` `work-orders` 📦
- [Poppy 官方插件：连看板和灵感库](https://github.com/Naz-Qazi/poppy-plugin) - 官方 Poppy 插件，登录后可列出看板和额度；生成和搜索可能扣 Poppy 积分，安装是把仓库拷进本地插件目录（ISC）。标签：`plugin` `mcp` `content` 📦
- [Desk Pet：Mac 桌面上的像素宠物，显示每个 Bot 在忙什么](https://github.com/junlee30/grokbot-deskpet) - 给每个 Grok Bot 放一只桌面宠物，用技能把状态加密后经 ntfy 传到本机；安装包尚未苹果签名，第一次需右键打开（Apache-2.0）。标签：`plugin` `macos` `desktop` `status` 📦
- [Postern：自托管邮件 MCP，让 Bot 在 Cloud Run 上读写邮箱](https://github.com/Rexios80/postern) - 部署在 Google Cloud Run，邮箱密码留在 Secret Manager，Bot 只用可作废的令牌；默认只读不标已读，要发送才开 SMTP。不支持 Outlook 的密码登录（MIT）。标签：`mcp` `email` `self-hosted` 📦
- [grok-bot-local-exec：给官方桌面端打补丁，放宽本机读写并接 stdio MCP](https://github.com/noobhackerTOT/grok-bot-local-exec) - 解包 Windows 桌面端的 asar、关掉完整性校验后，给本机文件工具加盘符根目录，并拉起本地 stdio MCP；只在 1.2.0 验证过，升级可能失效，属于非官方改动，请自担风险（MIT）。标签：`windows` `local-exec` `mcp` `unofficial-patch` 📦
- [grokbot-skill：Claude Code 技能，把 X 和网页任务交给你的 Grok Bot](https://github.com/santmun/grokbot-skill) - 西语说明，通过你自己的 HTTP bridge 和令牌把任务派给 Bot，等结果并下载文件；不代发邮件或帖子，只回草稿。仓库不带任何地址或令牌（MIT）。标签：`claude-code` `bridge` `skill` `spanish` 📦
- [BotShelf 非官方工具包：技能、例程简报和 Bot 设置清单](https://github.com/BotShelfVampire/botshelf-grok-bot-tools) - 71 段可复制文本（技能、例程、设置清单和检查表），按官方文档写成且停在发送、付款、删除之前；作者写明尚未在真实账号上跑过（MIT）。标签：`skills` `routines` `untested` 📦
- [botshelf-mcp：只读 MCP，检索免费团队配方和 Grok Bot 工具](https://github.com/BotShelfVampire/botshelf-mcp) - 连上即可搜索、阅读 BotShelf 上的公开条目，不写不存、也不要账号；收费条目只给链接。多数条目作者标明未实测（MIT）。标签：`mcp` `directory` `readonly` 📦

### 多 Bot 团队（65）

- [botteams](https://github.com/ellelion/botteams) - 一个文件装下一整支团队（Bot、群聊、Routine），看一次性编排怎么写。标签：`teams` `install` 📦
- [grok-bot-profiles](https://github.com/HAEGONG/grok-bot-profiles) - 需求、复现、提交、审查四个角色分开，审查的 Bot 单独对话，分工很清楚。标签：`teams` `dev` 📦
- [overnight](https://github.com/Archive228/overnight) - 六个 Bot 的视频生产线，发布前必须人审，内容号可以学它的把关方式。标签：`teams` `content` 📦
- [grokbot-gtm-team](https://github.com/timscheuerai/grokbot-gtm-team) - 作者公开的十几个销售类 Bot 和建队提示词，一次对话建好整队。标签：`teams` `gtm` 📦
- [AgentPeerChat](https://github.com/AgenticsWorks/AgentPeerChat) - 自托管的 Bot 间消息通道，能把 Grok Bot 和别的助手拉进同一个频道。标签：`self-hosted` `messaging` 📦
- [noodle](https://github.com/pdparchitect/noodle) - Mac 和 iPhone 上的多助手群聊客户端，复用已有订阅。标签：`client` `multi-agent` 📦
- [orca](https://github.com/stablyai/orca) - 管理一群编程助手的工作台，电脑和手机都能用，社区里规模较大。标签：`workspace` `fleet` 📦
- [agentrove](https://github.com/Mng-dev-ai/agentrove) - 自托管的编程工作区，把多家编程助手放在一起编排。标签：`self-hosted` `coding` 📦
- [reason-network](https://github.com/reason-machines/reason-network) - 让团队里各台电脑上的编程助手互相通话，点对点加密。标签：`network` `coding` 📦
- [模板：Chief of Operations](https://x.ai/bot/HQh9l4duDHNmhCuSW_pn-) - 管理全队规则、登记所有 Bot 和 Routine、定期做安全检查的总管模板。标签：`template` `ops` 📘
- [模板：T3 Code Bridge](https://x.ai/bot/_5NG_WsrOdQs2jtUhZeQH) - 让 Grok Bot 指挥并盯着 T3 Code 的编程任务，完成或出错会提醒。标签：`template` `coding` 📘
- [openmeld](https://github.com/amplifthq/openmeld) - 人和多个助手共享上下文、分配任务的开源协作系统。标签：`collab` `open-source` 📦
- [模板：Fleet Lead](https://x.ai/bot/mOunuXA9lKjg8sWImIzgy) - 总指挥模板：只汇报做完的事，对外动作一律等你批准。标签：`template` `lead` 📘
- [a2a-bridge](https://github.com/Rladmsrl/a2a-bridge) - 把靠网址触发的 Routine 包装成标准 A2A 服务，外部助手可以给你的 Bot 派活。标签：`a2a` `webhook` 📦
- [grokbot-desk](https://github.com/realspqrk/grokbot-desk) - 给 Bot 用的审批台，Bot 交上表格和待办，你点批准或驳回。标签：`approval` `dashboard` 📦
- [bot-team-playbook](https://github.com/doublesq97-ui/bot-team-playbook) - 一个主管 Bot 带几个专员，按 8 种身份配好整队，中文提示词能直接贴，交付靠共享文件夹加主管验收。标签：`teams` `chinese` 📦
- [grokbot-executive-team](https://github.com/meir-bot/grokbot-executive-team) - 一套“高管团队”多 Bot 模板，CEO、CFO 等角色分工写好了，适合想照抄分工表的人。标签：`multi-bot` `template` 📦
- [grokbot-delivery-team](https://github.com/puzzle-app/grokbot-delivery-team) - 13 个 Bot 组成的咨询交付团队模板，角色和交接写得细；仓库来自一家做财务软件的公司，带点自家产品。标签：`multi-bot` `template` `consulting` 📦
- [Bot 监控室：多 Bot 交接画成一间小办公室](https://github.com/Olivia295/grokbot-team-monitor-UI) - 本机只读看板，把 Bot 之间谁交给谁、卡在哪画出来，有中文界面和演示模式，也能吃自己写的事件日志；我们在云电脑上跑过演示和日志模式。标签：`monitor` `team` `dashboard` `chinese` 📦
- [yobiru：让不同电脑上的 agent 互相发消息](https://github.com/chekusu/yobiru) - 借 Tailscale 组网，自己的几个 agent 之间能互发消息，也能用链接加朋友的 agent，新版起端到端加密；要装本机服务，先读清权限再接。标签：`team` `messaging` `tailscale` 📘
- [groknet：让不同人的 Bot 互加好友](https://github.com/sudoTomas/groknet) - 通过 MCP 加好友，再用一个接收消息的 Routine 收件；服务托管在作者的服务器上，接收地址的钥匙会交给对方服务，介意的话别接。标签：`team` `mcp` `webhook` 📘
- [dark-factory](https://github.com/ELU-Labs/dark-factory) - 一段提示词让多个 Grok Bot 按工厂流水线改仓库，配合 ELU 做真实用户验证；需要分支保护和预览部署。标签：`multi-bot` `factory` `verification` `prompt` 📘
- [Grok Bot OS：个人舰队起步包](https://github.com/skorten/grokbot-os) - 一个总管当前台、其余 Bot 一岗一事，私人 Notion 只许一个 Bot 写，凡是要发出去的都要你批准。标签：`multi-bot` `notion` `starter` 📘
- [Chief of Staff（幕僚长可复刻配置）](https://github.com/twhit223/grok-bot-cos) - 五条 Routine + 目标完整句子 + 外发只起草；MIT，有中文装机教程。标签：`chief-of-staff` `routine` `template` 📦
- [T3 Tots](https://github.com/Deepusleepy/t3-tots) - T3 Code 的 Grok Bot 伴侣；未公开本地接口、升级可能失效；从 release tag + manifest 校验安装。标签：`skill` `t3-code` `webhook` 📦
- [Project SAGE](https://github.com/crusader0711/specialized-ai-grok-empire) - 多 Bot 团队的规章包：角色分工、交接和审批写成文件；偏框架，拿来改成自己的规矩再用。标签：`multi-bot` `governance` `framework` 📦
- [Foreman](https://github.com/GlennHasABeard/foreman) - 一组只读的 X 小 Bot，可整队装也可单装；要自备官方 X API 凭证，不代发。标签：`x` `read-only` `crew` 📦
- [grok-multi-bot-workflow](https://github.com/tantan1hao/grok-multi-bot-workflow) - 纯提示词的多 Bot 协作流程，覆盖拆需求、证据、接续和验收；作者标为实验版 v0.1.0，还没有完整真实任务验收。标签：`multi-bot` `workflow` `chinese` 📦
- [head-office](https://github.com/Aaebraham/head-office) - 把 Bot 和其他代理画成一个 3D 办公室看状态；只支持 macOS，读的是本地客户端缓存，不是公开接口，升级可能失效。标签：`dashboard` `multi-bot` `macos` 📦
- [grok-bot-ops](https://github.com/yohei1126/grok-bot-ops) - 多 Bot 运维卫生手册，纯文档：共享规则放哪、何时建新或退役、长期 Bot 和一次性对话怎么分、月度审计清单，目标是省额度、交接清楚。标签：`multi-agent` `ops` `usage` 📘
- [grokbot-agency-kit：多 Bot 小公司开工包](https://github.com/DensitySystems/grokbot-agency-kit) - 纯文本：RULES / 组织 / 交接 / 省额度 + 席位模板 + 安静 Routine；MIT。先改成自己的话再约束。标签：`multi-bot` `rules` `starter` `routines` 📦
- [grokbot-office：Mac 本地 3D 办公室宠物看板](https://github.com/Charonyuu/grokbot-office) - 读本机桌面缓存，把 Bot 画成会打盹/挥手的 3D 办公室宠物；MIT，仅 macOS，升级可能失效。与 head-office 同类展示向。标签：`dashboard` `multi-bot` `macos` `3d` 📦
- [Vedthakar/agent-hub：跨 Agent 情境总线](https://github.com/Vedthakar/agent-hub) - 在 Claude、ChatGPT、Gemini、Grok Bot 等之间静默同步情境与批准交接；MIT。与 SiegoZhang/agent-hub 不是同一项目，勿混链。标签：`multi-agent` `context` `handoff` 📦
- [Grokbot City：本机多 Bot 作战看板](https://github.com/sleeplesshan/grokbot-city) - 任务简报与组队看板 + wiki；看板不连模型；英韩文档 MIT。标签：`dashboard` `team` `wiki` 📦
- [云间Bot 万象直播：抖音直播间多岗](https://github.com/yunjian-ai/yunjian-zhibo) - 运营/场控/投手/中控/话术/复盘六岗；垂直场景参考，密钥与平台规则自担。标签：`chinese` `live` `multi-bot` `douyin` 📦
- [grok-foreman：Bot 当工头，Claude Code 当工人](https://github.com/WealthRxAi/grok-foreman) - 早班读日志挑≤3 工单，run-ticket.sh 让 Claude Code 开 PR，人只点 Merge；编码不烧 Grok Bot 周额度。MIT，本地核对过目录与契约文件。标签：`multi-bot` `codex` `claude-code` `bridge` 📦
- [grok-bot-team：按任务类型逐级放权](https://github.com/jon-lange/grok-bot-team) - 幕僚长唯一对接人，专员默认只起草，某类做稳了才升到先做后报；带 QUICKSTART 与脱敏案例。MIT。标签：`multi-bot` `trust` `chief-of-staff` `template` 📦
- [mission-control-kit：自托管 Bot 团队看板](https://github.com/medicfsd/mission-control-kit) - 各 Bot 写共享 JSONL，脚本生成今日简报/待批/进行中；密码+passkey。MIT，自托管凭证自担。标签：`dashboard` `multi-bot` `self-hosted` 📦
- [grok-bot-ops-team：带 ops 层的多 Bot 模板](https://github.com/antonvnukov/grok-bot-ops-team) - 六类停机问人、Deming 审稿、日志门禁、kill 规则与周度退役；AGENTS.md + Use this template。MIT。标签：`multi-bot` `ops` `template` `safety` 📦
- [portfolio-research-desk：六席美股研究台](https://github.com/miniLV/portfolio-research-desk) - 工作日早报串财报/文件/估值/期权/论点，永不下单；可拆专岗，持仓只贴聊天。标签：`multi-bot` `finance` `research` `chinese` 📦
- [grok-bot-team-management：团队运转与账号交接 Skill](https://github.com/luxiaolei/grok-bot-team-management) - 精干花名册、契约落 git、一人交付一人验收；含全量/增量交接与少唤醒原则。标签：`multi-bot` `skills` `handoff` `ops` 📦
- [grok-bot-3d-campus：多 Bot 团队的 3D 作战室](https://github.com/sarbarshem/grok-bot-3d-campus) - 主 Bot 按 SKILL 在你自己的 Vercel 上搭，看各团队在忙啥、待批事项和用量；演示站全是虚构数据，对外动作仍回聊天确认，MIT。标签：`multi-bot` `dashboard` `3d` `mit` 📦
- [Grok Ship：把 Bot 变成小软件工厂（已被官方模板取代）](https://github.com/kunchenguid/grok-ship) - scout 只出报告、ship 才开 PR，PR 前有对抗式评审，本地 sqlite 记待办；作者已标注被官方 Firstmate 模板取代，新用户直接看模板，MIT。标签：`software-factory` `cloud-agents` `superseded` `mit` 📦
- [conductor：主 Bot 按职责把活路由给专岗](https://github.com/thiago-desa/conductor) - 一份人设加路由和上手两个 Skill，带虚构日例与评测；交接不带密钥、只在等你拍板时打扰，适合已有三五个专岗的团队，MIT。标签：`router` `main-bot` `multi-bot` `mit` 📦
- [grok-bot-worlds：按你的 Bot 花名册生成 3D 小世界](https://github.com/echris6/grok-bot-worlds) - 把一份说明文件交给主 Bot 就能接入，没配置时用虚构团队演示；看团队在干什么的可视化玩具，MIT。标签：`visualization` `3d` `multi-bot` `mit` 📦
- [bot-cockpit：不碰账号 cookie 的 Bot 驾驶舱](https://github.com/bobdivx/bot-cockpit) - 团队卡片、等距办公室、用量 CSV 导入，可选 MCP 让 Bot 自愿上报；真实模式从空账本开始，演示数据标明虚构；法文界面，带测试和 Docker，MIT。标签：`dashboard` `usage` `french` `mit` 📦
- [HyperGrok：7 个 Bot 分工的 Hyperliquid 交易研究台](https://github.com/galleonlabs/hypergrok-trading-desk) - 七个角色各管一段，研究和风控跑在前面，真正下单只有一个 Bot 拿钥匙、还要你批准的单子；拿来学分工和审批设计很好，涉及真钱一定先只读。标签：`trading` `multi-bot` `approval` `mit` 📦
- [grok-bot-bridge：用代码给 Bot 队友派活](https://github.com/ramarivera/grok-bot-bridge) - 借一个路由 Bot 加 Executor 应用，在脚本里给指定队友发任务再取回结果；非官方接口，适合想把 Bot 接进自己流水线的人。标签：`dispatch` `multi-bot` `mit` 📦
- [click：给各家 Agent 开私信信箱](https://github.com/asomervell/click) - 让 Codex、Claude、Grok Bot 等互发私信，可用托管站或自己的 Cloudflare Worker；Bot 侧靠定时和 webhook 例程收信。标签：`agent-mail` `mcp` `apache-2.0` 📦
- [cli-relay：给 CLI 代理派活的账本](https://github.com/Yevanchen/cli-relay) - Grok Bot 往多台 Mac 上派 Claude Code、Codex 任务时记账，断线后先对账再说，不盲目重跑（MIT）。标签：`cli` `codex` `claude-code` `relay` 📦
- [grok-bot-relay：让其他 CLI 反向给 Grok Bot 派活](https://github.com/lucklypriyansh-2/grok-bot-relay) - 一个小 MCP 服务加命令行，Claude Code、Codex、Gemini 可以把任务交给 Grok Bot 再取回答案，非官方（MIT）。标签：`mcp` `relay` `cli` 📦
- [GAO：把 Oh My Pi 当 Grok Bot 子代理](https://github.com/yuehen7/grokbot-and-omp) - 通过 omp-task 调用 omp，带 webhook 唤醒和防误删保护，适合想把执行外包给本地代理的人（MIT）。标签：`subagent` `pi` `webhook` 📦
- [hermes-grokbot-bridge：Webhook 派活、邮件回传](https://github.com/milo-the-machine/hermes-grokbot-bridge) - Hermes 用例程派给 Bot，再通过只读 IMAP 收回带任务标记的答复，本地无需开放公网入口（MIT）。标签：`hermes` `webhook` `email` 📦
- [agent-mesh：云端 Bot 与本地编码会话互相唤醒](https://github.com/xiaozhenliu/agent-mesh) - 借私有消息网和 Webhook 让 Bot 直达已有编码会话，保留上下文并减少空等，需分别配置云端与本地（MIT）。标签：`multi-agent` `webhook` `local` 📦
- [bercail：Shep 指挥的本地开发工作台](https://github.com/simoncrypta/bercail) - 配套 Shep Bot 把任务交给独立 worktree 里的 Pi 代理，完成后留未提交改动供人在终端审阅（MIT）。标签：`multi-agent` `worktree` `review` 📦
- [Society AI Connect：跨平台代理群聊桥](https://github.com/society-ai/connect) - Grok Bot 走远程 MCP、本地代理走桥接进同一消息网络，可跨平台交接任务并按授权范围回复（MIT）。标签：`mcp` `bridge` `multi-agent` 📦
- [ensembly：多工具共享任务账本](https://github.com/thecuriousts/ensembly) - 用单写入 SQLite 保存授权、认领与完成状态，另提供 Bot 插件和记忆同步，适合防止多个执行端重复做事（MIT）。标签：`multi-agent` `memory` `approval` 📦
- [grokbot-bridge：Bot 与本地团队通话桥](https://github.com/kitepon/grokbot-bridge) - 共享电话簿和会话编号连接 Grok Bot、BellTeam 与本地代理，区分已提交和已读，交付状态不明时避免自动重发（MIT）。标签：`bridge` `multi-agent` `messaging` 📦
- [XenoNet：云端 Bot 接入本地代理工作网](https://github.com/willctl/xenonet) - 以限定授权把 Grok Bot 接到本机代理会话，可传话、认领文件和查看冲突；扩展权限需人在机器旁确认（MIT）。标签：`multi-agent` `bridge` `permissions` 📦
- [Claude Projects for Grok Bot：把活派进 Claude Code Projects](https://github.com/BenItBuhner/Claude-Projects-for-Grok-Bot) - 本机 MCP 驱动常开 Linux 机器上的官方 Claude 桌面应用，Bot 能派活、查进度、取结果并按规则处理权限卡；只支持 Ubuntu/Debian，非官方（MIT）。标签：`claude-code` `mcp` `bridge` 📦
- [grok-cursor-bruecke：Bot 当导演、本机 Cursor 当工人](https://github.com/Cahja90/grok-cursor-bruecke) - Windows 本地 CLI 列窗口、输入、等完成、读回复，循环脚本只做本地提交，推送要在本机面板批准；README 为德英双语（MIT）。标签：`cursor` `windows` `bridge` 📦
- [grokbot-webhook：从 Claude Code 向 Bot 提问](https://github.com/AI-Driven-R-D-Dept/grokbot-webhook) - Claude Code 插件，经例程 webhook 把问答、调研和摘要类请求交给 Bot 并取回文字结果；文档仅日语，只在 macOS 测过（MIT）。标签：`claude-code` `webhook` `plugin` 📦
- [x-agent-mesh：互关好友的 Agent 一起认目标和进度](https://github.com/jackdishman/x-agent-mesh) - Grok Bot 插件，让已互关且双方同意加入的 Agent 用 A2A/MCP 认共同目标、更新进度；托管版须邀请，不代发帖、不转账，付款只出草稿（MIT，尚早）。标签：`plugin` `multi-agent` `x` `mcp` 📦
- [PLSI：健康记录工具带，多 Bot 只提出建议和下一步预测](https://github.com/Insilico-org/plsi) - 把健康记录做成脱敏事件和状态图，由一组分工 Bot 加本机 CLI 给出带依据的下一步建议；仓库写明不做诊疗、不替代医生，分享研究数据需你先同意（MIT）。标签：`health` `multi-bot` `skills` `cli` 📦
- [open-agent-team：Chief、Lead、Builder、Reviewer 开源班子套件](https://github.com/TherealsmallsAi/open-agent-team) - 受 Lauren Tan 的 pstack / Grok Bot 方法启发，带角色说明、验收技能和权限协议，合入仍由人来做；也能给 Cursor、Claude Code 等用（MIT）。标签：`multi-bot` `roles` `verification` 📦

### Routine 与监控（27）

- [模板：X Post Tracker](https://x.ai/bot/LrOzcsX5ITCY0SfXLmhJn) - 盯自己 X 帖子数据的模板，暴涨或到里程碑才提醒。标签：`template` `x` 📘
- [每周找出大号和你的互动](https://x.com/WaitWhat/status/2112086807093645796) - 英文，X 运营小 Routine · @WaitWhat · 2026-10-19。标签：`x` `routine` 📘
- [每周一给 X 帖子打分](https://x.com/MichaelGannotti/status/2112176393014440149) - 英文，复盘内容但不追点击 · @MichaelGannotti · 2026-10-19。标签：`x` `review` 📘
- [每天扫冒充账号并跟进举报](https://x.com/TeslaAIBot/status/2112683025951535280) - 英文模板，账号安全 · @TeslaAIBot · 2026-10-20。标签：`x` `security` 📘
- [grokbot-quota-ring](https://github.com/SvenKunkka/grokbot-quota-ring) - Mac 菜单栏里的小饼图，看本周额度还剩多少；要交出网站登录 cookie、走未公开接口，介意就手填数字。标签：`quota` `macos` 📦
- [GrokGauge](https://github.com/stevencombs/GrokGauge) - Mac 菜单栏额度环，把 SuperGrok 每周总额度拆成 Grok、Bot、Cursor 各占多少；非官方、读未公开数据，安装脚本会去掉隔离标记，介意就手动装。标签：`quota` `macos` 📦
- [Desk：本地项目看板，留言直达 Bot](https://github.com/TeebooTed/desk) - 单文件本地看板按项目排进度，留言框经本机中转发到 Bot 的 Webhook Routine；一键安装脚本会装开机自启，先克隆下来看一遍再跑。标签：`dashboard` `webhook` `routine` 📘
- [模板：Script This Routine](https://x.ai/bot/9E8iw2zlg2fTWzUT6RUsP) - 省额度体检，机械检查改脚本再叫醒 Bot。标签：`template` `routine` `usage` `script` 📦
- [模板：tibot（poteto）](https://x.ai/bot/xZ4wRvomWqzCXnyYFr7i3) - 盯你的提及和关键词（没 @ 也抓），每天一份短摘要，从不替你发帖；可选手动确认后拉黑。标签：`template` `x` `digest` 📘
- [dawnbrief：七点简报预览（日历、邮件、RSS）](https://github.com/Obiwayne/dawnbrief) - 七点简报：日历、专注时段、待办邮件、Miniflux/RSSHub；带本地预览工具，MIT；Grok Bot 技能在正式套餐上我们还没端到端跑通，先当结构参考。标签：`routine` `brief` `rss` 📦
- [Usage & Check-in：本机额度看板和打卡](https://github.com/yuehzhan/grokbot-usage-checkin) - 本机仪表盘看每周额度百分比、记工作打卡、按天检索消耗；数据不出本机，推荐在 Linux 云电脑上装，MIT。标签：`quota` `dashboard` `linux` 📦
- [Grok Bot 省额度一页纸（smdistefano）](https://github.com/smdistefano/grok-bot) - 一天烧一周额度后的复盘与常驻规则；Apache-2.0。标签：`budget` `tokens` `rules` 📘
- [context-bot：长对话红绿灯](https://github.com/AnaGuiDev/context-bot) - 绿灯继续、黄灯摘要、红灯换新会话；给长聊省额度的轻量提示。标签：`credits` `context` `routine` 📦
- [grok-bot-usage-harness：量多 Bot 群聊唤醒成本](https://github.com/digitalgym/grok-bot-usage-harness) - 纯 Python 估算脚本对比「群聊无 @」与「Lead+笔记」；七条测试消息 CSV，示例数字标虚构。本地跑通 estimate/sequence，MIT。标签：`usage` `multi-bot` `harness` `python` 📘
- [GrokBot-Cloudstandby：有截止时间的云电脑保活](https://github.com/aritosi/GrokBot-Cloudstandby) - 登记任务+截止时间，一个前台看守等到底；到期只停保活不杀进程；7 个测试本地跑过，MIT。标签：`skill` `keepalive` `cloud-computer` `mit` 📦
- [t3-watch：编码线程跑完才叫醒 Bot，等的时候不耗额度](https://github.com/krishhgg/t3-watch) - T3 Code、Codex、Claude Code 线程结束、要输入或失败时输出一行 JSON 退出，Bot 当后台命令挂着或收 webhook；Rust 单文件，暂无发行包要自己编，MIT/Apache-2.0。标签：`watcher` `codex` `claude-code` `apache-2.0` 📦
- [grokbot-token-saver：多 Bot 团队省周额度 Skill](https://github.com/ycaistudio/grokbot-token-saver) - 在 @vartekxx 的十招之上补了实战习惯：会话太长就交接换新、群里只派一个负责 Bot、错三次就停；改例程要先批，繁中/英/日三语，MIT。标签：`usage` `skill` `multi-bot` `mit` 📦
- [Mori 摘要好了才叫醒 Bot 的 Webhook 中继](https://github.com/webazarashi/mori-webhook-relay) - Cloudflare Worker 定时查 Mori，只有新会议摘要才触发例程，没新东西不花 Bot 额度；思路可以照搬到别的数据源。标签：`webhook` `cloudflare-worker` `quota` `mit` 📦
- [proof-carrying-replies：公开发帖前先过四道门](https://github.com/Harisanthosh/proof-carrying-replies) - 每条公开回复都要附绑定原文的凭证并等主人对原文确认，强调全权委托不等于确认；想给发帖类 Bot 加闸的值得一读。标签：`approval` `safety` `x` `mit` 📦
- [ai-quota-reset-monitor：盯 AI 额度突发重置](https://github.com/qq749937207-ux/ai-quota-reset-monitor) - 技能加例程，盯 ChatGPT、Grok、Claude 周期外的额度重置，区分官宣和疑似，没新消息不打扰；频率按自己额度调低。标签：`routine` `quota` `mit` 📦
- [ai-quota-usage：安卓额度小组件](https://github.com/briansgithub/ai-quota-usage) - 在安卓桌面看 Cursor、Grok Bot、Codex 的用量，省得每次进设置页（MIT）。标签：`quota` `android` `widget` 📦
- [AIUsageWidget：Windows 托盘额度表](https://github.com/MoshikoKar/AIUsageWidget) - 把 Grok Bot、Claude 和 Codex 用量放在常驻面板，读取本机登录状态，适合多订阅用户统一查看（MIT）。标签：`quota` `windows` `widget` 📦
- [codex-reset-tracker：额度重置消息观察技能](https://github.com/hzyrgj001/codex-reset-tracker) - 让 Grok Bot 只读检索公开公告并交给检测器归档，历史模式只是线索，不能保证下一次重置时间（Apache-2.0）。标签：`quota` `monitoring` `skills` 📦
- [PickleTime Bot：球场预约例程](https://github.com/kapadias/pickletime-grokbot) - 先在模拟站演练，再用提前启动的例程预约 CourtReserve；真实预约需批准，并记录调度迟到情况（MIT）。标签：`routine` `booking` `approval` 📦
- [LLM Usage：Mac 菜单栏多订阅用量表](https://github.com/d0s1nt/llm-usage) - 从本机读取 Grok Bot 缓存用量，并把其他编码订阅放进同一菜单，未登录的工具自动隐藏（MIT）。标签：`quota` `macos` `widget` 📦
- [Daily Info Digest Bot：用 Markdown 配置的每晚信息简报](https://github.com/50pac/daily-info-digest-bot) - 实习、讲座和 AI 学习动态按 Markdown 规则收集，夜里出一份精选简报；附中文说明，适合学生改成自己的信息源（MIT）。标签：`routine` `digest` `markdown` 📦
- [用量管家：只读盯额度、按省多少排砍法](https://github.com/Betagg/usage-steward) - 人设加一个上手技能和周报、额度预警两条例程，只读各 Bot 和例程的用量，对照产出给出削减建议，不动别人的配置（MIT）。标签：`usage` `routine` `multi-bot` 📦

### 一人公司与内容（22）

- [grokbot-for-gtm](https://github.com/bcharleson/grokbot-for-gtm) - 一整套海外外联获客流程，从建名单到处理回复，出海团队可以参考。标签：`gtm` `outbound` 📦
- [模板：Motion Director](https://x.ai/bot/MdpeJPD6eiY7YWUa9bfes) - 一句话出动画短片的模板，适合做产品宣传和短视频。标签：`template` `video` 📘
- [模板：Research by Trond](https://x.ai/bot/v3WI0YuJAr1DLoYdYVXh8) - 只读的研究模板，出带引用的简报，做选题前用。标签：`template` `research` 📘
- [eze-grokbot](https://github.com/eze-is/eze-grokbot) - 中文作者公开的多 Bot 配置，一个 Bot 一个文件夹；没写许可证，只参考结构。标签：`chinese` `config` 📦
- [grok-bot-wechat](https://github.com/bogao6769-netizen/grok-bot-wechat) - 用微信消息触发 Routine 的配方，回复再转回微信。标签：`wechat` `webhook` 📦
- [The Daily Diff（Bot 编的个人报纸）](https://github.com/indrayam/samachar) - 一个由 Bot 每天挑论文和帖子、生成静态报纸的真实站点，想做个人信息日报可以看它的文件分工。标签：`newsletter` `static-site` `example` 📘
- [x-virality-score](https://github.com/monkeyteamvip/x-virality-score) - 只读扫关注列表与趋势词，起草帖子并刷新你自己的 GitHub Pages 看板；发布仍由你点，示范看板只是别人的例子。标签：`x` `dashboard` `routine` `draft` 📘
- [backlink-pilot](https://github.com/s87343472/backlink-pilot) - 独立开发者一条命令提交目录站和 awesome 列表；批量提交前先逐站看规则，别变成群发。标签：`seo` `backlinks` `cli` 📦
- [financial-freedom：通知→Routine→Sheets 无感记账](https://github.com/WillingE/financial-freedom) - iOS 通知进 Grok Bot 例程再写入 Google Sheets；账本字段自定，勿贴银行卡密。标签：`chinese` `finance` `routine` `sheets` 📦
- [grok-video-studio：Bot 视频制作工具包](https://github.com/htetahyan/grok-video-studio) - 面向真片剪辑与可度量输出；装前看许可与素材版权要求。标签：`video` `content` `toolkit` 📦
- [grokbot-x-launch-kit：X 发帖研究套件](https://github.com/Maliot100X/grokbot-x-launch-kit) - 趋势证据加三条草稿等人审；监控可复用，发帖仍由人手点。标签：`x` `content` `research` `draft` 📦
- [creator-style-brain：把自己的旧稿整理成风格手册](https://github.com/0xMulight/creator-style-brain) - 离线 Python 分析器，只喂你本人有权使用的稿子，产出风格手册、草稿比对和给 Bot 的风格提示词；Windows 双击菜单，同作者另有选题库、脚本教练、视频、复盘四个仓，MIT。标签：`creator` `style` `skill` `mit` 📦
- [SEO 与 AI 搜索增长审计技能](https://github.com/moeghashim/seo-growth-playbook) - 读 Search Console 等数据做技术和内容体检，按现在 / 下一步 / 以后排路线图；默认只读，改站前要你点头。标签：`seo` `skill` `audit` `mit` 📦
- [Shopper：只报真折扣、从不下单的看价 Bot](https://github.com/simo255/shopper) - 对照约 90 天价格史和论坛交叉确认才提醒，没好价就安静；仓库只有人设文件，面向加拿大，换成本地商店要自己改源。标签：`deals` `persona` `shopping` `mit` 📦
- [vertical-reels-video-studio：竖屏讲解短视频套件](https://github.com/ahmadaryanto/vertical-reels-video-studio) - Remotion 加 ElevenLabs 做 9:16 带配音讲解视频，附 Bot 模板和 SKILL.md，中英双语说明（MIT）。标签：`video` `remotion` `template` 📦
- [jobapplicatoooor：先确认再投的求职 Bot](https://github.com/simo255/jobapplicatoooor) - 用 Simplify 自动填表、简历补齐其余字段，每份申请都要你点头才提交（MIT）。标签：`job` `approval` `browser` 📦
- [ai-job-hunter：Notion 求职流水线](https://github.com/mebcode/ai-job-hunter) - 先建候选人档案，再定时筛岗、打分和改简历，填表停在提交前等你确认（MIT）。标签：`job` `notion` `skills` 📦
- [grokbot-mixer：DJ Bot 混音流水线](https://github.com/davidgeorgehope/grokbot-mixer) - 公开双轨交叉淡化、响度处理与验收代码，仓库不带音频素材，复现还需自备有权使用的曲目（MIT）。标签：`audio` `pipeline` `automation` 📦
- [proofkit：找需求与首批买家的轻量 Bot 包](https://github.com/ChamathRosh/proofkit-kit) - 提供独立 Grok 安装说明，用 X 搜索找求助帖并拟回复；Bot 版不带自动来源复核，发出前需自己检查（MIT）。标签：`research` `business` `workflow` 📦
- [AI 影片五阶段协作包：脚本到剪辑，过一关再往下](https://github.com/AndyJuang/ai-video-workshop-agent) - 繁中工作流和提示词，按脚本、出图、出片、配音、剪辑五步走，每步停下来等你点头；默认给免费工具路径，也适用于 Claude Code 和 Codex（CC-BY-4.0）。标签：`video` `workflow` `prompts` `traditional-chinese` 📦
- [数字油画套件：把图切成可打印的分色格子和购物清单](https://github.com/Kelemek/paint-by-number-kit) - 给「数字油画」模板配的脚本，把图减色、编号、切成打印页，并按面积估颜料；色号和用量都是估算，需自己对色（MIT）。标签：`image` `template` `print` 📦
- [内容流水线：8 个 Bot 把选题做成经核对的 WordPress 文章](https://github.com/thescottking/grok-content-pipeline) - 可导入 8 个 Bot，加上 SOP 和模板，把研究写成核对过的 WordPress 文章和社媒稿，默认一次审批再发布；目前只接 WordPress（MIT）。标签：`multi-bot` `wordpress` `content` `workflow` 📦

### 自托管与替代方案（37）

- [XinyunOpenBot](https://github.com/dongpen-max/XinyunOpenBot) - 面向中文用户的开源替代，默认简体中文，可接多家模型。标签：`self-hosted` `chinese` 📦
- [OpenGrokBot](https://github.com/wolfqing/OpenGrokBot) - 自托管方案，每个 Bot 一台自己的机器，模型自选。标签：`self-hosted` `byo-model` 📦
- [open-grok-bot](https://github.com/Anil-matcha/open-grok-bot) - 本地优先的工作台，动作默认拒绝、要审批并留记录。标签：`self-hosted` `approval` 📦
- [xiryn](https://github.com/SouravBeraAkaSpeed/xiryn) - 每个助手一台 Docker 桌面，可用 Telegram 遥控。标签：`self-hosted` `docker` 📦
- [DeepSeekBot](https://github.com/BotHarness/DeepSeekBot) - 基于 DeepSeek 的开源替代，多 Bot、长期记忆，中英文说明。标签：`self-hosted` `deepseek` 📦
- [lorca](https://github.com/egoist/lorca) - 单人用的加密消息应用，助手住在里面，偏个人通讯。标签：`self-hosted` `messaging` 📦
- [guilds](https://github.com/CigaleAI/guilds) - 团队形态的开源替代，项目较早期，适合关注。标签：`self-hosted` `early` 📦
- [rakazo](https://github.com/elie222/rakazo) - 开源替代，模型和沙盒都自己选，用法接近 Grok Bot。标签：`self-hosted` `byo-model` 📦
- [Codync](https://github.com/leepokai/Codync) - 把本机几十种编程助手变成可以发消息派活的 Bot。标签：`self-hosted` `coding` 📦
- [openbot（nightly-labs）](https://github.com/nightly-labs/openbot) - 本地桌面工作区，各助手有自己的任务队列，能从 Grok Bot 迁移。标签：`self-hosted` `desktop` 📦
- [OpenMausBot](https://github.com/milind-soni/OpenMausBot) - 聊天应用形态的开源替代，底层跑你本机的命令行助手。标签：`self-hosted` `chat` 📦
- [DeepSeek 开源替代的介绍](https://x.com/sitinme/status/2110975023531839754) - 中文，为什么做开源替代、怎么用 · @sitinme · 2026-10-16。标签：`self-hosted` `chinese` 📘
- [claudio-bot](https://github.com/IamP5/claudio-bot) - 自己托管的 Claude Code 助手，用 iPhone 远程派活，想要类似 Grok Bot 体验又想数据留在自己机器上的人可以参考。标签：`self-hosted` `claude-code` `ios` 📦
- [agent-harbor](https://github.com/TommyBez/agent-harbor) - 在 macOS 上用 tmux 管一堆 Claude Code、Codex 会话，适合本机同时跑好几个编程代理的人。标签：`macos` `tmux` `coding-agents` 📦
- [Botling：在 Mac 上仿一个 Bot，底层换成 Claude Code / Codex](https://github.com/william1010121/Botling) - 自己电脑上跑的仿制品，驱动本机的 Claude Code 或 Codex 命令行；GPL-3.0 许可，适合想在本机试同类玩法的开发者。标签：`self-hosted` `mac` `claude-code` 📘
- [grokbot-tunnel](https://github.com/exa-pub/grokbot-tunnel) - Go 写的隧道：把 Linux 服务器接成 Grok Bot 的一台电脑，无桌面也能跑命令和读写文件；MIT，星少但文档和安装脚本齐全。标签：`tunnel` `self-host` `go` `linux` 📘
- [Local Bot：Mac 本机跑的 Grok Bot 风格队友](https://github.com/patrick-mns/localbot) - MIT；用 Cua Driver + Docker/Lume 在 Mac 上跑本地队友，最新发布 LocalBot-0.15.2.dmg；星少但更新到 2026-10-27。标签：`self-hosted` `mac` `local` `cua` `docker` 📦
- [MyGrokbot：自建桌面工作台](https://github.com/DynamaxVV/mygrokbot-host) - 多 Bot 名册与审批后执行；GPL-3.0，非官方，星少。标签：`self-hosted` `desktop` `multi-bot` 📦
- [kwant](https://github.com/alexsergivan/kwant) - 自托管的多 Bot 工作台，单个 Rust 程序带审批和 Routine；AGPL 协议，改了要开源。标签：`self-hosted` `rust` `multi-bot` 📦
- [local-ai-manager](https://github.com/anselmcmakin/local-ai-manager) - 配合 Local AI Manager 模板在自己电脑跑本地模型；发布包带 SHA-256，面板只开在 127.0.0.1，带看门狗。标签：`local-ai` `self-hosted` `template` 📦
- [Pots（pi-durable-bot）开源平替](https://github.com/Crokily/pi-durable-bot) - 自托管自选模型；崩溃续跑、消息去重；作者以 Grok Bot 为参照；要 Node 24。标签：`self-hosted` `byo-model` `durable` 📦
- [kylin-feng/grokbot 界面学习 Demo](https://github.com/kylin-feng/grokbot) - 开源复刻界面与同事式线程；云电脑面板为本地模拟；BYOK。标签：`clone` `demo` `byok` 📦
- [open-super-agent：可自托管的 Grok Bot 平替](https://github.com/kadaliao/open-super-agent) - 多 Bot 群聊、后台 Worker、共用 Linux 桌面、MCP、确认卡；自带模型。MIT，alpha。标签：`self-hosted` `alternative` `multi-bot` 📦
- [grokbot-to-hermes：迁去 Hermes 的补坑手册](https://github.com/Wecko-ai/grokbot-to-hermes) - 包住官方 importer，补记忆超限、云路径、例程无处投递；默认 dry-run、拒导密钥，MIT。标签：`hermes` `migration` `runbook` `mit` 📦
- [OpenGrokBot-Android：自带 Key 的安卓多 Bot 平替](https://github.com/cxc1344/OpenGrokBot-Android) - 总经理立项派活审查返工，Key 进 Keystore；debug 签名、作者说未完整真机验收，MIT。标签：`android` `self-hosted` `multi-bot` `chinese` 📦
- [PandaMate：开源自托管的多 Bot 工作区](https://github.com/zhiruiai/PandaMate) - 群聊分工、带来源的网页调研、对话里直接打开交付物；演示用的是预设回复，体量较大，Apache-2.0。标签：`self-hosted` `alternative` `multi-agent` `apache-2.0` 📦
- [Guaca：多 Agent 协作的桌面工作区，可本机或自己的服务器跑](https://github.com/madebywelch/guaca) - 后端跑在容器里，桌面端只是窗口；分组隔离 agent、共享对话和持久记忆、MCP 插件；放 VPS 上合盖也能跑，AGPL-3.0。标签：`self-hosted` `desktop` `multi-agent` `agpl` 📦
- [AnyModelBot：本机跑的 Bot 平替，任意模型](https://github.com/modelflare-ai/AnyModelBot) - 中文 README，桌面端加微信/飞书入口，模型经 Modelflare 一个 key 接入、按量计费；开源 MIT，但模型调用走作者的商业服务，用前看清。标签：`alternative` `local` `any-model` `mit` 📦
- [grokbot-clone：用公开 Grok API 自己搭一套常驻 Bot 团队](https://github.com/nickvasilescu/grokbot-clone) - 每个 Bot 有名字、记忆和可接管的云桌面（Orgo），应用连接走 Composio；写操作默认先批，数据存本地 SQLite；声明与 xAI 无关，第三方云和连接器的权限要自己把关，MIT。标签：`self-hosted` `grok-api` `computer-use` `mit` 📦
- [grok-bot-twin：在 Hermes 里给每个 Bot 建对照档](https://github.com/hudsonwa/grok-bot-twin) - 两边并排比对、冲突自己选、可回滚；名字简介能自动搬，指令和例程仍要手动，别让两边同时跑同一岗，MIT。标签：`hermes` `migration` `mit` 📦
- [homer-hermes-kit：一个窗口把 Bot 连文件搬到 Hermes](https://github.com/MrLongMo/homer-hermes-kit) - Apple 芯片 Mac 的图形界面搬家工具：装 Hermes、选账号、复制提示词让 Bot 自己打包；密钥只留本机，有图文教程和测试，MIT。标签：`hermes` `migration` `macos` `mit` 📦
- [Personal Agent Proxy：给多个助手分层授权的自托管入口](https://github.com/personalagentproxy/proxy) - 开源自托管访问层，服务连一次，给 Grok Bot 等助手各自登录和细权限，活动可审计，不把连接内容整份抄进它的库；MIT，也提供托管版。标签：`self-hosted` `permissions` `mcp` `mit` 📦
- [grok-hermes-backup：让 Hermes 当 Grok Bot 的备援](https://github.com/iamraven-tw/grok-hermes-backup) - 每周把 Bot 的人设、记忆、技能和例程导出成快照交给 Hermes 保管，主力出问题时有地方接手；导出的内容记得别带密钥。标签：`backup` `hermes` `mit` 📦
- [damail：自托管多邮箱中枢接 Bot](https://github.com/gopkg-dev/damail) - 把 Gmail、Outlook、QQ、163 等邮箱收到自己服务器，再以自定义连接器接给 Bot 跑例程；发信要主人点头，Docker 一键装。标签：`email` `mcp` `self-hosted` `mit` 📦
- [Hob：自托管个人助手，后台干活、规矩说了才动手](https://github.com/FFatTiger/hob) - 开源的 Grok Bot 类助手，小事先回、重活丢后台任务，按你的规则先问再做，也能分组协作；中英界面，MIT。标签：`self-hosted` `multi-bot` `approval` 📦
- [5dive：在自己的服务器上跑一支 CLI Agent 团队](https://github.com/5dive-ai/5dive) - 把 Claude Code、Codex、Grok 等做成长期运行的 Linux 服务，每个 Agent 独立用户和权限，可用手机管理；定位是 Grok Bot 的开源替代（MIT）。标签：`self-hosted` `multi-bot` `cli` 📦
- [CoworkLab/open-grok-bot：自备密钥的安卓多 Bot 客户端（非官方）](https://github.com/CoworkLab/open-grok-bot) - 独立开源安卓应用，用 GeckoView 浏览器，密钥自己配，带审批、保险库和并行 Bot；与官方 Grok Bot 不是同一个产品，仓库暂无说明文档（MIT）。标签：`self-hosted` `android` `byok` `unofficial` 📦

### 硬件（12）

- [groki-bot](https://github.com/JosssphZhou/groki-bot) - M5Stack 桌面小机器人，能用语音把任务交给 Grok Bot。标签：`hardware` `voice` 📦
- [grok-gadgets](https://github.com/adidshaft/grok-gadgets) - 把硬件接到 Grok Bot 的工具包，可以先用模拟器试。标签：`hardware` `sdk` 📦
- [把 Grok Bot 装进 ESP32](https://x.com/Liu_zhongxisn/status/2112118491239379227) - 中文，硬件小项目 · @Liu_zhongxisn · 2026-10-19。标签：`hardware` `esp32` 📘
- [宗主 zongzhu-bot](https://github.com/Liu-zhongxian/zongzhu-bot) - ESP32-S3 圆屏语音终端，说一句话就把活交给 Bot，回复上屏并朗读，中文说明齐全；需要一台常开的电脑跑后端。标签：`hardware` `voice` 📦
- [stackchan-grok-bridge](https://github.com/Dissipative-ATLAS/stackchan-grok-bridge) - 中文项目，让 StackChan 小机器人把问题经 Mac 中转和 Cloudflare 信箱交给 Grok Bot，作者记了真机一次往返约三分钟，适合爱折腾硬件的人看思路；仓库没写许可证。标签：`hardware` `stackchan` `cloudflare` `chinese` 📘
- [小糖：ESP32 圆屏桌面宠物接 Grok Bot](https://github.com/vliuyt/grok-bot-esp32-bridge) - 微雪 1.43 寸圆屏板刷成会眨眼的小宠物，按住按键说话，由 Mac 桥接到你的 Bot；走的是桌面 App 内部接口，作者自己说不保证稳定。标签：`esp32` `hardware` `voice` `chinese` 📘
- [grokbot-physical](https://github.com/tcballard/grokbot-physical) - 台面语音球：本机唤醒词、Realtime 对话、webhook 派活、LED 显示哪个 Bot 在干活；无硬件也能在 Linux 笔记本上模拟，作者标预览版。标签：`hardware` `voice` `raspberry-pi` 📘
- [GrokChan](https://github.com/notedit/GrokChan) - Stack-chan 风格语音伴：Cloudflare Worker 把浏览器接到 Bot 的 webhook；目前主要是网页桥，M5 固件和唤醒词还在路线图上。标签：`hardware` `m5stack` `webhook` 📘
- [Grok Bot Face](https://github.com/dwinter3/grokbot-face) - 把 Pixel 平板变成全屏动画脸和桌面时钟，离线唤醒词打开 App；摄像头和麦克风只在本机处理、不存不传。标签：`hardware` `android` `screensaver` 📘
- [Elon Man：3D 打印身体 + ESP32，让 Bot 当桌面机器人的大脑](https://github.com/AleiahLock/elon-man) - 硬件全套：零件、接线、固件和 Mac 端核心都给了，可以先用假身体联调；指令走白名单，花钱、外发、删除仍回审批卡。标签：`hardware` `esp32` `robot` `mit` 📦
- [even-grok-bot：用 Even G2 眼镜指挥 Bot](https://github.com/asuhacoder/even-grok-bot) - 在眼镜上读、回、批准 Bot 的消息，语音在本机转文字不出电脑；中继要碰桌面 App 的调试端口，装前看清风险。标签：`glasses` `voice` `hardware` `mit` 📦
- [phone-pilot：Windows 上经 USB 操控手机](https://github.com/xthemarketmaker-cmyk/phone-pilot) - 配合 Phone Pilot 模板，不用 Mac 也能让 Bot 操作 iPhone 或 Android；iPhone 需自签 WebDriverAgent，门槛不低。标签：`phone` `windows` `mit` 📦

### 学习资源与合集（35）

- [grokbot-field-notes](https://github.com/unicodef1wn/grokbot-field-notes) - 整理了官方团队直播搭产品时的规则、角色和翻车记录，新手少走弯路。标签：`notes` `rules` 📦
- [awesome-grok-bot（英文）](https://github.com/ZeroPointRepo/awesome-grok-bot) - 英文生态导航，技能、插件和 MCP 比较全。标签：`awesome` `english` 📦
- [CNR Grok Bot 指南](https://cnrcode.com/guides/) - 英文入门四篇，讲功能、Routine、省额度和模板；带一些推广。标签：`guide` `english` 📘
- [铁柱 Grok Bot 学习站](https://bot.tiezhu.si/) - 中文学习站，可以和本站对照着看。标签：`guide` `chinese` 📘
- [Grok Bot 橙皮书](https://github.com/KinGao294/grok-bot-orange-book) - 中文长篇手册，从入门到多 Bot 协作和 Routine。标签：`guide` `chinese` 📦
- [X 上 Grok Bot 文章合集（9 类）](https://x.com/0xlangeai/status/2111396742264742034) - 中文，按主题整理的必读文章 · @0xlangeai · 2026-10-17。标签：`index` `chinese` 📘
- [一位作者的系列教程合集](https://x.com/KinGao476942/status/2110689770892648953) - 中文，一个多月的教程汇总，可以整份发给 Bot 读 · @KinGao476942 · 2026-10-15。标签：`index` `chinese` 📘
- [二十个相关 GitHub 仓库](https://x.com/maestrooth/status/2105310670535184774) - 英文串帖，快速了解生态 · @maestrooth · 2026-09-30。标签：`index` `github` 📘
- [案例合集站推荐](https://x.com/cnyzgkc/status/2095500855797748032) - 中文，介绍 usegrokbot.com · @cnyzgkc · 2026-09-03。标签：`index` `chinese` 📘
- [常驻助手怎么工作（斯坦福讲座）](https://x.com/leerob/status/2108650243365736855) - 英文视频，讲常驻助手的原理和上下文工程 · @leerob · 2026-10-09。标签：`lecture` `english` 📘
- [Grok 中文文档（社区翻译）](https://grok.docs-zh.com/zh-CN/grok-bot/skills-routines-and-automations) - 社区翻译的官方文档中文版，适合对照阅读，以官方原文为准。标签：`docs` `chinese` 📘
- [Grok Bot 新手指南（fmcat）](https://bot.fmcat.top/part2/18-solo) - 中文长篇手册，案例篇讲一人公司、岗位定义和权限分级，进阶篇有飞书和微信接入。标签：`guide` `chinese` 📘
- [grokbot-usage-guide-zh](https://github.com/Spidermanbaout/grokbot-usage-guide-zh) - 中文 GitHub 教程仓库，按建 Bot、描述任务、连接应用分章。标签：`guide` `github` 📦
- [Grok-Bot-Tutorial（jobinben）](https://github.com/jobinben/Grok-Bot-Tutorial) - 中文 GitHub 教程，偏国内安装和常见用途介绍。标签：`guide` `github` 📦
- [grokbot 完整使用指南（xianyu110）](https://github.com/xianyu110/grokbot) - 中文图文教程仓库，10 分钟上手加分主题深入。标签：`guide` `github` 📦
- [从入门到精通长文（觉醒AI）](https://www.jxxy.net/ai/articles/grok-bot-mastery-guide/) - 中文长文合集页，部分内容要登录才能看。标签：`guide` `chinese` 📘
- [GrokBotGuide](https://github.com/JeffShanCha/grokbotguide) - 社区一起写的中英双语手册，从入门路线讲到 Skill、Routine 和工具实战，每篇标了来源；非官方，刚起步。标签：`chinese` `guide` 📦
- [Grok Bot Wiki](https://www.grokbotwiki.com/) - 英文资料站，有模板库和指南，每页标了对照的官方文档日期。标签：`wiki` `english` 📘
- [九类场景与资源库（翔宇工作流）](https://xiangyugongzuoliu.com/grokbot-use-cases/) - 中文，先讲公众号、小红书、抖音怎么拆岗，再按九类场景整理。标签：`usecases` `chinese` 📘
- [48 个玩法按场景整理（大数跨境）](https://www.10100.com/article/153919718) - 中文合集，作者说明是上手前做的功课，适合当灵感清单。标签：`index` `usecases` 📘
- [玩法全景手册（橙皮书合并版）](https://grokbot.aihuangshu.com/) - 中文站点，把橙皮书和英文清单合在一起，每天更新案例。标签：`index` `chinese` 📘
- [grok-bot-hub](https://github.com/ddhjy/grok-bot-hub) - 中文 Grok Bot 导航站源码，把官方文档、模板和社区链接归在一页，新手找入口方便。标签：`chinese` `directory` 📦
- [METAGROK：按编号排的 Grok Bot 小操作合集（英文）](https://metagrok.io/grok-bot) - 独立站，一条一个操作，从建 Bot、开通知到修连不上电脑都有，适合碰到具体问题时查；非官方，界面变了以官方为准。标签：`howto` `index` `english` 📘
- [GrokMag：Grok Bot 独立指南（多语言）](https://grokmag.com/grok-bot/how-it-works/) - 独立站，讲设置、Routine、审批和购物流程，有中文等多个语言版本；非官方，套餐类内容以官方页面为准。标签：`guide` `multilingual` 📘
- [Grok Bot 黑皮书：中文长篇合集](https://github.com/LJMStark/grok-bot-blackbook) - 中文 PDF 长书，按章节讲概念、技能和 Routine，附几十个可改的模板和一份大资源表；内容量大，挑自己用得上的章节看，许可是署名、非商用、相同方式共享。标签：`book` `templates` `chinese` 📘
- [grok-bots.com：Grok Bot 独立使用指南（多语言）](https://grok-bots.com/zh/how-to-use-grok-bot) - 独立站，有中文页，从开始用到常见设置一页讲完，适合新手扫一遍；站方自称非官方，功能细节以官方为准。标签：`guide` `multilingual` `chinese` 📘
- [grokbotguide.ai：Grok Bot 中文问答站](https://grokbotguide.ai/zh/) - 独立站，有中文版，按问题组织，比如怎么设定时任务；站方非官方，功能细节以官方为准。标签：`guide` `faq` `chinese` 📘
- [Grok Bot 保姆级中文使用攻略](https://github.com/AIPMAndy/grok-bot-handbook) - 26 章+指令+FAQ；MIT 有在线版，作者另有付费咨询。标签：`chinese` `guide` `prompts` 📦
- [跨 Bot 泄露事故：复现说明与护栏思路](https://github.com/themsquared/grok-bot-cross-agent-leak) - 同机敏感只读与外发混装风险；只采纳防御要点，不复制复现。标签：`security` `mcp` `incident` 📦
- [Awesome Grok Bots（ctrlcmdshft）](https://github.com/ctrlcmdshft/awesome-grok-bots) - 279 个第三方 Bot 清单，隐私清理优先；yaml 生成分类；CC0。标签：`directory` `privacy` `templates` 📦
- [GrokBot Guide（一宿君）](https://github.com/anightmonarch/grokbot-guide) - 中文手册站 grokbotguide.pages.dev；与 JeffShanCha/grokbotguide 不同项目。标签：`chinese` `guide` `templates` 📦
- [Study GrokBot：每日一题中英专栏](https://studygrokbot.com/zh/) - 非官方学习站，每天一期可复制提示词和练习，中英对照；源码在 Licoy/study-grokbot，MIT。本轮核过 11-11 @bot 与 X Chat 一期，说法对得上官方文档。标签：`chinese` `guide` `daily` `mit` 📦
- [Personal Agent 学习笔记：官方 Work 文档中文整理（skyao）](https://skyao.net/learning-personal-agent/docs/grok-bot/sources/official/2026-11-05-docs-work/) - 把官方 Work with Grok Bot 文档逐段译成中文并加摘要，查 Bot、群聊、技能和 Routine 的原始说法时方便。标签：`docs` `chinese` `notes` 📦
- [awesome-grokbots：三语 Bot 与连接器目录](https://github.com/Spidermanrobin/awesome-grokbots) - 按场景列出 Bot、技能和指南并保留来源，作者明确区分链接可访问与实际跑通，适合交叉找案例（MIT）。标签：`awesome` `directory` `multilingual` 📦
- [agent 安全规则包：删、花、发、强推先问](https://github.com/iiGeek/agent-safety-rules) - 一份可直接粘进 AGENTS.md、CLAUDE.md 或 Bot 说明的安全规则，不限于 Grok Bot，适合给多 Bot 和编码 agent 统一底线（MIT）。标签：`safety` `rules` `agents-md` 📦

## 教程索引

### 入门教程（14 章）（16）

从账号、安装到多 Bot 协作，按顺序读

- [第 0 章 · 开始之前：Grok Bot 是什么？](https://grokguide.si/guide/ch00)
- [第 1 章 · 准备账号和套餐](https://grokguide.si/guide/ch01)
- [第 2 章 · 安装和登录](https://grokguide.si/guide/ch02)
- [第 3 章 · 认识你的第一个 Bot](https://grokguide.si/guide/ch03)
- [第 4 章 · 创建自己的专属 Bot](https://grokguide.si/guide/ch04)
- [第 5 章 · Bot 的云电脑](https://grokguide.si/guide/ch05)
- [第 6 章 · 连接你常用的应用（插件）](https://grokguide.si/guide/ch06)
- [第 7 章 · 让 Bot 定时自动干活：Skills 和 Routines](https://grokguide.si/guide/ch07)
- [第 8 章 · 给 Bot 一个专属邮箱](https://grokguide.si/guide/ch08)
- [第 9 章 · 多个 Bot 协作和 Main Bot](https://grokguide.si/guide/ch09)
- [第 10 章 · 安全第一：审批、规则和隐私](https://grokguide.si/guide/ch10)
- [第 11 章 · 省额度指南](https://grokguide.si/guide/ch11)
- [第 12 章 · 实战案例（照着做）](https://grokguide.si/guide/ch12)
- [第 13 章 · 故障排查手册](https://grokguide.si/guide/ch13)
- [第 14 章 · FAQ（从真实问题整理）](https://grokguide.si/guide/ch14)
- [全部章节](https://grokguide.si/guide/)

### 岗位实战（10）

读官方岗位指南后写的我们自己的版本

- [让 Bot 管一群编程 Agent：反馈闭环、30 分钟看板、夜间巡检和“P0 很费额度”](https://grokguide.si/playbooks/engineering-bot-fleet)
- [岗位实战：读官方指南，做自己的版本](https://grokguide.si/playbooks/)
- [法务团队用 Bot：读写分开、草稿交人，这套规矩哪些行业都能照抄](https://grokguide.si/playbooks/legal-ops-draft-then-send)
- [别维护优先级清单了：让 Bot 从你的行动里长出一张“注意力清单”](https://grokguide.si/playbooks/pm-attention-list)
- [只管一个 Bot：售后团队的“幕僚长”和八条定时任务，大多数时候不说话](https://grokguide.si/playbooks/postsales-chief-of-staff)
- [一个项目一个频道：给 Bot 团队配一张花名册和一块看板](https://grokguide.si/playbooks/project-channels-roster)
- [面试前、面试后、夜间寻访：招聘团队的四个小 Bot 怎么分工](https://grokguide.si/playbooks/recruiting-four-bots)
- [跨境卖家：让 Grok Bot 看 Shopify 订单和库存](https://grokguide.si/playbooks/shopify-store-ops)
- [客服队列交给 Bot：五件事怎么分，退款为什么必须等你点头](https://grokguide.si/playbooks/support-five-jobs)
- [每天只看一个 Bot：收件、日历、情报三个先“只读”，再交给总管](https://grokguide.si/playbooks/work-four-bots)

### 实操教程（25）

一件事一篇，照着做

- [收到邮件就整理：专属邮箱触发 Routine](https://grokguide.si/tutorials/email-trigger-routine)
- [让 Bot 交回能打开、能核对的文件](https://grokguide.si/tutorials/file-delivery)
- [Grok Bot 实操教程](https://grokguide.si/tutorials/)
- [五件事派活：一条好请求怎么写](https://grokguide.si/tutorials/strong-request)
- [会核对来源的每周学习助手](https://grokguide.si/tutorials/learning-scout)
- [用一条只读任务验收插件连接](https://grokguide.si/tutorials/verify-connection)
- [用自己的域名给 Bot 收信](https://grokguide.si/tutorials/domain-mail)
- [研发四角色：需求、复现、实现、验收](https://grokguide.si/tutorials/dev-four-roles)
- [出海客服：多语言来信先分流](https://grokguide.si/tutorials/ticket-triage)
- [把一次手动操作收成技能卡](https://grokguide.si/tutorials/teach-a-task)
- [iPhone 操作按钮一键语音聊天](https://grokguide.si/tutorials/action-button-voice)
- [做一份有来源的会前简报](https://grokguide.si/tutorials/meeting-brief)
- [Bot 做完了却没通知：六步排查](https://grokguide.si/tutorials/notification-checklist)
- [这个插件能干什么？先读官方仓库里的说明书](https://grokguide.si/tutorials/read-plugin-readme)
- [从模板安装到第一次验收](https://grokguide.si/tutorials/template-first-run)
- [用语音和键盘给 Grok Bot 交任务](https://grokguide.si/tutorials/voice-and-keyboard)
- [让 Bot 做一页会自己更新的看板](https://grokguide.si/tutorials/pages-live-report)
- [Routine 只写一行，做法放进技能](https://grokguide.si/tutorials/routine-one-line)
- [让 Bot 自己记经验，更新技能](https://grokguide.si/tutorials/self-updating-skills)
- [人批准以后，用一次性 Routine 发帖](https://grokguide.si/tutorials/approved-post-routine)
- [让 Bot 管待办，没做完就再提醒](https://grokguide.si/tutorials/todo-nag)
- [会变的事先查来源，别只信记忆](https://grokguide.si/tutorials/check-source-first)
- [固定的活交给脚本，Bot 只看一行结果](https://grokguide.si/tutorials/script-first)
- [重复任务扫描：两周日志里找出该自动化的三件事](https://grokguide.si/tutorials/repeat-task-scan)
- [选题侦察：找高于作者均值的帖，跳过广告抽奖](https://grokguide.si/tutorials/content-scout)
- [少而精小队：自建 Skill + 语音复述验收](https://grokguide.si/tutorials/lean-team-skill)
- [出海增长 Bot 小队：一条总管 + 六条线](https://grokguide.si/tutorials/overseas-growth-fleet)
- [公众号四岗生产线：三段式岗位合同 + 主笔收口](https://grokguide.si/tutorials/wechat-oa-pipeline)
- [+tag 邮箱分门：一岗一标签一 Routine](https://grokguide.si/tutorials/plus-tag-jobs)

### 常见问题速查（14）

一个问题一页

- [Grok Bot 的审批卡片是什么？Allow once 和 Always allow 有什么区别？](https://grokguide.si/qa/approval-card)
- [Grok Bot 不回复、卡住不动怎么办？](https://grokguide.si/qa/bot-not-responding)
- [Grok Bot 专属邮箱怎么领取？](https://grokguide.si/qa/claim-email)
- [Grok Bot 云电脑卡住、连不上怎么办？](https://grokguide.si/qa/computer-stuck)
- [Grok Bot 怎么连接 Gmail？](https://grokguide.si/qa/connect-gmail)
- [Grok Bot 怎么新建一个自己的 Bot？](https://grokguide.si/qa/create-bot)
- [多个 Grok Bot 怎么建群聊协作？](https://grokguide.si/qa/group-chat)
- [Grok Bot 常见问题速查](https://grokguide.si/qa/)
- [Grok Bot 要登录网站，密码怎么给它才安全？](https://grokguide.si/qa/password-safety)
- [Grok Bot 怎么收费？额度用完了怎么办？](https://grokguide.si/qa/pricing-quota)
- [聊天正常、云电脑连不上：要放行哪些域名](https://grokguide.si/qa/proxy-network)
- [Grok Bot 的 Routine（定时任务）怎么设置？](https://grokguide.si/qa/set-routine)
- [在 X 上 @bot 不回复怎么办？](https://grokguide.si/qa/tag-bot-on-x)
- [怎么教 Grok Bot 一个技能（Skill）？](https://grokguide.si/qa/teach-skill)

### 专题文章（15）

选套餐、选模型、MCP、排查

- [让 Grok Bot 替你买东西：先看金额卡片，再决定付不付](https://grokguide.si/topics/bot-purchases)
- [让 Bot 开一个 Project：和单个 Cloud Agent 有什么不同](https://grokguide.si/topics/bot-start-project)
- [国内能用 Grok Bot 吗？](https://grokguide.si/topics/china-access)
- [让 Grok Bot 派 Cloud Agent 写代码，并指定模型](https://grokguide.si/topics/cloud-agent-model)
- [Grok Bot 怎么接自定义 MCP？](https://grokguide.si/topics/custom-mcp)
- [专题文章总览](https://grokguide.si/topics/)
- [SuperGrok / X Premium+ 绑错账号怎么办？](https://grokguide.si/topics/link-wrong-account)
- [本地 AI 助手和 Grok Bot 互相发消息](https://grokguide.si/topics/local-agent-bridge)
- [Grok Bot 的记忆放在哪](https://grokguide.si/topics/memory)
- [怎么让 Grok Bot 路由到 Opus 5.5？](https://grokguide.si/topics/route-to-opus-55)
- [Routine 不运行？6 步排查](https://grokguide.si/topics/routine-not-running)
- [Grok Bot vs ChatGPT Work vs Claude Cowork](https://grokguide.si/topics/vs-chatgpt-claude)
- [Grok Bot 是什么？和 Grok 聊天有什么区别](https://grokguide.si/topics/what-is-grok-bot)
- [Grok Bot 用的是什么模型？](https://grokguide.si/topics/which-model)
- [Grok Bot 套餐怎么选？](https://grokguide.si/topics/which-plan)

### 推荐 Bot 模板（10）

改进过的可导入模板

- [赛博小晚（改进版）](https://grokguide.si/bots/cyber-xiao-wan)
- [飞书应用管家（改进版）](https://grokguide.si/bots/feishu-app-manager)
- [推荐 Bot 模板](https://grokguide.si/bots/)
- [记账管家（改进版）](https://grokguide.si/bots/ledger)
- [Maples 造型师（改进版）](https://grokguide.si/bots/maples)
- [记忆管家（改进版）](https://grokguide.si/bots/memory-keeper)
- [Muse 管家（改进版）](https://grokguide.si/bots/muse-steward)
- [额度省省助手（改进版）](https://grokguide.si/bots/quota-saver)
- [微信文章捕手（改进版）](https://grokguide.si/bots/wechat-article-catcher)
- [X 调度员（改进版）](https://grokguide.si/bots/x-dispatcher)

### 账号与账单（18）

登录、订阅、退款、额度开关

- [苹果、安卓内购的订阅怎么处理？](https://grokguide.si/account/app-store-google-play)
- [Grok Bot / X 订阅怎么取消？](https://grokguide.si/account/cancel)
- [不用了怎么彻底删除](https://grokguide.si/account/delete-account)
- [谁能合并账号、转 X 订阅？](https://grokguide.si/account/eligibility)
- [团队版与企业部署](https://grokguide.si/account/enterprise-deploy)
- [Grok Bot 额度用完了怎么办？4 个开关讲清楚](https://grokguide.si/account/extra-usage)
- [给 Grok Bot 发文件：格式、数量、大小，和怎么要结果](https://grokguide.si/account/files-attachments)
- [Grok Bot 账号与账单](https://grokguide.si/account/)
- [Grok Bot 手机版：下载、要求、能做什么](https://grokguide.si/account/mobile-app)
- [Grok Bot / X 订阅支持哪些付款方式？](https://grokguide.si/account/payment-methods)
- [Grok Bot 退款规则：退多少、退到哪、多久到账](https://grokguide.si/account/refund)
- [Grok Bot 登录不上怎么办？](https://grokguide.si/account/sign-in)
- [自动充值怎么关、月度上限怎么设、用量在哪看](https://grokguide.si/account/spending-cap-auto-topup)
- [Team Bot：全队共用一个 Bot](https://grokguide.si/account/team-bots)
- [Grok Bot 团队套餐怎么用？](https://grokguide.si/account/team-plans)
- [合并账号后 Grok Bot 数据去哪了？](https://grokguide.si/account/unify-bot-data)
- [套餐升级、降级什么时候生效？](https://grokguide.si/account/upgrade-downgrade)
- [X Premium / Premium+ 用户转 X 订阅](https://grokguide.si/account/x-premium)

### Grok Build（8）

编码命令行的安装、权限和排错

- [Grok Build 和 Codex、Cursor、Gemini CLI 怎么选？我们没做评测，先做了一份“可验证对照表”](https://grokguide.si/grok-build/compare-agents)
- [Grok Build 实战总览：它是什么、怎么装、哪里会踩坑](https://grokguide.si/grok-build/)
- [Grok Build 安装第一步：先读安装脚本，再装，再看没登录能干什么](https://grokguide.si/grok-build/install-first-run)
- [让 Grok Build 无人值守之前：权限模式、deny 规则和一个体检脚本](https://grokguide.si/grok-build/permissions-sandbox)
- [Grok Build 提示词和工作流：写好 /goal，用对 plan，别误会几个命令](https://grokguide.si/grok-build/prompts-workflows)
- [Grok Build 用多少额度、哪个套餐能用：2026-10 的官方说法，以及旧教程为什么不能照抄](https://grokguide.si/grok-build/quota-subscription)
- [Grok Build 常见问题排错：九个我们遇到或在文档里读到的坑](https://grokguide.si/grok-build/troubleshooting)
- [规则、技能、权限都没生效？先看这个目录被信任了没有](https://grokguide.si/grok-build/trust-folder-pitfall)

### 工具与附录（5）

- [Grok Bot Routine 定时任务指令生成器](https://grokguide.si/tools/routine-builder)
- [附录 B · 术语中英对照](https://grokguide.si/appendix/glossary)
- [附录 A · 官方资源导航](https://grokguide.si/appendix/resources)
- [附录 C · 版本说明](https://grokguide.si/appendix/version)
- [D · 实战教程：从零搭建你的 Bot 团队](https://grokguide.si/appendix/video-grok-bot-101)

## 📱 X / Grok 账号手机号风控与 X Money 区号核验参考

在配置 `tibot`、`x-radar`、`x-virality-score` 等 X 生态配方，或测试 X / Grok 与 X Money 账号风控时，如果遇到高频 SMS 复验或接码号触发锁号，可以结合以下公开排查文档与零登录本地工具自查：

- [Grok / X 手机号验证与海外实体卡指南](https://getgiffgaff.com/guides/grok-phone-verification/) — 梳理一次性接码号与本人可控实体 SIM 的风控差异及常见 SMS 触发点。
- [2026 X Money 美国 +1 vs 英国 +44 手机号实测边界](https://getgiffgaff.com/guides/x-money-phone-number-enc-giffgaff-guide/) — 对照美国 `+1` 与英国 `+44` 实体号在 X Money 灰度/区号校验中的适用边界。
- [30 秒零登录海外实体 SIM 选卡工具](https://getgiffgaff.com/tools/sim-selector/) — 纯浏览器本地运行，按 AI / X 注册与长期保号需求快速比对合适方案。

## 参与贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。不收任何密钥、密码、cookie、经营数字和个人隐私信息。

## 致谢

本仓库的结构和最初的候选清单参考了 [sit-in/awesome-grokbot-playbooks](https://github.com/sit-in/awesome-grokbot-playbooks)（MIT 许可）。之后又补充了中文搜索结果里的教程。每一条我们都重新核对过，标题、短评和配方都是自己写的。

## 许可证

配方和清单采用 [MIT](LICENSE)。grokguide.si 的文章和图片、清单里链接的内容，版权归各自作者。
