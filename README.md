# 九天高科 · Jiutian Gaoke

纯静态科技企业展示站，零依赖、无构建步骤，由 Cloudflare Pages 托管。

## 页面

- `/` 首页：业务、实力、流程、联系
- `/about.html` 关于我们
- `/privacy.html` 隐私说明

## 本地查看

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 改动流程

1. 修改 `index.html` / `styles.css` / `script.js`
2. `git add . && git commit -m "feat: 更新内容"`
3. `git push origin main`
4. GitHub 连接 Cloudflare Pages 后自动部署，或用 `wrangler pages deploy . --project-name=jiutiangaoke` 直传

## 上线前待办

- 把 `hello@jiutiangaoke.com` 换成真实邮箱
- 绑定自定义域名后，同步替换 `index.html` / `about.html` / `privacy.html` 里的 canonical、og:url、og:image，以及 `sitemap.xml`、`robots.txt` 中的地址
