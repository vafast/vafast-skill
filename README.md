# Vafast Skill

为 Claude CLI 提供的 Vafast 框架开发规则，让 AI 更懂 Vafast 的写法。

## 什么是 Skill？

Skill 是 Claude CLI 的扩展机制，安装后 AI 会自动理解特定框架或领域的最佳实践。

## 安装

### 方式 1：从文件安装

```bash
# 下载 vafast.skill 文件后
codex skill install vafast.skill
```

### 方式 2：从 GitHub 安装

```bash
# 克隆仓库
git clone https://github.com/vafast/vafast-skill.git

# 安装
codex skill install vafast-skill/vafast.skill
```

## 使用

安装后，在 Claude CLI 对话中使用 `@vafast` 即可：

```
@vafast 帮我创建一个用户管理 API

@vafast 如何定义 SSE 流式响应？

@vafast 写一个带鉴权的中间件
```

## Skill 内容

安装后，Claude CLI 会理解：

- ✅ **路由定义** - `defineRoute` + `defineRoutes` 模式
- ✅ **Schema 验证** - TypeBox 类型定义
- ✅ **中间件** - `defineMiddleware` 类型安全模式
- ✅ **SSE** - `createSSEHandler` 流式响应
- ✅ **错误处理** - `err()` 工具函数 + HTTP 状态码 + `{ code, message }` 格式
- ✅ **API 客户端** - `@vafast/api-client` 中间件架构

## 文件说明

```
vafast-skill/
├── SKILL.md              # 主规则文件（Claude CLI 读取）
├── references/
│   └── schema.md         # TypeBox 详细参考
├── vafast.skill          # 打包文件（可分发）
└── README.md             # 本文件
```

## 示例

### 创建路由

```typescript
import { defineRoute, defineRoutes, Type } from 'vafast'

const routes = defineRoutes([
  defineRoute({
    method: 'GET',
    path: '/users',
    name: 'get_users',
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
  })
])
```

### 错误处理（最佳实践）

```typescript
import { err } from 'vafast'

defineRoute({
  method: 'GET',
  path: '/users/:id',
  handler: ({ params }) => {
    const user = db.findUser(params.id)
    if (!user) {
      throw err.notFound('用户不存在')  // HTTP 404, { code: 404, message: "用户不存在" }
    }
    if (!user.active) {
      throw err.forbidden('账号已禁用', 10001)  // HTTP 403, { code: 10001, message: "账号已禁用" }
    }
    return user
  }
})
```

### 中间件

```typescript
import { defineMiddleware } from 'vafast'

const authMiddleware = defineMiddleware<{ user: User }>(async (req, next) => {
  const user = await verifyToken(req)
  return next({ user })
})
```

### SSE 流式

```typescript
import { createSSEHandler } from 'vafast'

defineRoute({
  method: 'GET',
  path: '/stream',
  handler: createSSEHandler(async function* (ctx) {
    yield { event: 'start', data: {} }
    yield { data: { text: 'chunk' } }
    yield { event: 'end', data: {} }
  })
})
```

### API 客户端

```typescript
import { createClient, eden, InferEden } from '@vafast/api-client'

// 创建客户端
const client = createClient('http://localhost:3000')
  .headers({ 'Authorization': 'Bearer token' })
  .timeout(30000)

// 类型推断
type Api = InferEden<typeof routes>
const api = eden<Api>(client)

// Go 风格错误处理
const { data, error } = await api.users.get({ page: 1 })
if (error) {
  console.error(`错误 ${error.code}: ${error.message}`)
  return
}
console.log(data.users)
```

## 相关链接

- [Vafast 框架](https://github.com/vafast/vafast)
- [Vafast 文档](https://vafast.dev)
- [@vafast/api-client](https://github.com/vafast/vafast-api-client)
- [create-vafast-app](https://github.com/vafast/create-vafast-app)

## License

MIT
