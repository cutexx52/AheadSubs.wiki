# AheadSubs

[English](https://github.com/cutexx52/AheadSubs/wiki/Home) | [简体中文](https://github.com/cutexx52/AheadSubs/wiki/Home.zh-CN)

**提前准备字幕，按你选择的语言观看。**

AheadSubs 提前读取即将播放的音频，识别语音、翻译对白，再把带时间轴的字幕送回播放器。可以在自己的电脑上运行模型，也可以接入云端 API，或混合使用两者，无需等待整部视频处理完再开始观看。

![AheadSubs 工作流程：播放器提供进度，后台提前读取有限音频，使用本地或云端模型识别翻译，再将按原媒体时间对齐的字幕送回播放器。](https://raw.githubusercontent.com/cutexx52/AheadSubs/main/docs/images/aheadsubs-overview.zh-CN.png)

*播放器提供播放头；AheadSubs 处理前方有界区间，将字幕按原媒体时间加载。配图用于解释流程，不是界面截图，也不代表零延迟承诺。*


[快速开始：本地与云端](https://github.com/cutexx52/AheadSubs/blob/main/README.zh-CN.md) · [下载](https://github.com/cutexx52/AheadSubs/releases)

## 文档

仓库每篇 Markdown 文档均可切换英文和简体中文，默认入口为英文。

| 从这里开始 | 内容 |
| --- | --- |
| [Windows 安装](https://github.com/cutexx52/AheadSubs/blob/main/docs/windows.zh-CN.md) | 下载、包选择、安装与系统支持 |
| [桌面助手](https://github.com/cutexx52/AheadSubs/blob/main/docs/desktop.zh-CN.md) | 模型、凭据、托盘和诊断 |
| [字幕调校](https://github.com/cutexx52/AheadSubs/blob/main/docs/tuning.zh-CN.md) | 识别、边界、预读和双语显示 |
| [模型后端](https://github.com/cutexx52/AheadSubs/blob/main/docs/providers.zh-CN.md) | 本地/云端选择、授权和 provider 合约 |
| [Agent / CLI 接入](https://github.com/cutexx52/AheadSubs/blob/main/docs/automation.zh-CN.md) | MCP 配置、文本翻译、整文件 SRT 与自动化 |
| [播放器集成](https://github.com/cutexx52/AheadSubs/blob/main/docs/adapters.zh-CN.md) | PotPlayer、mpv 和新适配器 |
| [HTTP 协议](https://github.com/cutexx52/AheadSubs/blob/main/docs/server.zh-CN.md) / [架构](https://github.com/cutexx52/AheadSubs/blob/main/docs/architecture.zh-CN.md) | API、会话、时间轴与模块边界 |
| [开发与贡献](https://github.com/cutexx52/AheadSubs/blob/main/docs/contributing.zh-CN.md) | 开发、测试和 Agent PR 到合并流程 |
| [发布与预算](https://github.com/cutexx52/AheadSubs/blob/main/docs/releases.zh-CN.md) | 自动预览版、构建验证和成本控制 |
| [性能与设备](https://github.com/cutexx52/AheadSubs/blob/main/docs/performance.zh-CN.md) | 实测数据与验证范围 |
| [Windows 打包](https://github.com/cutexx52/AheadSubs/blob/main/packaging/README.zh-CN.md) | 构建与安装验证 |

Wiki 仅作导航，正文在主仓库通过 PR 维护。文档新增、移动或删除时，同步检查中英文 Wiki；带文字的图片分别引用对应语言版本。
