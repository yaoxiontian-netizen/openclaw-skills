# SKILL.md - Claude Code 集成

_调用 Claude Code 进行编程辅助、代码审查、任务自动化等_

## 触发条件

当用户提到以下内容时使用此 skill：
- "调用 claude code"
- "用 claude code"
- "帮我写代码"
- "代码审查"
- "用 ai 帮我编程"

## 功能概览

| 功能 | 说明 |
|------|------|
| 代码编写 | 让 Claude Code 编写/修改代码 |
| 代码审查 | 审查代码问题、安全漏洞 |
| Bug 修复 | 分析错误，定位并修复 bug |
| 写测试 | 为代码单元编写测试 |
| 任务自动化 | 批量处理文件、生成文档 |

## 使用方法

### 方式一：通过 OpenClaw 直接调用（推荐）

由于当前环境已集成 Claude Code 能力，可以直接让 OpenClaw 执行：
- 读取代码文件
- 编写/修改代码
- 执行命令
- 代码审查

**直接告诉我你想要做什么**，我会帮你完成。

### 方式二：调用本地 Claude Code CLI

如果需要在你本地电脑运行 Claude Code：

```bash
# 安装 Claude Code (macOS/Linux/WSL)
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# 然后在项目中运行
cd your-project
claude
```

### 常用命令

```bash
# 让 Claude 写测试并运行
claude "write tests for the auth module, and run them"

# 自动修复 lint 错误
claude "fix all lint errors in the project"

# 创建提交
claude "commit my changes with a descriptive message"

# 解决合并冲突
claude "resolve merge conflicts"
```

## MCP 集成

Claude Code 支持 MCP (Model Context Protocol) 连接外部工具：
- 读取 Google Drive 文档
- 更新 Jira 工单
- 从 Slack 获取数据
- 使用自定义工具

如需配置 MCP，编辑 `~/.claude/settings.json`。

## CLAUDE.md 项目指令

在项目根目录创建 `CLAUDE.md`，可让 AI 记住：
- 代码规范
- 架构决策
- 首选库
- 审查清单

示例：
```markdown
# 项目规范

- 使用 TypeScript strict 模式
- 提交前必须运行 `npm run lint`
- API 响应格式见 docs/api.md
```

## 注意事项

- Claude Code 需要付费订阅（claude.com/pricing）
- 终端 CLI 和 VS Code 也支持第三方 providers
- 所有表面的 CLAUDE.md、设置、MCP 服务器互通

---

_更多文档：https://code.claude.com/docs_
