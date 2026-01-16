---
title: 使用 React.cache() 进行每请求去重
impact: MEDIUM
impactDescription: 在请求内去重
tags: server, cache, react-cache, deduplication
---

## 使用 React.cache() 进行每请求去重

使用 `React.cache()` 进行服务器端请求去重。身份验证和数据库查询受益最大。

**用法：**

```typescript
import { cache } from 'react'

export const getCurrentUser = cache(async () => {
  const session = await auth()
  if (!session?.user?.id) return null
  return await db.user.findUnique({
    where: { id: session.user.id }
  })
})
```

在单个请求内，多次调用 `getCurrentUser()` 只执行一次查询。
