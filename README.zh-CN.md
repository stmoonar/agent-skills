# Agent Skills（AI 助手技能）

为 AI 代码助手提供的技能集合。技能是打包好的指令和脚本，可以扩展 AI 助手的能力。

技能遵循 [Agent Skills](https://agentskills.io/) 格式。

## 可用技能

### react-best-practices（React 最佳实践）

来自 Vercel 工程团队的 React 和 Next.js 性能优化指南。包含 8 个类别的 40+ 条规则，按影响程度排序。

**适用场景：**
- 编写新的 React 组件或 Next.js 页面
- 实现数据获取（客户端或服务端）
- 审查代码的性能问题
- 优化打包大小或加载时间

**涵盖类别：**
- 消除瀑布流（关键）
- 打包大小优化（关键）
- 服务端性能（高）
- 客户端数据获取（中高）
- 重渲染优化（中）
- 渲染性能（中）
- JavaScript 微优化（低-中）

### web-design-guidelines（Web 设计指南）

审查 UI 代码是否符合 Web 界面最佳实践。针对 100+ 条规则审核您的代码，涵盖可访问性、性能和用户体验。

**适用场景：**
- "审查我的 UI"
- "检查可访问性"
- "审核设计"
- "审查 UX"
- "根据最佳实践检查我的网站"

**涵盖类别：**
- 可访问性（aria-labels、语义化 HTML、键盘处理）
- 焦点状态（可见焦点、focus-visible 模式）
- 表单（自动完成、验证、错误处理）
- 动画（prefers-reduced-motion、合成器友好的变换）
- 排版（弯引号、省略号、tabular-nums）
- 图片（尺寸、懒加载、alt 文本）
- 性能（虚拟化、布局抖动、preconnect）
- 导航和状态（URL 反映状态、深度链接）
- 深色模式和主题（color-scheme、theme-color meta）
- 触摸和交互（touch-action、tap-highlight）
- 本地化和国际化（Intl.DateTimeFormat、Intl.NumberFormat）

### vercel-deploy-claimable（Vercel 可认领部署）

即时将应用程序和网站部署到 Vercel。专为 claude.ai 和 Claude Desktop 设计，支持直接从对话中进行部署。部署是"可认领的"——用户可以将所有权转移到自己的 Vercel 账户。

**适用场景：**
- "部署我的应用"
- "部署到生产环境"
- "上线这个"
- "部署并给我链接"

**特性：**
- 从 `package.json` 自动检测 40+ 种框架
- 返回预览 URL（上线网站）和认领 URL（转移所有权）
- 自动处理静态 HTML 项目
- 上传时排除 `node_modules` 和 `.git`

**工作原理：**
1. 将项目打包成 tarball
2. 检测框架（Next.js、Vite、Astro 等）
3. 上传到部署服务
4. 返回预览 URL 和认领 URL

**输出：**
```
部署成功！

预览 URL: https://skill-deploy-abc123.vercel.app
认领 URL:   https://vercel.com/claim-deployment?code=...
```

## 安装

```bash
npx add-skill vercel-labs/agent-skills
```

## 使用方法

安装后技能自动可用。当检测到相关任务时，AI 助手会自动使用它们。

**示例：**
```
部署我的应用
```
```
审查这个 React 组件的性能问题
```
```
帮我优化这个 Next.js 页面
```

## 技能结构

每个技能包含：
- `SKILL.md` - AI 助手的指令
- `scripts/` - 自动化辅助脚本（可选）
- `references/` - 支持文档（可选）

## 许可证

MIT
