---
name: games-hub-release
description: 为 BUPT Games Hub 主站发布正式版或 Nightly。用于主站打标签、创建 GitHub Release、跟踪生产部署和排查发版。个人游戏作品发布与 ZIP 导入使用 games-hub-publish。
---

# Games Hub 主站发版

在 Games Hub 主站仓库操作，先读该仓库的 [发版规范](https://github.com/BUPT-GMC-4399/games-hub/blob/main/.agents/rules/release-versioning.md)。从远端 `origin/main` 最新提交发版，使用已有的 `release-deploy.yml`，跟踪发版检查、GitHub Release 和生产部署的结果。

- GitHub Release 标题填写标签原文。正式版示例 `v0.3.2`，Nightly 示例 `v0.3.2_nightly`。标题只包含版号及标签已有的后缀。
- 正式版号按规则递增。Nightly 以当次发版前的最新正式 Release 为基准，附加 `_nightly`，发布为预发布。
- 同一正式版号的 Nightly 共用一个标签。先确认上一次发布已结束。更新已有 nightly 标签时，用 `--force-with-lease` 指定远端旧对象 ID，避免覆盖并发更新。标签已指向当前提交时，以该标签运行 `gh workflow run release-deploy.yml --ref <nightly-tag>`。
- 只有收到明确发版指令或从用户授权的 Nightly 定时任务运行时才推送发版标签。检查 Actions 是否成功部署，并核对 Release 标题、类型与对应提交。
