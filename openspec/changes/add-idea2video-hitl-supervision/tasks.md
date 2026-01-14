## 1. Proposal Acceptance Gate
- [ ] 1.1 与维护者确认：监督能力的交互形态（仅 REST/也支持文件信号/是否需要 Web UI）
- [ ] 1.2 与维护者确认：阶段粒度（Idea2Video 仅到 scene 脚本？还是细化到 Script2Video 的镜头资产？）

## 2. Core Data Model & State Machine
- [ ] 2.1 定义 `StageStatus` / `Action` / `StageName` 枚举与序列化格式
- [ ] 2.2 定义 `Project`、`ProjectStage`、`StageAsset` 数据模型与存储接口（SQLite 优先，提供内存实现用于开发）
- [ ] 2.3 定义状态迁移规则与并发控制（禁止 `IN_PROGRESS` 时 confirm/regenerate）

## 3. Supervision Integration Layer
- [ ] 3.1 新增 `Supervisor` 接口：`checkpoint(stage, payload)` / `update_asset(...)` / `request_action(...)`
- [ ] 3.2 提供 `AutoSupervisor`（默认直接 APPROVE/继续运行）
- [ ] 3.3 提供 `ApiBackedSupervisor`（通过 DB+API 驱动等待/确认）

## 4. Pipeline Instrumentation
- [ ] 4.1 在 [`Idea2VideoPipeline.__call__()`](../../pipelines/idea2video_pipeline.py:262) 的关键步骤插入 checkpoint（故事/角色/立绘/scene 脚本/拼接）
- [ ] 4.2 在 [`Script2VideoPipeline.__call__()`](../../pipelines/script2video_pipeline.py:127) 的关键步骤插入 checkpoint（storyboard/shot_description/frames/videos/final concat）
- [ ] 4.3 将现有落盘缓存文件映射为 stage 输出（例如 `story.txt`、`characters.json`、`script.json`、`shots/*`）

## 5. API Service (FastAPI)
- [ ] 5.1 实现工程管理 API：create/list/detail
- [ ] 5.2 实现阶段通用操作 API：generate/confirm
- [ ] 5.3 实现单资产操作 API：角色立绘/帧/视频重试与下载
- [ ] 5.4 实现 SSE/WebSocket（可选）：推送阶段状态变更

## 6. Reliability & Security
- [ ] 6.1 审计记录：谁在何时确认/编辑/触发重试
- [ ] 6.2 幂等与恢复：服务重启后可从 DB + `working_dir` 恢复
- [ ] 6.3 基础鉴权（可选）：API token 或本地模式限制

## 7. Documentation
- [ ] 7.1 增补 README：如何以“自动模式/监督模式”运行
- [ ] 7.2 增补示例：一个完整 project 的阶段流转与 API 调用

