<img src="site/journal.svg" width="56" height="56" alt="" />

# Chumanic Journal

[![Build](https://github.com/Chumaniac/chumanic-blog-app/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/Chumaniac/chumanic-blog-app/actions/workflows/pages.yml) [![License](https://img.shields.io/badge/license-MIT-555)](LICENSE)

一个不依赖框架的文章阅读页：文章目录、标题和正文搜索、字号行距栏宽设置，并能记住上次读的是哪一篇。仓库里带三篇示例短文，换成自己的文章就能放到任何静态网站上。

**[在浏览器里试用 →](https://chumaniac.github.io/chumanic-blog-app/)** · [下载页面文件](https://github.com/Chumaniac/chumanic-blog-app/releases/tag/showcase-2026.11.17)

试用页里是三篇示例短文，设置只保存在当前浏览器。

[![Chumanic Journal 的文章目录、正文和阅读设置](docs/preview/online.png)](https://chumaniac.github.io/chumanic-blog-app/)

## 可以做什么

- 从目录选文章，或者按标题、正文里的词搜索。
- 调整字号、行距和栏宽，下次打开仍然生效。
- 点「保存阅读位置」记住当前这篇文章，下次打开直接回到它。
- 把当前文章和排版设置导出成一个 JSON 文件，在另一个浏览器里导入。
- 只用键盘也能操作：Tab 移动，Enter 选择。手机上目录收成一个按钮。
- 脚本没有加载出来时，仍然能读第一篇文章。

## 在本机运行

需要 Python 3，只用来起一个本机网页服务，换成任何静态服务器都可以。

```sh
git clone https://github.com/Chumaniac/chumanic-blog-app.git
cd chumanic-blog-app
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

打开 `http://127.0.0.1:8000/`。在 Windows 上把 `python3` 换成 `python`。不需要安装依赖，也不需要账号或环境变量。

## 换成自己的文章

文章写在 `site/journal.js` 的 `articles` 数组里，每篇四项：

```js
{
  id: "hello",            // 唯一标识，用来记住读者读到哪一篇
  title: "文章标题",
  section: "栏目名",
  body: ["第一段。", "第二段。"],
}
```

- 正文只支持纯文字段落。
- `site/index.html` 里另有第一篇文章的一份副本（`#section`、`#title`、`#body`），脚本没有加载出来时显示它。改了第一篇，这里也要一起改。
- 改掉某篇文章的 `id` 后，读者之前在这篇上保存的阅读位置会失效，打开时回到第一篇。

## 部署

`site/` 目录就是完整的网站，一共四个文件，复制到任何静态托管即可。

本仓库用 GitHub Pages：`site/` 的改动合入 `main` 后，`.github/workflows/pages.yml` 会把它发布出去。Fork 之后需要在仓库的 Settings → Pages 里把 Source 选成 GitHub Actions。

## 系统要求

|          | 要求                                                                         |
| -------- | ---------------------------------------------------------------------------- |
| 浏览器   | Chrome 或 Edge 105、Safari 15.4、Firefox 121 及以上（排版设置用到 `:has()`） |
| 本机运行 | Python 3，或任何静态服务器                                                   |
| 运行测试 | Node 24                                                                      |

## 数据保存在哪里

全部在浏览器的本地存储里。页面的内容安全策略禁止了对外连接，不会把任何内容发到服务器。

| 内容       | 本地存储的键                      |
| ---------- | --------------------------------- |
| 记住的文章 | `chumanic.journal.sample.v1`      |
| 排版设置   | `chumanic.journal.preferences.v1` |

清除浏览器里这个网站的数据，这两项会一起清掉。导出的文件叫 `journal-reading-profile.json`，只有文章的 `id` 和三项排版设置，不含正文。

## 常见问题

**需要账号或服务器吗？** 不需要。页面加载完以后，搜索和阅读都在浏览器里完成。

**为什么刷新后回到了第一篇？** 只有点过「保存阅读位置」的那篇会被记住。

**导入设置后，刷新又变回去了？** 导入只改当前页面。要留下来，再点一次「保存阅读位置」和「保存阅读设置」。

**浏览器不允许保存怎么办？** 页面会提示没有保存成功，阅读和搜索不受影响。

**导入时提示文件不对？** 只能导入本页导出的 JSON，大小不超过 8 KiB，而且文件里的文章要在当前目录中。

**这里有 Chumanic 博客的文章吗？** 没有，只有三篇示例短文。

## 参与

- 问题和建议请提 [Issue](https://github.com/Chumaniac/chumanic-blog-app/issues)。
- 改代码之前请看[贡献说明](CONTRIBUTING.md)。
- 许可：[MIT](LICENSE)。
