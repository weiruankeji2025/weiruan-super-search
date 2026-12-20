# 🔍 威软快搜（weiruan-super-search）

[![Stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-super-search)](https://github.com/weiruankeji2025/weiruan-super-search)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue.svg)](https://weiruan.org)

一站式聚合搜索工具：网页、网盘、学术、视频等多源搜索一页搞定，附热搜榜单、搜索历史与实用小工具。

## 功能亮点

- 🔎 **多源搜索**：综合（百度/必应/谷歌/搜狗/360）、网盘（盘搜搜/大力盘/56网盘/易搜）、学术（谷歌学术/知网/万方）、论坛（知乎/贴吧/微博/豆瓣）、视频（B站/优酷/爱奇艺）、图片（百度图片/谷歌图片）、文档（百度文库/豆丁）、软件（GitHub/Gitee）
- 🔥 **热搜榜单**：微博热搜、百度热搜、知乎热榜、抖音热点，支持一键刷新
- 🧰 **快捷工具**：在线翻译、计算器、天气查询、IP 查询、快递查询、二维码生成、颜色转换、时间戳转换
- ✨ **使用体验**：搜索历史记录、智能搜索建议、关键词高亮、深色/浅色主题切换、响应式移动端适配
- ⌨️ **快捷键**：`/` 聚焦搜索框，`Ctrl/Cmd + K` 聚焦并选中，`Enter` 执行搜索，`Esc` 关闭弹窗
- 🧱 **技术栈**：纯 HTML5 / CSS3 / JavaScript（ES6+）+ LocalStorage，无需后端；结构为 `index.html` + `css/style.css` + `js/`（config / search / hotSearch / tools / app）

## 安装 / 使用

```bash
git clone https://github.com/weiruankeji2025/weiruan-super-search.git
```

直接在浏览器中打开 `index.html` 即可使用；或起本地服务器：

```bash
python -m http.server 8080
# 或
npx serve
```

浏览器支持：Chrome（推荐）/ Firefox / Safari / Edge 等现代浏览器。

开发计划：接入真实搜索 API、更多搜索引擎、实时热搜数据、用户账号系统、搜索结果聚合展示、PWA 支持。

## 相关项目

- 🧰 [威软工具箱](https://weiruan.org/index.php/tools/) — 威软科技全部在线工具入口
- 🧭 [weiruan-bds](https://github.com/weiruankeji2025/weiruan-bds) — 极简网址导航系统：智能收录/后台运营
- 🤖 [weiruan-AI](https://github.com/weiruankeji2025/weiruan-AI) — 威软 AI 聚合工具：10+ AI 平台/API 调用/多 AI 协作

## License

[MIT](LICENSE) © weiruankeji2025
