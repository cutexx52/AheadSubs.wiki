# AheadSubs

[English](https://github.com/cutexx52/AheadSubs/wiki/Home) | [简体中文](https://github.com/cutexx52/AheadSubs/wiki/Home.zh-CN)

**Subtitles prepared ahead of playback, in the language you choose.**

AheadSubs reads upcoming audio, transcribes speech, translates dialogue, and sends timed subtitles back to your player. Run models on your own computer, connect cloud APIs, or combine both—without waiting for a whole video to finish processing.

![AheadSubs workflow: player position drives bounded audio look-ahead, local or cloud transcription and translation, and timed subtitles returned to the player.](https://raw.githubusercontent.com/cutexx52/AheadSubs/main/docs/images/aheadsubs-overview.png)

*The player supplies the playhead. AheadSubs processes a bounded window ahead of it and loads subtitles on the original media timeline. The illustration shows the workflow, not a screenshot or a zero-latency guarantee.*


[Quick start: local and cloud](https://github.com/cutexx52/AheadSubs/blob/main/README.md) · [Downloads](https://github.com/cutexx52/AheadSubs/releases)

## Documentation

Every repository Markdown page offers an English / Simplified Chinese switch. English is the default entry point.

| Start here | What it covers |
| --- | --- |
| [Windows setup](https://github.com/cutexx52/AheadSubs/blob/main/docs/windows.md) | Downloads, packages, installation and supported systems |
| [Desktop guide](https://github.com/cutexx52/AheadSubs/blob/main/docs/desktop.md) | Models, credentials, tray controls and diagnostics |
| [Subtitle tuning](https://github.com/cutexx52/AheadSubs/blob/main/docs/tuning.md) | Recognition, boundaries, look-ahead and bilingual display |
| [Providers](https://github.com/cutexx52/AheadSubs/blob/main/docs/providers.md) | Local/cloud choices, authorization and provider contracts |
| [Agent / CLI integrations](https://github.com/cutexx52/AheadSubs/blob/main/docs/automation.md) | MCP setup, text translation, whole-file SRT and automation |
| [Player integrations](https://github.com/cutexx52/AheadSubs/blob/main/docs/adapters.md) | PotPlayer, mpv and new adapters |
| [HTTP protocol](https://github.com/cutexx52/AheadSubs/blob/main/docs/server.md) / [Architecture](https://github.com/cutexx52/AheadSubs/blob/main/docs/architecture.md) | APIs, sessions, timeline and module boundaries |
| [Contributing](https://github.com/cutexx52/AheadSubs/blob/main/docs/contributing.md) | Development, tests and Agent PR-to-merge workflow |
| [Releases and budget](https://github.com/cutexx52/AheadSubs/blob/main/docs/releases.md) | Automatic previews, build verification and cost controls |
| [Performance and devices](https://github.com/cutexx52/AheadSubs/blob/main/docs/performance.md) | Measurements and validation limits |
| [Windows packaging](https://github.com/cutexx52/AheadSubs/blob/main/packaging/README.md) | Builds and installation verification |

This Wiki is navigation only; maintained content is reviewed through PRs in the main repository. Check both Wiki editions when adding, moving or removing documentation; text-bearing images must match the page language.
