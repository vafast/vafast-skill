---
name: vafast
description: Vafast 框架开发指南 - 高性能、类型安全的 TypeScript Web 框架。当用户需要：(1) 使用 Vafast 创建 Web API，(2) 定义路由和 schema，(3) 编写中间件，(4) 实现 SSE 流式响应，(5) 处理错误，(6) 使用 @vafast/api-client 调用 API 时触发此 skill。
---

# Vafast 开发指南

Vafast 是高性能、类型安全的 TypeScript Web 框架。

## 核心原则

1. **类型安全** - 使用 TypeBox schema，类型自动推断
2. **函数式** - 用函数而非 class
3. **Go 风格错误处理** - 返回 `{ data, error }`
4. **HTTP 状态码** - 错误使用正确的 HTTP 状态码
5. **模块化** - 职责单一

## 路由定义

```typescript
import { defineRoute, defineRoutes, Type } from 'vafast'

const routes = defineRoutes([
  defineRoute({
    method: 'GET',
    path: '/users',
    name: 'get_users',           // snake_case，用于 AI tools
    description: '获取用户列表',
    schema: {
      query: Type.Object({
        page: Type.Number(),
        limit: Type.Optional(Type.Number()),
      })
    },
    handler: ({ query }) => ({
      users: [],
      page: query.page,
    })
  }),
  
  defineRoute({
    method: 'POST',
    path: '/users',
    name: 'create_user',
    schema: {
      body: Type.Object({
        name: Type.String(),
        email: Type.String({ format: 'email' }),
      })
    },
    handler: ({ body }) => ({
      id: crypto.randomUUID(),
      ...body,
    })
  }),
  
  defineRoute({
    method: 'GET',
    path: '/users/:id',
    name: 'get_user',
    schema: {
      params: Type.Object({ id: Type.String() })
    },
    handler: ({ params }) => ({
      id: params.id,
      name: 'User',
    })
  })
])
```

## Schema（TypeBox）

```typescript
import { Type, Static } from 'vafast'

// 基础类型
Type.String()
Type.Number()
Type.Boolean()
Type.Null()
Type.Optional(Type.String())

// 对象
const UserSchema = Type.Object({
  id: Type.String(),
  name: Type.String(),
  email: Type.String({ format: 'email' }),
  age: Type.Optional(Type.Number()),
})
type User = Static<typeof UserSchema>

// 数组
Type.Array(Type.String())

// 联合
Type.Union([Type.String(), Type.Number()])

// 格式
Type.String({ format: 'email' })
Type.String({ format: 'uuid' })
Type.String({ format: 'date-time' })
```

## 中间件

```typescript
import { defineMiddleware } from 'vafast'

// 泛型定义注入的上下文类型
const authMiddleware = defineMiddleware<{ user: User }>(async (req, next) => {
  const token = req.headers.get('Authorization')
  const user = await verifyToken(token)
  return next({ user })  // 注入到 handler
})

defineRoute({
  method: 'GET',
  path: '/profile',
  middleware: [authMiddleware],
  handler: ({ user }) => ({  // user 类型自动推断
    id: user.id,
    name: user.name,
  })
})
```

## 错误处理（最佳实践）

使用 HTTP 状态码 + `{ code, message }` 格式：

```typescript
import { err } from 'vafast'

// 预定义错误（默认 code 等于 HTTP status）
throw err.notFound('用户不存在')      // HTTP 404, { code: 404, message: "用户不存在" }
throw err.unauthorized('请先登录')    // HTTP 401, { code: 401, message: "请先登录" }
throw err.badRequest('参数错误')       // HTTP 400, { code: 400, message: "参数错误" }
throw err.forbidden('无权访问')        // HTTP 403, { code: 403, message: "无权访问" }

// 自定义业务错误码
throw err.notFound('用户不存在', 10001)  // HTTP 404, { code: 10001, message: "用户不存在" }
throw err.unauthorized('Token 过期', 10002)

// 完全自定义
throw err('自定义错误', 500, 20001)  // HTTP 500, { code: 20001, message: "自定义错误" }
```

**错误响应格式：**

```json
HTTP 404 Not Found

{
  "code": 10001,
  "message": "用户不存在"
}
```

**为什么用 HTTP 状态码？**

- 监控系统自动识别错误率
- 浏览器 DevTools 红色标记失败请求
- CDN 不会缓存错误响应
- 重试策略可基于状态码决定（503 重试，422 不重试）

### Schema 校验失败（422）

`defineRoute` 的 `schema` 校验失败时**自动返回 HTTP 422**，无需手写中间件：

