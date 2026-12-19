[README.md](https://github.com/user-attachments/files/36579526/README.md)
# PassVault<div align="center">

# PassVault

**本地优先的 macOS 账号密码管理器**

一款轻量、安全的原生 macOS 应用。密码只存系统钥匙串，数据不上传云端，界面采用 Apple 原生 Liquid Glass 液态玻璃风格。

![macOS](https://img.shields.io/badge/macOS-15.0%2B-blue)
![Swift](https://img.shields.io/badge/Swift-5.0-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-1.0.0-brightgreen)

</div>

---

## 为什么选择 PassVault

- **数据只属于你** —— 没有账号系统、没有云端同步、完全离线，所有数据留在你的 Mac。
- **密码不明文落盘** —— 密码存入系统 Keychain，本地 JSON 只保存不含密码的元数据。
- **生物识别加锁** —— 可为单个账号绑定 Touch ID / Face ID，查看密码前先验明身份。
- **原生精致体验** —— SwiftUI + Liquid Glass，自动适配浅色 / 深色模式，支持 VoiceOver。

## 功能

| 功能 | 说明 |
|---|---|
| 三大选项卡 | 主页（卡片网格）、账号详情（列表 + 详情面板）、设置 |
| 账号管理 | 新增、编辑、删除（二次确认）、搜索过滤 |
| 密码安全 | 掩码显示、显隐切换、强度评估、随机生成、剪贴板定时清空 |
| 生物识别 | 单账号 Touch ID / Face ID 加密，最多保护 5 个账号 |
| 头像 | 从访达选图，或一键拉取网站图标（favicon） |
| 便捷操作 | 账号 / 网址 / 密码一键复制、右键快捷菜单、网址跳转 |
| 其他 | 分类标签、闲置自动锁定、浅色 / 深色模式、无障碍支持 |

## 快速开始

### 环境要求

- macOS 15.0 或更高版本（推荐 macOS 26+ 以获得完整 Liquid Glass 效果）
- Xcode 26 或更高版本

### 从源码运行

```bash
git clone https://github.com/jun249/PassVault.git
cd PassVault
open PassVault.xcodeproj
```

在 Xcode 中选择 `PassVault` Scheme，按 `⌘R` 运行。首次启动会询问是否启用生物识别，按设备情况选择即可。

> 使用个人免费 Apple ID 的自动签名即可运行，无需付费开发者账号。

### 从 DMG 安装

下载 `PassVault-1.0.0.dmg`，双击挂载后：

1. 把 PassVault 拖入 Applications 文件夹
2. 双击运行「签名脚本.command」完成签名
3. 从 Applications 启动

若提示「身份不明」，右键点击 app → 打开。

## 项目结构

```
PassVault/
├── PassVault.xcodeproj/          # Xcode 工程配置
└── PassVault/
    ├── App/                      # 应用入口、Info.plist、图标
    ├── Models/                   # Account、PasswordStrength 数据模型
    ├── Services/                 # Keychain、生物识别、头像、剪贴板、状态管理
    └── Views/                    # 主页、账号详情、编辑表单、设置及玻璃组件
```

## 安全设计

- 密码通过 `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` 存入系统 Keychain，本地 JSON 绝不含密码。
- 生物识别保护基于 `SecAccessControl.biometryCurrentSet`，读取密码必须传入已认证的 `LAContext`。
- 元数据与头像图片保存在 `~/Library/Application Support/PassVault/`，随应用沙盒隔离。
- 复制密码可设置超时自动清空剪贴板；闲置可自动锁定并清空内存密码缓存。

> 本项目用于演示与学习。生产环境建议进一步引入主密码派生加密与第三方安全审计。

## 常见问题

**Q：DMG 打开提示「已损坏」或「身份不明」？**
A：DMG 采用 ad-hoc 免费签名、未公证，需按安装步骤运行签名脚本，或右键 app → 打开。如需双击即开无警告，需 Developer ID 证书 + 公证。

**Q：支持 iOS / Windows 吗？**
A：目前仅支持 macOS，是纯原生 SwiftUI 应用，不依赖跨平台 Web 容器。

**Q：数据会同步到云端吗？**
A：不会。PassVault 完全本地运行，没有任何云端上传逻辑。

## 许可证

本项目采用 [MIT](LICENSE) 许可证，可自由使用、修改与分发。

---

<div align="center">

由 SwiftUI 与 Liquid Glass 构建 · 纯原生 macOS 应用

</div>
