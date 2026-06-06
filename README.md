# 🔥 坦克大战 (Tank Battle)

一个基于 HTML5 Canvas 的经典坦克大战游戏，纯前端实现，无需任何后端。

## 🎮 在线试玩

直接在浏览器中打开 `index.html` 即可开始游戏！

## 🎯 游戏玩法

- **WASD** 或 **方向键** 控制坦克移动
- **空格键** 发射炮弹
- **P键** 暂停游戏

### 游戏目标

1. 消灭所有敌方坦克
2. 保护自己的基地（黄色星星）不被摧毁
3. 通关全部 5 个关卡！

## ✨ 游戏特性

- 🏆 **5个关卡**，难度逐步提升
- 🤖 **智能敌人 AI**，会自动追踪玩家
- 🛡️ **出生护盾保护**
- 💥 **粒子爆炸特效**
- 🔊 **音效系统**（射击、爆炸、命中）
- 📊 **分数排行榜**（本地存储最高分）
- 🧱 **多种地形**：砖墙、钢墙、水域、草地
- ⭐ **基地保护机制**

## 🗺️ 地形说明

| 地形 | 说明 |
|------|------|
| 🧱 砖墙 | 可被普通炮弹摧毁 |
| 🔩 钢墙 | 只有强力炮弹才能摧毁 |
| 💧 水域 | 坦克无法通过 |
| 🌿 草地 | 坦克可以隐藏其中 |
| ⭐ 基地 | 保护它！被摧毁则游戏结束 |

## 🚀 本地运行

```bash
# 克隆仓库
git clone https://github.com/yourusername/tank-battle.git

# 进入目录
cd tank-battle

# 直接在浏览器中打开
open index.html
```

或者使用本地服务器：

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .

# 然后访问 http://localhost:8080
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3
- Web Audio API (音效)
- LocalStorage (数据持久化)

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML + CSS + JS）
└── README.md     # 项目说明
```

> 注：本项目为单文件实现，所有代码都包含在 `index.html` 中，方便直接运行和分享。

## 📸 截图

![游戏截图](screenshot.png)

## 📝 更新日志

### v1.0.0
- ✅ 基础游戏玩法
- ✅ 5个关卡
- ✅ 敌方AI
- ✅ 音效系统
- ✅ 粒子特效
- ✅ 本地排行榜

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

---

Made with ❤️ by Tank Battle Team
