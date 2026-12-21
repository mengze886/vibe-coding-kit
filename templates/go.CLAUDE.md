# Go 项目规范（CLAUDE.md 模板）

> 复制为项目根目录 `CLAUDE.md` 后按实际命令替换占位符。更多实践：[Vibe Coding 与 AI 项目落地实战](https://www.zaogesha.com/topics/1/)

## 常用命令

- 格式化检查：`gofmt -l .`（修复：`gofmt -w .`）
- 静态分析：`go vet ./...`
- 单元测试：`go test -count=1 ./...`
- 竞态检测（关键并发改动）：`go test -race ./...`
- Linux 发布构建：`CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o bin/app .`

## 项目约定

- 保持单一明确的数据模型与接口合同，不留旧字段别名、双读或双写。
- `context.Context` 必须作为首个参数透传；禁止在共享请求合并（`singleflight`）中直接绑定首个请求的可取消 Context。
- 对外部请求、数据库操作和并发渲染设置显式超时与并发上限。
- 错误信息不要泄露 SQL、内网地址、密钥或堆栈给客户端。

## 安全红线

- 参数化 SQL 查询，禁止字符串拼接用户输入。
- 文件上传先限体量（`http.MaxBytesReader`），图片解码前限制宽高防内存炸弹，并剥离 EXIF/元数据。
- 已合入的 `migrations/*.sql` 禁止修改或删除，结构变更只能新增递增迁移。
- 凭据与私钥只从环境变量读取，禁止写入仓库或日志。

## 按需查阅

- 安全自检清单：`checklists/vibe-security.md`
- MCP 权限与限流：`mcp/guardrails.md`

## 验收要求

- 修改后依次通过 `gofmt -l .`、`go vet ./...`、`go test -count=1 ./...`；涉及数据库/迁移时用真实临时 PostgreSQL 实测。
