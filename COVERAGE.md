# 覆盖状态

**阶段：提取中。当前没有依据本配方进行的独立重建。**

## 固定来源

- yt-dlp `2026.10.26`，源码提交 `f264a6cbd1f630894da0f368df00f8aae50140e0`。
- 来源、星数、许可证和阅读边界见 `SOURCES.md`。
- 本机 `/usr/bin/yt-dlp --version` 输出 `2026.10.26`；未证明发行二进制与上述源码提交逐字节对应。

## 已观察

- 2026-10-29 在本机用 FFmpeg 生成 895 字节的合成 MP4，通过仅监听 `127.0.0.1` 的临时 HTTP 服务提供给系统 yt-dlp。`yt-dlp --quiet --no-warnings --proxy '' -o <临时输出> http://127.0.0.1:<端口>/sample.mp4` 返回 0，生成文件 895 字节，SHA-256 与输入相同。
- 这是系统发行程序的单条 generic direct-media 路径观察，不是固定源码构建、真实站点支持验证或配方重建验收。
- 固定提交 README 描述其为支持大量站点的命令行音视频下载器；站点清单明确说明列表不保证当前站点仍可用。
- 固定提交文档要求 Python 3.11+；发行说明另列官方 Windows 二进制的 Windows 10 下限。
- 固定提交 README 指出 `ffmpeg`/`ffprobe` 用于分离音视频合并及部分后处理，完整 YouTube 支持另需 `yt-dlp-ejs` 和兼容 JavaScript 运行时。

## 缺口

- 未按配方重建；未运行本地 HTTP 样本以外的独立实现。
- 未覆盖站点 extractor、播放列表、format selector 排序、多格式下载、分片/并发、重试、节流、超时、认证/cookies、代理、配置优先级、模板安全、字幕、缩略图、插件和 Python API。
- 未验证 `yt-dlp-ejs` 集成、JavaScript 运行时、FFmpeg 合并/后处理、发行二进制、跨平台、性能、资源使用或安全边界。
- `ffmpeg` Recipkg 依赖仍在提取中；完整 YouTube 支持所需的 `yt-dlp-ejs` 当前没有 Recipkg 配方。
- `software-quality` 已作为构建指导依赖打包；尚无独立重建结果可用于判断其质量合同是否满足。
- 未访问公共媒体站点；没有使用用户凭据，也没有验证站点清单中的全部条目。
