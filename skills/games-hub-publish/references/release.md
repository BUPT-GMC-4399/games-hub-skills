# Release 发布流程

以下例子假设成品目录包含 `index.html` 与 `assets/`，请按实际成品调整文件列表。工作目录为该游戏的静态成品目录，ZIP 写到成品目录外。

```sh
python -m zipfile -c ../neon-drift.zip index.html assets
python -m zipfile -t ../neon-drift.zip
python -m zipfile -l ../neon-drift.zip
```

确认要发布的 commit 已经存在于作者的远端作品仓库。发布请求已获授权时，使用作者已登录的 GitHub CLI 创建 Release。以下仓库与标签是示例，`COMMIT_SHA` 替换为要发布的提交。

```sh
gh release create neon-drift-v1.0.0 ../neon-drift.zip \
  --repo creator/web-games --target COMMIT_SHA \
  --title "Neon Drift v1.0.0" --notes "Neon Drift 网页版"
gh release view neon-drift-v1.0.0 --repo creator/web-games --json tagName,assets,url
```

在 Release 页面确认 ZIP 出现在附件列表中，再把标签填写到 Games Hub。GitHub 自动生成的源代码压缩包是仓库归档。Games Hub 的附件选择器读取作者上传的 ZIP。
