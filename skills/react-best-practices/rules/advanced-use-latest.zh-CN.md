---
title: 使用 useLatest 获取稳定的回调引用
impact: LOW
impactDescription: 防止 effect 重新运行
tags: advanced, hooks, useLatest, refs, optimization
---

## 使用 useLatest 获取稳定的回调引用

在回调中访问最新值而无需将其添加到依赖数组中。防止 effect 重新运行，同时避免闭包过期。

**实现：**

```typescript
function useLatest<T>(value: T) {
  const ref = useRef(value)
  useEffect(() => {
    ref.current = value
  }, [value])
  return ref
}
```

**不正确（每次回调变化时 effect 都会重新运行）：**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('')

  useEffect(() => {
    const timeout = setTimeout(() => onSearch(query), 300)
    return () => clearTimeout(timeout)
  }, [query, onSearch])
}
```

**正确（稳定的 effect，新鲜的回调）：**

```tsx
function SearchInput({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('')
  const onSearchRef = useLatest(onSearch)

  useEffect(() => {
    const timeout = setTimeout(() => onSearchRef.current(query), 300)
    return () => clearTimeout(timeout)
  }, [query])
}
```
