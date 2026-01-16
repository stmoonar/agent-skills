---
title: 数组比较时首先检查长度
impact: MEDIUM-HIGH
impactDescription: 当长度不同时避免昂贵操作
tags: javascript, arrays, performance, optimization, comparison
---

## 数组比较时首先检查长度

当使用昂贵操作（排序、深度比较、序列化）比较数组时，首先检查长度。如果长度不同，数组不可能相等。

在实际应用中，当比较在热路径中运行时（事件处理器、渲染循环），此优化特别有价值。

**不正确（始终运行昂贵的比较）：**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 即使长度不同也会排序和连接
  return current.sort().join() !== original.sort().join()
}
```

即使 `current.length` 是 5 而 `original.length` 是 100，也会运行两次 O(n log n) 排序。此外还有连接数组和比较字符串的开销。

**正确（首先 O(1) 长度检查）：**

```typescript
function hasChanges(current: string[], original: string[]) {
  // 如果长度不同则提前返回
  if (current.length !== original.length) {
    return true
  }
  // 仅在长度匹配时排序/比较
  const currentSorted = current.toSorted()
  const originalSorted = original.toSorted()
  for (let i = 0; i < currentSorted.length; i++) {
    if (currentSorted[i] !== originalSorted[i]) {
      return true
    }
  }
  return false
}
```

这种新方法更高效，因为：
- 当长度不同时，避免了排序和连接数组的开销
- 避免为连接的字符串消耗内存（对于大数组尤其重要）
- 避免改变原始数组
- 发现差异时提前返回
