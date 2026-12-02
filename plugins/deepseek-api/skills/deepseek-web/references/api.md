# 接口参考

## 调用

脚本须在 macOS 上运行。请将示例路径换成本技能 `scripts/run.py` 的绝对路径。无需设置 `cwd`。命令行只接收操作名，从 `stdin` 传入 UTF-8 JSON 对象，并以 EOF 结束输入。

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" search <<'JSON'
{"query":"Python 3.9 官方发布说明","count":5}
JSON
```

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" fetch <<'JSON'
{"url":"https://example.com"}
JSON
```

无需配置或联网即可用 `--help` 查看操作和参数。脚本只接受下表列出的参数，并会补全默认值。字符串至少须包含一个非空白字符。请求总时限为 45 秒，从准备请求起算，包含网络等待时间。

脚本会自行从 `~/.config/agents/config.json` 读取 `deepseek-api.api_key`，请勿在参数中传入密钥。

## 参数

### `search`

| 参数 | 约束与默认值 |
|---|---|
| `query` | 必填字符串，最多 128 字符 |
| `count` | 整数 1–50，默认 10 |
| `need_content` | 布尔值，默认 `false`。设为 `true` 时会为每条结果附上正文 |
| `ori_question` | 可选字符串，填写用户的原始问题，最多 128 字符 |

用 `site:example.com` 限定站点。需要查多个站点时，用 `OR` 连接。用 `-词` 或 `-site:example.com` 排除内容，用 `"精确短语"` 做精确匹配。用 `lang:zh,en` 限定语言，用 `after:2025-01-01`、`before:2026-06-01` 限定发布日期。多个词或短语用空格分隔。

### `fetch`

| 参数 | 约束与默认值 |
|---|---|
| `url` | 必填字符串，最多 8192 字符。填写不含用户名或密码的 HTTP(S) 绝对地址 |

## 结果

退出码为 `0` 时，从 `stdout` 读取 JSON。退出码为 `1` 时，按下节处理错误。如果没有返回 JSON，就结合 `stderr` 日志报告执行失败。

两个操作都直接返回 JSON。如果预计正文较长，可以在运行前将 `stdout` 重定向到临时 JSON 文件，随后按需从文件读取同一次请求的结果。

### `search`

从 `results[]` 读取搜索结果。没有找到结果时，该数组为空。每项结果包含下列字段。

| 字段 | 用途 |
|---|---|
| `title` | 标题 |
| `url` | 来源链接 |
| `summary` | 完整摘要，优先使用 |
| `snippet` | 简短摘要 |
| `content` | 网页正文。未请求正文或正文不可用时为空 |
| `rerank_score` | 相关性 0–3，≥1.5 为优质 |
| `authority` | 权威度 0–4，≥3 为高权威，-1 为未知 |
| `date` | RFC 3339 UTC 时间，`null` 表示未知 |

### `fetch`

`fetch` 返回下列字段。

| 字段 | 用途 |
|---|---|
| `title` | 标题，可能为空 |
| `content` | Markdown 正文 |

## 错误处理

错误结果包含 `code` 和 `message`，也可能包含 `path` 或 `http_status`。按 `code` 选择处理办法。

| `code` | 处理 |
|---|---|
| `invalid_request` | 按 `message` 修正参数或 URL |
| `fetch_failed` | 直接改用其他来源 |
| `config_error` | 请用户自行检查配置文件和 `deepseek-api.api_key`。不得读取或输出密钥 |
| `auth_failed` / `billing_error` | 提示用户处理密钥或余额问题 |
| `rate_limited` / `network_error` / `service_error` | 可以等待后重试一次。如果再次失败，就停止调用 |
| `invalid_response` / `internal_error` | 停止调用并报告失败。不要凭记忆补写结果 |

## 来源

[Search / Fetch 指南](https://api-docs.deepseek.com/guides/search/#errors) · [搜索接口](https://api-docs.deepseek.com/api/search/) · [抓取接口](https://api-docs.deepseek.com/api/fetch/)
