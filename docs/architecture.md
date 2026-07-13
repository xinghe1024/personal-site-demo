# 系统架构说明

## 1. 架构目标

这个项目既是个人网站，也是用于学习 Vue 3、FastAPI、MySQL、Redis 和容器部署的实践项目。架构设计主要围绕以下目标：

- 前端和后端通过稳定的 API 契约解耦。
- 每个业务模块保持清晰职责，避免所有逻辑集中在单个文件。
- 数据库、Redis、HTTP 请求统一采用异步 I/O。
- 生产配置与程序代码分离，敏感信息只通过环境变量注入。
- 数据库结构可以持续演进，并且能够记录和回滚迁移过程。
- 关键功能具备自动化测试，而不是只依赖手动点击验证。

## 2. 请求链路

```mermaid
sequenceDiagram
    participant U as 浏览器
    participant N as Nginx
    participant G as API Gateway
    participant S as 业务服务
    participant R as Redis
    participant D as MySQL

    U->>N: HTTPS 请求
    N->>G: 转发 /api/v1/*
    G->>R: 鉴权状态 / 限流检查
    G->>S: 转发请求与内部身份信息
    S->>R: 查询或更新缓存
    S->>D: SQLAlchemy Async 数据访问
    D-->>S: 查询结果
    S-->>G: Pydantic 响应模型
    G-->>N: HTTP 响应
    N-->>U: JSON 或静态资源
```

Nginx 负责提供前端静态文件、上传媒体访问和反向代理。API Gateway 负责公开 API 的统一入口、版本前缀、管理员鉴权、限流和业务路由转发。业务服务只处理各自领域逻辑。

## 3. 服务职责

| 服务 | 主要职责 |
| --- | --- |
| API Gateway | API 版本、鉴权、TOTP 登录、JWT、限流、请求转发 |
| 文章服务 | 文章增删改查、软删除、还原、审计与缓存失效 |
| 访客服务 | 文章详情、浏览统计、点赞与访问去重 |
| 动态服务 | 短内容的发布、查询、软删除与还原 |
| 图库服务 | 图片上传、校验、预览处理和存储清理 |
| 项目服务 | 项目内容和技术栈信息管理 |
| 状态服务 | 近期状态发布和读取 |
| 代理服务 | 天气、音乐等第三方接口代理与缓存 |

服务拆分的目的主要是练习职责边界和独立资源生命周期，不代表所有个人网站都必须采用多服务架构。对于规模更小或团队人数有限的系统，模块化单体通常具有更低的部署与维护成本。

## 4. 数据访问

后端使用 SQLAlchemy 2.0 Async 与 aiomysql 连接 MySQL。Session 通过 FastAPI `Depends()` 注入，路由不会自行创建数据库连接。

查询只使用 SQLAlchemy 2.0 风格：

```python
statement = select(Post).where(Post.deleted_at.is_(None))
result = await database_session.execute(statement)
posts = result.scalars().all()
```

这样写的原因是 `execute()` 明确表达异步数据库操作，`scalars()` 负责从结果行中取得 ORM 对象，也避免继续使用旧版 `session.query()` 接口。

## 5. Redis 设计

Redis 主要承担以下职责：

- 缓存热点文章与第三方接口结果，减少重复查询和外部请求。
- 记录浏览、点赞去重状态，避免刷新页面造成重复统计。
- 使用有序集合实现滑动窗口限流。
- 保存 refresh token 摘要，使会话可以主动撤销。
- 通过 Lua 脚本完成需要“检查后修改”的原子操作。

缓存只保存适合共享的数据。与访问者身份相关的状态不会直接混入公共内容缓存，避免不同用户之间互相污染结果。

## 6. 容器与启动顺序

Docker Compose 编排前端／Nginx、Gateway、业务服务、MySQL、Redis 和 Alembic migration。

```text
MySQL 健康
  → 执行 Alembic migration
  → 启动依赖数据库的业务服务
  → 启动 Gateway
  → Nginx 提供统一入口
```

健康检查会真实访问 MySQL 或 Redis，而不是固定返回“正常”。这样才能区分“进程仍在运行”和“服务实际可以处理请求”。

## 7. 设计取舍

- 单人后台没有引入完整 RBAC，避免为当前需求增加不必要复杂度。
- 内容删除优先采用软删除和还原；需要同步清理磁盘文件的图库资源单独处理。
- 数据库结构进入持续演进后使用 Alembic，不再依赖只在首次建库时执行的初始化 SQL。
- 共享配置、日志、分页、异常和审计能力集中管理，减少业务服务之间的重复代码。
