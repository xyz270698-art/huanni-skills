# 浣泥一键出图

2026-12-15 备份，对应 Codex 技能 `huanni-main-image`。包含品牌标志、暖灰背景、宋体版模板、参考样图与批量脚本。

## 在 Mac 上安装

1. 下载 [浣泥一键出图技能包](./huanni-main-image.zip) 并解压。若已安装同名技能，先将旧版移到技能目录以外备份。
2. 在 Finder 按 Shift + Command + G，前往 `~/.codex/skills/`，将整个 `huanni-main-image` 文件夹放进去。
3. 确认入口为 `~/.codex/skills/huanni-main-image/SKILL.md`，重新打开 Codex 并新建对话。

完整排版流程使用 macOS、华文宋体、Xcode 命令行工具、Python 3、Node.js 和 Sharp。压缩包不包含这些运行依赖。若需核对下载文件，请在下载目录运行 `shasum -a 256 -c SHA256SUMS`。

## 使用

提交商品照片、目录或 ZIP，并输入「用浣泥一键出图处理这批素材，先给我验收」。

由 Codex 分款、精修并适配各款模板。方图、竖图、详情分屏及长图先在工作区预览，确认交付后才写入「桌面/浣泥成品/12月15日/商品名称/详情主图」。日期按确认当天填写。估算参数上架前请实测核对。
