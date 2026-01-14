## Context
现有流水线以“落盘缓存 + 幂等跳过”实现断点续跑（例如 [`Idea2VideoPipeline.develop_story()`](../../pipelines/idea2video_pipeline.py:175) 会优先读取 `story.txt`）。但缺少一个统一的“人工审核/编辑/确认/重试”的抽象。

本设计希望在不破坏现有 `working_dir` 事实来源的前提下，引入一个可选的监督层：

- **自动模式**：不等待人类，checkpoint 直接通过；行为与当前尽量一致。
- **监督模式**：在 checkpoint 处暂停，直到用户通过 API/CLI 对产物进行确认（必要时编辑并保存）。

## Goals / Non-Goals
- Goals
  - 将 Idea2Video（并可扩展到 Script2Video）的关键步骤变为可监督阶段。
  - 阶段与资产具备统一状态机，并可通过 API 查询/驱动。
  - 与现有缓存文件兼容，支持“从中间继续跑”。
- Non-Goals
  - 不定义前端 UI 细节。
  - 不要求所有外部生成器支持“取消任务”。

## Decisions
### Decision: `working_dir` 为产物事实来源，DB 仅存元数据与状态
- 原因：仓库已大量依赖“文件存在则跳过”的幂等策略（如 [`Script2VideoPipeline.design_storyboard()`](../../pipelines/script2video_pipeline.py:596)）。
- 结果：
  - `ProjectStage.output_ref` 记录“主输出的相对路径/标识”。
  - `StageAsset.file_path` 记录具体图片/视频文件。
  - DB 可由扫描 `working_dir` 进行修复/重建（best-effort）。

### Decision: 监督层以接口注入到 pipeline，而不是把 pipeline 改造成服务
- 原因：当前入口偏脚本运行（见 `main_*.py`），保持 pipeline 可在无服务情况下独立运行更符合现状。
- 结果：
  - 新增 `Supervisor` 抽象：
    - `checkpoint(stage_name, payload, artifacts) -> ApprovedPayload`
    - `set_stage_status(...)` / `set_asset_status(...)`
  - 默认 `AutoSupervisor` 直接返回 `payload`。

### Decision: Stage 粒度先覆盖 Idea2Video 顶层 + Script2Video 关键节点（可配置）
- 原因：顶层阶段最有价值；镜头级资产很多，默认全部人工审核成本过高。
- 结果：
  - 以配置（YAML 或参数）控制 checkpoint 集合与“自动通过/必须人工确认”的策略。

## Risks / Trade-offs
- 风险：监督模式会引入等待，导致 async 任务长期挂起。
  - 缓解：checkpoint 等待应支持超时/取消；服务端存储等待状态；pipeline 可退出并在确认后恢复。
- 风险：多资产阶段（如镜头帧/视频）并发多，状态同步复杂。
  - 缓解：以 `asset_id` 为粒度更新；阶段完成条件由“资产全部 COMPLETED”派生。

## Migration Plan
1. 先实现 `AutoSupervisor` + 基础数据模型 + 最少 checkpoints（故事/角色/脚本）。
2. 增加 API + SQLite 持久化，并实现“等待确认”的监督模式。
3. 扩展到 Script2Video 的镜头资产阶段；补齐下载/重试接口。

## Open Questions
- 监督模式的“等待”形态：
  - pipeline 进程常驻等待？还是退出并由服务在确认后触发恢复？
- 是否需要将“编辑内容”写回到原始缓存文件（例如 `story.txt`）并触发下游重算？

