---
title: 缩小 Effect 依赖范围
impact: LOW
impactDescription: 最小化 effect 重新运行
tags: rerender, useEffect, dependencies, optimization
---

## 缩小 Effect 依赖范围

指定原始依赖项而不是对象，以最小化 effect 重新运行。

**不正确（任何 user 字段变化时都重新运行）：**

```tsx
useEffect(() => {
  console.log(user.id)
}, [user])
```

**正确（仅当 id 变化时重新运行）：**

```tsx
useEffect(() => {
  console.log(user.id)
}, [user.id])
```

**对于派生状态，在 effect 外部计算：**

```tsx
// 不正确：在 width=767, 766, 765... 时运行
useEffect(() => {
  if (width < 768) {
    enableMobileMode()
  }
}, [width])

// 正确：仅在布尔转换时运行
const isMobile = width < 768
useEffect(() => {
  if (isMobile) {
    enableMobileMode()
  }
}, [isMobile])
```
