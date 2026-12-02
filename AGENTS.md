# 开发指南

本仓库维护供 ZCode 和 Codex 使用的 `yansh97` 插件市场。编写清单时，请参照 [ZCode 插件文档](https://zcode.z.ai/cn/docs/plugin)和 [OpenAI 插件文档](https://developers.openai.com/plugins/build/plugins)。编写技能时，请参照 [ZCode 技能文档](https://zcode.z.ai/cn/docs/skill)和 [OpenAI 技能文档](https://developers.openai.com/plugins/build/skills)。

## 目录与清单

### 目录结构

```text
marketplace.json
.agents/plugins/marketplace.json
config.example.json
README.md
plugins/<plugin>/
├── .zcode-plugin/plugin.json
├── .codex-plugin/plugin.json
└── skills/<skill>/
    └── SKILL.md
```

API 技能还包含 `scripts/run.py` 和 `references/api.md`。Writing Tools 的署名与许可见该插件目录下的 `NOTICE`。

### 市场与插件清单

- 在根目录的 `marketplace.json` 登记 ZCode 市场条目，在 `.agents/plugins/marketplace.json` 登记 Codex 市场条目。两份清单都按 DeepSeek API、OpenAI API、Writing Tools 的顺序列出插件。每个插件都可单独安装。
- 在 `.zcode-plugin/plugin.json` 和 `.codex-plugin/plugin.json` 中声明对应客户端的插件组件。两份清单的 `skills` 都指向 `./skills/`。将 Codex 的展示信息写在 `interface` 中。只声明插件实际包含的组件。本仓库的插件不注册 MCP 服务。
- 市场中的 `source`（ZCode）和 `source.path`（Codex）均以仓库根目录为基准。组件路径以插件根目录为基准。清单只使用官方文档列出的字段。
- 两种插件清单和 ZCode 市场条目都先写 `name`、`version`、`description`，并保持三处的值一致，再写来源、元数据和组件声明。Codex 市场条目只登记名称、来源、策略和分类，从插件清单获取版本和描述。同类配置使用同一字段顺序。

## 技能与文档

### 技能目录

- 按厂商或用途组织插件，再按任务的关联程度和所需说明的篇幅划分技能。DeepSeek API 包含 `deepseek-web`、`deepseek-ocr`、`deepseek-audio`，OpenAI API 包含 `openai-image`，Writing Tools 包含 `polish-chinese`。同一个 API 插件中的技能共用配置。Writing Tools 不调用外部 API。
- 在 `skills/` 下为每个技能直接建一个目录，并将说明写入 `skills/<skill>/SKILL.md`。文件头的 YAML 元数据必须包含 `name` 和具体的 `description`，描述最多 1024 字符。

### 文档约定

- 使用简体中文，中文与英文、数字之间留空格，代码标识使用反引号。代码注释和错误消息使用简洁英文。
- 用具体的词和简短的句子说明做法。同一种行为用同一种说法，精简时保留默认值、限制和操作流程。
- 参数与响应字段优先放在表格中，每行说明一个字段。用短段落说明调用条件、参数组合限制和处理步骤。
- API 技能先说明何时调用、怎么调用和如何选参数，再交代如何保存和使用结果，以及失败时怎么办。技能不生成文件时，可省略「保存」一节。接口参考依次说明调用方式、参数、返回值和错误处理，最后列出来源。需要时可补充尺寸和按需读取的说明。
- 插件的展示名为 DeepSeek API、OpenAI API 和 Writing Tools。各技能的展示名为 DeepSeek Web、DeepSeek OCR、DeepSeek Audio、OpenAI Image 和 Polish Chinese。保持插件 ID、操作名、配置键和模型名稳定。
- 将用户说明集中维护在仓库根目录的 README。先说明安装、配置和通用用法，再按插件列出技能、使用示例、默认行为和限制。每条规则集中在一处讲清，其他位置用链接引用，必要时简述默认行为。
- 技能补充 ZCode 和 Codex 的内置能力。README 和技能说明须写明何时可以直接完成任务、何时优先用内置工具，以及有哪些适用的本地替代方式。根据当前会话可用的工具作选择，优先满足用户指定的工具、模型和交付格式。
- 保留规范文件名，其他文档使用简短的小写英文名，多词用连字符。

| 文件 | 读者与内容 |
|---|---|
| `AGENTS.md` | 供开发者查看目录、实现约定、验证和发布流程 |
| `README.md` | 供用户查看插件、运行要求、两种客户端的安装步骤、共用配置、使用示例、默认行为和限制 |
| `SKILL.md` | 供模型查阅技能的调用条件和执行说明 |
| `references/api.md` | 供调用技能的模型查阅脚本用法、参数、约束和返回值。只写调用所需的信息，省去上游请求实现和历史取舍 |
| `NOTICE` | 记录插件所用规则的来源、作者、许可和改动 |

## API 脚本

### 脚本约定

- 脚本只支持 macOS，须兼容 Python 3.9，并且只使用标准库。启动时检查平台。如果系统不是 macOS，就向 `stderr` 写入提示，并以退出码 `1` 结束。
- 将能独立运行的代码放在每个技能的 `scripts/run.py` 中。脚本需要能在任意目录启动，也能复制到其他位置运行，不依赖 pip、虚拟环境或其他插件。可以保留少量重复代码。
- 技能从实际加载目录找到脚本，再用 `/usr/bin/python3` 和脚本的绝对路径运行。调用无需设置 `cwd` 或依赖环境变量。为输入和输出文件都传入绝对路径。
- 将参数校验、请求、文件处理和命令入口分别写成函数。使用 `search`、`fetch`、`ocr`、`asr`、`tts`、`generate`、`edit` 作为操作名。将参数定义写在脚本中，明确列出每个操作对应的处理函数。脚本启动时直接核对操作与参数定义，无需读取插件清单。
- 按操作为各字段定义一层参数规则，供脚本校验和 `--help` 共用。规则覆盖类型、必填项、默认值、长度、枚举和范围。脚本补全默认值，在业务函数中检查参数组合。只校验接口和本地操作所要求的条件。
- 命令行只接收操作名。通过 `stdin` 传入 UTF-8 JSON 对象，脚本读到 EOF 后执行一次操作。脚本在 `stdout` 输出一个 UTF-8 JSON 结果，使用 `ensure_ascii=False` 保留非 ASCII 字符，并将日志写入 `stderr`。成功时退出码为 `0`，失败时为 `1`。
- `--help` 须在无需配置或联网的情况下列出操作及参数定义。日志不得写入密钥、上传内容或上游返回的原始错误。

### 结果与文件

- 调用时提交完整输入，等服务返回完整结果。TTS 收齐 HTTP 响应中的音频后再保存。OCR 允许上游发送空白字符来保持连接。脚本不提供 WebSocket、SSE 或实时流式交互。
- 需要产出文件时，先保存完整结果，`stdout` 只返回实际路径、大小及操作相关信息。技能按任务从已保存的文件读取、预览或交付结果，无需为此再次调用。网页操作直接返回 JSON。
- 技能负责选择参数，有合理默认值时直接使用，缺少关键信息时再问用户。优先使用用户给出的保存位置和文件名，未指定的部分由模型确定。文件重名时由脚本追加序号。
- 按 README 的[结果与文件](README.md#结果与文件)约定命名，并在生成文件的技能中给出各操作的文件名示例。技能选定目录和文件名后，通过 `path` 传给脚本。脚本不推导默认路径，也不规范化用户指定的文件名。

### 配置约定

- API 脚本每次调用都只从 `Path.home() / ".config/agents/config.json"` 读取配置。以插件 ID 作为配置分组名，须与插件清单的 `name` 一致。
- 修改配置字段时同步更新 `config.example.json`，示例密钥留空。其他运行参数由脚本中的常量或逻辑确定。
- 不读取 `XDG_CONFIG_HOME`，不提供 `userConfig`、环境变量、命令行配置或代理入口。密钥不得进入业务参数、命令行、URL 或仓库。

### 请求时限

在主线程用 `SIGALRM` / `setitimer` 控制请求总时限。把上传准备和网络等待计入时限，保存结果前先清理定时器，发生异常时也要清理。如果命令先返回进程标识，就继续等待该进程。

| 技能 / 操作 | 脚本请求时限 | 技能命令总时限至少 |
|---|---|---|
| DeepSeek Web | 45 秒 | 60 秒 |
| DeepSeek OCR | 210 秒 | 240 秒 |
| DeepSeek Audio / ASR | 660 秒 | 720 秒 |
| DeepSeek Audio / TTS | 1800 秒 | 1860 秒 |
| OpenAI Image | 600 秒 | 720 秒 |

### 错误处理

- 根据接下来要采取的措施给错误分类，例如修正请求、换用来源、处理账户问题或等待重试。需要采取同一种措施的错误归为一类。
- 优先按 HTTP 状态码识别上游错误。不能进一步区分的 4xx 归为 `invalid_request`，5xx 归为 `service_error`。只在响应正文中查找官方文档列出的错误码。如果没有错误码或正文无法解析，就按 HTTP 状态码分类。不得匹配错误文案或自行添加格式和别名。
- 修改错误映射前，先查对应接口如何解释状态码。各服务的含义以各自文档为准，链接集中放在各技能的 `references/api.md`。
- 返回 `code` 和简短的 `message`，需要时附上 `http_status`、相关 `path` 或已保存的文件 `saved`。省略上游原始错误、过滤细节及与下一步操作无关的诊断字段。
- 脚本不自动重试。OCR、音频和图片请求超时或断连后，上游仍可能完成处理，所以技能也不得自动重试。网页检索遇到临时故障时，可以在规定次数内重试。

## 验证

### 离线检查

请在仓库根目录运行以下静态检查。

```bash
ruff check plugins
ruff format --check plugins
ty check plugins
```

本项目不维护测试文件。验证行为时，请在仓库外使用临时文件，完成后删除。默认不读取真实配置，也不发起付费调用。

以下命令无需配置或联网即可列出操作和参数定义。

```bash
/usr/bin/python3 plugins/deepseek-api/skills/deepseek-web/scripts/run.py --help
/usr/bin/python3 plugins/deepseek-api/skills/deepseek-ocr/scripts/run.py --help
/usr/bin/python3 plugins/deepseek-api/skills/deepseek-audio/scripts/run.py --help
/usr/bin/python3 plugins/openai-api/skills/openai-image/scripts/run.py --help
```

- 离线核对两个市场和插件的清单字段、组件路径、技能格式、示例配置，以及参数和默认值。检查超时、配置更新、错误分类、平台检查、标准输入输出和退出码。核对文档中的文件名，并验证重名时如何编号、一次生成多张图时如何编号。
- 将脚本单独复制到临时目录，在空工作目录中运行，确认挪动脚本后也能使用。检查时包含脚本路径中有空格的情况。

### 客户端联调

- 分别在两个客户端联调。先刷新市场并更新已安装的副本，必要时重启客户端。再检查能否安装并发现技能、能否找到脚本并读取配置，以及能否等到长请求结束。
- 交付时分别说明离线验证、客户端联调和上游调用的完成情况。

## 版本与发布

- 每个插件独立管理版本。技能和脚本使用所属插件的版本号，随插件一同发布。
- 同一批未提交的改动只递增一次版本。同一个插件的版本号须在两种插件清单、ZCode 市场条目和根 README 中保持一致。脚本不维护版本常量。
- 新增插件时登记两份市场清单。未经用户要求，不提交或发布。
