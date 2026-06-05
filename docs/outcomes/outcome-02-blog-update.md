# Outcome 2: 博文的博客更新之旅

## Persona
作者（项目创建者）— 自动化专业学生，想写就写，像日常随笔

## Trigger
想写点东西的时候，没有固定频率

## Walkthrough
1. 在 Obsidian/Typora 写好文章
2. 把 .md 文件复制到项目的 src/content/ 文件夹
3. Git push
4. Vercel 自动部署
5. 访问博客网址确认新文章上线

### Failure Paths
- Git push 失败 / Vercel 部署出错 / Markdown 格式问题 → 检查 bug，重新 push，重新部署

## Verification
1. 访问博客网址看到新文章
2. Vercel 部署成功通知

## Contracts Exposed
- 新文章出现在首页列表
- 分类标签更新
- 每日更新热力图数据

## Dependencies
- 博客框架已经搭建好
- 分类标签已经定义好

## Status
Approved — ready to build
