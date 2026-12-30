# CITY'S AI THOUGHT

基于 [Hugo](https://gohugo.io/) 和 [Mana](https://github.com/Livour/hugo-mana-theme) 主题的个人博客，部署在 GitHub Pages：https://city2011.github.io/

## 环境要求

- Hugo **extended** 版本，当前使用 `v0.152.2`（CI 中版本固定，见 `.github/workflows/hugo.yaml`）
- macOS 安装：`brew install hugo`
- 检查版本：`hugo version`（输出需包含 `extended`）

## 常用命令

| 目的 | 命令 |
|------|------|
| 新建文章 | `hugo new content posts/my-first-post.md` |
| 本地预览（含草稿） | `hugo server -D` |
| 指定端口预览 | `hugo server -D --port 1314` |
| 本地预览（不含草稿，接近线上效果） | `hugo server` |
| 构建站点到 `public/` | `hugo` |
| 构建并清理旧产物 | `hugo --cleanDestinationDir` |

预览默认地址是 http://localhost:1313/ ，修改文章、配置、模板后页面会自动刷新。

## 新增一篇博客

1. 创建文章：

   ```bash
   hugo new content posts/my-first-post.md
   ```

   会按 `archetypes/default.md` 生成 `content/posts/my-first-post.md`，标题默认取文件名（`-` 替换为空格）。

2. 编辑文章，front matter 示例：

   ```toml
   +++
   date = '2025-11-28T16:58:56+08:00'
   draft = true
   title = 'My First Post'
   tags = ['hugo', 'ai']
   description = '文章摘要，用于列表和 SEO'
   +++

   正文使用 Markdown 编写。
   ```

3. 本地预览：`hugo server -D`（`-D` 才会显示 `draft = true` 的草稿）。

4. 写完后把 `draft = true` 改为 `draft = false`（或直接删掉该行），否则线上不会发布。

5. 提交并推送，GitHub Actions 会自动构建部署（见下文）。

### 文章里使用图片

- 放在 `static/` 下，例如 `static/images/xxx.png`，正文中用 `![说明](/images/xxx.png)` 引用。
- 也可以把文章建成目录（`hugo new content posts/my-post/index.md`），图片和文章放在同一目录，用相对路径引用。

## 目录结构

```
.
├── hugo.toml            # 站点配置（当前使用 Mana 主题）
├── hugo.loveit.toml     # 旧的 LoveIt 主题配置备份
├── archetypes/          # 新建文章的模板
├── content/
│   ├── posts/           # 博客文章
│   └── about/           # About 页面
├── assets/images/       # 通过 Hugo Pipes 处理的图片（头像等）
├── static/              # 原样复制到站点根目录的静态文件
├── layouts/             # 覆盖主题的自定义模板（不要直接改 themes/）
│   └── _default/home.html   # 首页 hero 区（标题 + 动态线条画布）
├── themes/
│   ├── mana/            # 当前主题
│   └── LoveIt/          # 备用主题
├── public/              # 构建产物（hugo 生成）
└── .github/workflows/hugo.yaml   # 自动部署
```

## 站点配置

主要配置在 `hugo.toml`：

| 配置项 | 说明 |
|--------|------|
| `title` | 站点标题 |
| `theme` | 当前主题名（对应 `themes/` 下的目录） |
| `params.description` | 首页副标题 |
| `params.heroTitleLine1` / `heroTitleLine2` | 首页大标题的两行 |
| `params.social.github` | 首页 GitHub 图标链接 |
| `params.avatar.assetPath` | About 页头像（`assets/` 下的路径） |
| `[[menus.main]]` | 顶部导航菜单 |

自定义样式或页面结构时，把主题中的同名文件复制到项目根目录的 `layouts/`、`assets/` 下修改即可，Hugo 会优先使用项目里的版本，主题升级不受影响。

### 首页动态线条

首页右侧的线条动画在 `layouts/_default/home.html` 的脚本里绘制，可调参数：

- `LINES`：线条数量
- `SPEED`：动画速度
- 画布宽度和与标题的重叠范围：同文件 `<style>` 中的 `.hero-image`（`width`、`right`、`mask-image`）

## 切换主题

项目里保留了两套配置，主题可以随时切换：

```bash
# 使用 LoveIt 预览
hugo server -D --config hugo.loveit.toml

# 或者对调两个配置文件名，永久切换默认主题
```

不同主题的 `params` 不通用，切换时需要使用各自的配置文件。

## 部署

推送到 `main` 分支后，GitHub Actions（`.github/workflows/hugo.yaml`）会自动安装 Hugo、构建并发布到 GitHub Pages。

```bash
git add .
git commit -m "feat: 新增文章 xxx"
git push
```

在仓库的 Actions 页面可以查看构建状态，通常一两分钟后线上生效。

## 常见问题

- **文章在线上看不到**：检查 `draft` 是否仍为 `true`，以及 `date` 是否是未来时间（未来日期默认不发布）。
- **本地改了没有变化**：重启 `hugo server`，或加上 `--disableFastRender` 强制完整重建。
- **主题样式缺失 / 构建报错**：确认安装的是 extended 版本，主题目录 `themes/mana` 存在。
- **端口被占用**：换端口，例如 `hugo server -D --port 1314`。
