# 安全说明

## 1. 安全设计

### 管理后台登录

后台登录同时验证管理密钥和 TOTP 六位动态验证码。TOTP 验证通过后，会签发短效 access token 与长期 refresh token：

- access token 使用短有效期 JWT，减少凭证泄漏后的可利用时间。
- refresh token 使用随机不透明字符串，Redis 只保存其 SHA-256 摘要。
- 刷新时通过 Lua 原子完成旧 token 删除和新 token 创建，避免同一个旧 token 在并发请求中生成多个有效后继。
- 已使用的 TOTP 验证码会被短暂记录，降低有效时间窗口内的重放风险。

### 服务间验证

管理员写操作先由 Gateway 验证，再携带内部凭证转发给业务服务。业务服务不会仅凭客户端可以伪造的身份 Header 授予管理权限。

### API 限流

Gateway 使用 Redis 有序集合与 Lua 脚本实现滑动窗口限流。Lua 将清理过期记录、统计请求数和写入本次请求合并为原子操作，避免多个并发请求同时通过限制判断。

### 配置与网络隔离

- 密钥、数据库密码和 Redis 密码通过环境变量注入，不写入镜像。
- MySQL、Redis、Gateway 和业务服务只加入容器内部网络。
- Nginx 是唯一计划对公网开放的服务入口。
- 生产环境关闭 Swagger、ReDoc 与 OpenAPI 文档。
- CORS 使用明确白名单，不允许任意来源携带凭证。
- 容器使用非 root 用户运行，并限制日志文件大小和保留数量。

### 原始码公开策略

不公开完整原始码可以减少攻击者直接获得部署结构和实现细节的机会，但不能替代真正的安全机制。即使没有原始码，公开网站的接口仍可能通过浏览器请求、前端资源和自动扫描被发现，因此系统安全仍以鉴权、限流、隔离和及时更新为基础。

## 2. 后端测试

后端使用 pytest、pytest-asyncio 与 httpx `ASGITransport`。测试通过依赖覆盖与 `AsyncMock` 隔离 Redis、数据库或下游 HTTP 服务，使核心行为不依赖真实生产环境。

重点覆盖：

- Gateway API 版本、鉴权、TOTP、JWT 与 refresh token 轮换。
- Redis 限流正常路径与降级路径。
- 畸形 JSON、参数边界和统一异常响应。
- 文章缓存失效、软删除与还原。
- 浏览与点赞的并发原子操作。
- 图片格式校验、预览处理和文件清理。
- Alembic baseline、迁移配置和 schema guard。
- 应用 lifespan 中 HTTP Client、Redis 与数据库资源释放。

执行方式：

```bash
python -m pytest tests/
```

## 3. 前端测试

前端使用 Vitest，覆盖 API 请求封装、路由守卫、Pinia 状态、日期组件、无障碍属性、图片预览和主要页面交互。

执行方式：

```bash
cd personal-site-frontend
npm run test
```
