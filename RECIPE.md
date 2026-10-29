# yt-dlp 软件配方（提取中）

```toml
format = "recipkg/1"

[package]
name = "yt-dlp"
version = "0.1.0"
kind = "software"
description = "yt-dlp 命令行媒体下载器的可观察行为重建配方；站点与集成覆盖仍不完整。"
entry = "BUILD_PROMPT.md"

[dependencies.ffmpeg]
git = "https://github.com/recipkg/ffmpeg.git"
rev = "1006e775c99e91af5fba7d83bb3f8c8ae1a3b791"

[dependencies.quality]
git = "https://github.com/recipkg/recipkg.git"
rev = "41e5b55c6612a9a5a10e499b5ace6a1a3fed0f2b"
subdir = "recipes/software-quality"
```

## 来源和范围

固定上游为 yt-dlp `2026.10.26`，提交 `f264a6cbd1f630894da0f368df00f8aae50140e0`。本配方面向 `yt-dlp` CLI 的下载、格式选择、输出和后处理行为，不要求复刻 Python API 或内部代码结构。来源、许可证、候选比较和观察边界见 `SOURCES.md`。

`ffmpeg` 是分离音视频合并及部分后处理所需的可选运行程序；这里将其配方作为完整构建提示词中的行为依赖。该配方当前也在提取中，只能按其 `COVERAGE.md` 已记录的范围复用。

`quality` 提供 CLI 可读性、错误处理、代码组织和性能证据的通用质量合同，不是运行时依赖。它同时作为 `ffmpeg` 的递归依赖出现；根配方仍明确声明它，因为这些质量要求直接适用于 yt-dlp CLI。

上游文档说明，完整 YouTube 支持需要 `yt-dlp-ejs` 和可支持的 JavaScript 运行时。标准库尚无 `yt-dlp-ejs` 配方，因此这是未解决的外部前提，不能声称全站支持已覆盖。Python 3.11+ 是固定上游版本记录的运行要求；重建语言不由本配方强制指定。

主仓库许可证为 Unlicense；发行二进制还可能带有其他依赖许可，具体边界见 `SOURCES.md`。配方只保存 Markdown，不包含 yt-dlp 源码、发行文件、媒体样本或账号凭据。
