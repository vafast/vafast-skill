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
4. **模块化** - 职责单一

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

## SSE 流式响应

```typescript
import { createSSEHandler } from 'vafast'

defineRoute({
  method: 'GET',
  path: '/chat/stream',
  handler: createSSEHandler(async function* ({ query }) {
    yield { event: 'start', data: { message: '开始' } }
    
    for await (const chunk of aiStream(query.prompt)) {
      yield { data: { text: chunk } }
    }
    
    yield { event: 'end', data: { message: '完成' } }
  })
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

```typescript
import { eden, InferEden } from '@vafast/api-client'

// 类型推断（monorepo）
type Api = InferEden<typeof routeDefinitions>
const api = eden<Api>('http://localhost:3000')

// 调用（Go 风格错误处理）
const { data, error } = await api.users.get({ page: 1 })
if (error) {
  console.error(error.message)
  return
}
console.log(data.users)

// 动态参数
const { data: user } = await api.users({ id: '123' }).get()

// SSE 流式
api.chat.stream.subscribe({
  onMessage: (data) => console.log(data.text),
  onError: (err) => console.error(err),
})
```

## 禁止事项

1. ❌ 不用 `as` 类型断言
2. ❌ 不用 class
3. ❌ 不手动 JSON.parse/stringify
4. ❌ 不创建统一类型导出文件
5. ❌ 不用 try-catch 包裹所有代码

## 详细文档

更多 schema 用法见 `references/schema.md`。
