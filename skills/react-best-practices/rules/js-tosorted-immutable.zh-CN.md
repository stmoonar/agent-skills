---
title: 使用 toSorted() 而不是 sort() 以保持不可变性
impact: MEDIUM-HIGH
impactDescription: 防止 React 状态中的变异错误
tags: javascript, arrays, immutability, react, state, mutation
---

## 使用 toSorted() 而不是 sort() 以保持不可变性

`.sort()` 会原地改变数组，这可能导致 React 状态和属性的错误。使用 `.toSorted()` 创建一个新的已排序数组而不发生变异。

**不正确（改变原始数组）：**

```typescript
function UserList({ users }: { users: User[] }) {
  // 改变了 users 属性数组！
  const sorted = useMemo(
    () => users.sort((a, b) => a.name.localeCompare(b.name)),
    [users]
  )
  return <div>{sorted.map(renderUser)}</div>
}
```

**正确（创建新数组）：**

```typescript
function UserList({ users }: { users: User[] }) {
  // 创建新的已排序数组，原始数组保持不变
  const sorted = useMemo(
    () => users.toSorted((a, b) => a.name.localeCompare(b.name)),
    [users]
  )
  return <div>{sorted.map(renderUser)}</div>
}
```

**为什么这在 React 中很重要：**

1. Props/状态变异破坏了 React 的不可变模型 —— React 期望将 props 和状态视为只读
2. 导致闭包过期错误 —— 在闭包（回调、effect）内改变数组可能导致意外行为

**浏览器支持（旧浏览器的后备方案）：**

`.toSorted()` 在所有现代浏览器中可用（Chrome 110+、Safari 16+、Firefox 115+、Node.js 20+）。对于旧环境，使用展开运算符：

```typescript
// 旧浏览器的后备方案
const sorted = [...items].sort((a, b) => a.value - b.value)
```

**其他不可变数组方法：**

- `.toSorted()` - 不可变排序
- `.toReversed()` - 不可变反转
- `.toSpliced()` - 不可变拼接
- `.with()` - 不可变元素替换
