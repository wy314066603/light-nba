# Light NBA 🏀

> 无视频 · 无广告 · 无推送 · 无后台流量 —— 一个 HTML 文件，安安静静看 NBA 比分和数据

[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)
[![single file](https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6-%E9%9B%B6%E4%BE%9D%E8%B5%96-brightgreen.svg)](index.html)
[![no tracking](https://img.shields.io/badge/%E6%97%A0%E8%B7%9F%E8%B8%AA-%E6%97%A0%E5%81%B7%E6%B5%81%E9%87%8F-blue.svg)](#)

## 为什么做这个

我只是想**按日期看看今天和历史的 NBA 比赛，点进去看看双方数据**，结果：

- **官方 App**：更新后越来越卡，设置里禁了视频也没用，点开比赛还是疯狂加载视频。看两场比赛的数据，流量被吃掉 2G+
- **国内比分 App**：广告满天飞、开屏推送、想找完赛的历史比赛像大海捞针

需求这么简单，却找不到一个干净的工具——所以自己写了一个。

## 特性

- 🗓 **按日期浏览**：任意历史/未来日期，前后翻页或日历直跳（比赛时间为北京时间）
- 📊 **完整球员数据**：时间 / 得分 / 篮板 / 助攻 / 投篮 / 三分 / 罚球 / 抢断 / 盖帽 / 失误 / ±值
- 🧊 **表格冻结**：上下滑表头冻结、左右滑球员名字列固定，双队 Tab 左右切换
- 🇨🇳 **全中文**：30 支球队 + 531 名现役球员中文译名（译名参考虎扑球员库及主流媒体译法）
- 🪶 **真·轻量**：单 HTML 文件、零依赖、零构建，每次请求只有几 KB 的纯 JSON，浏览一场比赛的数据流量不到 100 KB
- 🌙 自适应深色模式
- 📱 手机浏览器"添加到主屏幕"后像原生 App 一样全屏使用
- 🔄 比赛进行中自动刷新（仅页面在前台时）

## 使用

### 方式一：在线使用（GitHub Pages）

> ⚠️ 境内网络访问 GitHub Pages 可能不稳定，打不开请用方式二

**[点此打开](https://你的用户名.github.io/light-nba/)**（部署后替换此链接）

### 方式二：下载文件（推荐境内用户）

1. 下载本仓库中的 [`index.html`](index.html)（微信"文件传输助手"发给自己也行）
2. 手机浏览器打开（Chrome / Edge / Safari 均可）
3. 浏览器菜单 → **添加到主屏幕**，之后点图标全屏使用

## 截图

| 首页比分列表 | 比赛详情 |
|:---:|:---:|
| ![比赛列表](screenshots/list.jpg) | ![比分与状态](screenshots/detail-score.jpg) |
| ![分节比分](screenshots/quarters.jpg) | ![球员数据](screenshots/boxscore.jpg) |

## 自定义

- **球员译名**：编辑文件中的 `PN` 字典，格式为 `姓名小写:"译名"`，未收录的球员会显示英文名
- **配色**：修改 `:root` 中的 CSS 变量即可换主题色

## 数据来源与声明

- 比分与统计数据来自 **ESPN 公开接口**（`site.api.espn.com`），本项目与 ESPN 无任何官方关联，仅供个人学习交流
- 球员中文译名参考了[虎扑球员库](https://nba.hupu.com/players/)及主流媒体通行译法
- ESPN 接口为非官方文档化接口，未来若变更导致数据无法加载，属正常风险，望知悉
- 球队 logo 版权归 NBA 及各球队所有

## License

[MIT](LICENSE)
