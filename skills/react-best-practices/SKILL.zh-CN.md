---
name: vercel-react-best-practices
description: 来自 Vercel 工程团队的 React 和 Next.js 性能优化指南。此技能应在编写、审查或重构 React/Next.js 代码时使用，以确保最佳性能模式。触发场景包括涉及 React 组件、Next.js 页面、数据获取、打包优化或性能改进的任务。
license: MIT
metadata:
  author: vercel
  version: "1.0.0"
---

# Vercel React 最佳实践

为 React 和 Next.js 应用程序提供的全面性能优化指南，由 Vercel 维护。包含 8 个类别的 45 条规则，按影响程度排序，指导自动化重构和代码生成。

## 适用场景

在以下情况下参考这些指南：
- 编写新的 React 组件或 Next.js 页面
- 实现数据获取（客户端或服务端）
- 审查代码的性能问题
- 重构现有的 React/Next.js 代码
- 优化打包大小或加载时间

## 规则类别（按优先级）

| 优先级 | 类别 | 影响 | 前缀 |
|--------|------|------|------|
| 1 | 消除瀑布流 | 关键 | `async-` |
| 2 | 打包大小优化 | 关键 | `bundle-` |
| 3 | 服务端性能 | 高 | `server-` |
| 4 | 客户端数据获取 | 中高 | `client-` |
| 5 | 重渲染优化 | 中 | `rerender-` |
| 6 | 渲染性能 | 中 | `rendering-` |
| 7 | JavaScript 性能 | 低-中 | `js-` |
| 8 | 高级模式 | 低 | `advanced-` |

## 快速参考

### 1. 消除瀑布流（关键）

- `async-defer-await` - 将 await 移到实际使用的分支中
- `async-parallel` - 对独立操作使用 Promise.all()
- `async-dependencies` - 对部分依赖使用 better-all
- `async-api-routes` - 在 API 路由中尽早启动 promise，延迟 await
- `async-suspense-boundaries` - 使用 Suspense 流式传输内容

### 2. 打包大小优化（关键）

- `bundle-barrel-imports` - 直接导入，避免桶文件
- `bundle-dynamic-imports` - 对重型组件使用 next/dynamic
- `bundle-defer-third-party` - 在 hydration 后加载分析/日志
- `bundle-conditional` - 仅在功能激活时加载模块
- `bundle-preload` - 在 hover/focus 时预加载以提升感知速度

### 3. 服务端性能（高）

- `server-cache-react` - 使用 React.cache() 进行请求内去重
- `server-cache-lru` - 使用 LRU 缓存进行跨请求缓存
- `server-serialization` - 最小化传递给客户端组件的数据
- `server-parallel-fetching` - 重构组件以并行化数据获取
- `server-after-nonblocking` - 使用 after() 进行非阻塞操作

### 4. 客户端数据获取（中高）

- `client-swr-dedup` - 使用 SWR 自动去重请求
- `client-event-listeners` - 去重全局事件监听器

### 5. 重渲染优化（中）

- `rerender-defer-reads` - 不要订阅仅在回调中使用的状态
- `rerender-memo` - 将昂贵的工作提取到 memo 化组件中
- `rerender-dependencies` - 在 effect 中使用原始类型依赖
- `rerender-derived-state` - 订阅派生的布尔值，而非原始值
- `rerender-functional-setstate` - 使用函数式 setState 实现稳定回调
- `rerender-lazy-state-init` - 对昂贵的值传递函数给 useState
- `rerender-transitions` - 对非紧急更新使用 startTransition

### 6. 渲染性能（中）

- `rendering-animate-svg-wrapper` - 动画 div 包装器，而非 SVG 元素
- `rendering-content-visibility` - 对长列表使用 content-visibility
- `rendering-hoist-jsx` - 将静态 JSX 提取到组件外部
- `rendering-svg-precision` - 降低 SVG 坐标精度
- `rendering-hydration-no-flicker` - 使用内联脚本处理仅客户端数据
- `rendering-activity` - 使用 Activity 组件进行显示/隐藏
- `rendering-conditional-render` - 使用三元运算符，而非 && 进行条件渲染

### 7. JavaScript 性能（低-中）

- `js-batch-dom-css` - 通过 class 或 cssText 批量修改 CSS
- `js-index-maps` - 为重复查找构建 Map
- `js-cache-property-access` - 在循环中缓存对象属性
- `js-cache-function-results` - 在模块级 Map 中缓存函数结果
- `js-cache-storage` - 缓存 localStorage/sessionStorage 读取
- `js-combine-iterations` - 将多个 filter/map 合并为一个循环
- `js-length-check-first` - 在昂贵比较前先检查数组长度
- `js-early-exit` - 尽早从函数返回
- `js-hoist-regexp` - 将 RegExp 创建提升到循环外部
- `js-min-max-loop` - 使用循环而非 sort 获取最小/最大值
- `js-set-map-lookups` - 使用 Set/Map 进行 O(1) 查找
- `js-tosorted-immutable` - 使用 toSorted() 保持不可变性

### 8. 高级模式（低）

- `advanced-event-handler-refs` - 在 ref 中存储事件处理器
- `advanced-use-latest` - useLatest 实现稳定回调引用

## 使用方法

阅读单个规则文件获取详细解释和代码示例：

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
rules/_sections.md
```

每个规则文件包含：
- 简要说明为什么重要
- 错误代码示例及解释
- 正确代码示例及解释
- 额外上下文和参考

## 完整编译文档

完整指南（所有规则展开）：`AGENTS.md`
