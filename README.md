# 月色真美 · 开源软件分享站（GitHub Pages）

在线地址：https://natie233.github.io/yuesezhenmei/
仓库：https://github.com/Natie233/yuesezhenmei

纯静态单页 HTML/CSS，无外部依赖。深色「午夜墨」配色：暖黑纸底 `#0e0d0c`、米色文字 `#ece2cf`、香槟金点缀 `#d4a04a`，细字大标题、等宽小标签、方角。7 张封面图和 favicon 已内嵌进 `index.html`，单文件打开就有图。

## 入口规则

- 主按钮只放 **夸克网盘下载**。
- **GitHub 仓库**用灰色小字标在每款下面（`github.com/...`），只作出处标注。
- ModAVD 暂未上传网盘，先显示「夸克网盘 · 暂未上传」+ 灰色 GitHub。
- 网盘版本比 GitHub 旧的两款已在小字标注：文析助手 Windows v2.4.5、QQ 表情包提取 v1.5.5。

## 收录的软件（7 个）

| # | 名称 | 说明 | 夸克网盘 |
|---|------|------|----------|
| 01 | BGX | 本地 AI 抠图（Win / mac / Linux） | https://pan.quark.cn/s/d8b67d5b8427 |
| 02 | 文析助手 AsterLink | 17 家网盘管理（Android / Win / iOS / mac） | https://pan.quark.cn/s/f589279745d6 |
| 03 | Atrium | Windows 11 桌面增强 | https://pan.quark.cn/s/6fe9d1a8850d |
| 04 | 存根 Cungen | 安卓记账 | https://pan.quark.cn/s/1232ecaa843f |
| 05 | Arke | Windows 文件管理器 | https://pan.quark.cn/s/30ffd990f666 |
| 06 | ModAVD | 开源 Android 模拟器（v0.62.0） | 暂未上传 |
| 07 | QQ 表情包批量提取工具 | QQNT 收藏表情包提取 | https://pan.quark.cn/s/3823b142be2a |

## 文件

- `index.html` — 页面（样式内联、7 张封面已内嵌，约 560 KB）
- `assets/og.jpg` — 深色分享卡片图（1200×630），需要一起上传
- `assets/software/*.jpg` — 封面原图（1280×720，页面已内嵌，上传可选）
- `assets/favicon.svg` — 深色金「月」字图标（页面已内嵌）
- `robots.txt` / `sitemap.xml` — 搜索引擎用

## 部署到 GitHub Pages

1. 把本目录里的 `index.html`、`assets/og.jpg`、`robots.txt`、`sitemap.xml` 上传到仓库根目录并 Commit（整夹拖上去也行；`assets/software` 传不传都能显示图片）。
2. 仓库 Settings → Pages → Build and deployment → Source 选 Deploy from a branch。
3. Branch 选 main，目录选 / (root)，Save。
4. 等 1–2 分钟访问 https://natie233.github.io/yuesezhenmei/ 。

## 以后怎么改

- 改软件链接/文案：在 `index.html` 里直接搜名字、`pan.quark.cn` 或 `github.com`，在线点铅笔图标改，Commit 即可。
- 加新软件：复制一个 `<article class="entry">` 整段，改 id、编号、标题、简介、链接；再把封面压成 16:9 用 Pillow 转 base64 填进 `img src`（或让 agent 重跑构建脚本）。
- 换夸克推广链接：搜 `pan.quark.cn` 替换对应那一处。

## 自定义域名（可选）

1. Settings → Pages → Custom domain 填域名。
2. 域名服务商加 CNAME 记录指向 `natie233.github.io`。
3. 打开 Enforce HTTPS。
4. 同步改 `index.html` 里的 canonical、og:url、og:image、twitter:image 与 `sitemap.xml`、`robots.txt`。

## 注意

- 这个页面只用于站外承接（搜索引擎、GitHub、个人渠道），小红书笔记和评论里不放链接。
- 国内访问 github.io 偶尔不稳定，正式推广建议绑自定义域名，并提交到 Bing 站长与百度搜索资源平台。
