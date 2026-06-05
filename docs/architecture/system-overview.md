# System Overview — tech-blog

## 架构风格
静态博客 + 轻量数据库

## 核心组件
- **Astro** — 静态站点生成器，构建博客前端
- **Markdown 文件** — 内容存储，作者在 Obsidian/Typora 编写
- **Vercel KV** — 存储阅读量和热力图数据
- **Vercel** — 部署和托管

## 数据流
1. 作者编写 Markdown → 复制到 src/content/ → Git push
2. Vercel 自动构建 Astro 项目 → 部署静态站点
3. 读者访问博客 → 浏览文章 → 阅读量写入 Vercel KV
4. 首页展示热力图数据 ← 从 Vercel KV 读取

## 访问模式
- 完全公开，无需登录
- 读者只读，作者通过 Git 管理内容
