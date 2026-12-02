# 接口参考

## 调用

脚本须在 macOS 上运行。请将示例路径换成本技能 `scripts/run.py` 的绝对路径。无需设置 `cwd`。命令行只接收操作名，从 `stdin` 传入 UTF-8 JSON 对象，并以 EOF 结束输入。

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" ocr <<'JSON'
{"file":"/Users/example/Documents/report.pdf","path":"/Users/example/Downloads/report-ocr.json"}
JSON
```

无需配置或联网即可用 `--help` 查看操作和参数。脚本只接受下表列出的参数，并会补全默认值。字符串至少须包含一个非空白字符。请求总时限为 210 秒，从准备请求起算，包含网络等待时间，保存结果的时间另计。

脚本会自行从 `~/.config/agents/config.json` 读取 `deepseek-api.api_key`，请勿在参数中传入密钥。

## 参数

| 参数 | 约束与默认值 |
|---|---|
| `file` | 必填字符串，填写本地文件的绝对路径，支持展开 `~`。文件须非空且不超过 100 MiB |
| `path` | 必填字符串，填写以 `.json` 结尾的输出绝对路径，支持展开 `~` |
| `purpose` | `text_recognition` 或 `rich_layout_recognition`，默认 `text_recognition` |

服务根据文件内容判断格式，支持 PDF、Word（DOC、DOCX）、PowerPoint（PPT、PPTX）及 PNG、JPEG、WebP、GIF、BMP、TIFF 等图片。文件最多 1000 页。如果文件加密、损坏或格式不受支持，请先处理文件。

`text_recognition` 会从不含图片的 Word 或 PowerPoint 文件中直接提取文字，对其他文件则逐页识别。要让服务对所有文件都逐页识别，请用 `rich_layout_recognition`。

## 结果

退出码为 `0` 时，从 `stdout` 读取 JSON。退出码为 `1` 时，按下节处理错误。如果没有返回 JSON，就结合 `stderr` 日志报告执行失败。

脚本先保存完整结果，再通过 `stdout` 返回文件路径等信息。按返回路径从本地读取或交付文件，无需再次请求。

### 标准输出

| 字段 | 用途 |
|---|---|
| `path` | 实际保存的 JSON 绝对路径 |
| `bytes` | 文件字节数 |
| `page_count` | 已保存的页数 |
| `incomplete_page_count` | `finish_reason=length` 的页数。大于 0 时须说明有页面不完整 |

### 结果文件

脚本将完整结果保存为 UTF-8 JSON，并保留下列上游字段。

| 字段 | 用途 |
|---|---|
| `page_count` | 页数，与 `pages` 长度一致 |
| `pages[].index` | 从 0 开始的页码，按页顺序返回 |
| `pages[].text` | 页面原始文字，可能含版面标记 |
| `pages[].finish_reason` | `stop` 表示页面识别完整。如果返回 `length`，说明该页达到输出上限，须告知用户页面不完整 |
| `usage` | 用量参考，不用于计费 |

逐页识别的文字可能含 `<｜ref｜>`、`<｜box｜>` 等标记。服务从页面左上角起算，以 `[[x1, y1, x2, y2]]` 表示区域坐标，并按页宽和页高把坐标缩放到 0–1000。换算成像素时，先分别用横坐标乘页宽、纵坐标乘页高，再将每个结果除以 1000。直接提取的文字不含这些标记。

脚本会创建父目录。如果文件重名，就追加 `-1`、`-2` 等序号，保留已有文件。用脚本返回的实际路径找到结果。需要 TXT 或 Markdown 时，从已保存的 JSON 导出。

## 按需读取

按任务选取页码、关键词或文本范围，避免直接回显整个 JSON。整理全文时，从同一个结果文件中分批读取。下面的命令会读取第一页的前 2000 个字符。可按需调整页码和范围。

```bash
/usr/bin/python3 - "/实际返回的路径/report-ocr.json" <<'PY'
import json
import sys

with open(sys.argv[1], encoding="utf-8") as stream:
    result = json.load(stream)
for page in result["pages"][:1]:
    print(page["index"], page.get("finish_reason"))
    print(page["text"][:2000])
PY
```

样例只截取要查看的文字，文件中的其他内容仍可读取。要判断页面是否识别完整，请查看 `finish_reason`。

## 错误处理

错误结果包含 `code` 和 `message`，也可能包含 `path` 或 `http_status`。即使 HTTP 返回 200，识别也可能失败。请查看进程退出码和返回的 JSON。

| `code` | 处理 |
|---|---|
| `invalid_request` | 按 `message` 检查参数、文件格式、大小、页数和路径 |
| `file_error` | 检查输入文件、输出目录和权限。保存失败时只处理保存问题，不重新识别 |
| `ocr_failed` | 报告识别失败。如果 `message` 明确提示超时，可以建议缩小文件。请勿猜测其他原因 |
| `config_error` | 请用户自行检查配置文件和 `deepseek-api.api_key`。不得读取或输出密钥 |
| `auth_failed` / `billing_error` | 提示用户处理密钥或余额问题 |
| `rate_limited` | 告知并发识别过多，可稍后再试 |
| `network_error` / `service_error` | 报告上传、网络或服务故障。服务仍可能完成识别 |
| `invalid_response` / `internal_error` | 停止调用并报告失败，不补写识别内容 |

识别按成功页计费。连接断开时，服务仍可能完成已提交的识别并计费。失败后不要自动重试，也不要直接重传同一文件。

## 来源

[OCR 指南](https://api-docs.deepseek.com/guides/ocr/) · [OCR 接口](https://api-docs.deepseek.com/api/ocr/) · [通用错误码](https://api-docs.deepseek.com/quick_start/error_codes/)
