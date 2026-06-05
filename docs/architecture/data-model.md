# Data Model — tech-blog

## 内容数据（Markdown 文件）

### 文章 Frontmatter
```yaml
---
title: "文章标题"
description: "文章摘要"
pubDate: 2026-06-05
category: "ai-projects"
tags: ["python", "机器学习"]
---
```

### 目录结构
```
src/content/
  blog/
    my-first-post.md
    ai-project-demo.md
```

## 动态数据（Vercel KV）

### 阅读量
Key: `views:{slug}`
Value: 数字（文章被阅读次数）

### 热力图
Key: `heatmap:{date}`
Value: 当日更新文章数量
