# TypeBox Schema 详细参考

## 基础类型

```typescript
import { Type, Static } from 'vafast'

// 字符串
Type.String()
Type.String({ minLength: 1, maxLength: 100 })
Type.String({ pattern: '^[a-z]+$' })

// 数字
Type.Number()
Type.Number({ minimum: 0, maximum: 100 })
Type.Integer()
Type.Integer({ minimum: 1 })

// 布尔
Type.Boolean()

// 空
Type.Null()

// 可选
Type.Optional(Type.String())
```

## 字符串格式

```typescript
// 邮箱
Type.String({ format: 'email' })

// UUID
Type.String({ format: 'uuid' })

// 日期时间
Type.String({ format: 'date-time' })
Type.String({ format: 'date' })
Type.String({ format: 'time' })

// URI
Type.String({ format: 'uri' })

// IPv4/IPv6
Type.String({ format: 'ipv4' })
Type.String({ format: 'ipv6' })
```

## 复合类型

```typescript
// 对象
const UserSchema = Type.Object({
  id: Type.String(),
  name: Type.String(),
  email: Type.String({ format: 'email' }),
  age: Type.Optional(Type.Number()),
})

// 嵌套对象
const OrderSchema = Type.Object({
  id: Type.String(),
  user: UserSchema,
  items: Type.Array(Type.Object({
    productId: Type.String(),
    quantity: Type.Number(),
  })),
})

// 数组
Type.Array(Type.String())
Type.Array(UserSchema)
Type.Array(Type.Number(), { minItems: 1, maxItems: 10 })

// 元组
Type.Tuple([Type.String(), Type.Number()])
```

## 联合与交叉

```typescript
// 联合类型
Type.Union([Type.String(), Type.Number()])

// 字面量联合
Type.Union([
  Type.Literal('admin'),
  Type.Literal('user'),
  Type.Literal('guest'),
])

// 交叉类型
Type.Intersect([
  Type.Object({ id: Type.String() }),
  Type.Object({ name: Type.String() }),
])
```

## 字面量与枚举

```typescript
// 字面量
Type.Literal('active')
Type.Literal(42)
Type.Literal(true)

// 枚举
Type.Enum({
  Active: 'active',
  Inactive: 'inactive',
  Pending: 'pending',
})
```

## 记录类型

```typescript
// 字符串键，任意值
Type.Record(Type.String(), Type.Unknown())

// 字符串键，特定值类型
Type.Record(Type.String(), Type.Number())
```

## 类型提取

```typescript
const UserSchema = Type.Object({
  id: Type.String(),
  name: Type.String(),
})

// 提取静态类型
type User = Static<typeof UserSchema>
// 等价于：{ id: string; name: string }
```

## 部分与必需

```typescript
const UserSchema = Type.Object({
  id: Type.String(),
  name: Type.String(),
  email: Type.String(),
})

// 部分（所有字段可选）
Type.Partial(UserSchema)
// { id?: string; name?: string; email?: string }

// 必需（所有字段必填）
Type.Required(UserSchema)

// 选取
Type.Pick(UserSchema, ['id', 'name'])
// { id: string; name: string }

// 排除
Type.Omit(UserSchema, ['email'])
// { id: string; name: string }
```

## 常用 Schema 示例

### 分页查询

```typescript
const PaginationSchema = Type.Object({
  page: Type.Optional(Type.Number({ minimum: 1, default: 1 })),
  limit: Type.Optional(Type.Number({ minimum: 1, maximum: 100, default: 20 })),
  sort: Type.Optional(Type.String()),
  order: Type.Optional(Type.Union([
    Type.Literal('asc'),
    Type.Literal('desc'),
  ])),
})
```

### 用户创建

```typescript
const CreateUserSchema = Type.Object({
  name: Type.String({ minLength: 1, maxLength: 50 }),
  email: Type.String({ format: 'email' }),
  password: Type.String({ minLength: 8 }),
  role: Type.Optional(Type.Union([
    Type.Literal('admin'),
    Type.Literal('user'),
  ])),
})
```

### 错误响应

```typescript
// 业务错误（handler 中 throw err.xxx()）
// HTTP 状态码表示错误类型，body 为 { code, message }
const ErrorResponseSchema = Type.Object({
  code: Type.Number(),
  message: Type.String(),
})
// 示例 HTTP 404: { "code": 10001, "message": "用户不存在" }

// Schema 校验失败（defineRoute.schema 自动校验）
// HTTP 422，body 含 details[]
const ValidationErrorResponseSchema = Type.Object({
  code: Type.Literal(422),
  message: Type.String(),
  details: Type.Array(Type.Object({
    location: Type.Union([
      Type.Literal('body'),
      Type.Literal('query'),
      Type.Literal('params'),
      Type.Literal('headers'),
      Type.Literal('cookies'),
    ]),
    path: Type.String(),    // JSON Pointer，如 /email、/receiver/name
    field: Type.String(),   // 表单路径，如 email、receiver.name
    message: Type.String(), // TypeBox 原始英文
    value: Type.Optional(Type.Unknown()),
  })),
})
```

### 分页响应

```typescript
// 分页响应（成功时 HTTP 200）
const PaginatedResponseSchema = <T extends TSchema>(itemSchema: T) => Type.Object({
  items: Type.Array(itemSchema),
  total: Type.Number(),
  page: Type.Number(),
  limit: Type.Number(),
})
```
