---
title: 使用循环查找最小值/最大值而不是排序
impact: LOW
impactDescription: O(n) 而不是 O(n log n)
tags: javascript, arrays, performance, sorting, algorithms
---

## 使用循环查找最小值/最大值而不是排序

查找最小或最大元素只需要遍历数组一次。排序是浪费且较慢的。

**不正确（O(n log n) - 排序以查找最新）：**

```typescript
interface Project {
  id: string
  name: string
  updatedAt: number
}

function getLatestProject(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => b.updatedAt - a.updatedAt)
  return sorted[0]
}
```

仅为了查找最大值而对整个数组进行排序。

**不正确（O(n log n) - 排序以查找最旧和最新）：**

```typescript
function getOldestAndNewest(projects: Project[]) {
  const sorted = [...projects].sort((a, b) => a.updatedAt - b.updatedAt)
  return { oldest: sorted[0], newest: sorted[sorted.length - 1] }
}
```

当只需要最小值/最大值时仍然不必要地排序。

**正确（O(n) - 单次循环）：**

```typescript
function getLatestProject(projects: Project[]) {
  if (projects.length === 0) return null

  let latest = projects[0]

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt > latest.updatedAt) {
      latest = projects[i]
    }
  }

  return latest
}

function getOldestAndNewest(projects: Project[]) {
  if (projects.length === 0) return { oldest: null, newest: null }

  let oldest = projects[0]
  let newest = projects[0]

  for (let i = 1; i < projects.length; i++) {
    if (projects[i].updatedAt < oldest.updatedAt) oldest = projects[i]
    if (projects[i].updatedAt > newest.updatedAt) newest = projects[i]
  }

  return { oldest, newest }
}
```

单次遍历数组，无需复制，无需排序。

**替代方案（Math.min/Math.max 用于小数组）：**

```typescript
const numbers = [5, 2, 8, 1, 9]
const min = Math.min(...numbers)
const max = Math.max(...numbers)
```

这适用于小数组，但由于展开运算符的限制，对于非常大的数组可能较慢。使用循环方法以确保可靠性。
