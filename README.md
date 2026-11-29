# GTA6 整活页

一个整活 / 防骗示范页面。**没有 GTA6 破解版**，所有下载按钮最终都指向各游戏官方网站。

## 本地预览

```bash
python -m http.server 8000
```

然后打开 <http://127.0.0.1:8000>

> 注意：直接双击 `index.html` 用 QQ / 微信的「文件预览」打开会丢失样式和 JS，
> 必须用浏览器访问 http 地址，或者部署后发链接。

## 部署方式

### 1. GitHub Pages（免费，仅公开仓库）

1. 新建公开仓库，把本目录内容推上去
2. Settings → Pages → Source 选 `Deploy from a branch`
3. Branch 选 `main`，目录选 `/ (root)`，保存
4. 一分钟后访问 `https://<用户名>.github.io/<仓库名>/`

国内访问 `github.io` 不稳定，建议只作为主仓库。

### 2. Cloudflare Pages（推荐，国内可访问）

1. 登录 Cloudflare → Workers & Pages → Create → Pages → Connect to Git
2. 选择本仓库
3. 构建设置：Framework preset 选 `None`，Build command 留空，Build output directory 填 `/`
4. 部署完成后得到 `https://<项目名>.pages.dev`

之后每次 push 到 `main` 都会自动重新部署。

### 3. Vercel / Netlify（备选）

同样连仓库，Build command 留空，Output directory 填 `.`。
这两个平台的默认域名（`*.vercel.app` / `*.netlify.app`）在国内经常无法访问。

### 4. 国内镜像

- 对象存储（阿里云 OSS / 腾讯云 COS）：绑定自定义域名需要备案，默认域名访问 HTML 可能被强制下载
- Gitee Pages：需要实名，内容审核严格，标题含「破解版」大概率不通过

## 镜像检查清单

每个镜像域名上线后，都要单独验证：

- [ ] 手机 QQ 内置浏览器能正常打开（不是文件预览）
- [ ] 样式正常，不是白底黑字
- [ ] 卡片列表能渲染出来（说明 JS 执行了）
- [ ] 点击卡片能弹出确认框
- [ ] 点「前往××」能跳转到对应官网

## 声明

本页面与 Rockstar Games、米哈游、库洛游戏均无任何关系。
页面不提供任何破解、私服或第三方下载，不收集任何信息，不加载任何外部资源。
