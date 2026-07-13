# 个人内容管理与展示网站

一个使用 Vue 3、FastAPI、MySQL、Redis 与 Docker Compose 构建的前后端分离个人网站，包含文章、项目、动态、图库、动画实验与后台内容管理功能。

> 当前线上地址暂不公开：服务器位于中国大陆，域名 ICP 备案仍在办理。本仓库定位为作品展示与技术说明，不包含完整业务源码、生产环境配置和部署密钥。

## 演示视频

[点击查看 1 分 57 秒完整演示](demo/personal-site-demo.mp4)

[下载或查看简体中文字幕](demo/personal-site-demo.zh-CN.srt)

演示内容包含首页交互、项目展示、动态时间线、图库、文章系统、动画实验，以及后台登录与管理界面。

## 项目预览

### 前台首页

首页采用固定画布与卡片式布局，整合个人信息、近期状态、日期时间、天气、音乐和内容入口。

![前台首页](assets/home-overview.png)

### 文章与内容展示

文章模块支持列表、详情、Markdown 内容渲染、浏览统计和点赞交互。

![文章列表](assets/post-list.png)

![文章详情](assets/post-detail.png)

### 管理后台

后台登录采用管理密钥与 TOTP 六位动态验证码，登录后可统一管理文章、项目、动态、图库和近期状态。

![后台登录](assets/admin-login-2fa.png)

![管理后台](assets/admin-dashboard.png)

### 动画实验

网站内置独立动画实验页面，用于练习 GSAP 动画、组件生命周期清理和鼠标交互效果。

![动画实验列表](assets/animation-lab.png)

## 核心功能

- 文章发布、编辑、软删除、还原、浏览统计与点赞。
- 项目、动态、图库和近期状态管理。
- 图片上传、格式校验、预览生成与存储清理。
- Markdown 内容渲染和代码块展示。
- 管理密钥、TOTP 二步验证、短效 JWT 与 refresh token 轮换。
- Redis 内容缓存、访问去重与滑动窗口限流。
- 写操作审计、统一异常响应和 API 版本控制。
- Docker Compose 服务编排、健康检查与数据库迁移。
- pytest、pytest-asyncio、httpx 和 Vitest 自动化测试。

## 技术栈

| 分层 | 技术 |
| --- | --- |
| 前端 | Vue 3、Composition API、Vite、Pinia、Vue Router、GSAP |
| 后端 | Python、FastAPI、Pydantic v2、httpx |
| 数据访问 | SQLAlchemy 2.0 Async、aiomysql、MySQL 8 |
| 缓存与限流 | Redis 7、redis.asyncio、Lua |
| 部署 | Docker、Docker Compose、Nginx、Uvicorn |
| 数据库迁移 | Alembic |
| 测试 | pytest、pytest-asyncio、httpx、Vitest |

## 系统架构

```mermaid
flowchart TD
    Browser["浏览器 / Vue 3"] --> Nginx["Nginx<br/>静态资源与反向代理"]
    Nginx --> Gateway["FastAPI API Gateway<br/>鉴权、限流、路由转发"]
    Gateway --> Post["文章服务"]
    Gateway --> Visitor["访客统计服务"]
    Gateway --> Moment["动态服务"]
    Gateway --> Gallery["图库服务"]
    Gateway --> Project["项目服务"]
    Gateway --> Status["状态服务"]
    Gateway --> Proxy["第三方接口代理"]
    Post --> MySQL[(MySQL)]
    Visitor --> MySQL
    Moment --> MySQL
    Gallery --> MySQL
    Project --> MySQL
    Status --> MySQL
    Gateway --> Redis[(Redis)]
    Visitor --> Redis
    Post --> Redis
    Proxy --> Redis
```

所有公开 API 使用 `/api/v1/` 前缀。Nginx 是唯一对外入口，MySQL、Redis、Gateway 与业务服务仅在容器内部网络通信。

更完整的设计说明见 [系统架构](docs/architecture.md) 与 [安全和测试](docs/security-and-testing.md)。

## 关键设计思路

### 异步数据访问

FastAPI 路由、httpx、Redis 和 SQLAlchemy Session 全部使用 async/await，避免在异步请求处理中执行同步网络或数据库 I/O。数据库查询采用 SQLAlchemy 2.0 的 `select()`、`insert()`、`update()` 和 `delete()` 风格。

### Redis 的实际用途

Redis 不只是作为普通键值缓存，还用于热点文章缓存、浏览与点赞去重、第三方接口缓存、滑动窗口限流，以及 refresh token 状态管理。需要保证原子性的操作通过 Redis Lua 脚本完成，避免并发请求造成竞争条件。

### 安全边界

写操作统一经过 API Gateway 验证；后台使用管理密钥和 TOTP 二步验证，access token 采用短有效期 JWT，refresh token 保存摘要并在刷新时原子轮换。业务服务还会验证网关携带的内部凭证，避免直接伪造管理员身份头。

### 数据库迁移

数据库结构变更统一通过 Alembic migration 管理。容器启动时先等待 MySQL 健康，再执行迁移，迁移成功后才启动依赖数据库的业务服务，避免依靠固定延时猜测数据库是否就绪。

## AI 辅助开发说明

本项目采用 AI 辅助开发。我负责需求拆解、功能取舍、架构选择、模块整合、问题排查、测试验证和部署整理；AI 主要用于提供实现建议、检查潜在问题和辅助分析错误。

我会对合并进项目的代码进行阅读、修改和验证，并将 AI 建议视为需要验证的候选方案，而不是直接作为最终实现。

## 原始码与展示说明

本仓库只用于展示项目成果、架构思路、技术选型和操作流程，不提供完整原始码。由于本项目会连接实际部署的个人网站与管理后台，生产配置、部署脚本、安全规则和基础设施细节也不会公开。

原始码不公开只是为了减少不必要的信息暴露，并不是系统的主要安全手段。正式环境仍依靠二步验证、短效凭证、API 限流、内部服务验证、容器网络隔离、密钥管理和依赖更新进行防护。

## 当前状态

- 前后端主要功能已经完成。
- 本地与 Docker Compose 环境可以运行。
- 中国大陆服务器已经购买，域名 ICP 备案正在办理。
- 正式线上地址将在备案、安全检查与部署验证完成后决定是否公开。

## 素材说明

页面中的部分图片用于非商业学习与界面演示，相关素材版权归原作者所有；正式公开展示前会进一步确认授权或替换为可公开使用的素材。