```json
HTTP 422 Unprocessable Entity

{
  "code": 422,
  "message": "请求参数校验失败",
  "details": [
    {
      "location": "body",
      "path": "/email",
      "field": "email",
      "message": "Expected string to match 'email' format",
      "value": "invalid"
    }
  ]
}
```

- `details[].path`：JSON Pointer（`/receiver/name`、`/orderIds/0`）
- `details[].field`：表单字段路径（`receiver.name`、`orderIds.0`）
- `details[].message`：TypeBox 原始英文，服务端不做翻译
- 业务错误 `{ code, message }` **不含** `details`

## SSE 流式响应

```typescript
import { defineRoute, sse } from 'vafast'

defineRoute({
  method: 'GET',
  path: '/chat/stream',
  sse: true,
  handler: async function* ({ query }) {
    yield { type: 'start', message: '开始' }

    for await (const chunk of aiStream(query.prompt)) {
      yield { type: 'text_delta', text: chunk }
    }

    yield sse({ event: 'end' }, { message: '完成' })
  },
})
```

## 嵌套路由

```typescript
defineRoute({
  path: '/api/v1',
  middleware: [apiKeyMiddleware],
  children: [
    defineRoute({
      method: 'GET',
      path: '/users',
      handler: () => []
    }),
    defineRoute({
      method: 'POST',
      path: '/users',
      schema: { body: CreateUserSchema },
      handler: ({ body }) => ({ ...body, id: '1' })
    })
  ]
})
// 生成：GET /api/v1/users, POST /api/v1/users
```

## 启动服务器

```typescript
import { Server, serve } from 'vafast'

const server = new Server(routes)

serve({ fetch: server.fetch, port: 3000 }, () => {
  console.log('🚀 Server running on http://localhost:3000')
})
```

## API 客户端（@vafast/api-client）

### 基础用法

```typescript
import { createClient, eden, InferEden } from '@vafast/api-client'

// 1. 创建客户端
const client = createClient('http://localhost:3000')
  .headers({ 'Authorization': 'Bearer token' })
  .timeout(30000)

// 2. 类型推断（monorepo）
type Api = InferEden<typeof routeDefinitions>

// 3. 创建 API 实例
const api = eden<Api>(client)

// 4. 调用（Go 风格错误处理）
const { data, error } = await api.users.get({ page: 1 })
if (error) {
  console.error(`错误 ${error.code}: ${error.message}`)
  return
}
console.log(data.users)

// Schema 校验失败（422）— 映射到表单
import { isValidationError, mapDetailsToFormFields } from '@vafast/api-client'

const { error: formError } = await api.users.post({ email: 'bad' })
if (formError && isValidationError(formError)) {
  formRef.setFields(mapDetailsToFormFields(formError.details))
}

// 动态参数
const { data: user } = await api.users({ id: '123' }).get()
```

### 中间件

```typescript
import { createClient, defineMiddleware, retryMiddleware } from '@vafast/api-client'

// 自定义中间件
const authMiddleware = defineMiddleware('auth', async (ctx, next) => {
  const token = localStorage.getItem('token')
  if (token) {
    ctx.headers.set('Authorization', `Bearer ${token}`)
  }
  
  const response = await next()
  
  // Token 过期处理
  if (response.status === 401) {
    // 刷新 token...
  }
  
  return response
})

// 组合中间件
const client = createClient('http://localhost:3000')
  .use(authMiddleware)
  .use(retryMiddleware({ count: 3 }))
  .timeout(30000)
```

### 多服务配置

```typescript
// Auth 服务
const authClient = createClient(import.meta.env.VITE_AUTH_API_URL)
  .use(authMiddleware)

// API 服务（需要额外 header）
const apiClient = createClient(import.meta.env.VITE_API_URL)
  .use(authMiddleware)
  .use(dynamicHeaderMiddleware)

// 分别创建 eden 实例
const authApi = eden<AuthApi>(authClient)
const api = eden<Api>(apiClient)
```

### SSE 流式

```typescript
api.chat.stream.subscribe(
  { prompt: 'Hello' },
  {
    onMessage: (data) => console.log(data.text),
    onError: (err) => console.error(err),
    onClose: () => console.log('完成'),
  }
)
```

## 禁止事项

1. ❌ 不用 `as` 类型断言
2. ❌ 不用 class
3. ❌ 不手动 JSON.parse/stringify
4. ❌ 不创建统一类型导出文件
5. ❌ 不用 try-catch 包裹所有代码
6. ❌ 不返回 200 + `{ success: false }` 格式错误

## 详细文档

更多 schema 用法见 `references/schema.md`。
