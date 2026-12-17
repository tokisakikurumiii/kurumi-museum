# 狂三主题个人网站（Kurumi Museum）

西二在线第一阶段「HTML 与 CSS」考核作业：一个时崎狂三主题的个人站点，纯静态、零依赖（原生 HTML / CSS / JavaScript）。

## 在线预览

- 站点首页：<https://tokisakikurumiii.github.io/kurumi-museum/>
- 博客列表：<https://tokisakikurumiii.github.io/kurumi-museum/blog.html>

## ⚠️ 为什么 main 分支是空的？

本站点的代码**不在 `main` 分支**，而在 **`feature/museum` 分支**：

| 分支 | 作用 |
|---|---|
| `main` | 仓库初始化占位分支，保持空白（本 README 除外），用于 PR 审核合并 |
| `feature/museum` | **站点全部代码**在这里；GitHub Pages 也从这个分支构建 |

所以你打开仓库主页如果看到空空如也，请点分支下拉框切换到 `feature/museum`，就能看到 `index.html`、`blog.html`、`post.html`、`posts.js` 和 `images/`。

## 页面结构

- `index.html`：站点首页，六个板块（Hero / 藏品 / 收藏心得 / 关于狂三 / 爱好 / 个人），顶部导航可跳转到博客
- `blog.html`：博客列表，支持标签筛选、排序、收藏
- `post.html`：文章详情页（通过 `?p=<slug>` 定位文章）
- `posts.js`：博客文章数据（单一数据源）
- `images/`：全站图片资源

## 本地预览

在该分支目录下启动一个静态服务器（避免 `file://` 下的跨域限制）：

```bash
python -m http.server 8899
```

然后浏览器打开 <http://127.0.0.1:8899/>。

## 技术栈

原生 HTML5 / CSS3 / JavaScript，无框架、无构建步骤。深浅主题切换、博客筛选排序收藏等功能均由浏览器端 JS 实现，数据存放于 `localStorage`。
