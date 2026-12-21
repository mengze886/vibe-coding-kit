# Python 项目规范（CLAUDE.md 模板）

> 复制为项目根目录 `CLAUDE.md` 后按实际工具（`uv` / `poetry` / `pip`）调整命令。更多实践：[Vibe Coding 与 AI 项目落地实战](https://www.zaogesha.com/topics/1/)

## 常用命令

- 环境同步：`uv sync`
- 代码检查与格式：`uv run ruff check . && uv run ruff format --check .`
- 类型检查：`uv run mypy src`
- 测试：`uv run pytest -q`

## 项目约定

- 使用虚拟环境与锁文件（`uv.lock` / `poetry.lock`），禁止往全局 Python 装包。
- 新增第三方库前核对 PyPI 真实包名与维护状态，防范幻觉依赖包与名称抢注。
- 所有公开函数与接口层尽量补全类型标注；避免隐式吞掉异常（裸 `except:`）。
- 涉及外部 HTTP 请求必须设置显式 `timeout`，并防止用户可控 URL 触发 SSRF。

## 安全红线

- 禁止使用 `eval`、`exec`、不安全 `pickle.loads`、以及 `shell=True` 拼接用户输入。
- SQL 必须参数化或走 ORM 安全查询，禁止 f-string 拼接查询语句。
- API 密钥、数据库 DSN 与签名私钥只从环境变量读取，禁止入库。

## 按需查阅

- 上线前安全自检：`checklists/vibe-security.md`
- MCP 权限与限流：`mcp/guardrails.md`

## 验收要求

- 修改后必须通过 `ruff check`、`mypy`（如项目启用）与 `pytest -q`。
