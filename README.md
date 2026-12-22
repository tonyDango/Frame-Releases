# Frame

**用一句创意开始，和导演助手一起完成短片。**

Frame 是一款桌面视频创作工具。你可以从剧本、参考图或分镜开始，安排角色和机位，预审提示词，生成画面与声音，最后在时间线上剪辑并导出。

## 下载安装

| 系统 | 正式发布的最新测试包 |
| --- | --- |
| Windows 64 位 | [下载 Windows 安装包](https://github.com/tonyDango/Frame-Releases/releases/latest/download/Frame-Windows-x64.msi) |
| 配备 Apple 芯片的 Mac，macOS 14 或更高版本 | [下载 Mac 拖拽安装版 DMG](https://github.com/tonyDango/Frame-Releases/releases/download/v1.17.0/Frame-macOS-arm64.dmg) |

[查看各版本的更新说明与附件](https://github.com/tonyDango/Frame-Releases/releases)

## 在 Mac 上安装 Frame

1. 双击下载的 **DMG**。在弹出的访达窗口里，把左边的 **Frame** 拖进右边的 **应用程序** 文件夹。
2. 复制完成后，推出 Frame 磁盘，再到「应用程序」里双击 Frame。无需运行 PKG。
3. 测试版使用本地签名，尚无 Apple Developer ID 和 Apple 公证。若首次启动时系统仅提示无法验证开发者或无法检查恶意软件，请先确认来源可信，核对 [DMG 校验值](https://github.com/tonyDango/Frame-Releases/releases/tag/v1.17.0)，再到「系统设置 → 隐私与安全性」，在 Frame 旁点「仍要打开」，再确认「打开」。参见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

若提示「已损坏」「会损坏电脑」或校验不一致，请停止安装。无需关闭系统安全保护。

<details>
<summary>如何核对 Mac 安装包的校验值？</summary>

在「终端」中输入 `shasum -a 256`，再加一个空格，将下载的 DMG 文件拖进终端窗口，按回车。将输出开头的 64 位字符与发布页的 DMG SHA-256 比较，应完全一致。

</details>

如需备用格式，可下载 [Mac 版 ZIP](https://github.com/tonyDango/Frame-Releases/releases/download/v1.17.0/Frame-macOS-arm64.zip)，按解压后的指南操作。Windows 测试包暂未使用发布者证书签名。

## 可灵 4.5 Preview

在「设置 → 模型连接 → 供应商连接 → 可灵 AI」填入已开通 4.5 Preview 的 API Key。回到「正在使用」，在「参考 / 文生视频」或「首尾帧视频」搜索 `可灵 4.5`。两个入口独立保存，支持 3–45 秒。制作手绘短片时，在创作画布的「导演写法」选择「二维动画」。

480p 样片和 1080p 正片分开计费。仅生成样片不会自动购买正片。

## Seedance 2.6

在「设置 → 模型连接」中打开「参考 / 文生视频」或「首尾帧视频」，搜索 `2.6` 即可选用。两个入口独立保存。需要已开通对应模型的火山方舟账号。原有作品和模型选择会保留。

## 第一次使用

1. 先在演示模式里试做一部短片，熟悉创作、评审与后期流程。
2. 真实制作前，在设置里连接你的模型。使用云端模型可能产生费用。
3. 写下想法，添加参考图，在导演对话中选择合适的制片权限。点「一键成片」开始制作，或逐步处理各个镜头。

从 1.16.0 起，Frame 每次启动时会在后台检查此仓库。有新版本时，应用会展示更新说明，可选择立即更新或稍后处理。下载后将验证更新清单签名和文件摘要。更新前请保存正在编辑的内容。

此仓库用于分发 Frame 测试版本。请勿在公开反馈中上传 API 密钥、私人素材或完整项目数据库。
