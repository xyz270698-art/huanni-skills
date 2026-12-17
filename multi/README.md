# 浣泥一键出图（多品排版版）

适用于礼盒装、茶具套装和多件组合主图。保留 1.0 的单品排版、方图、竖图与详情页流程。制作组合主图时按实拍核对件数、器型、纹样、盒形和相对尺寸，再按器物关系安排前后层次与间距。

## 下载

- [多品排版版](./huanni-main-image-multi.zip) · `$huanni-main-image-multi` · [多品版 SHA-256](./SHA256SUMS)
- [原版 1.0](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/4f4a443d602d731cc1c24883233b2eae75ed78d1/huanni-main-image.zip) · `$huanni-main-image` · [1.0 SHA-256](https://github.com/xyz270698-art/huanni-skills/blob/4f4a443d602d731cc1c24883233b2eae75ed78d1/SHA256SUMS)
- [仓库根目录原版及更新说明](../README.md) · `$huanni-main-image`

多品版沿用 12 月 15 日的 1.0 基础规则。根目录原版另有 12 月 17 日的更新。两个原版共用同一安装名，选其一即可与多品版并存。

## 在 Mac 上安装

1. 下载所选 ZIP 并解压。可将对应版本的校验文件与 ZIP 放在同一目录，在该目录运行 `shasum -a 256 -c SHA256SUMS` 核对压缩包。
2. 在 Finder 按 Shift + Command + G，前往 `~/.codex/skills/`。若目录不存在，先创建。将解压后的技能文件夹放入该目录。若已有同名文件夹，先将旧版移到技能目录外备份。
3. 确认多品版入口为 `~/.codex/skills/huanni-main-image-multi/SKILL.md`，原版入口为 `~/.codex/skills/huanni-main-image/SKILL.md`。重新打开 Codex 并新建对话，输入上方对应的调用名，附上实拍素材和需求。

完整排版流程使用 macOS、华文宋体、Xcode 命令行工具、Python 3、Node.js 和 Sharp。这些运行依赖需在新电脑上就绪。品牌标志、暖灰背景、版式参考图、模板及脚本均随包提供。
