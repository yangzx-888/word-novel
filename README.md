# 单词小说机 · 静态版（方法二）

这个目录可以直接上传到任意静态托管，得到一个公开网址：

- Cloudflare Pages（推荐，免费）：Workers & Pages → Create → Pages → 直接上传目录，选这个文件夹
- Netlify：Add new site → Deploy manually → 拖入这个文件夹
- GitHub Pages：把本目录推到仓库，Settings → Pages 选择分支
- Vercel：New Project → 部署静态目录

## 功能

- 输入词表 / 生成提示词 / 渲染阅读 / 点词查义、朗读、生词本
- 章节小测 + 下一章词表调度
- 词表导入：电子书（PDF / DOCX / EPUB / TXT）、图片 OCR（可框选区域）、粘贴文本 → 词表确认页（勾选、改释义、按单元筛选、合并重复、设置本章词数）

> 解析库（pdf.js / mammoth / JSZip / Tesseract.js）首次使用时从 CDN 加载，需要联网；失败时页面会提示，可改用「粘贴文本」。解析在浏览器本地进行，上传的文件不会发到站长服务器。

## 会不会消耗你的 token？

不会。静态版不包含任何 API Key，也没有后端。
- 用户点「生成提示词并复制」→ 免费，自己去 GPT / 豆包 / Kimi 生成
- 用户想一键生成 → 在左侧「高级：GPT API 设置」里填**自己的**外部接口地址、Key、模型名，由用户自己的账号付费
- 页面不会向站长发送任何请求，所有数据存在用户本机浏览器

## 本地预览

双击 index.html 即可，或在本目录运行：

    python -m http.server 8789

然后打开 http://127.0.0.1:8789/
