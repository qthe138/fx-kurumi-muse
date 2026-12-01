# 项目维护

本仓库保存《FX戦士くるみちゃん》福賀くるみ的 Muse 动态头像，以及制作这套头像时用到的参考图、动作关键帧和本地预览。

- `muse/` 存放从 Muse 当前版本实际导出的主图和动画。`references/` 存放制作素材。`work/` 和 `outputs/` 供本地暂存和打包，不提交。
- 接手前先读 `git log -5 --oneline` 和 `CHANGELOG.md`，然后运行 `shasum -a 256 -c SHA256SUMS` 校验素材。
- 每次只提交一件事。用中文提交说明写清改了什么和为什么，并在 `CHANGELOG.md` 记一节。目录、校验方式或维护约定变化时同步更新本文件。
- 修改媒体后更新 `SHA256SUMS`，执行 `shasum -a 256 -c SHA256SUMS` 和 `git diff --cached --check`。新增视频还要用播放器或 `ffmpeg` 验证可完整解码。
- 在 Git 工作区维护文件。不要直接修改 iCloud 里的发布副本，也不要提交客户端缓存、聊天截图、临时分享链接或账号资料。区分本地动作预览和 Muse 导出的视频。
