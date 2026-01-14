# Project Context

## Purpose
本项目（ViMax）是一个 **Agentic（多智能体）端到端视频生成框架**：将「创意 / 剧本 / 小说」等叙事输入，自动转化为多场景、多镜头的视频产物，并尽可能保持 **角色一致性、场景连续性与镜头语言合理性**。

核心目标：
- **Idea2Video**：从一句话创意生成故事 → 剧本 → 多段视频并拼接。
- **Script2Video**：从结构化/半结构化剧本生成分镜与镜头，产出视频。
- **Novel2Movie / Novel2Video**：对长文本进行压缩与结构化改编，切分事件/场景并视频化。
- **一致性与质量控制**：参考图管理 + 多候选生成 + VLM/MLLM 选择，提升可用率与连贯性。

## Tech Stack
- 语言与运行时
  - Python **3.12+**（见 [`pyproject.toml`](../pyproject.toml:1)）
  - 异步编程（`asyncio`）
- 依赖/环境管理
  - `uv`（锁文件 [`uv.lock`](../uv.lock:1)）
- LLM 编排与结构化输出
  - LangChain（`langchain`, `langchain-community`, `langchain-openai`；见 [`pyproject.toml`](../pyproject.toml:7)）
  - Pydantic（接口/模型与输出解析；如 [`interfaces/character.py`](../interfaces/character.py:8)）
- 图像/视频处理
  - Pillow（PIL）
  - MoviePy（视频片段拼接；如 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:9)）
  - OpenCV + SceneDetect（镜头/场景检测；依赖见 [`pyproject.toml`](../pyproject.toml:14)）
- 检索与向量索引
  - FAISS（`faiss-cpu`；见 [`pyproject.toml`](../pyproject.toml:9)）
- 可靠性
  - Tenacity（重试；如 [`utils/retry.py`](../utils/retry.py:5)、[`tools/image_generator_nanobanana_google_api.py`](../tools/image_generator_nanobanana_google_api.py:28)）
  - 内建 `logging`
- 外部模型/服务（按具体配置启用）
  - OpenAI SDK（`openai`）
  - Google GenAI（`google-genai`，例如 Gemini 图像/视频；如 [`tools/image_generator_nanobanana_google_api.py`](../tools/image_generator_nanobanana_google_api.py:7)）
  - 其他供应商封装：Doubao / Veo / Yunwu（见 `tools/` 下各类生成器）

## Project Conventions

### Code Style
- 命名约定
  - Python 模块/函数/变量使用 `snake_case`
  - 类使用 `PascalCase`（例如 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:16) 的 `Idea2VideoPipeline`）
  - 常量/模板字符串通常以较长的 `*_template_*` 命名（例如 [`agents/screenwriter.py`](../agents/screenwriter.py:12)）
- 类型与数据结构
  - 公共数据结构优先使用 **Pydantic `BaseModel`**（见 [`interfaces/character.py`](../interfaces/character.py:8)）
  - 与 LLM 交互的结构化输出，优先通过 `PydanticOutputParser`（见 [`agents/screenwriter.py`](../agents/screenwriter.py:152)）
- 异步优先
  - 外部服务调用（LLM/图片/视频）尽量设计为 `async`，便于并发与吞吐（例如 [`tools/image_generator_nanobanana_google_api.py`](../tools/image_generator_nanobanana_google_api.py:29)）
- 日志与可观测性
  - 使用 `logging` 输出关键步骤与失败原因；必要时保留 debug 级别堆栈（见 [`utils/retry.py`](../utils/retry.py:5)）
- 工程格式化/静态检查
  - 仓库目前未在 [`pyproject.toml`](../pyproject.toml:1) 中显式声明格式化/检查器配置；建议贡献代码时遵循 PEP8、保持一致的 import 分组与清晰的类型标注。

### Architecture Patterns
整体采用「**多智能体 + 分层流水线**」架构：

- `agents/`：面向任务的智能体（Prompt + 输出解析 + 调用 LLM），负责“理解/规划/生成/选择”等子能力。
  - 典型模式：在智能体内部维护 system/human prompt 模板，并使用 LangChain 模型 `.ainvoke()`；需要结构化结果时用 Pydantic 解析（见 [`agents/screenwriter.py`](../agents/screenwriter.py:125)）。
- `pipelines/`：编排层，将多个智能体与生成器串联成可执行的端到端流程。
  - 典型模式：`Pipeline.init_from_config()` 从 YAML 创建 chat/image/video 生成器与限流器，并将产物写入 `working_dir`（见 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:36)）。
  - **幂等/断点续跑**：多数阶段会先检查 `working_dir` 是否已有缓存文件（`story.txt`、`characters.json`、`script.json` 等），存在则跳过计算（见 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:175)）。
- `tools/`：对外部服务的薄封装（图片生成、视频生成、reranker 等），通常具备：
  - 可选 `RateLimiter`
  - Tenacity 重试（如 [`tools/image_generator_nanobanana_google_api.py`](../tools/image_generator_nanobanana_google_api.py:28)）
