# 机场节点知识库（vpnshare.blog）— 纯静态 HTML + 原生 CSS 站点

零构建器、零外部框架、秒开级加载速度的纯静态中文知识库网站。所有 CSS、JS、图片与站内跳转链接均严格采用标准相对路径（如 `css/style.css`、`../css/style.css`、`recommend/index.html`），**本地直接双击 `index.html`（`file://` 协议）与线上部署到 `https://vpnshare.blog` 均可完整加载与跳转**。

## 目录结构

```text
vpnshare.blog/
├── index.html                                   # 首页
├── about.html                                   # 关于本站
├── contact.html                                 # 联系与勘误
├── privacy.html                                 # 隐私说明
├── 404.html                                     # 404 页面
├── sitemap.xml                                  # 站点地图
├── robots.txt                                   # 搜索引擎抓取规则
├── css/
│   └── style.css                                # 原生响应式样式表（含自动深浅色模式）
├── js/
│   └── search.js                                # 零依赖轻量本地检索与标签筛选脚本（兼容 file://）
├── images/                                      # 轻量 SVG 图标、OG 封面与栏目/正文配图
├── templates/
│   └── article-template.html                    # 新增文章可复用纯 HTML 模板
├── recommend/
│   ├── index.html                               # 机场推荐栏目页
│   └── beginner-selection-guide.html            # 选型指南示例文章
├── ranking/
│   └── index.html                               # 机场排行与评分方法页
├── reviews/
│   ├── index.html                               # 机场测评栏目页（16 品牌总览）
│   ├── ttyjsq.html                              # 跳跳鱼加速器介绍与专属福利
│   ├── breezenet.html                           # 微风网络 Breezenet 测评
│   ├── yinxingren.html                          # 隐形人测评
│   └── dalaoyun.html                            # 大佬云测评
├── kb/
│   ├── index.html                               # 知识库栏目页（支持按主题筛选）
│   ├── protocol-comparison.html                 # 常见代理协议对比
│   ├── routing-and-lines.html                   # 直连、中转与专线区别
│   └── troubleshooting-checklist.html           # 订阅与连接故障排查清单
├── tutorials/
│   ├── index.html                               # 使用教程栏目页
│   └── client-setup-quickstart.html             # 客户端安装与分流配置教程
└── blog/
    ├── index.html                               # 博客文章栏目页
    └── how-to-evaluate-airport-stability.html   # 长期稳定性评估文章
```

## 本地预览方式

- **直接双击打开**：在资源管理器中双击根目录 `index.html` 即可通过浏览器 `file://` 协议直接预览全部样式、配图、搜索与页面跳转。
- **可选本地 HTTP 预览**：如需模拟线上 HTTP 环境，可用任意静态服务器（例如 `python -m http.server 8080` 或 `npx serve .`）。

## 日常维护与新增文章

1. 复制 `templates/article-template.html` 到目标栏目目录（如 `kb/`、`reviews/`、`blog/`）。
2. 替换 `<title>`、`meta description`、`canonical`、JSON-LD、正文标题、日期与内容。
3. 在对应栏目 `index.html` 的文章列表与 `js/search.js` 的 `SITE_INDEX` 数组中追加一条记录，并在 `sitemap.xml` 中补充对应 URL。
4. 确保所有新增链接、图片和资源路径使用相对路径（不以 `/` 开头）。

## 部署到 `vpnshare.blog`

由于无需构建步骤，直接将整个项目根目录上传或连接至任意静态托管服务即可秒级上线：

- **Cloudflare Pages / Vercel / Netlify**：Build Command 留空，Output Directory 设为 `.`（根目录），绑定自定义域名 `vpnshare.blog` 并启用强制 HTTPS。
- **自有服务器（Nginx）**：直接将根目录文件上传至 `/var/www/vpnshare.blog`，配置 `index index.html;` 与 `error_page 404 /404.html;` 即可。
