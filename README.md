# 浣泥一键出图

茶器视频技能 · [浣泥导演v1.1 安装与使用](./video/v1.1/) · [下载 v1.1 安装包](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/main/video/v1.1/huanni-video-director.zip) · [旧版 v1.0](./video/v1.0/)

## 最新版 1.5

[直接下载 1.5 安装包](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/main/v1.5/huanni-main-image-1-5.zip) · [安装和使用说明](./v1.5/) · [SHA-256 校验文件](./v1.5/SHA256SUMS)

默认按方案 A 交付，验收时可查看整页长图，正式交付每款标准全套 26 张。方形主图保留 JPG 和无损 PNG，3:4 竖版主图只交 JPG。每款商品文件夹小于 20 MB，另附整批 Windows 兼容 ZIP。商品文件夹和 ZIP 均保留五个正式分类，排除整页预览。

## 旧版 1.0

2026-12-17 版，对应 Codex 技能 `huanni-main-image`。包含品牌标志、暖灰背景、宋体版模板、参考样图与批量脚本。

### 本版更新

- 方形和 3:4 主图 01 默认用文件名为「1」的完整正面原片，也识别「款号 (1)」。需要替换时会在验收时说明原因。
- 单只杯的方形首图以杯高约占画面高度 40% 为基准，按器型调整留白。3:4 竖图单独构图。
- 每款逐张审片，主动优化拍摄造成的光感、色调和质感问题。保留器型、纹饰、描金和真实釉面光泽，黑地亮釉保持亮面。

### 在 Mac 上安装

1. 下载 [浣泥一键出图技能包](./huanni-main-image.zip) 并解压。若已安装同名技能，先将旧版移到技能目录以外备份。
2. 在 Finder 按 Shift + Command + G，前往 `~/.codex/skills/`，将整个 `huanni-main-image` 文件夹放进去。
3. 确认入口为 `~/.codex/skills/huanni-main-image/SKILL.md`，重新打开 Codex 并新建对话。

完整排版流程使用 macOS、华文宋体、Xcode 命令行工具、Python 3、Node.js 和 Sharp。压缩包不包含这些运行依赖。如需校验，请将 [SHA256SUMS](./SHA256SUMS) 与原压缩包放在同一目录，在该目录运行 `shasum -a 256 -c SHA256SUMS`。

### 使用

提交商品照片、目录或 ZIP，并输入「用浣泥一键出图处理这批素材，先给我验收」。

由 Codex 分款、精修并适配各款模板。方图、竖图、详情分屏及长图先在工作区预览，确认交付后才写入「桌面/浣泥成品/12月17日/商品名称/详情主图」。日期按确认当天填写。估算参数上架前请实测核对。