- `interfaces/`：跨模块共享的数据模型/协议（Pydantic），保证 agent/pipeline/tool 之间数据结构稳定。
- `utils/`：通用能力（重试回调、限流、图像/视频工具等）。

目录与职责边界（约定）：
- “业务语义”放在 `agents/` 与 `pipelines/`
- “第三方 API 细节”放在 `tools/`
- “数据结构/协议”放在 `interfaces/`
- “可复用小工具”放在 `utils/`

### Testing Strategy
当前仓库未显式提供测试目录/框架约定（例如 `tests/`）。建议的测试策略（后续补全时遵循）：

- 单元测试（优先级高）
  - 对 `utils/` 中纯函数、限流与重试逻辑进行单测。
  - 对 `interfaces/` 的模型校验、序列化/反序列化（`model_dump` / `model_validate`）进行单测。
- 集成测试（可选）
  - 对 `pipelines/` 进行“离线/Mock”集成测试：mock 外部 LLM/生成器返回，验证缓存落盘、流程编排与错误处理。
  - 避免在 CI 中直接调用付费外部 API（成本与不确定性）。
- 回归与可复现
  - 对关键 prompt/解析结构的变更，应新增样例输入与期望输出快照，减少格式漂移。

### Git Workflow
建议工作流（如无特别说明，默认采用）：

- 分支策略
  - `main` 保持可运行
  - 功能/修复使用 `feat/*`、`fix/*` 分支，通过 PR 合并
- 提交信息
  - 建议使用 Conventional Commits：`feat: ...`、`fix: ...`、`refactor: ...`、`docs: ...`、`chore: ...`
- 变更管理（OpenSpec）
  - 当涉及“新增能力/破坏性变更/架构调整/性能与安全策略变化”时，先走 OpenSpec proposal（见 [`openspec/AGENTS.md`](./AGENTS.md:15)）。

## Domain Context
领域术语与关键概念（供 AI 助手理解代码语义）：

- **Scene / Shot**：场景与镜头。场景通常由时间/地点连续性划分；镜头是场景内的具体摄影机段落。
- **First Frame / Reference Frames**：首帧/参考帧。常用于指导图像与视频生成以维持一致性。
- **Consistency Check**：一致性校验。通过并行生成多个候选图像，再使用 VLM/MLLM 选择“最符合参考与约束”的结果。
- **Storyboard**：分镜描述（视觉叙事+构图+镜头语言），是从文本到可生成提示词的中间表示。
- **working_dir**：流水线运行目录，承载缓存、日志与产物；用于断点续跑。

典型端到端流程（以 Idea2Video 为例）：
1) 由 `Screenwriter` 从 idea 发展故事，再改写为按场景切分的脚本（见 [`agents/screenwriter.py`](../agents/screenwriter.py:125)）。
2) 解析/抽取角色信息并生成角色立绘（见 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:118)）。
3) 对每个场景运行 Script2Video，生成片段视频并最终拼接（见 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:283)）。

## Important Constraints
- Python 版本要求：`>=3.12`（见 [`pyproject.toml`](../pyproject.toml:6)）
- 外部 API Key/网络依赖：
  - 运行时必须配置相应供应商的 API key（LLM/图像/视频），通常在 `configs/*.yaml` 中指定（示例见 [`README_ZH.md`](../README_ZH.md:379)）。
- 成本与速率限制：
  - 外部生成服务可能昂贵且有限流；项目支持对 chat/image/video 分别设置 `max_requests_per_minute/day` 并在运行期限流（见 [`pipelines/idea2video_pipeline.py`](../pipelines/idea2video_pipeline.py:47)）。
- 非确定性：
  - LLM 与生成式模型输出具有随机性；需要通过缓存（`working_dir`）与一致性选择降低波动。
- 媒体资源体积：
  - 图像/视频文件较大，不建议将产物提交进 Git；应通过 `.gitignore` 与工作目录管理。

## External Dependencies
- 语言模型（通过 LangChain `init_chat_model` 统一初始化）
  - OpenAI / OpenRouter（示例 Base URL 见 [`README_ZH.md`](../README_ZH.md:383)）
- 图像生成服务（`tools/`）
  - Google Gemini Image（`google-genai`；见 [`tools/image_generator_nanobanana_google_api.py`](../tools/image_generator_nanobanana_google_api.py:1)）
  - 以及其他供应商封装：Doubao Seedream、Yunwu 等（见 `tools/image_generator_*`）
- 视频生成服务（`tools/`）
  - Google Veo、Doubao Seedance、Yunwu 等（见 `tools/video_generator_*`）
- 依赖库/系统组件
  - FFmpeg（MoviePy 常依赖；本仓库未显式 vendoring，需在环境中可用）
  - OpenCV（用于视频/场景处理）
