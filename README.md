# C++ Racing

第一人称赛车游戏，基于 SFML 开发。

## 项目结构

```
.
├── src/                # 源代码
│   └── main.cpp
├── assets/             # 游戏资源
│   ├── images/         # 图片素材
│   └── sounds/         # 音效与背景音乐
├── lib/                # 运行时依赖 DLL
├── C++racing.sln      # Visual Studio 解决方案
├── C++racing.vcxproj  # VS 项目文件
└── .gitignore
```

## 环境要求

- Visual Studio 2022 (v143 工具集)
- [SFML 2.6.x](https://www.sfml-dev.org/)
- 设置环境变量 `SFML_HOME` 指向 SFML 安装目录（包含 `include/` 和 `lib/` 子目录）

## 构建

1. 用 Visual Studio 打开 `C++racing.sln`
2. 选择 `Debug | x64` 或 `Release | x64` 配置
3. 生成解决方案（`Ctrl+Shift+B`）

构建完成后，`lib/` 中的 DLL 会自动复制到输出目录。

## 玩法

| 按键 | 功能 |
|------|------|
| ↑ / ↓ | 加速 / 减速 |
| ← / → | 左右移动 |
| Space | 跳跃 |

赛道上会出现运算符和数字道具，拾取后会改变分数。
