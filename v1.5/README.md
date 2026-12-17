# 浣泥一键出图 1.5

独立技能 `$huanni-main-image-1-5`，可与原版和多品版并存。支持单品和套装、方图与竖图、七屏详情及礼盒和服务尾屏。尺寸与容量只填本款核实数据。

[下载 1.5 压缩包](./huanni-main-image-1-5.zip) · [下载 SHA-256 校验文件](./SHA256SUMS)

## 在另一台 Mac 安装

1. 把 ZIP 和本目录的 `SHA256SUMS` 存到同一个空文件夹，保留原名。若浏览器自动解压，请保留原 ZIP。在这个文件夹打开终端，运行 `shasum -a 256 -c SHA256SUMS`，看到 `huanni-main-image-1-5.zip: OK` 再解压。
2. 在 Finder 按 ⇧⌘G 前往 `~/.codex/skills/`，缺少目录时先创建。放入解压后的整个 `huanni-main-image-1-5` 文件夹。若已有同名版本，先移到技能目录外备份，避免合并新旧文件。
3. 确认入口为 `~/.codex/skills/huanni-main-image-1-5/SKILL.md`，不要多套一层文件夹。重新打开 Codex，新建对话。可先输入「用 $huanni-main-image-1-5 检查本机运行依赖，只读，不出图」。

## 运行条件

完整流程需要 macOS、华文宋体、苹方、Xcode 命令行工具（Swift、支持 C++20 的 clang++）、Python 3、Node.js 和 Sharp。包内不含这些依赖。Node.js 需支持 `util.parseArgs`，Sharp 需支持 `withIccProfile`。标准导出检查也需要 Sharp。脚本会查找 Codex 运行环境的模块，新电脑需确认能加载。

## 使用

附上实拍素材和已核实的规格，输入「用 $huanni-main-image-1-5 处理这批素材，先给我验收」。由 Codex 逐款适配模板。第 08 屏缺核准礼盒照时只写包装说明，第 09–11 屏默认使用包内浣泥通用文案。交付前需人工核图并确认。
