---
name: games-hub-publish
description: 为 BUPT Games Hub 打包网页游戏、准备作者个人仓库的 GitHub Release，并说明如何把 ZIP 导入「我的作品」。用于“发布到 Games Hub”“从 GitHub 导入游戏”和排查作品包入口或资源路径；主站运维与发版走主站自己的流程。
---

# 发布网页游戏到 Games Hub

## 找到要发布的游戏

- 从作者的个人公开 GitHub 仓库开始。一个仓库可以维护多款游戏，例如 `games/neon-drift/` 和 `games/maze/`。只打包本次发布的游戏。
- 优先使用项目已有构建或引擎 Web 导出流程。纯 HTML 游戏可以直接使用静态成品。确认 ZIP 里的 `index.html` 可以在非根路径加载，JS、图片、音频和 WASM 使用相对地址。Vite 项目检查 `base: './'`。
- ZIP 仅包含试玩所需的成品文件，顶层放 `index.html`。保留完整资源目录结构。排除源码、包管理器缓存、开发依赖和凭据。路径穿越、绝对路径和符号链接会被拒绝。
- ZIP 不超过 60 MiB，解压后不超过 120 MiB，普通文件最多 1,000 个。打包后检查入口、文件列表和体积。例子见 [Release 发布流程](references/release.md)。

## 交付与发布

1. 向作者说明 ZIP 路径、目标个人仓库和 Release 标签。作者授权发布时，在自己的仓库创建 Release 并上传 ZIP 附件。已有标签时，先核对版本，保留历史附件。
2. 在 Games Hub 的「我的作品」打开作品，或先保存一条草稿。展开「从 GitHub 导入 Release」，绑定当前 GitHub 账号名下的公开仓库，输入标签并查找附件。
3. 选中本次产物后点击「导入并发布」。打开作品页试玩并检查关键资源。更新沿用同一记录，上一版在保留期内可以回滚。
