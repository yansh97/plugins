# 接口参考

## 调用

脚本须在 macOS 上运行。请将示例路径换成本技能 `scripts/run.py` 的绝对路径。无需设置 `cwd`。命令行只接收操作名，从 `stdin` 传入 UTF-8 JSON 对象，并以 EOF 结束输入。

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" asr <<'JSON'
{"file":"/Users/example/Recordings/message.wav","path":"/Users/example/Downloads/message-asr.json"}
JSON
```

```bash
/usr/bin/python3 "/本技能的绝对路径/scripts/run.py" tts <<'JSON'
{"text":"你好，欢迎收听。","path":"/Users/example/Downloads/welcome-tts.wav"}
JSON
```

无需配置或联网即可用 `--help` 查看操作和参数。脚本只接受下表列出的参数，并会补全默认值。字符串至少须包含一个非空白字符。`asr` 的请求总时限为 660 秒，`tts` 为 1800 秒。两项时限都从准备请求起算，包含网络等待时间，保存结果的时间另计。

脚本会自行从 `~/.config/agents/config.json` 读取 `deepseek-api.api_key`，请勿在参数中传入密钥。

## 参数

### `asr`

| 参数 | 约束与默认值 |
|---|---|
| `file` | 必填字符串，填写本地文件的绝对路径，支持展开 `~`。文件须非空且不超过 8 MiB |
| `path` | 必填字符串，填写以 `.json` 结尾的输出绝对路径，支持展开 `~` |

服务接受最长 120 秒的 16-bit PCM WAV 或 Ogg Opus 音频，并检查格式和时长。WAV 采样率可为 8000、16000、22050、24000、32000、44100 或 48000 Hz。服务支持单声道和双声道，但双声道只转写左声道。服务会自动识别语言。

### `tts`

| 参数 | 约束与默认值 |
|---|---|
| `text` | 必填字符串，完整朗读文本 |
| `path` | 必填字符串，填写输出文件的绝对路径，扩展名为 `.wav` 或 `.pcm`，支持展开 `~` |
| `voice_id` | `stella`（女声，默认）或 `tide`（男声） |
| `format` | `wav` 或 `pcm`。省略时按路径扩展名补全，显式传入时须与扩展名一致 |
| `filter_markdown` | 布尔值，默认 `true`。设为 `true` 时过滤 Markdown 标记 |

每次最多可提交 10000 个计费字符。汉字计 2 个，其他字符计 1 个，实际计数以服务端为准。JSON 请求体最多 64 KiB，一次最多合成 30 分钟音频。接口不接受 `stream`、语言或语速参数。

## 结果

退出码为 `0` 时，从 `stdout` 读取 JSON。退出码为 `1` 时，按下节处理错误。如果没有返回 JSON，就结合 `stderr` 日志报告执行失败。

脚本先保存完整结果，再通过 `stdout` 返回文件路径等信息。按返回路径从本地读取、播放或交付文件，无需再次请求。

### `asr`

脚本返回以下文件和转写信息。

| 字段 | 用途 |
|---|---|
| `path` | 实际保存的 JSON 绝对路径 |
| `bytes` | 文件字节数 |
| `characters` | 转写文字的字符数 |
| `duration_ms` | 可选，音频时长，毫秒 |

脚本将完整转写结果保存为 UTF-8 JSON，并保留下列上游字段。

| 字段 | 用途 |
|---|---|
| `text` | 完整转写文字 |
| `duration_ms` | 音频时长，毫秒 |
| `request_id` | 请求 ID |

### `tts`

脚本返回以下文件和音频信息。

| 字段 | 用途 |
|---|---|
| `path` | 实际保存的绝对路径 |
| `format` | 音频格式 |
| `bytes` | 文件字节数 |
| `voice_id` | 所用声音 |
| `duration_ms` | 音频时长，以毫秒计并向下取整。WAV 无法解析时省略 |
| `sample_rate` | 仅 PCM 返回，采样率为 24000 Hz |
| `channels` | 仅 PCM 返回，声道数为 1 |
| `sample_width_bits` | 仅 PCM 返回，采样位数为 16 |

脚本会创建父目录。如果文件重名，就追加 `-1`、`-2` 等序号，保留已有文件。请按返回的实际路径交付。

脚本根据音频数据计算时长。如果 WAV 文件头声明的帧数比实有帧数多，就按实际可用的完整帧计算。若本地解析器不支持该 WAV 格式，脚本会保存原文件并省略时长，无需重新合成。

PCM 文件只有采样数据，格式为 24 kHz、16 位有符号、单声道。播放或转换时须使用返回的采样参数，因为文件没有 WAV 文件头。脚本能检测 HTTP 传输是否中途截断，但如果服务正常结束却漏读部分文字，脚本无法发现。

## 按需读取

需要分析时，从 ASR JSON 分段读取所需的 `text`，避免直接回显整个文件。需要 TXT 时，从已有文件导出。下面的命令只读取前 2000 个字符，可按需调整范围。

```bash
/usr/bin/python3 - "/实际返回的路径/message-asr.json" <<'PY'
import json
import sys

with open(sys.argv[1], encoding="utf-8") as stream:
    result = json.load(stream)
print(result["text"][:2000])
PY
```

样例未读取的文字仍在文件中。整理全文时，继续分段读取其余内容。

## 错误处理

错误结果包含 `code` 和 `message`，也可能包含 `path` 或 `http_status`。按 `code` 选择处理办法。

| `code` | 处理 |
|---|---|
| `invalid_request` | 按 `message` 检查参数、音频要求、文本长度和请求体大小。如果原因不明，就说明请求被拒绝 |
| `file_error` | 检查文件、目录和权限。保存失败时只处理保存问题，不重新转写或合成 |
| `config_error` | 请用户自行检查配置文件和 `deepseek-api.api_key`。不得读取或输出密钥 |
| `auth_failed` / `billing_error` | 提示用户处理密钥或余额问题 |
| `rate_limited` | 告知并发请求过多，可稍后再试 |
| `network_error` / `service_error` | 报告上传、连接、接收或服务故障。不要重复提交 |
| `invalid_response` / `internal_error` | 停止调用并报告失败。只交付实际保存的文件 |

即使请求超时、断连或遇到服务错误，服务也可能已经处理了请求。请勿自动重试，也不要重新上传仍在等待结果的文件。接收、保存或读取结果时出错，只处理相应故障，不重新转写或合成。

## 来源

[ASR 指南](https://api-docs.deepseek.com/guides/asr/) · [ASR 接口](https://api-docs.deepseek.com/api/asr/) · [TTS 指南](https://api-docs.deepseek.com/guides/tts/) · [TTS 接口](https://api-docs.deepseek.com/api/tts/) · [通用错误码](https://api-docs.deepseek.com/quick_start/error_codes/)
