# 浣泥导演v1.0

用茶器实拍图、实测参数、口播和场景参考设计短视频。支持手部、露脸、纯产品三种拍法，可逐段核对原稿、首镜器形和手持比例。

[下载安装包](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/main/video/v1.0/huanni-video-director.zip) · [下载校验文件](./SHA256SUMS)

## 安装

1. 下载并解压 `huanni-video-director.zip`。如需校验，在同一目录保存 `SHA256SUMS`，在 Mac 终端运行 `shasum -a 256 -c SHA256SUMS`。
2. 把解压得到的整个 `huanni-video-director` 文件夹放进 `~/.codex/skills/`。已有同名版本时，先把旧目录移到技能目录外备份。
3. 确认入口为 `~/.codex/skills/huanni-video-director/SKILL.md`。重新打开 Codex，新建对话，用 `$huanni-video-director` 调用。

## 手托杯开场示例

> 用浣泥导演v1.0。第一帧杯子已经在左手里，指腹托住圈足，右手从画面右侧靠近杯把，轻轻转出正面花纹。保持手持近景，手和杯一起留在焦点内。参考片只借握法、运镜与光线。器形按本款正面照和实测尺寸校准，掌中大小按同款上手照核对。保留原稿，只写分镜。

只写分镜可直接使用。逐字比对脚本需要 Python 3，视频抽帧另需 FFmpeg。画布和视频生成需要单独连接相应服务。安装包不含账号、额度、商品素材或主播音视频。
