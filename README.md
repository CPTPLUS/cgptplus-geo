# 单页站 GEO 模板：llms.txt + Schema + og 图

一个给单页服务站用的 GEO（生成式引擎优化）最小模板，来自 [cgptplus.com](https://cgptplus.com/) 的实战配置。解决的问题：新域名单页站，Google 沙盒期没流量、AI 搜索（ChatGPT / Perplexity / Claude）引用不到。

## 包含什么

- `llms.txt`：给 AI 爬虫看的站点说明书，价格/服务/联系方式一处写清，避免 AI 引用到旧价格
- `robots.txt`：明确放行 OAI-SearchBot、PerplexityBot、ClaudeBot、GPTBot、Google-Extended、Bingbot、Bytespider
- `sitemap.xml`：带图片条目，`lastmod` 跟真实更新日期走
- 首页结构化数据：Organization + Product（多套餐）+ FAQPage + WebSite，JSON-LD 一块写完
- `og-image.png`：1200×630 分享图，og:image + Twitter 大卡
- `_headers`：Cloudflare Pages 安全头与缓存策略

## 怎么用

1. 把 `llms.txt`、`robots.txt`、`sitemap.xml` 放到站点根目录，改成你自己的域名和价格
2. 首页 `<head>` 里加上 og:image / twitter:card 和 JSON-LD（模板见 `index-head-snippet.html`）
3. 部署到 Cloudflare Pages 后，在 Google Search Console 和 Bing Webmaster 提交 sitemap，并手动请求索引
4. 外链先用自己已有账号发（X、Telegram、YouTube、GitHub），不要批量注册小号刷链接

## 实战案例

- 站点：[CGPTPLUS · ChatGPT Plus 正规充值](https://cgptplus.com/)
- 选购指南：[ChatGPT Plus 和 Pro 怎么选](https://cgptplus.com/blog/chatgpt-plus-vs-pro)
- 效果预期：新域名前 4–6 周是沙盒期，技术项补齐后靠时间和真实外链，不要因为短期没量就改站

## 说明

本仓库只放模板和说明，不含任何账号、密钥或客户信息。站点源码以线上为准。
