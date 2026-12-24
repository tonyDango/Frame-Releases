# Frame

**用一句创意开始，和导演助手一起完成短片。**

Frame 是一款桌面视频创作工具。你可以从剧本、参考图或分镜开始，安排角色和机位，预审提示词，生成画面与声音，最后在时间线上剪辑并导出。

[使用手册](docs/README.md) · [制作第一条短片](docs/first-film.md) · [问题反馈与功能建议](https://github.com/tonyDango/Frame-Releases/issues/new/choose) · [账号与数据](docs/privacy.md)

## Frame 1.20.0

左上角可打开项目主页、使用手册和问题反馈。点击左下角头像可用邮箱验证码登录，短信暂未开放。仍可免登录在本机创作。

未登录时基础使用次数只保存在本机。登录后，新的基础计数会按日期、版本和系统类别汇总。作品统计默认关闭，可在「账号与隐私」开启或删除。统计不含提示词、对话、原始作品、密钥和原始报错。[了解数据用途](docs/privacy.md)

## 下载安装

| 系统 | 正式发布的最新测试包 |
| --- | --- |
| Windows 64 位 | [下载 Windows 安装包](https://github.com/tonyDango/Frame-Releases/releases/latest/download/Frame-Windows-x64.msi) |
| 配备 Apple 芯片的 Mac，macOS 14 或更高版本 | [下载 Mac 版 ZIP](https://github.com/tonyDango/Frame-Releases/releases/download/v1.20.0/Frame-macOS-arm64.zip) |

[查看各版本的更新说明与附件](https://github.com/tonyDango/Frame-Releases/releases)

## 在 Mac 上安装 Frame

当前新版可从上方下载 ZIP。解压后把 Frame 拖入「应用程序」，核对[发布页上的 ZIP 校验值](https://github.com/tonyDango/Frame-Releases/releases/tag/v1.20.0)。如使用拖拽安装版，可按下面步骤操作。

1. 双击下载的 **DMG**。在弹出的访达窗口里，把左边的 **Frame** 拖进右边的 **应用程序** 文件夹。
2. 复制完成后，推出 Frame 磁盘，再到「应用程序」里双击 Frame。无需运行 PKG。
3. 测试版使用本地签名，尚无 Apple Developer ID 和 Apple 公证。若首次启动时系统仅提示无法验证开发者或无法检查恶意软件，请先确认来源可信，核对 [DMG 校验值](https://github.com/tonyDango/Frame-Releases/releases/tag/v1.19.0)，再到「系统设置 → 隐私与安全性」，在 Frame 旁点「仍要打开」，再确认「打开」。参见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

若提示「已损坏」「会损坏电脑」或校验不一致，请停止安装。无需关闭系统安全保护。

<details>
<summary>如何核对 Mac 安装包的校验值？</summary>

在「终端」中输入 `shasum -a 256`，再加一个空格，将下载的 DMG 文件拖进终端窗口，按回车。将输出开头的 64 位字符与发布页的 DMG SHA-256 比较，应完全一致。

</details>

如需备用格式，可下载 [Mac 版 ZIP](https://github.com/tonyDango/Frame-Releases/releases/download/v1.20.0/Frame-macOS-arm64.zip)，按解压后的指南操作。Windows 测试包暂未使用发布者证书签名。

## 本地推理

在「设置 → 模型连接 → 本地推理」中，左侧选择图片模型，右侧分别选择参考生视频和首尾帧视频。两项视频设置独立保存。先看本机推荐，点击型号查看容量和剩余下载量。展开时详情覆盖同一栏的相邻选项，再点一次或按 Esc 恢复。

- 图片可选 Ming-Image 0.2 Design、MiniMax H3-Image、Qwen-Image 2.1、FLUX.3 Image Klein 等。人物一致性可同时参考图片编辑榜。
- 已安装 H3 时，Pika H3 Flex 可复用对应的多图或首尾帧权重。两种模式各有独立适配器。
- FLUX.3 和 LTX-2.5 需要在官方模型页接受许可。点「查看所需文件」，将指定权重下载到同一文件夹，点「导入已有权重」选择这个文件夹。已有 ComfyUI 可直接用「连接已有服务」检测。
- 本地名次来自 [AA 开放权重文生图榜](https://artificialanalysis.ai/image/leaderboard/text-to-image)和[图生视频榜](https://artificialanalysis.ai/video/leaderboard/image-to-video)。在原榜选择 Open weights。评测条件与本机精度、分辨率或工作流可能不同。未匹配的型号不显示名次。

## 语音输入与连接

点击导演输入框的麦克风开始录音，最多两分钟。点勾号后由内置 Whisper Base 在本机转写，检查文字后再发送。语音输入无需配置密钥，发送后导演会按当前模型设置处理文字。旁白可选千问 Audio TTS 3.1 Flash、Plus 和豆包 TTS 3.0。

海外 Gemini 型号通过 4Router 使用。曾选择直连的用户需在对应栏目重新选模型并单独配置中转凭据。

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
