# Frame

**用一句创意开始，和导演助手一起完成短片。**

Frame 是一款桌面视频创作工具。你可以从剧本、参考图或分镜开始，安排角色和机位，预审提示词，生成画面与声音，最后在时间线上剪辑并导出。

## 下载安装

| 系统 | 正式发布的最新测试包 |
| --- | --- |
| Windows 64 位 | [下载 Windows 安装包](https://github.com/tonyDango/Frame-Releases/releases/latest/download/Frame-Windows-x64.msi) |
| 配备 Apple 芯片的 Mac，macOS 14 或更高版本 | [下载 Mac 测试版 ZIP](https://github.com/tonyDango/Frame-Releases/releases/download/v1.16.0/Frame-macOS-arm64.zip) |

[查看各版本的更新说明与附件](https://github.com/tonyDango/Frame-Releases/releases)

## Mac 首次打开

1. 下载上方的 ZIP，解压后把 **Frame.app** 拖进「应用程序」。无需运行 PKG。压缩包里有一份图文指南。
2. 从「应用程序」双击 Frame。测试版使用本地签名，尚无 Apple Developer ID 和 Apple 公证，macOS 可能会提醒无法验证开发者或无法检查恶意软件。
3. 仅在确认来源可信、ZIP 与[发行页校验值](https://github.com/tonyDango/Frame-Releases/releases/tag/v1.16.0)一致，且遇到上述提醒时，打开「系统设置 → 隐私与安全性」，在 Frame 旁选择「仍要打开」，再确认「打开」。参见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

若提示「已损坏」「会损坏电脑」或校验不一致，请停止安装。无需关闭系统安全保护。Windows 测试包暂未使用发布者证书签名。

## 第一次使用

1. 先在演示模式里试做一部短片，熟悉创作、评审与后期流程。
2. 真实制作前，在设置里连接你的模型。使用云端模型可能产生费用。
3. 写下想法，添加参考图，在导演对话中选择合适的制片权限。点「一键成片」开始制作，或逐步处理各个镜头。

从 1.16.0 起，Frame 每次启动时会在后台检查此仓库。有新版本时，应用会展示更新说明，可选择立即更新或稍后处理。下载后将验证更新清单签名和文件摘要。更新前请保存正在编辑的内容。

此仓库用于分发 Frame 测试版本。请勿在公开反馈中上传 API 密钥、私人素材或完整项目数据库。
