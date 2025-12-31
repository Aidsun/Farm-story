# 🌾 Farm-Story (农村物语)




  <p align="center">
    <strong>一个基于 Unity 引擎开发的 2D 像素风农场模拟经营游戏</strong>
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/Unity-2021.3%2B-black?logo=unity" alt="Unity">
    <img src="https://img.shields.io/badge/Language-C%23-blue?logo=csharp" alt="C#">
    <img src="https://img.shields.io/badge/Platform-PC%20%7C%20Web-lightgrey" alt="Platform">
  </p>

---

## 📖 项目介绍 (Introduction)

**Farm-Story** 是一个致敬《星露谷物语》(Stardew Valley) 的完整 2D 农场模拟游戏案例。本项目涵盖了从**角色控制、耕种系统、背包管理**到**场景交互**等核心游戏机制的完整实现。

该项目旨在展示 Unity 2D 游戏开发的综合能力，同时也作为一个优秀的学习资源，帮助开发者理解复杂游戏系统的架构与解耦。

## ✨ 核心功能 (Key Features)

本项目实现了以下核心游戏机制：

### 🛠️ 交互与系统
* **角色控制 (Player Controller)**：流畅的 2D 角色移动与动画状态机切换。
* **背包系统 (Inventory System)**：
  * 支持物品的拾取、拖拽交换、丢弃。
  * 动态数据结构管理物品槽位与 UI 同步。
* **时间系统 (Time Manager)**：
  * 模拟游戏内的昼夜更替与光照变化。
  * 季节与日期计算系统。
* **持久化存储 (Save/Load)**：支持游戏进度的保存与读取（JSON/Binary）。

### 🌿 农场玩法
* **耕种系统 (Farming System)**：
  * **锄地**：基于 Tilemap 的网格交互，改变地形状态。
  * **播种与生长**：农作物具有多个生长阶段，需每日浇水。
  * **收割**：成熟作物收割后自动进入背包。
* **景观互动**：
  * 树木/草丛遮挡半透明效果。
  * 场景物品（如杂草、石块）的破坏与掉落。

### 🗺️ 地图与场景
* **场景切换 (Scene Transition)**：无缝加载不同场景（农场、房屋、野外），并保留角色位置状态。
* **Tilemap 绘制**：分层绘制地形、碰撞体与装饰物。

## 🏗 技术架构 (Tech Stack)

* **引擎版本**：Unity 2021.3 LTS (或更高版本)
* **编程语言**：C#
* **核心技术点**：
  * **ScriptableObject**：用于物品数据（ItemData）和作物属性的配置管理。
  * **Tilemap System**：高效的 2D 地图构建与网格交互。
  * **Observer Pattern (观察者模式)**：用于事件系统（如时间变更通知、背包更新）。
  * **Singleton Pattern (单例模式)**：管理全局管理器（GameManager, TimeManager）。
  * **Object Pooling (对象池)**：优化掉落物与特效的生成性能。

## 📂 项目结构 (Project Structure)

```text
Farm-story/
├── Assets/
│   ├── Scripts/            # 核心代码逻辑
│   │   ├── Player/         # 玩家控制
│   │   ├── Inventory/      # 背包逻辑
│   │   ├── Farming/        # 耕种系统
│   │   ├── Managers/       # 全局管理器 (Time, Game, Save)
│   │   └── UI/             # 界面逻辑
│   ├── Sprites/            # 游戏美术资源
│   ├── Scenes/             # 游戏场景文件
│   ├── Prefabs/            # 预制体
│   └── Data/               # ScriptableObject 数据文件
├── ProjectSettings/        # 项目设置
└── README.md               # 说明文档
```

## 🚀 快速开始 (Getting Started)

### 环境要求

- Unity Hub
- Unity Editor (建议 2021.3.x 或更高)
- Visual Studio / JetBrains Rider / VS Code

### 安装步骤

1. **克隆仓库**：

   Bash

   ```
   git clone [https://github.com/Aidsun/Farm-story.git](https://github.com/Aidsun/Farm-story.git)
   ```

2. **打开项目**：

   - 启动 Unity Hub。
   - 点击 "Open" -> "Add project from disk"。
   - 选择克隆下来的 `Farm-story` 文件夹。

3. **运行游戏**：

   - 在 Project 窗口找到 `Assets/Scenes` 文件夹。
   - 双击打开 `PersistentScene` 或 `MainScene`。
   - 点击编辑器顶部的 ▶️ **Play** 按钮。

## 🎮 操作说明 (Controls)

| **按键**          | **功能**               |
| ----------------- | ---------------------- |
| **W / A / S / D** | 角色移动               |
| **Shift**         | 奔跑 / 行走切换        |
| **鼠标左键**      | 使用工具 / 攻击 / 交互 |
| **B / Tab**       | 打开/关闭背包          |
| **E**             | 拾取物品 / 对话        |

<div align="center">

