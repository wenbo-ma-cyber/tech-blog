# Contract Map — tech-blog

## Shared Contracts (System Foundations)

### 博客框架
定义：博客的基本结构，包括首页、文章详情页、分类系统
使用方：成果 1（博文浏览）、成果 2（作者发布）
来源：系统基础 — 构建阶段创建

## Outcome Contracts

### 成果 1：博文的 AI 项目探索之旅
Persona：博文（读者）

Produces:
- 文章阅读量 +1：每篇文章被查看时增加计数

Consumes:
- 文章已存在：由成果 2（作者发布）提供
- 首页可访问：由系统基础（博客框架）提供

### 成果 2：博文的博客更新之旅
Persona：作者

Produces:
- 新文章出现在首页：发布后的文章显示在首页列表
- 分类标签更新：文章的分类标签加入筛选系统
- 每日热力图数据：记录每日更新频率

Consumes:
- 博客框架已搭建：由系统基础提供
- 分类标签已定义：由系统基础提供

## External Dependencies
无

## Orphan Resolutions
- 每日热力图数据：展示型功能，无需消费方，直接在首页展示

## Build Dependency Order
1. 先搭建博客框架（系统基础）— 首页、文章详情页、分类系统
2. 成果 2（作者发布）— 创建文章和分类功能
3. 成果 1（博文浏览）— 依赖文章存在，可最后实现交互功能
