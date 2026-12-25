# vibe-coding-kit

**AI 编程与 Vibe Coding 实战模板仓** —— 精简 `CLAUDE.md`、分栈规范模板、上线前安全自检清单、MCP 权限护栏与 Headless 自动审 PR 工作流，由 [造个啥（zaogesha.com）](https://www.zaogesha.com/) 社区持续维护。

> **English summary**: A lightweight starter kit of concise `CLAUDE.md` templates (Go / Next.js / Python), a pre-launch Vibe Coding security checklist, MCP least-privilege & rate-limit guardrails, and a fork-safe headless Claude Code PR diff review workflow. Curated by [ZaoVibe](https://www.zaogesha.com/).

## 快速使用

1. 点击右上角绿色 **`Use this template`** 按钮一键复制到你自己的账号下，或直接按需复制单个文件到现有项目。
2. 将根目录 `CLAUDE.md`（或 `templates/` 下对应语言栈模板）按你的实际命令替换占位符；**保持根文件精简**，其余清单交给 AI 按需读取。
3. 如需启用 GitHub Actions 自动审 PR：在仓库 `Settings → Secrets and variables → Actions` 配置 `ANTHROPIC_API_KEY`（未配置时工作流会自动跳过，不会报错）。
4. 复制 `mcp/mcp.example.json` 为 `.mcp.json` 前，确认所有密钥仅通过环境变量传入，绝不提交真实凭据。

## 内容目录与配套解析

| 文件 / 目录 | 用途 | 配套原理与踩坑解析 |
| --- | --- | --- |
| [`CLAUDE.md`](./CLAUDE.md) | 60 行以内精简主模板，演示渐进式披露与子代理分工 | [CLAUDE.md 别写太长：用渐进式披露和子代理保住上下文](https://www.zaogesha.com/p/1000007/) |
| [`templates/go.CLAUDE.md`](./templates/go.CLAUDE.md) | Go 后端项目规范模板（并发/超时/迁移/安全红线） | [Vibe Coding 与 AI 项目落地实战（合集）](https://www.zaogesha.com/topics/1/) |
| [`templates/nextjs.CLAUDE.md`](./templates/nextjs.CLAUDE.md) | Next.js / TypeScript 项目规范模板（Server/Client 隔离、RLS） | [Vibe Coding 与 AI 项目落地实战（合集）](https://www.zaogesha.com/topics/1/) |
| [`templates/python.CLAUDE.md`](./templates/python.CLAUDE.md) | Python 项目规范模板（`uv`/`ruff`/`mypy`/`pytest`、防 SSRF） | [Vibe Coding 与 AI 项目落地实战（合集）](https://www.zaogesha.com/topics/1/) |
| [`checklists/vibe-security.md`](./checklists/vibe-security.md) | 上线前 5 大类安全自检清单 + 一键复制 AI 审计 Prompt | [Vibe Coding 上线前最容易漏的 5 个安全坑：前端密钥、RLS 与幻觉依赖包](https://www.zaogesha.com/p/1000008/) |
| [`mcp/guardrails.md`](./mcp/guardrails.md) & [`mcp/mcp.example.json`](./mcp/mcp.example.json) | MCP Server 最小权限、防刷接口限流与环境变量示例 | [接上 MCP Server 后账单暴涨？防「Agent 话痨刷接口」的限流与审批清单](https://www.zaogesha.com/p/1000009/) |
| [`.github/workflows/claude-pr-review.yml`](./.github/workflows/claude-pr-review.yml) | Headless 模式按 `git diff` 自动审 PR（含体积截断与 Fork 安全保护） | [用 Claude Code Headless 模式接入 GitHub Actions：按 git diff 自动审 PR 与补单测](https://www.zaogesha.com/p/1000010/) |

## 贡献与更新

- 发现更好的规则模板或安全检查项，欢迎提 Issue 或 PR。
- 更多可体验的 AI 作品、真实构建过程与实用工作流，见 [造个啥社区](https://www.zaogesha.com/)。

## License

[MIT](./LICENSE)
