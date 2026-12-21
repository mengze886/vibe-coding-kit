# Vibe Coding 上线前安全自检清单

> 配套深挖文章：[Vibe Coding 上线前最容易漏的 5 个安全坑：前端密钥、RLS 与幻觉依赖包](https://www.zaogesha.com/p/1000008/)
> 建议在每次准备上线生产前逐项勾选；也可直接复制文末 Prompt 让 AI 编程助手先扫一遍代码库。

## 1. 前端密钥与环境隔离

- [ ] 前端构建产物（`dist/`、`.next/`、浏览器 DevTools Source）里搜不到任何 API 私钥、数据库密码、`SERVICE_ROLE_KEY` 或 SMTP 凭据。
- [ ] 没有把服务端密钥错写成 `NEXT_PUBLIC_*` / `VITE_*` / `PUBLIC_*`。
- [ ] `.env`、`runtime.env`、`*.pem`、`*.key` 已加入 `.gitignore`，且从未提交到 Git 历史中。
- [ ] 所有第三方 Webhook / OAuth 回调都做了签名验证与 `state` 防 CSRF。

## 2. 数据库权限（RLS）与服务端越权

- [ ] 使用 Supabase / Firebase / PostgREST 时，每张暴露给客户端的表都已开启 **RLS（Row Level Security）**，并验证过未登录态与跨用户越权请求均被拒绝。
- [ ] 所有敏感写接口（编辑、删除、改权限、导数据）都在服务端重新校验「当前用户身份 + 资源归属」，不信任请求体里的 `user_id` / `role`。
- [ ] 所有 SQL 均为参数化查询，不存在字符串拼接用户输入。
- [ ] 测试账号、默认管理员密码与调试后门路由已移除或禁用。

## 3. 幻觉依赖包与供应链安全

- [ ] 锁文件（`package-lock.json` / `pnpm-lock.yaml` / `go.sum` / `uv.lock`）中新增的每个包都真实存在、来自官方源、维护正常。
- [ ] 跑过至少一次基础依赖漏洞扫描（`npm audit --omit=dev` / `govulncheck ./...` / `pip-audit`）。
- [ ] 镜像/二进制不以 `root` 运行应用进程；CI workflow 不向 Fork PR 暴露 Secrets。

## 4. 接口限流、文件上传与 SSRF

- [ ] 登录、注册、发码、搜索、AI 调用与文件上传接口均有明确限流（按 IP 与按失败账号维度区分，避免锁死正常用户）。
- [ ] 上传接口限制文件体量、真实 MIME/解码校验与尺寸上限；图片剥离 EXIF/GPS 元数据（JPEG 保留并应用 Orientation 旋转）；压缩包限制条目数防 Zip Bomb。
- [ ] 静态用户上传内容返回 `Content-Security-Policy: default-src 'none'; sandbox` 与 `X-Content-Type-Options: nosniff`。
- [ ] 后端拉取外部 URL（抓网页、导入头像、Webhook）时禁止访问内网/环回/云元数据地址（`127.0.0.0/8`、`10.0.0.0/8`、`169.254.169.254` 等）。

## 5. Session、CSP 与响应头

- [ ] 登录 Cookie 设置 `HttpOnly`、`Secure`、`SameSite=Lax`（或 `Strict`）；登出与改密时失效旧会话。
- [ ] 配置了基础安全响应头：`Content-Security-Policy`、`X-Frame-Options: DENY`（或 `frame-ancestors 'none'`）、`Referrer-Policy`、`Permissions-Policy`、`Cross-Origin-Opener-Policy`。
- [ ] 错误响应对用户脱敏，不返回完整堆栈、SQL 原文或内部主机路径。

---

## 附：一键复制给 AI 助手的审计 Prompt

```text
请以只读方式审计当前代码库，对照以下 5 类上线安全风险逐项给出结论（通过 / 风险 / 待确认），不要直接改代码：
1. 前端代码、构建配置或 git 跟踪文件中是否泄漏服务端密钥/Token/环境变量。
2. 所有写接口和数据库策略（含 RLS）是否存在越权、信任前端 user_id/role 或 SQL 拼接。
3. 依赖清单中是否有可疑、过时或疑似幻觉的第三方包。
4. 登录/注册/上传/AI 调用/外部抓链接口是否缺失限流、体量限制、元数据剥离或 SSRF 防护。
5. Cookie 属性、安全响应头（CSP / X-Frame-Options / Referrer-Policy / COOP）与错误脱敏是否到位。

对每个风险项，请给出：严重等级（高/中/低）、精确文件路径与行号、以及最小修复建议。
```
