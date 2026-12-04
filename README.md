# 关于康岫岩老师的部分情况介绍 · 手机端朗读与语音批注页

## 目录说明
- `index.html`：单文件静态页面（包含全部正文内容、交互样式与脚本，无需后端服务）。
- `README.md`：部署说明文档。

## 部署方式
本页面为纯静态前端页面，解压后可直接部署到任意静态托管环境：

1. **云托管平台（推荐，自动提供 HTTPS）**
   - 直接将解压后的文件夹拖拽或上传至 Cloudflare Pages、Vercel、Netlify、GitHub Pages，或阿里云 OSS / 腾讯云 COS（开启静态网站并绑定 HTTPS 域名）。
2. **自有服务器（Nginx / Apache）**
   - 将 `index.html` 上传至网站根目录（例如 `/var/www/kang-reader/`），配置好 HTTPS 即可访问。
3. **本地快速测试**
   - 在解压目录运行：`python3 -m http.server 8080`，浏览器访问 `http://localhost:8080`。

## 使用提醒
- **HTTPS 要求**：手机浏览器出于隐私安全限制，通常要求在 **HTTPS**（或本地 `localhost`）环境下才允许调用麦克风进行语音备注录音；朗读（语音合成）与字体调节在普通环境均可使用。
- **网络依赖**：页面通过公开 CDN 加载 Tailwind CSS 与 Lucide 图标库，访问时需保持设备联网。
