# 浣泥一键出图 1.5

独立技能 `$huanni-main-image-1-5`，可与原版和多品版并存。支持单品和套装、方图与竖图、七屏商品详情及三屏服务与须知。尺寸与容量只填本款核实数据。

[下载 1.5 压缩包](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/main/v1.5/huanni-main-image-1-5.zip) · [下载 SHA-256 校验文件](./SHA256SUMS)

## 在另一台 Mac 安装

1. 把 ZIP 和本目录的 `SHA256SUMS` 存到同一个空文件夹，保留原名。若浏览器自动解压，请保留原 ZIP。在这个文件夹打开终端，运行 `shasum -a 256 -c SHA256SUMS`，看到 `huanni-main-image-1-5.zip: OK` 再解压。
2. 在 Finder 按 ⇧⌘G 前往 `~/.codex/skills/`，缺少目录时先创建。放入解压后的整个 `huanni-main-image-1-5` 文件夹。若已有同名版本，先移到技能目录外备份，避免合并新旧文件。
3. 确认入口为 `~/.codex/skills/huanni-main-image-1-5/SKILL.md`，不要多套一层文件夹。重新打开 Codex，新建对话。可先输入「用 $huanni-main-image-1-5 检查本机运行依赖，只读，不出图」。

## 运行条件

完整流程需要 macOS、华文宋体、苹方、Xcode 命令行工具（Swift、支持 C++20 的 clang++）、Python 3、Node.js 和 Sharp。包内不含这些依赖。Node.js 需支持 `util.parseArgs`，Sharp 需支持 `withIccProfile`。标准导出检查也需要 Sharp。脚本会查找 Codex 运行环境的模块，新电脑需确认能加载。

## 使用

附上实拍素材和已核实的规格，输入「用 $huanni-main-image-1-5 处理这批素材，先给我验收」。由 Codex 逐款适配模板。默认每款 10 屏，第 07 屏规格之后依次为 08 尊享服务、09 使用须知、10 温馨提示。商品包装只在尊享服务中说明一次。交付前需人工核图并确认。

## 默认交付方案 A

- 标准全套每款 27 个文件，含 5 张方图 JPG、5 张方图无损 PNG、5 张 3:4 竖图 JPG、10 张详情分屏 JPG、1 张透明导购 PNG 和 1 张整页预览 JPG。竖版 PNG 仅作内部工作稿。
- 验收前和打包前按整个商品文件夹核算，合计须小于 20,000,000 字节。无损优化后仍超限时，先征求用户意见。
- 商品文件夹下直接放置 `01-主图 JPG`、`02-详情分屏 JPG`、`03-主图无损 PNG`、`04-竖版主图 3比4 JPG`、`06-导购透明素材` 和 `07-整页预览`。待验收版、桌面散图及 ZIP 采用相同结构。打包前自动检查是否多套了「详情主图」或「详情组图」。
- 用户确认后按交付日期和商品名归档，保留散图，在日期目录内另附经解压核验的 Windows 兼容 ZIP。整批 ZIP 不受单款 20 MB 限制。
