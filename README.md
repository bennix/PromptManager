# 提示词管理器 (Prompt Manager)

> **License / 许可:** Original code authored by bennix: **MITNC-1.0**.
> Upstream and third-party material retain their original terms and notices.
> See [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md) for the current licensing scope.


一个功能完整的 macOS Swift 应用程序，用于管理和组织 AI 提示词。智能搜索和一键复制功能。

## ✨ 主要功能


### 🔍 智能搜索和过滤
- 实时文本搜索提示词标题、内容和关键词
- 按分类过滤（写作、编程、分析、创意、商务、学习）
- 按用途过滤（聊天机器人、内容生成、代码审查、翻译、总结、头脑风暴）
- 组合过滤条件支持

### 📋 剪贴板集成
- 一键复制提示词内容到剪贴板
- 支持键盘快捷键操作
- 复制确认提示

### 🏷️ 分类和标签管理
- 预定义的 6 个分类，每个分类有独特的颜色和图标
- 6 种常用用途定义
- 自定义关键词标签系统
- 视觉化的分类选择界面

### 💾 数据持久化
- 自动保存所有提示词、分类和用途
- 使用 UserDefaults 进行本地存储
- 应用重启后数据保持不变



### 现代化设计
- 采用 SwiftUI 和 macOS 设计规范
- 响应式布局适配不同窗口大小
- 美观的颜色主题和图标系统


## 🚀 预设示例

应用程序包含 6 个精心设计的示例提示词：

1. **代码审查助手** - 用于代码质量检查和优化建议
2. **文章写作助手** - 帮助创作各类文章内容
3. **翻译专家** - 专业的多语言翻译服务
4. **创意头脑风暴** - 激发创新思维和想法生成
5. **商务邮件助手** - 撰写专业商务邮件
6. **学习总结助手** - 总结学习材料和知识要点



## 🛠️ 技术特性

- **Swift 5** 和 **SwiftUI** 框架
- **MVVM 架构模式** 确保代码组织清晰
- **响应式数据绑定** 实现实时界面更新
- **模块化设计** 便于功能扩展和维护
- **macOS 专用优化** 充分利用平台特性

## 📁 项目结构

```
promptManager/
├── Models.swift              # 数据模型定义
├── PromptManager.swift       # 数据管理和业务逻辑
├── ContentView.swift         # 主界面布局
├── Views/
│   ├── PromptListView.swift  # 提示词列表视图
│   ├── PromptDetailView.swift # 详细信息视图
│   └── PromptEditView.swift  # 编辑和创建视图
├── Localizable.xcstrings     # 多语言字符串配置
└── Assets.xcassets/          # 应用图标和颜色资源
```

## 🔧 开发环境

- **macOS 15.5+**
- **Xcode 16.0+**
- **Swift 5.0+**
- **SwiftUI 4.0+**

## 📝 许可证

[MITNC-1.0](LICENSE) · [Scope / 许可范围](LICENSING.md)

---

**开发者**: AI Assistant  
**版本**: 1.0.0  
**更新日期**: 2025年7月4日

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
