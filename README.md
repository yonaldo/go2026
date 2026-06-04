# 2026 FIFA World Cup - 世界杯网站

2026年国际足联世界杯官方网站前端页面。

## 功能

- **概览** - 赛事基本信息、举办国、比赛时间
- **赛程时间轴** - 关键节点：揭幕战 → 小组赛 → 淘汰赛 → 决赛
- **小组赛** - A-L组48队72场比赛完整赛程，支持分组标签切换
- **冠军赔率** - 中国体育彩票48队冠军赔率榜
- **淘汰赛** - 32强 → 16强 → 8强 → 半决赛 → 决赛对阵图
- **比赛场馆** - 美国/加拿大/墨西哥16座球场

## 技术栈

- HTML5 + CSS3
- 原生JavaScript（无框架依赖）
- SVG国旗 + PNG国旗（flagcdn.com）
- Google Fonts（Noto Color Emoji）

## 文件结构

```
├── index.html      # 主页面
├── flags/          # 国旗图片
│   ├── england.svg # 英格兰（红十字）
│   ├── scotland.svg# 苏格兰（白X蓝底）
│   └── *.png       # 其他国家国旗
└── README.md       # 本文件
```

## 数据来源

- 小组赛数据：豆包AI提供
- 冠军赔率：中国体育彩票官方API
- 国旗：flagcdn.com + 自制SVG

## 浏览器支持

- Chrome / Edge / Firefox / Safari 最新版
- 移动端响应式适配

---

Built for 2026 FIFA World Cup 🏆
