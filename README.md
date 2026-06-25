# 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas + JavaScript 实现的经典坦克大战小游戏，可直接在浏览器中运行。

## 🎮 在线试玩

👉 [点击这里在线游玩](https://qiange8605.github.io/tank-battle/)

## 🕹️ 操作说明

- **移动**：`WASD` 或 `方向键`
- **射击**：`空格键`
- **开始 / 重新开始**：点击按钮或按 `Enter`

## 🎯 游戏目标

- 消灭所有敌方坦克即可获胜。
- 保护你的基地（底部中央的 ★）。
- 你有 3 条生命，生命耗尽则游戏结束。

## 🧱 地图元素

| 元素 | 说明 |
|------|------|
| 🟩 绿色坦克 | 玩家 |
| 🟥 红色坦克 | 敌人 |
| 🟫 棕色砖块 | 可破坏的墙 |
| ⬜ 灰色钢块 | 不可破坏的墙 |
| ⭐ 基地 | 需要保护的目标 |

## 🚀 本地运行

无需任何构建工具，直接用浏览器打开 `index.html` 即可：

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

## 📁 文件结构

```
tank-battle/
├── index.html   # 游戏主文件（含 CSS 与 JavaScript）
├── README.md    # 项目说明
└── .gitignore   # Git 忽略规则
```

## 📝 技术特点

- 单文件 HTML，零依赖
- 使用 Canvas 2D 渲染
- 原生 JavaScript 游戏循环与碰撞检测
- Web Audio API 合成音效（无需外部音频资源）
- 支持 GitHub Pages 一键部署

## 📄 License

MIT License — 可自由学习、修改和分发。
