# Change: 为 Idea2Video 流水线引入 Human-in-the-loop（人工监管）

## Why
当前 [`pipelines/idea2video_pipeline.py`](../../pipelines/idea2video_pipeline.py:16) 与 [`pipelines/script2video_pipeline.py`](../../pipelines/script2video_pipeline.py:18) 以“全自动 + 落盘缓存（`working_dir`）”为主，缺少统一的**人工审核/编辑/确认**能力。

在实际生成中，故事文本、角色信息、角色立绘、分镜/镜头描述、首尾帧与视频等关键中间产物往往需要人工纠错与决策，否则会把错误一路放大到最终视频。

## What Changes
- 新增一个“人工监管（HITL）”能力：把 Idea2Video 的关键步骤抽象为**可监督阶段（Stage）**，每个阶段具备统一的状态机与操作（编辑/确认/重试）。
- 提供一个可插拔的“监督适配层”，让流水线在关键节点**暂停并等待人类确认**（或在自动模式下直接通过）。
- 引入项目级别的持久化状态（Project、Stage、Asset），将“当前阶段/结果/错误/可执行动作”标准化暴露给交互层。
- 提供后端交互接口（建议 FastAPI）以便前端或 CLI 工具进行：工程创建/查询、阶段生成、阶段确认、单资产重试与下载。
- **兼容现有幂等/断点续跑机制**：继续以 `working_dir` 落盘文件为事实来源；监督层仅补齐“状态/动作/审计”。

## Impact
- Affected specs:
  - 新增 capability：`idea2video-supervision`
- Affected code (planned):
  - [`pipelines/idea2video_pipeline.py`](../../pipelines/idea2video_pipeline.py:16)（在 `develop_story` / `extract_characters` / `generate_character_portraits` / `write_script_based_on_story` / 拼接阶段增加 checkpoint）
  - [`pipelines/script2video_pipeline.py`](../../pipelines/script2video_pipeline.py:127)（在 storyboard / shot_description / frame/video 生成与选择阶段增加可选 checkpoint）
  - 新增 supervision 模块（例如 `supervision/` 或 `services/supervision/`）
  - 新增 API 服务入口（例如 `main_supervision_api.py` 或 `apps/supervision_api/`）

## Non-Goals
- 不在本提案内交付完整前端 UI（仅定义 API/数据契约与后端行为）。
- 不改变现有生成算法与 prompt 语义（除非为支持编辑/重试所必须）。
- 不强制所有用户使用 HITL：默认仍可“全自动”运行。

## Breaking Changes
- 无（计划以“可选开关/默认自动通过”的方式集成；若启用监督模式，流程行为将变为可暂停）。

