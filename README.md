# yt-dlp · Recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1438223784.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872252969&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

**命令行媒体下载器配方：从 URL 和站点 extractor 到格式选择、下载与后处理。**

[标准库](https://github.com/recipkg/standard-library) · [配方](RECIPE.md) · [来源](SOURCES.md) · [重建要求](BUILD_PROMPT.md) · [验收](ACCEPTANCE.md) · [覆盖状态](COVERAGE.md)

![从软件与依赖整理配方，再交给 Agent 重建](https://raw.githubusercontent.com/recipkg/recipkg/main/assets/recipkg-cover.png)

本仓库只保存重建配方，不包含 yt-dlp 源码或媒体文件。当前配方仍在提取中；本机系统版的一项本地媒体样本通过，不代表独立重建。完整 YouTube 支持、站点 extractor、播放列表、格式选择和 postprocessor 均有待验证范围。

依赖图还随包收录 `software-quality` 合同，用于 CLI 可读性、错误反馈和有证据的性能要求；它不是运行时依赖。

```mermaid
flowchart LR
    U[URL 与选项] --> X[站点或通用 extractor]
    X --> F[元数据与格式选择]
    F --> D[HTTP / 分片下载]
    D --> M[文件模板与元数据]
    D --> P[可选后处理]
    P --> FF[FFmpeg / ffprobe]
    M --> O[媒体文件与诊断]
    FF --> O
    E[yt-dlp-ejs 与 JS runtime] -.完整 YouTube 支持.-> X
```

## 使用

```sh
work="$(mktemp -d)"
recipkg pack . -o "$work/yt-dlp.recipe.tar.gz"
recipkg check "$work/yt-dlp.recipe.tar.gz"
recipkg build "$work/yt-dlp.recipe.tar.gz" --lang zh-CN --output "$work/build.md"
```

Recipkg 只打包和渲染完整提示词，不调用模型或执行生成的软件。
