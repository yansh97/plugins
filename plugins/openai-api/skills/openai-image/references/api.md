# 接口参考

## 调用

脚本须在 macOS 上运行。请将示例路径换成本技能 `scripts/run.py` 的绝对路径。无需设置 `cwd`。命令行只接收操作名，从 `stdin` 传入 UTF-8 JSON 对象，并以 EOF 结束输入。

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" generate <<'JSON'
{"prompt":"浅灰背景上的陶瓷花瓶产品图","path":"/Users/example/Downloads/vase-generate.png"}
JSON
```

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" edit <<'JSON'
{"prompt":"把花瓶改成蓝色，保留光照和背景","path":"/Users/example/Downloads/blue-vase-edit.png","image":["/Users/example/Downloads/vase-generate.png"]}
JSON
```

无需配置或联网即可用 `--help` 查看操作和参数。脚本只接受下表列出的参数，并会补全默认值。字符串至少须包含一个非空白字符。请求总时限为 600 秒，从准备请求起算，包含网络等待时间，保存结果的时间另计。

脚本会自行从 `~/.config/agents/config.json` 读取 `openai-api.api_key` 和 `openai-api.base_url`，请勿在参数中传入密钥。

## 参数

| 参数 | 约束与默认值 |
|---|---|
| `prompt` | 必填字符串，最多 32000 字符 |
| `path` | 必填字符串，填写输出文件的绝对路径，扩展名为 `.png`、`.jpg` 或 `.jpeg`，支持展开 `~` |
| `image` | 仅 `edit` 使用，且为必填。填写 1–16 个本地 PNG/JPEG/WebP 图片的绝对路径，支持展开 `~`。每个路径和图片文件都须非空，每张图片须小于 50 MiB |
| `model` | `gpt-image-2.6-flare` 或 `gpt-image-2.6-sunburst`。生成默认使用 Flare，编辑默认使用 Sunburst |
| `size` | 写作 `WIDTHxHEIGHT`。生成默认 `2560x1440`（16:9）。如未指定编辑尺寸，脚本会按主图计算，规则见下节 |
| `quality` | `low/medium/high/xhigh/max`，默认 `high` |
| `complexity` | `low/medium/high`，默认 `high` |
| `n` | 整数 1–10，默认 1 |
| `output_format` | `png/jpeg`。省略时按扩展名补全，显式传入时须与扩展名一致 |
| `background` | `opaque/transparent`，默认 `opaque`。只有 PNG 支持透明背景 |
| `output_compression` | 整数 0–100，默认 95。仅在输出 JPEG 时可以传入 |

## 尺寸

填写 `size` 时，用小写 `x` 连接宽和高。此参数不接受 `auto`。宽和高都须是 16 的倍数，每边最多 3840 px，长短边之比最多 3:1，总像素数须在 655360–8294400 之间。

### 生成

请按用途选择比例。下表所列尺寸都符合要求，常规尺寸的短边约为 1440 px，大尺寸的短边约为 2160 px。如果用途和比例都不明确，就用 `2560x1440`。

| 比例 | 短边约 1440 px | 短边约 2160 px |
|---|---|---|
| 1:1 | 1440x1440 | 2160x2160 |
| 3:2 / 2:3 | 2160x1440 / 1440x2160 | 3264x2176 / 2176x3264 |
| 4:3 / 3:4 | 1920x1440 / 1440x1920 | 2880x2160 / 2160x2880 |
| 5:4 / 4:5 | 1840x1472 / 1472x1840 | 2720x2176 / 2176x2720 |
| 16:9 / 9:16 | 2560x1440 / 1440x2560 | 3840x2160 / 2160x3840 |

### 编辑

若省略 `size`，脚本只根据主图计算输出尺寸。如果主图是 JPEG，就按 EXIF 方向确定宽和高。主图尺寸符合要求时，直接使用这个尺寸。如果总像素数低于下限，就等比例放大。如果总像素数或边长超过上限，就等比例缩小。随后将宽和高取整到最接近的 16 的倍数，恰好位于中间时向上取整。如果取整后的比例或总像素数越界，脚本会再调整尺寸。

例如 `1025x768` → `1024x768`，`500x500` → `816x816`，`4000x4000` → `2880x2880`。主图比例超过 3:1 时须先确定可接受的输出尺寸，并显式传入 `size`。上传文件保持原样。

## 结果

退出码为 `0` 时，从 `stdout` 读取 JSON。退出码为 `1` 时，按下节处理错误。如果没有返回 JSON，就结合 `stderr` 日志报告执行失败。

脚本先保存完整结果，再通过 `stdout` 返回文件路径等信息。按返回路径从本地预览或交付文件，无需再次请求。

| 字段 | 用途 |
|---|---|
| `images[]` | 已保存图片列表 |
| `images[].path` | 图片的绝对路径 |
| `images[].size` | 图片的实际尺寸 |
| `images[].bytes` | 图片文件字节数 |
| `model` | 实际使用的模型 |
| `output_format` | 输出格式 |
| `requested_size` | 请求尺寸。交付时使用 `images[].size` 中的实际尺寸 |
| `quality` | 本次质量 |
| `complexity` | 本次复杂度 |
| `warnings` | 可选，实际尺寸与请求不同时返回，须告知用户 |
| `usage` | 可选，用量信息 |

脚本会创建父目录并将图片保存在本地，同时保留已有文件和输入图。单张图片遇到重名时，脚本会追加 `-1`、`-2` 等序号。一次生成多张图片时，从 `-1` 开始编号。请按返回的实际路径交付。

## 错误处理

错误结果包含 `code` 和 `message`，也可能包含 `path` 或 `http_status`。如果有图片保存失败，`saved[]` 会用与 `images[]` 相同的结构列出已保存的文件。先交付这些文件，再说明哪些图片未保存。

| `code` | 处理 |
|---|---|
| `invalid_request` | 按 `message` 修正参数、尺寸或输入文件 |
| `file_error` | 检查文件、目录和权限。有 `saved[]` 时先交付已有文件，不重新生成 |
| `moderation_blocked` | 告知请求被内容过滤，不自动重试 |
| `config_error` | 请用户自行检查配置文件中的 `openai-api.api_key` 和 `openai-api.base_url`。不得读取或输出密钥 |
| `auth_failed` | 提示用户检查密钥、组织、IP 白名单、权限或地区限制 |
| `billing_error` | 提示用户检查余额、用量额度或支出上限 |
| `rate_limited` / `network_error` / `service_error` | 报告限流、网络或服务故障，不重复提交 |
| `invalid_response` / `internal_error` | 停止调用并报告失败，不宣称图片已保存 |

即使请求超时、断连或遇到服务错误，服务也可能已经生成图片。失败后不要自动重试。遇到保存错误时，只处理保存问题，不重新发起生成。

## 来源

[生成接口](https://developers.openai.com/api/reference/resources/images/methods/generate) · [编辑接口](https://developers.openai.com/api/reference/resources/images/methods/edit) · [图片指南](https://developers.openai.com/api/docs/guides/image-generation#handling-blocked-requests-and-other-errors) · [错误码](https://developers.openai.com/api/docs/guides/error-codes) · [HTTP 状态分类](https://developers.openai.com/api/reference/python#handling-errors)
