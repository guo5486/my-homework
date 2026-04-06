# 🐍 霓虹贪吃蛇 | Neon Snake

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://yourusername.github.io/neon-snake-game/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个赛博朋克风格的网页版贪吃蛇游戏，具有霓虹视觉效果和流畅的游戏体验。

![Game Screenshot](assets/screenshot.png)

## 🎮 在线试玩

👉 **[点击这里开始游戏](https://yourusername.github.io/neon-snake-game/)**

## ✨ 特性

- 🌈 **赛博朋克霓虹风格** - 青色和粉色的渐变配色，发光效果
- 🎨 **自定义Logo** - 独特的霓虹蛇形Logo设计
- 📱 **响应式设计** - 完美适配桌面和移动设备
- 🎯 **流畅操作** - 支持键盘方向键、WASD和触屏控制
- 💾 **本地存储** - 自动保存最高分记录
- ⚡ **渐进难度** - 速度随分数增加而提升
- 🎊 **粒子特效** - 吃食物时的爆炸粒子效果

## 🚀 技术栈

- **HTML5 Canvas** - 游戏渲染
- **CSS3** - 霓虹视觉效果和动画
- **原生 JavaScript** - 游戏逻辑（无外部依赖）

## 📁 项目结构

```
neon-snake-game/
├── index.html          # 游戏主文件
├── assets/
│   ├── logo.png        # 游戏Logo (400x400)
│   ├── favicon.png     # 网站图标 (32x32)
│   └── logo-180.png    # Apple Touch Icon
├── README.md           # 项目说明
└── LICENSE             # MIT许可证
```

## 🛠️ 本地运行

1. 克隆仓库
```bash
git clone https://github.com/yourusername/neon-snake-game.git
```

2. 进入目录
```bash
cd neon-snake-game
```

3. 用浏览器打开 `index.html`

或者使用本地服务器：
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve
```

然后访问 `http://localhost:8000`

## 🎮 操作说明

| 操作 | 按键 |
|------|------|
| 移动 | ↑ ↓ ← → 或 W A S D |
| 暂停/继续 | 空格键 |
| 重新开始 | R 键 |

**移动端**：使用屏幕下方的方向按钮

## 📝 自定义

### 修改Logo
替换 `assets/logo.png` 为你自己的Logo图片（建议400x400像素）

### 调整游戏难度
在 `index.html` 中修改配置：
```javascript
const config = {
    initialSpeed: 150,    // 初始速度（毫秒）
    minSpeed: 50,         // 最快速度
    speedDecrement: 2,    // 每次加速减少的毫秒数
    // ...
};
```

### 更换配色
修改 CSS 变量：
```css
:root {
    --neon-cyan: #00f5ff;    /* 主色调 */
    --neon-green: #00d4aa;   /* 次要色 */
    --neon-pink: #ff006e;    /* 食物颜色 */
}
```

## 📄 许可证

本项目采用 [MIT 许可证](LICENSE) - 自由使用、修改和分发

## 🙏 致谢

- 字体：[Orbitron](https://fonts.google.com/specimen/Orbitron) - Google Fonts
- 灵感：经典贪吃蛇游戏 + 赛博朋克2077视觉风格

---

Made with 💜 and JavaScript
