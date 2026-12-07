# 人工智能应用笔记

一个用来记录、整理和分享人工智能应用相关笔记的网站，基于 MkDocs Material 构建，并自动部署到 GitHub Pages。

## 网站地址

部署完成后访问：`https://<用户名>.github.io/<仓库名>/`

## 如何新增笔记

笔记以 Markdown 文件形式存放在 `docs/` 目录中。你可以：

- **直接在 GitHub 网页上编辑**：进入 `docs/notes/`，点击右上角「Add file → Create new file」，文件名以 `.md` 结尾。
- **在本地编辑**：克隆仓库后编辑 `docs/` 下的 Markdown 文件，然后 `git push`。

每次推送到 `main` 分支后，GitHub Actions 会自动构建并发布网站，大约 1 分钟生效。

## 本地预览（可选）

```bash
pip install -r requirements.txt
mkdocs serve
```

然后打开 <http://127.0.0.1:8000> 预览。
