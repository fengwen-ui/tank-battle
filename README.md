# 🎮 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas 制作的经典坦克大战游戏，灵感来源于经典 FC/NES 游戏 **Battle City**。

## 🎯 游戏特色

- 🕹️ **经典玩法** — 控制坦克，消灭敌人，保护基地
- 🧱 **多种地形** — 砖墙（可破坏）、钢铁（不可破坏）、河流（不可通行）、树林（视野遮挡）
- 🎨 **Canvas 绘制** — 纯前端实现，无需任何依赖
- 📱 **触屏支持** — 移动端也可以游玩
- 🔊 **简易音效** — 使用 Web Audio API 生成射击和爆炸音效
- 🏆 **关卡系统** — 3 种内置地图，无限循环，难度递增
- 💀 **生命系统** — 3 条命，被击中后短暂无敌保护

## 🎮 操作说明

| 按键 | 操作 |
|------|------|
| `↑` `↓` `←` `→` | 移动坦克 |
| `空格` | 发射子弹 |
| `P` | 暂停 / 继续 |

## 🚀 快速开始

直接在浏览器中打开 `index.html` 即可游玩！

```bash
# 或者使用任意 HTTP 服务器
npx serve .
# 然后访问 http://localhost:3000
```

## 🏗️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- Web Audio API
- CSS3

## 📂 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML / CSS / JS）
└── README.md     # 项目说明
```

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
