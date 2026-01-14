## ADDED Requirements

### Requirement: Supervised Stage Model
系统 SHALL 将 Idea2Video 流水线拆分为一组有序的“可监督阶段（Stage）”，并为每个阶段维护统一的阶段状态与可执行动作集合。

#### Scenario: 查询工程详情时返回阶段列表
- **WHEN** 客户端请求工程详情
- **THEN** 响应 SHALL 包含按顺序排列的 `stages[]`，每个元素包含 `stage_name`、`status`、`actions` 与输出引用（如 `output_data_path` 或 `assets`）

### Requirement: Stage Status State Machine
系统 SHALL 为每个阶段实现一致的状态机，至少包含：`PENDING`、`EDITING`、`IN_PROGRESS`、`COMPLETED`、`APPROVED`、`ERROR`。

#### Scenario: 生成成功后等待人工确认
- **WHEN** 某阶段生成任务成功完成
- **THEN** 阶段状态 SHALL 变为 `COMPLETED` 且允许执行 `confirm`（并在需要时允许 `edit`）

#### Scenario: 生成失败后允许重试
- **WHEN** 某阶段生成任务失败
- **THEN** 阶段状态 SHALL 变为 `ERROR` 且允许执行 `regenerate`

### Requirement: Actions and Concurrency Guard
系统 SHALL 提供阶段通用操作 `confirm` 与 `regenerate`，并 SHALL 防止在 `IN_PROGRESS` 状态下执行会改变执行流的操作。

#### Scenario: IN_PROGRESS 时禁止 confirm
- **WHEN** 阶段处于 `IN_PROGRESS`
- **THEN** 系统 SHALL 拒绝 `confirm` 请求并返回可诊断错误（例如 409/400）

#### Scenario: COMPLETED 时允许 regenerate
- **WHEN** 阶段处于 `COMPLETED`
- **THEN** 系统 SHALL 允许 `regenerate` 并将阶段状态变更为 `IN_PROGRESS`

### Requirement: Idea2Video Checkpoints
系统 SHALL 在 [`Idea2VideoPipeline.__call__()`](../../../../pipelines/idea2video_pipeline.py:262) 的关键产物点提供 checkpoint，使得在监督模式下流程可以在该点暂停并等待人类确认/编辑。

#### Scenario: 故事阶段 checkpoint
- **WHEN** 故事生成完成并产生 `story.txt`
- **THEN** 系统 SHALL 进入“故事阶段”`COMPLETED` 并等待 `confirm` 后才允许进入“角色提取阶段”

#### Scenario: 角色提取阶段 checkpoint
- **WHEN** `characters.json` 生成完成
- **THEN** 系统 SHALL 在监督模式下允许用户编辑角色信息并在确认后触发角色立绘生成

### Requirement: Script2Video Optional Supervision
系统 SHALL 支持对 [`Script2VideoPipeline.__call__()`](../../../../pipelines/script2video_pipeline.py:127) 的关键中间产物进行可选监督，并 SHALL 允许通过配置关闭该监督以控制人工成本。

#### Scenario: 仅监督 storyboard
- **WHEN** 配置指定仅对 storyboard 开启监督
- **THEN** 系统 SHALL 在 `storyboard.json` 生成后进入等待确认，但其他镜头资产生成 SHALL 自动继续

### Requirement: Multi-Asset Stage Support
系统 SHALL 支持多资产阶段（例如角色立绘、镜头首尾帧、镜头视频），并为每个子资产维护独立状态（`PENDING`/`IN_PROGRESS`/`COMPLETED`/`ERROR`）。

#### Scenario: 子资产全部完成后阶段完成
- **WHEN** 某多资产阶段下的所有子资产状态均为 `COMPLETED`
- **THEN** 阶段状态 SHALL 变为 `COMPLETED` 并允许 `confirm`

#### Scenario: 单资产失败不阻塞其他资产
- **WHEN** 多资产阶段中某个子资产失败进入 `ERROR`
- **THEN** 系统 SHALL 允许对该子资产单独重试，且其他子资产状态不被回滚

### Requirement: Persistence and Recovery
系统 SHALL 持久化工程、阶段与资产的状态与输出引用，并 SHALL 支持在进程/服务重启后从持久化状态与 `working_dir` 恢复执行。

#### Scenario: 重启后继续生成
- **WHEN** 系统重启且工程存在已生成的缓存文件（如 `story.txt`、`script.json`）
- **THEN** 系统 SHALL 识别这些产物并将对应阶段标记为 `COMPLETED`（或 `APPROVED`），以允许从下一个阶段继续

### Requirement: API Contract for Human-in-the-loop
系统 SHALL 提供可被前端/CLI 驱动的 API（例如 FastAPI），用于工程管理、阶段操作与资产操作。

#### Scenario: 触发阶段生成
- **WHEN** 客户端调用 `POST /projects/{project_id}/stages/{stage_name}/generate`
- **THEN** 系统 SHALL 启动生成任务并将阶段置为 `IN_PROGRESS`

#### Scenario: 提交编辑并确认阶段
- **WHEN** 客户端调用 `POST /projects/{project_id}/stages/{stage_name}/confirm` 并携带编辑后的内容
- **THEN** 系统 SHALL 保存编辑结果、将阶段置为 `APPROVED`，并触发下一阶段（如存在）

### Requirement: Backward Compatibility (Auto Mode)
系统 SHALL 提供默认的“自动通过”监督实现，使不启用监督时行为与当前流水线尽量一致。

#### Scenario: 不启用监督时不阻塞
- **WHEN** 以默认配置运行 Idea2Video
- **THEN** checkpoint SHALL 自动通过且流水线 SHALL 连续执行至最终视频生成
