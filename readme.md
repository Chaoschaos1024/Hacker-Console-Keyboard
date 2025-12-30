# ⌨️ HackerConsole 键盘模组

> 专为 HackerConsole 手持终端设计的机械键盘模组，提供新旧两代版本，支持完全自主制造与定制化。

![Badge](https://img.shields.io/badge/Hardware-Keyboard_Module-blue) ![Badge](https://img.shields.io/badge/Version-New%2FOld-green) ![Badge](https://img.shields.io/badge/License-MIT-orange)

---

## 📂 项目结构

```
hackerconsole-keyboard/
├── 📁 new_version/          # 新版键盘（推荐）
│   ├── 📁 code/            # 新版键盘固件代码
│   ├── 📁 image/           # 新版相关图片资源
│   ├── 📁 pcb/             # PCB设计与生产文件
│   │   ├── 📁 gerber/      # PCB生产文件
│   │   ├── 📄 bom.csv      # 物料清单
│   │   ├── 📄 placement.csv # 贴片坐标文件
│   │   └── 📄 project.json  # 立创EDA PCB项目文件
│   └── 📁 sch/             # 原理图文件
│       ├── 📄 schematic.pdf # 原理图PDF
│       └── 📄 project.json  # 立创EDA原理图项目文件
│    
└── 📁 old_version/         # 旧版键盘（兼容旧设备）
    ├── 📁 code/            # 旧版键盘固件代码
    ├── 📁 image/           # 旧版相关图片资源
    ├── 📁 pcb/             # PCB设计与生产文件
    │   ├── 📁 gerber/      # PCB生产文件
    │   ├── 📄 bom.csv      # 物料清单
    │   ├── 📄 placement.csv # 贴片坐标文件
    │   └── 📄 project.json  # 立创EDA PCB项目文件
    └── 📁 sch/             # 原理图文件
        ├── 📄 schematic.pdf # 原理图PDF
        └── 📄 project.json  # 立创EDA原理图项目文件

```

---

## 🔧 快速开始

### 1️⃣ 硬件选择
- **新版**：改进布局与手感，推荐现阶段打样使用，以及后续修改
- **旧版**：适用于已有旧版 HackerConsole 设备的替换或维修

### 2️⃣ 自行打样步骤
1. 下载对应版本的 **Gerber 文件** 提交给 PCB 制造商
2. 根据 **BOM 文件** 采购元器件
3. 使用 **贴片坐标文件** 进行 SMT 贴片
4. 焊接剩余插件元件
**⚠️ 重要：新版本的键盘有部分器件不用焊接，如usb接口以及ldo，这部分器件是为了调试使用，根据个人实际需求自行处理**

### 3️⃣ 固件烧录
- 程序已包含在各版本文件夹中
- **⚠️ 重要：请务必使用对应版本的固件进行烧录**

---

## 🛠 开发与定制

### 使用立创EDA编辑
新版键盘包含完整的立创EDA项目文件，位于 `new_version/project/` 目录下，可使用[立创EDA](https://lceda.cn)直接打开并进行修改。

---

## 📌 注意事项
- 确认你的 HackerConsole 设备版本，选择对应的键盘模组
- 烧录固件前，请再次核对硬件版本
- 如有问题，请先查阅相关硬件文档

---

## 🔗 相关项目

### HackerConsole 主项目
了解更多关于 HackerConsole 手持终端的信息，请访问：
> [https://github.com/Chaoschaos1024/Hacker-Console-source-code](https://github.com/Chaoschaos1024/Hacker-Console-source-code)

这里包含完整的设备源码、硬件设计及使用文档。

---

## 📄 许可证
本项目采用 MIT 许可证，详情见 LICENSE 文件。

---

## 🌟 致谢
感谢所有为 HackerConsole 项目做出贡献的开发者和硬件爱好者！

---

*如本项目对你有帮助，欢迎点个 ⭐ Star 支持！*

---

**🛠 由硬件爱好者打造，为极客精神而生。**