# Next.js / TypeScript 项目规范（CLAUDE.md 模板）

> 复制为项目根目录 `CLAUDE.md` 后按包管理器（`pnpm` / `npm` / `bun`）调整命令。更多实践：[Vibe Coding 与 AI 项目落地实战](https://www.zaogesha.com/topics/1/)

## 常用命令

- 安装依赖：`pnpm install --frozen-lockfile`
- 本地开发：`pnpm dev`
- 类型检查：`pnpm tsc --noEmit`
- Lint：`pnpm lint`
- 测试：`pnpm test`
- 生产构建：`pnpm build`

## 项目约定

- 优先使用 Server Components；只在需要事件/状态/浏览器 API 时加 `'use client'`。
- 严格区分服务端与客户端环境变量：带 `NEXT_PUBLIC_` 前缀的变量会直接打进前端包，**绝对禁止**放私钥、Service Role Key、SMTP 或支付密钥。
- 所有写操作（Route Handler / Server Action）必须在服务端完成身份校验、归属校验与入参 Schema 校验（如 Zod）。
- 新增依赖前先确认 npm 上真实存在、近期有维护且无异常脚本，禁止盲装模型编造的包名。

## 安全红线

- 数据库（如 Supabase / Postgres）启用 RLS，默认拒绝未授权读写，禁止用 Service Role Key 在客户端直连。
- 避免 `dangerouslySetInnerHTML`；确需渲染 HTML/Markdown 时先经白名单消毒。
- 公开写接口与登录/验证码接口必须加限流与防刷验证。

## 按需查阅

- 上线前安全自检：`checklists/vibe-security.md`
- MCP 配置护栏：`mcp/guardrails.md`

## 验收要求

- 修改后必须通过 `pnpm tsc --noEmit`、`pnpm lint`、`pnpm test` 和 `pnpm build`（若影响路由/打包）。
