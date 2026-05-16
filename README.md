# 北京浮生记 (Beijing Fushengji) - PC游戏源代码

这是经典Windows游戏 **北京浮生记** 的完整源代码。北京浮生记是一款以北京为背景的经营模拟类游戏。

## 📋 项目信息

| 项目 | 详情 |
|------|------|
| **游戏名称** | 北京浮生记 PC版 |
| **版本** | v1.2.2 |
| **编程语言** | C++ |
| **开发工具** | Visual C++ 6.0 |
| **编译环境** | Windows XP 及以上 |
| **框架** | MFC (Microsoft Foundation Classes) |
| **许可证** | GPL v2.0 |
| **原作者** | Guo xianghao (郭相浩) |
| **源码地址** | https://github.com/chrisguo/beijing_fushengji |

## 🎮 游戏特色

- 📍 以真实北京为背景的经营模拟游戏
- 💼 完整的经济系统和社交系统
- 🏠 房产购买与管理系统
- 💰 银行理财和股票交易
- 📰 动态新闻系统
- 🏆 排行榜和成就系统
- 🎵 背景音乐和音效系统

## 🛠️ 编译环境要求

### 必需软件
- **Visual C++ 6.0** (推荐 SP6 或更高版本)
- **Windows XP/7/8/10** (Windows 11 需兼容性模式)
- **DirectX 9.0c** (用于音效和图形渲染)

### 项目文件结构

```
beijing_fushengji/
├── DualListDemo.dsw      # Visual Studio 工作区文件
├── DualListDemo.dsp      # Visual Studio 项目文件
├── StdAfx.h/cpp          # 预编译头文件
├── DualListDemo.h/cpp    # 应用程序主类
├── DualListDemoDlg.h/cpp # 主对话框类
├── SelectionDlg.h/cpp    # 人物选择对话框
├── StoryDlg.h/cpp        # 故事剧情对话框
│
├── [游戏逻辑模块]
├── BankJiaoyi.h/cpp      # 银行交易模块
├── EnterBank.h/cpp       # 进入银行界面
├── Ticker.h/cpp          # 股票行情显示
├── BuyDlg.h/cpp          # 购买对话框
├── SellDlg.h/cpp         # 出售对话框
│
├── [UI 组件]
├── BitmapDialog.h/cpp    # 位图对话框
├── BtnST.h/cpp           # 自定义按钮控件
├── StaticCounter.h/cpp   # 文字计数显示
├── TipDlg.h/cpp          # 提示对话框
├── HyperLink.cpp         # 超链接控件
│
├── [资源文件]
├── DualListDemo.rc       # 资源脚本文件
├── resource.h            # 资源头文件
├── sound/                # 音效文件目录
├── res/                  # 图像资源目录
│
├── [数据文件]
├── News.txt              # 游戏新闻文本
├── Tips.txt              # 游戏提示文本
├── helpinfo              # 帮助信息文件
└── score.txt             # 高分记录文件
```

## 📦 编译步骤

### 第一步：准备环境

1. 安装 **Visual C++ 6.0** (或更高版本的兼容编译器)
2. 确保系统已安装 **DirectX 9.0c** 或更高版本
3. 克隆或下载本仓库代码

### 第二步：打开项目

1. 启动 Visual C++ 6.0
2. 打开 `DualListDemo.dsw` 文件
3. 等待项目加载完成

### 第三步：编译

**菜单路径：Build → Rebuild All**

编译输出：`Release/DualListDemo.exe`

### 第四步：配置资源

编译完成后，在 `Release` 目录下需要创建以下文件夹和文件。

## 🚀 运行游戏

直接运行生成的 EXE 文件。

---

**游戏版本**: v1.2.2
