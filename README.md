# 月色真美 · 开源软件分享站（GitHub Pages）

在线地址：https://natie233.github.io/yuesezhenmei/
仓库：https://github.com/natie233/yuesezhenmei

深色「午夜墨」单页：暖黑底 `#0e0d0c`、米色字 `#ece2cf`、香槟金 `#d4a04a`。页面上方支持**分类筛选**与**关键词搜索**；7 张封面与 favicon 内嵌在 `index.html`，单文件打开也有图。

## 入口规则

- 主按钮只放 **夸克网盘下载**。
- **GitHub 仓库**用灰色小字标在每款下面，只作出处标注。
- 没传过网盘的条目（ModAVD）显示「夸克网盘 · 暂未上传」。
- 网盘版本比 GitHub 旧的在灰色小字行标注：文析助手 Windows v2.4.5、QQ 表情包提取 v1.5.5。

## 文件

- `site.json` — 唯一数据源：分类 + 软件条目（slug / 名称 / category / meta / desc / quark / github / 封面 / alt）
- `tools/template.html` — 页面模板（head、CSS、布局、分类与搜索 JS）
- `tools/share_site.py` — 构建、新增/更新条目、发布到 GitHub Pages
- `index.html` — **生成物**（`build` 产出，不要手改）；内嵌封面与 favicon
- `assets/og.jpg` — 1200×630 分享图
- `assets/software/*.jpg` — 1280×720 封面原图（构建时压成 960 宽内嵌）
- `assets/favicon.svg`、`robots.txt`、`sitemap.xml`、`README.md`

## 收录的软件（7 个）

| # | 名称 | 分类 | 说明 | 夸克网盘 |
|---|---|---|---|---|
| 01 | BGX | 图像 | 本地 AI 抠图（Win / mac / Linux） | https://pan.quark.cn/s/d8b67d5b8427 |
| 02 | 文析助手 AsterLink | 网盘 | 17 家网盘管理（Android / Win / iOS / mac） | https://pan.quark.cn/s/f589279745d6 |
| 03 | Atrium | 桌面 | Windows 11 桌面增强 | https://pan.quark.cn/s/6fe9d1a8850d |
| 04 | 存根 Cungen | 安卓 | 安卓记账 | https://pan.quark.cn/s/1232ecaa843f |
| 05 | Arke | 桌面 | Windows 文件管理器 | https://pan.quark.cn/s/30ffd990f666 |
| 06 | ModAVD | 安卓 | 开源 Android 模拟器（v0.62.0） | 暂未上传 |
| 07 | QQ 表情包批量提取工具 | 工具 | QQNT 收藏表情包提取 | https://pan.quark.cn/s/3823b142be2a |

分类：全部 / 图像 / 网盘 / 桌面 / 安卓 / 工具（`image` / `drive` / `desktop` / `android` / `tool`）。

## 自动上架（视频 skill）

`software-promo-video` v4.15.0 起，每次成品归档后自动调用：

```bash
py tools/share_site.py upsert \
  --slug bgx --name "BGX" --category image \
  --meta "v0.4.1 · MIT · 121 MB · Windows / macOS / Linux" \
  --desc "一两句短介绍" \
  --quark "<夸克分享链接>" \
  --github "<仓库 URL>" --github-name "owner/repo" \
  --cover "<16:9 封面图>" --alt "界面说明" \
  --publish
```

- `slug` 已存在则更新版本/meta/文案/封面/链接，不重复新增；`--quark ""` 表示暂无网盘；`--gh-extra " · 网盘为 vX.Y.Z"` 标注旧版。
- 文案按 `de-ai-flavor` 写 1–2 句短句、约 50 字内，只写已核实事实，不写长段、不用营销堆词。
- 新分类加 `--category-label "<中文名>"`。
- 脚本自动改 `site.json`、裁压封面、重建 `index.html`、上传变化文件、轮询线上 rev 生效并输出条目 URL。

## 手动构建 / 发布

```bash
py tools/share_site.py build    # 只重建 index.html
py tools/share_site.py publish  # 上传有变化的文件并等线上 rev 生效
```

凭据在 `~/.dsh/share-site/github.json`（本机，不入库）：`owner` / `repo` / `branch` / `url` / `api_ip` / `token`，token 需要 Contents 读写。本机 hosts 把 `api.github.com` 指向 127.0.0.1，脚本按 `api_ip`（当前 `20.205.243.168`）直连，不改 hosts。可用环境变量 `SHARE_SITE_DIR`、`SHARE_SITE_CONFIG` 覆盖默认路径。

## 改东西时

- 改文案/链接/分类：改 `site.json` 对应条目 → `build` → `publish`（或直接 `upsert`）。
- 改样式/布局/搜索：改 `tools/template.html` → `build` → `publish`。
- 换 OG：重新生成 1200×630 `assets/og.jpg`（深底 + 米色大字 + 金带 + 小字，不要英文 kicker）→ `publish`。
- 不要直接改 `index.html`：它是生成物，下次 `build` 会覆盖。
- 自定义域名：同步改模板里的 canonical / og:url / og:image / twitter:image 与 `sitemap.xml`、`robots.txt`。

## 注意

- 只用于站外承接（搜索引擎、GitHub、个人渠道）；小红书笔记和评论里不放链接。
- 国内访问 github.io 偶尔不稳定，正式推广建议绑自定义域名，并提交到 Bing 站长与百度搜索资源平台。
