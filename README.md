# 坦克大战 - Tank Battle Game

一款基于 HTML5 Canvas 开发的经典坦克大战网页游戏，支持 GitHub Pages 部署。

## 🎮 游戏介绍

这是一款经典的坦克大战游戏，玩家需要控制坦克消灭所有敌人，同时保护自己的基地（老巢）。游戏采用像素风格设计，致敬经典游戏《坦克大战》。

### 游戏特色

- 🎯 **经典玩法**：消灭所有敌人进入下一关
- 🛡️ **基地保护**：保护老巢不被摧毁，老巢完好时可以无限复活
- 🗺️ **多样地形**：砖墙、钢墙、草地、水域等不同地形
- 🎨 **像素风格**：经典的8位像素风格设计
- ⚡ **流畅体验**：60FPS 流畅游戏体验
- 📱 **移动端支持**：完美适配手机和平板，支持触摸控制

## 🎮 游戏操作

### 桌面端
- **方向键** - 移动坦克
- **WASD** - 控制炮管方向
- **空格键** - 发射子弹
- **P键** - 暂停/继续游戏

### 移动端
- 使用屏幕下方的虚拟按键控制
- **方向键区域** - 移动坦克
- **WASD区域** - 控制炮管方向
- **发射按钮** - 发射子弹
- 游戏会自动适配手机屏幕大小

## 🚀 快速开始

### 本地运行

1. 克隆或下载此仓库
2. 直接在浏览器中打开 `index.html` 文件即可开始游戏

### GitHub Pages 部署

#### 方法一：通过 GitHub 网页界面

1. 将代码推送到 GitHub 仓库
2. 进入仓库的 **Settings**（设置）
3. 在左侧菜单找到 **Pages**（页面）
4. 在 **Source**（源）中选择 **main** 分支（或你的主分支）
5. 选择 **/ (root)** 作为文件夹
6. 点击 **Save**（保存）
7. 等待几分钟，GitHub 会生成你的网站地址：`https://你的用户名.github.io/仓库名/`

#### 方法二：使用 gh-pages 分支

1. 创建并切换到 `gh-pages` 分支：
   ```bash
   git checkout -b gh-pages
   ```

2. 将 `index.html` 放在根目录

3. 提交并推送：
   ```bash
   git add index.html
   git commit -m "Deploy to GitHub Pages"
   git push origin gh-pages
   ```

4. 在仓库设置中选择 `gh-pages` 分支作为源

## 📁 项目结构

```
.
├── index.html          # 游戏主文件（GitHub Pages 入口）
├── tank-battle.html    # 游戏源文件
├── README.md          # 项目说明（中文）
└── README.en.md       # 项目说明（英文）
```

## 🎯 游戏规则

1. **目标**：消灭地图上的所有敌方坦克
2. **基地**：保护底部中央的老巢，老巢有10点生命值
3. **复活**：只要老巢完好，玩家可以无限复活
4. **失败**：老巢被摧毁后游戏结束
5. **关卡**：消灭所有敌人后进入下一关，难度递增

## 🛠️ 技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式设计
- **JavaScript** - 游戏逻辑
- **Canvas API** - 游戏渲染

## 📝 开发说明

### 游戏特性

- 使用 Canvas 2D API 进行游戏渲染
- 实时碰撞检测系统
- AI 敌人自动寻路和攻击
- 多种地形和障碍物
- 爆炸特效和动画

### 浏览器兼容性

**桌面端：**
- Chrome/Edge（推荐）
- Firefox
- Safari
- 其他现代浏览器

**移动端：**
- iOS Safari（推荐）
- Android Chrome（推荐）
- 其他移动浏览器
- 支持横屏和竖屏模式

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

- 致敬经典游戏《坦克大战》(Battle City)
- 感谢所有贡献者和玩家

---

**享受游戏，保护基地！** 🎮🛡️
