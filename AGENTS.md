# yt-dlp 配方约定

阅读 `RECIPE.md`、`BUILD_PROMPT.md`、`ACCEPTANCE.md`、`SOURCES.md`、`COVERAGE.md` 和递归依赖。保持固定上游版本、命令行边界、依赖合同和未验证状态一致。

- 配方仓库只保存 UTF-8 Markdown；不得提交源文件、二进制、媒体样本、cookies、tokens 或执行钩子。
- 仅使用合成媒体和本地服务做验收，不在测试中访问公开视频站点或真实账号。
- `ffmpeg` 仅为合并与后处理提供提示词和部分可复用行为；按该依赖覆盖记录处理未知能力。
- `yt-dlp-ejs`、JavaScript runtime、站点 extractor 和账号认证仍有缺口；不得因 CLI help、打包成功或单个 generic URL 样本而宣称全站支持。
- 独立重建应在配方目录外实施。分别报告固定源观察、本机发行程序行为、结构打包、重建及实际验收。
