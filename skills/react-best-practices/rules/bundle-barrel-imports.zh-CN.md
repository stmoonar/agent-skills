---
title: Avoid Barrel File Imports
impact: CRITICAL
impactDescription: 200-800ms import cost, slow builds
tags: bundle, imports, tree-shaking, barrel-files, performance
---

## 避免桶文件导入

直接从源文件导入，而不是从桶文件导入，以避免加载数千个未使用的模块。**桶文件**是重新导出多个模块的入口点（例如，执行 `export * from './module'` 的 `index.js`）。

流行的图标和组件库的入口文件中可能有**多达 10,000 个重新导出**。对于许多 React 包，**仅导入它们就需要 200-800ms**，影响开发速度和生产环境冷启动。

**为什么 tree-shaking 无效：** 当库被标记为外部（未打包）时，打包器无法优化它。如果你打包它以启用 tree-shaking，构建会变得更慢，因为需要分析整个模块图。

**错误写法（导入整个库）：**

```tsx
import { Check, X, Menu } from 'lucide-react'
// 加载 1,583 个模块，开发环境额外耗时约 2.8s
// 运行时成本：每次冷启动 200-800ms

import { Button, TextField } from '@mui/material'
// 加载 2,225 个模块，开发环境额外耗时约 4.2s
```

**正确写法（只导入需要的）：**

```tsx
import Check from 'lucide-react/dist/esm/icons/check'
import X from 'lucide-react/dist/esm/icons/x'
import Menu from 'lucide-react/dist/esm/icons/menu'
// 只加载 3 个模块（约 2KB vs 约 1MB）

import Button from '@mui/material/Button'
import TextField from '@mui/material/TextField'
// 只加载你使用的
```

**替代方案（Next.js 13.5+）：**

```js
// next.config.js - 使用 optimizePackageImports
module.exports = {
  experimental: {
    optimizePackageImports: ['lucide-react', '@mui/material']
  }
}

// 然后你可以保持符合人体工程学的桶导入：
import { Check, X, Menu } from 'lucide-react'
// 在构建时自动转换为直接导入
```

直接导入可提供开发启动速度提升 15-70%，构建速度提升 28%，冷启动速度提升 40%，以及显著更快的 HMR。

常见受影响的库：`lucide-react`、`@mui/material`、`@mui/icons-material`、`@tabler/icons-react`、`react-icons`、`@headlessui/react`、`@radix-ui/react-*`、`lodash`、`ramda`、`date-fns`、`rxjs`、`react-use`。

参考：[How we optimized package imports in Next.js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js)
