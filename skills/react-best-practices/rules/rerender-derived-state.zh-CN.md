---
title: 订阅派生状态
impact: MEDIUM
impactDescription: 减少重新渲染频率
tags: rerender, derived-state, media-query, optimization
---

## 订阅派生状态

订阅派生的布尔状态而不是连续值，以减少重新渲染频率。

**不正确（每个像素变化都重新渲染）：**

```tsx
function Sidebar() {
  const width = useWindowWidth()  // 连续更新
  const isMobile = width < 768
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```

**正确（仅在布尔值变化时重新渲染）：**

```tsx
function Sidebar() {
  const isMobile = useMediaQuery('(max-width: 767px)')
  return <nav className={isMobile ? 'mobile' : 'desktop'}>
}
```
