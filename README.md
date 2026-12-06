# 快下课 · Скоро звонок

**把学校课表变成一个手机网页：打开就是下节课倒计时，添加到主屏幕后，断网也能用。**

Turn a university timetable into a mobile web app: open it and you immediately see a live countdown to your next class — works offline once added to the home screen.

🔗 **在线演示 / Live demo:** https://statuesque-sunshine-da345a.netlify.app
（示例数据为喀山联邦大学新闻系 13.3-300Д、13.3-300Г 两个班的真实课表）

![icon](template/icon-512.png)

## 页面截图 / Screenshots

| 今天（下节课倒计时） | 整周课表 |
|---|---|
| <img src="screenshots/screenshot-today.jpg" width="280" alt="今天页"> | <img src="screenshots/screenshot-week.jpg" width="280" alt="整周课表"> |

| 考试 | 我的 |
|---|---|
| <img src="screenshots/screenshot-exams.jpg" width="280" alt="考试页"> | <img src="screenshots/screenshot-me.jpg" width="280" alt="我的页"> |

## 功能 / Features

- **下节课倒计时（状态机）** — 上课时倒计时到下课（带进度条），课间倒计时到下一节，今天没课直接倒计时到最近的下一节，哪怕隔几天；每秒刷新。假期显示开学倒计时。
- **整周课表** — 一屏看完一周，只显示所选周真正有课的条目，可前后翻周；点任意一节看详情。
- **考试与免考标记** — 全部考试一屏看完；每场可标记「待确认 / 需参加 / 已确认免考」，记「老师说过什么」，可附照片；已免考的考试会被首页倒计时自动跳过。
- **临时变动** — 某节课临时换教室、改时间、取消或改网课，自己在手机上标一下，首页和课表同步生效。
- **作业** — 按课程记作业和截止日期，可附一张照片（课本页、题目），做完打勾。
- **倒计时模块** — 寒假、毕业、最近一场考试倒计时可开关；还能自己加倒计时（只填名称和日期），比如「回国」。
- **中俄双语** — 界面一键切换；中文界面下课程名带中文译名。
- **小彩蛋** — 没课的日子、下课前 5 分钟、考试周结束等时刻，首页会换一句话。
- **PWA 离线** — 第一次联网打开后整站存入手机，之后断网可用；所有时间按学校时区（Europe/Moscow）计算，手机时区在哪都不影响。

## 怎么用 / How to use

本仓库是一个 **skill**（`SKILL.md`），推荐用法：

1. 把本仓库放进你的 AI 助手的 skills 目录；
2. 把你学校官方的总课表（Google Sheets 链接或文件）和考试安排发给它，说一句「按这个课表给我做一个快下课」；
3. AI 会按 SKILL.md 的工作流逐条核对数据、填入模板、本地预览，最后部署到 Netlify 免费版，得到一个可以发给全班同学的链接。

也可以不用 AI，手动来：改 `template/index.html` 顶部的数据区（字段说明见 `DATA_GUIDE.md`），然后把 `template/` 里的 7 个文件一起上传到任意静态托管（Netlify / Vercel / GitHub Pages）即可。

## 技术说明 / Tech notes

- **单文件 HTML**（含全部 CSS/JS）+ `sw.js`（Service Worker，预缓存全部资源、离线可用）+ `manifest.webmanifest`（PWA）。
- **零后端、零数据库、零成本**：课表数据直接写在页面数据区；使用者的个人数据（免考状态、作业、变动）只存在各自手机的 localStorage 里，不上传、不进代码。
- 课表数据必须来自学校官方课表并逐条核对——这是本项目能用起来的前提，做法见 `SKILL.md`。

## 示例数据来源 / Sample data

`template/` 自带的示例课表与考试数据来自**喀山联邦大学（Казанский федеральный университет）公开总课表**与官方考试安排文件，为新闻系 2026/27 学年第一学期的公开信息。换成你自己的学校时，按 `DATA_GUIDE.md` 替换数据区即可。

## 目录 / Layout

```
kuaixiake-skill/
├── SKILL.md        # 给 AI 的完整工作流与硬规矩
├── DATA_GUIDE.md   # 数据区字段说明与新增班级组的方法
├── README.md       # 本文件
├── screenshots/    # 页面截图（高清）
└── template/       # 成品模板，7 个文件原样部署
    ├── index.html
    ├── sw.js
    ├── manifest.webmanifest
    ├── apple-touch-icon.png
    ├── favicon.png
    ├── icon-512.png
    └── egg-popper.png
```

## License

MIT
