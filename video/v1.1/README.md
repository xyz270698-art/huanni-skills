# 浣泥导演v1.1

为杯子、盖碗和茶壶设计短视频。可用产品图和实测参数起稿，也可按参考片拆解镜头，保留指定口播和场景。

[下载 v1.1 安装包](https://raw.githubusercontent.com/xyz270698-art/huanni-skills/main/video/v1.1/huanni-video-director.zip) · [SHA-256 校验文件](./SHA256SUMS) · [历史版本 v1.0](../v1.0/)

## 本版更新

- **素材预审**　按器类核对实物、参数和参考资料，指出缺项影响的镜头和最少补拍内容。
- **首帧审核**　分开核对器形、手持比例和画面占幅，区分已验证首帧与仅作参考的图片。
- **分批试产**　按首条样片、场景、拍法和文案逐步验证。可在本地生成和检查 CSV 计划表，脚本本身不会提交生成任务。
- **成片验收**　按时间点记录画面、动作和声音偏差，优先修正受影响的片段。

## 安装或升级

1. 下载 `huanni-video-director.zip`。如需校验，将 `SHA256SUMS` 存到同一个目录，在该目录运行 `shasum -a 256 -c SHA256SUMS`。
2. 解压安装包。v1.0 和 v1.1 使用同一调用名，升级前先将旧文件夹移到技能目录外备份。
3. 将整个 `huanni-video-director` 文件夹放进 `~/.codex/skills/`。确认入口为 `~/.codex/skills/huanni-video-director/SKILL.md`。
4. 重新打开 Codex，新建对话并输入「用 `$huanni-video-director` 预审这款茶器的素材，先不生成视频」。

## 运行条件

编写分镜可直接使用。原稿比对和批次管理脚本需要 Python 3，抽帧还需 FFmpeg。即梦和 ZZAI 画布需各自连接并授权。安装包不包含账号、令牌、额度或拍摄素材。
