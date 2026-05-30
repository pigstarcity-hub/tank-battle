# 🎮 坦克大战 - Tank Battle

一个使用纯 HTML5 Canvas 开发的浏览器坦克大战游戏。

![Game Screenshot](screenshot.png)

## 🎯 游戏特性

- **WASD / 方向键** 移动坦克
- **鼠标瞄准** + **左键射击**
- **R 键** 快速装弹
- 多种敌人 AI，会追踪玩家并躲避障碍
- 可破坏的砖墙 和 不可破坏的钢铁墙
- **道具系统**：❤️ 回血 | ⚡ 加速 | 🔥 快速射击
- **波次系统**：击败所有敌人进入下一波，难度递增
- 击中后短暂无敌时间
- 爆炸粒子特效

## 🚀 如何运行

1. 克隆仓库
```bash
git clone https://github.com/YOUR_USERNAME/tank-battle.git
```

2. 直接用浏览器打开 `index.html`

或者使用任意 HTTP 服务器：
```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

然后在浏览器访问 `http://localhost:8080`

## 🎮 操作说明

| 按键 | 功能 |
|------|------|
| WASD / 方向键 | 移动坦克 |
| 鼠标移动 | 瞄准 |
| 鼠标左键 | 开火 |
| R 键 | 快速装弹 |

## 🛠 技术栈

- 纯 HTML5 + CSS3 + JavaScript
- Canvas 2D 渲染
- 零依赖，单文件即可运行

## 📝 License

MIT
