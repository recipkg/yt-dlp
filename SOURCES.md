# yt-dlp 来源与候选选择

## 目录缺口与候选比较

当前标准库已有 FFmpeg 配方，覆盖媒体处理和转换；没有专门的命令行媒体下载器。yt-dlp 负责 URL extractor、媒体格式选择、网络下载和元数据/后处理，与 FFmpeg 的处理边界相邻但不同。

候选比较以 2026-10-29 GitHub 页面/API 为观察点：

- `yt-dlp/yt-dlp`：203,573 stars；固定观察到的最新发布为 `2026.10.26`；支持通用媒体下载及大量站点 extractor。
- `ytdl-org/youtube-dl`：约 141.4k stars；同属通用视频下载 CLI，但本轮未比较其当前发布版本。
- `mikf/gallery-dl`：约 20.3k stars；定位于图片画廊和集合下载，能力范围更窄。

选择 yt-dlp 是因为它补足媒体下载类别，用户面向清晰，观察日有近期固定发布，且在这些候选中 GitHub stars 较高。星数用于候选排序，不证明软件质量、覆盖或可重建性。GitHub API 在观察日记录仓库大小 65,011 KB；本轮不需要完整克隆，使用固定版本在线文档与本机同版本号程序的合成样本。

## 固定上游和许可

- 仓库：[yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)，固定发布：[2026.10.26](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.10.26)。
- 发布日期：2026-10-26；发布页指向的固定源码提交：`f264a6cbd1f630894da0f368df00f8aae50140e0`。
- 星数和仓库大小观察日期：2026-10-29。Stars 当时为 203,573；仓库大小为 65,011 KB。
- 项目源码 `LICENSE` 为 Unlicense。固定 README 说明，PyInstaller 打包的可执行文件含 GPLv3+ 代码，组合发行件按 GPLv3+ 许可；Unix zipimport 可执行文件和源码 tarball 还含 ISC 的 `meriyah` 与 MIT 的 `astring` 代码。发行形式不同，许可边界也不同。
- 官方发布说明将 Python 3.11 列为最低版本，并将官方 Windows 二进制的最低系统版本提高到 Windows 10。

## 依赖来源

- `ffmpeg` / `ffprobe`：上游 README 将其列为强烈建议依赖；分离音视频合并和若干后处理需要它们。本配方固定 Recipkg [ffmpeg 配方](https://github.com/recipkg/ffmpeg) 至 `1006e775c99e91af5fba7d83bb3f8c8ae1a3b791`。它仍在提取中，依赖包不能被视为完整 FFmpeg 重建。
- `software-quality`：Recipkg [质量合同](https://github.com/recipkg/recipkg/tree/41e5b55c6612a9a5a10e499b5ace6a1a3fed0f2b/recipes/software-quality) 固定至提交 `41e5b55c6612a9a5a10e499b5ace6a1a3fed0f2b`。它为 CLI 反馈、代码质量和可测量性能提供构建指导，不是运行时服务；FFmpeg 也递归引用同一质量合同。
- `yt-dlp-ejs` 及支持的 JavaScript runtime：上游文档称其为完整 YouTube 支持所需。标准库当前没有该配方；版本和行为尚未固定，列为外部缺口。
- 其他网络、元数据和平台可选依赖以固定提交 README 为准；每个发行件实际包含的依赖和许可证可能不同。

## 本轮核验来源

- [固定发布页](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.10.26)
- [固定提交 README](https://github.com/yt-dlp/yt-dlp/blob/f264a6cbd1f630894da0f368df00f8aae50140e0/README.md)：CLI、安装、依赖、格式选择、输出模板、配置、插件及与 youtube-dl 的差异。
- [固定提交 LICENSE](https://github.com/yt-dlp/yt-dlp/blob/f264a6cbd1f630894da0f368df00f8aae50140e0/LICENSE)
- [固定提交站点清单](https://github.com/yt-dlp/yt-dlp/blob/f264a6cbd1f630894da0f368df00f8aae50140e0/supportedsites.md)：清单是观察快照，不是持续可用保证。
- [youtube-dl 项目页](https://github.com/ytdl-org/youtube-dl) 与 [gallery-dl 项目页](https://github.com/mikf/gallery-dl)：候选用途与星数比较。
