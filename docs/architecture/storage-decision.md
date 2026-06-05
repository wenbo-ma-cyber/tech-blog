# Storage Decision — tech-blog

## 内容存储
**选择：Markdown 文件（Git 仓库）**
- 作者在 Obsidian/Typora 编写
- 复制到 src/content/ 目录
- 通过 Git 管理版本

## 动态数据存储
**选择：Vercel KV**
- 阅读量统计
- 热力图数据
- 免费额度足够个人博客使用

## 为什么不用传统数据库
- 个人博客流量低，不需要复杂数据库
- Vercel KV 与 Vercel 部署原生集成
- 配置简单，无需额外服务
