# AGENTS.md

本文件为 AI 代码助手（Claude Code、Cursor、Copilot 等）在此仓库中进行代码工作时提供指导。

## 仓库概述

这是一个为 Claude.ai 和 Claude Code 提供的技能集合，用于处理 Vercel 部署相关工作。技能是打包好的指令和脚本，可以扩展 Claude 的能力。

## 创建新技能

### 目录结构

```
skills/
  {skill-name}/           # 使用 kebab-case 命名的目录
    SKILL.md              # 必需：技能定义文件
    scripts/              # 必需：可执行脚本
      {script-name}.sh    # Bash 脚本（推荐）
  {skill-name}.zip        # 必需：打包后的分发文件
```

### 命名规范

- **技能目录**：使用 `kebab-case`（例如：`vercel-deploy`、`log-monitor`）
- **SKILL.md**：始终大写，必须使用这个确切的文件名
- **脚本**：使用 `kebab-case.sh`（例如：`deploy.sh`、`fetch-logs.sh`）
- **Zip 文件**：必须与目录名完全匹配：`{skill-name}.zip`

### SKILL.md 格式

```markdown
---
name: {skill-name}
description: {描述何时使用此技能的一句话。包含触发短语，如"部署我的应用"、"检查日志"等。}
---

# {技能标题}

{简要描述技能的功能。}

## 工作原理

{解释技能工作流程的编号列表}

## 使用方法

```bash
bash /mnt/skills/user/{skill-name}/scripts/{script}.sh [参数]
```

**参数：**
- `arg1` - 描述（默认值为 X）

**示例：**
{展示 2-3 个常见使用模式}

## 输出

{展示用户将看到的输出示例}

## 向用户展示结果

{Claude 向用户展示结果时应使用的格式模板}

## 故障排除

{常见问题和解决方案，特别是网络/权限错误}
```

### 上下文效率最佳实践

技能采用按需加载方式——启动时只加载技能名称和描述。完整的 `SKILL.md` 仅在 AI 助手判定该技能相关时才会加载到上下文中。为了最小化上下文使用：

- **保持 SKILL.md 在 500 行以内**——将详细参考资料放在单独的文件中
- **编写具体的描述**——帮助 AI 助手准确判断何时激活该技能
- **使用渐进式披露**——引用仅在需要时才读取的支持文件
- **优先使用脚本而非内联代码**——脚本执行不消耗上下文（只有输出会消耗）
- **文件引用支持一级深度**——从 SKILL.md 直接链接到支持文件

### 脚本要求

- 使用 `#!/bin/bash` shebang
- 使用 `set -e` 实现快速失败行为
- 将状态消息写入 stderr：`echo "Message" >&2`
- 将机器可读输出（JSON）写入 stdout
- 包含临时文件的清理 trap
- 脚本路径引用为 `/mnt/skills/user/{skill-name}/scripts/{script}.sh`

### 创建 Zip 包

创建或更新技能后：

```bash
cd skills
zip -r {skill-name}.zip {skill-name}/
```

### 最终用户安装

为用户记录以下两种安装方法：

**Claude Code：**
```bash
cp -r skills/{skill-name} ~/.claude/skills/
```

**claude.ai：**
将技能添加到项目知识库，或将 SKILL.md 内容粘贴到对话中。

如果技能需要网络访问，请指导用户在 `claude.ai/admin-settings/capabilities` 添加所需域名。
