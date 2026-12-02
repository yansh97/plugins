# yansh97/plugins

ZCode 和 Codex 用户可以从 `yansh97` 市场安装插件，用来搜索网页、识别文档、处理语音、生成和编辑图片，以及润色中文文稿。插件按厂商或用途组织。

## 插件

| 插件 | 版本 | 功能 |
|---|---|---|
| [DeepSeek API](#deepseek-api) | 0.1.2 | 网页搜索与抓取、文档识别、语音转写与合成 |
| [OpenAI API](#openai-api) | 0.1.2 | 图片生成与编辑 |
| [Writing Tools](#writing-tools) | 0.1.0 | 润色中文文稿 |

## 安装

### 运行要求

- DeepSeek API 和 OpenAI API 要求客户端能执行脚本。即使使用远程工作区，运行脚本的主机也必须是 macOS。主机须提供 `/usr/bin/python3`（Python 3.9 或以上），无需安装额外的 Python 依赖。
- 使用 API 插件前，请准备有效密钥和可用额度。
- Writing Tools 安装并启用后即可使用，无需配置 API。

### ZCode

在 ZCode 的「设置 → 插件 → 创建 → 添加插件市场」中填入仓库地址 `https://github.com/yansh97/plugins`，然后安装并启用所需插件。也可以使用本地仓库的绝对路径添加市场。

客户端操作说明见 [ZCode 插件文档](https://zcode.z.ai/cn/docs/plugin)。

### Codex

通过 Codex CLI 添加市场。

```bash
codex plugin marketplace add yansh97/plugins
```

如果要从本地仓库安装，请将命令里的仓库地址替换为本地仓库的绝对路径。添加市场后，在客户端的插件目录中选择 `yansh97`，安装并启用所需插件。

市场与插件的格式见 [OpenAI 插件文档](https://developers.openai.com/plugins/build/plugins)。

## 配置

ZCode 和 Codex 从同一个文件读取 API 配置。请创建 `~/.config/agents/config.json`，为要使用的 API 插件填写配置。如果目录不存在，请先创建。也可以复制仓库中的[示例配置](config.example.json)。

```json
{
  "deepseek-api": {
    "api_key": ""
  },
  "openai-api": {
    "api_key": "",
    "base_url": "https://api.openai.com/v1"
  }
}
```

将 `api_key` 的值换成对应厂商的 API 密钥。网页、OCR 和音频技能可以共用同一把 DeepSeek 密钥，可前往 [DeepSeek 平台](https://platform.deepseek.com)创建。

OpenAI API 插件必须填写 `base_url`。请填到版本前缀为止，例如 `https://api.openai.com/v1`。接入地址须支持下文列出的图片模型和文件上传。

请以 UTF-8 保存 JSON，并去掉注释和尾随逗号。已有配置文件时，将所需字段合并进去即可，下次调用就会读取新配置。请勿将实际密钥提交到仓库。

## 使用

安装插件并完成所需配置后，可以直接描述需求，也可以输入 `$` 或 `/` 选择技能。客户端会按任务加载技能。API 操作会等到收齐结果才返回，不提供实时流式交互。

### 能力选择

如果已有材料或本地工具足够，就直接用它们完成任务。需要检索、识别或生成时，先用当前会话可用的内置工具。内置工具无法完成任务，或用户明确指定 API 插件或接口时，再调用外部接口。

| 任务 | 选择依据 |
|---|---|
| 网页信息 | 手头的正文或本地文件足够时就直接使用。需要查找外部信息或核验来源时，先用内置工具搜索和阅读网页，需要时再用网页技能 |
| 文档与图片识别 | 优先从原文件提取文字。如果是扫描件、提取的文字不全，或需要逐页版面或坐标，可以用 OCR。只需理解画面时，直接看图 |
| 语音转写 | 已有转写稿足够时直接整理。需要从录音获取文字时，先用内置音频工具理解或转写，需要时再用 ASR |
| 语音合成 | 只修改朗读稿时，直接处理文字。需要朗读或交付音频时，先用内置工具。如果声音、格式或交付方式不符合要求，再用 TTS |
| 图片创作 | 几何图形、数据图表、流程图、文字排版和界面优先用 SVG、HTML/CSS、Canvas 等绘制，需要图片文件时再渲染导出。摄影、复杂插画、材质等适合用图像生成 |
| 图片修改 | 裁剪、缩放、旋转、转换格式和加字可用本地工具完成。需要更换主体、改变场景或风格、补画内容时，可以用图像编辑技能 |
| 中文润色 | 用户明确要求润色中文文本时，使用中文润色技能 |

优先使用用户指定的工具、模型和交付格式。

### 结果与文件

网页操作直接返回 JSON。需要产出文件的操作会先保存完整结果，再返回文件的实际路径、大小等信息。技能只把任务需要的内容读入上下文，也可以按需预览媒体或直接交付文件。整理内容或转换格式时，可以直接使用已保存的文件。

优先使用用户指定的目录和文件名。默认目录为运行主机的 `~/Downloads`，默认文件名采用 `<topic>-<operation>.<ext>`。主题用简短的小写英文词，词之间用连字符。扩展名须与文件格式一致，JPEG 默认用 `.jpg`。

| 操作 | 文件内容 | 文件名示例 |
|---|---|---|
| `ocr` | 完整识别 JSON，保留页码和版面信息 | `report-ocr.json` |
| `asr` | 完整转写 JSON，保留文字和时长等信息 | `message-asr.json` |
| `tts` | WAV 或 PCM 音频 | `welcome-tts.wav` |
| `generate` | PNG 或 JPEG 图片 | `vase-generate.png` |
| `edit` | PNG 或 JPEG 图片 | `blue-vase-edit.png` |

脚本会自动创建目录。遇到重名时，脚本会在扩展名前加上 `-1`、`-2` 等序号，保留原有文件。一次生成多张图片时从 `-1` 开始编号，遇到已有序号就顺延。请使用脚本返回的实际路径。

### 失败与重试

如果参数或文件不符合要求，请修正后再调用。遇到配置、密钥、余额或权限问题时，请先解决对应的问题。

网页检索遇到限流、网络问题或服务临时故障时，最多重试一次。文档识别、音频处理和图片生成失败后不会自动重试。请求超时或断连后，服务仍可能完成处理并计费。

内置工具仍在处理时，或 OCR、音频和图片请求超时后尚未确认结果时，不会自动换接口重发。

## 插件参考

### DeepSeek API

| 技能 | 操作 | 接口参考 |
|---|---|---|
| `deepseek-web` | `search`、`fetch` | [网页搜索与正文抓取](plugins/deepseek-api/skills/deepseek-web/references/api.md) |
| `deepseek-ocr` | `ocr` | [文档与图片识别](plugins/deepseek-api/skills/deepseek-ocr/references/api.md) |
| `deepseek-audio` | `asr`、`tts` | [语音转写与合成](plugins/deepseek-api/skills/deepseek-audio/references/api.md) |

#### 使用示例

- 查找 Python 3.9 的官方发布说明，附上来源。
- 阅读这个网页，提取安装步骤。
- 提取 `scans/report.pdf` 中的文字，按页整理。
- 把 `recordings/message.wav` 转写成文字。
- 用女声朗读这段文字，保存到 Downloads。

#### 默认行为与限制

请求直接发送到 DeepSeek 官方接口。

- **网页检索**默认返回 10 条搜索结果，请求总时限为 45 秒。请提供不含用户名或密码的网址。需要登录或依赖脚本渲染的页面可能读不到正文。
- **文档识别**支持本地 PDF、Word、PowerPoint 和图片。服务会根据文件内容识别格式，可以直接上传原文件。默认提取文字。如果需要保留版面、定位区域或逐页识别 Office 文件，请选版面识别模式。文件最多 100 MiB、1000 页，请求总时限为 210 秒。结果可能带有版面标记，达到输出上限的页面会标为不完整。
- **语音转写**支持 16-bit PCM WAV 和 Ogg Opus，文件最多 8 MiB，时长最多 120 秒。服务会自动识别语言，双声道录音只转写左声道。文件完整上传后，脚本会保存返回的转写结果。请求总时限为 660 秒。
- **语音合成**默认使用女声 `stella` 并过滤 Markdown 标记，也可选用男声 `tide`。每次最多 10000 个计费字符，汉字计 2 个，其他字符计 1 个。JSON 请求体最多 64 KiB，请求总时限为 1800 秒。

合成音频默认保存为 WAV，也可以保存为裸 PCM。脚本收齐音频才会写入文件。

### OpenAI API

| 技能 | 操作 | 接口参考 |
|---|---|---|
| `openai-image` | `generate`、`edit` | [图片生成与编辑](plugins/openai-api/skills/openai-image/references/api.md) |

#### 使用示例

- 生成一张 16:9 的陶瓷花瓶产品图，浅灰背景。
- 把 `images/vase.jpg` 中的花瓶改成蓝色，保留光照和背景。

#### 默认行为与限制

从文字生成图片时，默认用 `gpt-image-2.6-flare` 生成 `2560x1440`（16:9）的图片。编辑图片时，请提供本地参考图和修改说明。编辑默认用 `gpt-image-2.6-sunburst`，并尽量保留主图尺寸。两种操作都默认使用高质量，可按用途选择 PNG 或 JPEG。

脚本将请求直接发到配置的接入地址，请求总时限为 600 秒。服务可能过滤输入或生成结果。模型、尺寸和文件限制见接口参考。

### Writing Tools

| 技能 | 用途 |
|---|---|
| [`polish-chinese`](plugins/writing-tools/skills/polish-chinese/SKILL.md) | 润色中文文稿，让表达更自然、流畅 |

#### 使用示例

- 帮我把这段中文写得更流畅。

#### 默认行为与限制

只有用户明确要求润色中文文本时才会调用此技能。直接说明希望怎么改即可，无需点名技能。

规则来源、署名与许可见 [NOTICE](plugins/writing-tools/NOTICE)。
