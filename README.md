# Gragas Feng

个人网站：https://gragasfeng.github.io/

使用 Hugo + PaperMod。博客与笔记采用 Markdown，精选 Notion 内容可导出后复制到本站；请勿提交私人信息或尚未准备公开的笔记。

## 本地运行

```bash
git clone --recurse-submodules https://github.com/GragasFeng/gragasfeng.github.io.git
cd gragasfeng.github.io
hugo server -D
```

访问 http://localhost:1313/。如果已克隆但没有主题，运行 `git submodule update --init --recursive`。

## 新增文章

```bash
hugo new content blog/my-post.md
hugo new content notes/my-note.md
```

在 VS Code 编辑 `content/blog/` 和 `content/notes/`，通过 front matter 添加标题、日期、tags，确认后将 draft 改为 false。可以将图片放进相应页面的 Markdown 资源目录，或 `static/images/`。

```bash
git add .
git commit -m "Update content"
git push origin main
```

GitHub Pages 需设置为 GitHub Actions。Hugo 的生成目录 public/ 无需提交。根目录 index.html 为迁移前旧主页备份，Hugo 构建不使用它。
