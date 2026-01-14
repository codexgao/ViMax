# ViMax Agentic Video Generation 人工监管系统需求说明书（整理版）

> 说明：本文件由 [`supervision.md`](supervision.md) 内容整理而来，用于提升结构与可读性；不改变原始需求意图。

## 目录

- [1. 引言](#1-引言)
  - [1.1 项目背景](#11-项目背景)
  - [1.2 项目目标](#12-项目目标)
- [2. 功能需求](#2-功能需求)
  - [2.1 工程管理](#21-工程管理)
  - [2.2 人工监管阶段：通用状态与操作](#22-人工监管阶段通用状态与操作)
  - [2.3 监管节点与流程定义](#23-监管节点与流程定义)
- [3. API 设计（FastAPI）](#3-api-设计fastapi)
  - [3.1 工程管理 API](#31-工程管理-api)
  - [3.2 阶段通用操作 API](#32-阶段通用操作-api)
  - [3.3 特定资产操作 API](#33-特定资产操作-api)
- [4. 数据模型设计（数据库）](#4-数据模型设计数据库)
  - [4.1 projects 表](#41-projects-表)
  - [4.2 project_stages 表](#42-project_stages-表)
  - [4.3 stage_assets 表](#43-stage_assets-表)
- [5. 前后端交互与业务逻辑](#5-前后端交互与业务逻辑)

---

## 1. 引言

### 1.1 项目背景

ViMax 是一个多智能体视频生成系统，旨在将高层次的创意、小说或剧本自动化转换为多镜头视频。现有系统已具备较强的自动化生成能力，但在生成流程中引入**人工监管**（Human-in-the-loop）可以让用户对关键中间结果进行审查、编辑与决策，从而提升最终视频质量与用户满意度。

### 1.2 项目目标

在 ViMax 的 idea2video 流程中：

1. 引入明确的人工监管节点（每个阶段可查询状态、查看结果、编辑、重试与确认）。
2. 通过 API 接口实现前端用户与后端生成流程的交互，支持：
   - 阶段状态查询
   - 结果编辑
   - 重新生成
   - 确认与推进流程
3. 使用数据库持久化工程状态与生成资产信息，确保流程可追溯与可恢复。
4. 设计需与 ViMax 现有的检查点、缓存与可恢复性机制兼容。

---

## 2. 功能需求

### 2.1 工程管理

#### 2.1.1 新建工程

- 用户能够创建一个新的视频生成工程。
- 系统为每个工程分配唯一的 `project_id`。
- 系统为每个工程分配独立的 `working_dir`（以项目内 `.projects` 目录为根目录）。

#### 2.1.2 工程列表

- 用户能够查看所有工程列表。
- 列表至少包含：工程名称、总体状态、当前阶段。

#### 2.1.3 工程详情

- 用户能够查看特定工程的详细信息。
- 详情至少包含：
  - 所有阶段的进度与状态
  - 已生成内容（或资产列表）
  - 当前可执行操作（actions）

---

### 2.2 人工监管阶段：通用状态与操作

本系统将生成流程划分为多个阶段（Stage）。每个阶段遵循统一的状态机与通用操作。

#### 2.2.1 阶段状态（Stage Status）

| 状态 | 含义 | 典型 UI 表现 |
|---|---|---|
| `PENDING` | 等待前一阶段完成或被触发 | 展示“等待中” |
| `EDITING` | 内容可编辑（新工程初始状态；用户编辑已生成结果时也会进入） | 可编辑表单 |
| `IN_PROGRESS` | 生成任务执行中 | loading 占位卡片，按钮禁用 |
| `COMPLETED` | 生成任务完成，结果已保存，等待用户审查 | 展示结果（通常可编辑） |
| `APPROVED` | 用户确认阶段结果，允许进入下一阶段 | 展示结果（不可编辑） |
| `ERROR` | 阶段生成失败 | 展示错误信息，提供重试 |

#### 2.2.2 通用操作（Actions）

| 操作 | 适用状态（建议） | 行为与状态变更 |
|---|---|---|
| 确认（Confirm） | `COMPLETED` / `EDITING` | 将阶段置为 `APPROVED`；如在 `EDITING` 修改过内容则保存；并自动触发下一阶段 |
| 重新生成（Regenerate） | `COMPLETED` / `ERROR` | 重新启动当前阶段生成，阶段变为 `IN_PROGRESS` |

> 备注：`IN_PROGRESS` 状态下应禁用“确认/重新生成”等会改变执行流的操作，避免并发冲突。

---

### 2.3 监管节点与流程定义

下述各阶段按 idea2video 典型链路顺序排列。除特别说明外，均遵循 [2.2](#22-人工监管阶段通用状态与操作) 的通用状态与操作。

#### 2.3.1 用户输入（User Input）

- **状态**：`EDITING`（初始）、`APPROVED`
- **编辑字段**：`idea`、`user_requirement`、`style`
- **交互**：
  - `EDITING`：可编辑，提供“确认”。点击确认后进入 `APPROVED`，并自动触发“生成故事”。
  - `APPROVED`：不可编辑，无可执行动作。

#### 2.3.2 生成故事（Story Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面**：
  - `PENDING`：等待前置节点完成。
  - `IN_PROGRESS`：loading，占位卡片；“重新生成/确认”禁用。
  - `COMPLETED`：展示故事内容（可编辑）；可“重新生成/确认”。确认后进入 `APPROVED` 并触发“角色信息提取”。
  - `ERROR`：展示错误信息；仅允许“重新生成”（确认禁用）。
  - `APPROVED`：展示故事内容（不可编辑）。

#### 2.3.3 角色信息提取（Character Extraction）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面/动作**与“生成故事”同构：
  - `COMPLETED`：展示角色信息（可编辑）；可“重新生成/确认”。确认后触发“角色肖像生成”。

#### 2.3.4 角色肖像生成（Character Portrait Generation）

该阶段涉及多个子资产（每个角色多个肖像）。

- **单个角色肖像状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`
- **单个角色肖像 UI**：
  - `PENDING`：占位卡片。
  - `IN_PROGRESS`：占位卡片 + loading。
  - `COMPLETED`：肖像图片 + 提示词（prompt）+ 参考图（如有，均可编辑）。
- **单个角色肖像动作**：`生成`、`重新生成`

- **总体阶段状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **总体阶段 UI**：
  - `IN_PROGRESS`：多个角色卡片，显示各自状态。
  - `COMPLETED`：所有子任务完成后，展示全部结果卡片。
- **总体阶段动作**：当所有子资产均为 `COMPLETED` 时显示“确认”。确认后进入 `APPROVED` 并触发“场景剧本生成”。

#### 2.3.5 场景剧本生成（Scene Script Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：场景剧本（可编辑）。
- **动作**：`重新生成`、`确认`；确认后触发“分镜生成”。

#### 2.3.6 分镜生成（Storyboard Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：分镜信息（可编辑）。
- **动作**：`重新生成`、`确认`；确认后触发“镜头详情生成”。

#### 2.3.7 镜头详情生成（Shot Detail Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：镜头详情（可编辑）。
- **动作**：`重新生成`、`确认`；确认后触发“镜头关系树生成”。

#### 2.3.8 镜头关系树生成（Shot Relation Tree Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：镜头关系树详情（可编辑）。
- **动作**：`重新生成`、`确认`；确认后触发“首尾帧+过渡视频+镜头视频生成”。

#### 2.3.9 首尾帧 + 过渡视频 + 镜头视频生成（Multi-Asset Generation）

该阶段涉及多个子资产（每个镜头包含首帧、尾帧、过渡视频、最终镜头视频）。

- **单个资产状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`
- **单个资产 UI**：
  - `PENDING`：展示该资源生成用到的输入（可编辑）。
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：输入 + 生成结果（可编辑）。
- **单个资产动作**：`生成`、`重新生成`

- **总体阶段状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`、`APPROVED`
- **总体阶段 UI**：
  - `IN_PROGRESS`：展示所有待生成资源及其依赖关系。
  - `COMPLETED`：展示所有生成的资源及其依赖关系。
- **总体阶段动作**：当所有子资产均为 `COMPLETED` 时显示“确认”。确认后进入 `APPROVED` 并触发“视频拼接”。

#### 2.3.10 视频拼接（Video Concatenation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：生成的视频内容（不可编辑）。
- **动作**：`下载`
- **触发**：本阶段完成后，自动触发“最终视频生成”。

#### 2.3.11 最终视频生成（Final Video Generation）

- **状态**：`PENDING`、`IN_PROGRESS`、`COMPLETED`、`ERROR`
- **界面**：
  - `IN_PROGRESS`：loading。
  - `COMPLETED`：生成的视频内容（不可编辑）。
- **动作**：`下载`

---

## 3. API 设计（FastAPI）

所有 API 端点围绕 `/projects` 资源设计。

### 3.1 工程管理 API

- `POST /projects`：创建新工程
  - 请求：`project_name: Optional[str]`
  - 响应：`{"project_id": "uuid", "initial_stage": "User Input", "initial_status": "Editing"}`

- `GET /projects`：获取工程列表
  - 响应：`List[ProjectSummary]`

- `GET /projects/{project_id}`：获取工程详情
  - 响应：`ProjectDetail`，包含：
    - `overall_status`
    - `stages` 列表（每个阶段包含：`stage_name`、`status`、`output_data` / `sub_assets`、`actions` 等）

### 3.2 阶段通用操作 API

- `POST /projects/{project_id}/stages/{stage_name}/generate`：触发/重新生成指定阶段
  - 请求：`force_regenerate: bool = False`，`params: Optional[Dict] = None`
  - 响应：`{"message": "Stage generation initiated.", "stage_status": "In Progress"}`

- `POST /projects/{project_id}/stages/{stage_name}/confirm`：确认指定阶段结果，并触发下一阶段
  - 请求：`content: Optional[str] = None`（用户编辑后的内容）
  - 响应：`{"message": "Stage APPROVED, next stage initiated.", "new_project_status": "Next Stage In Progress"}`

### 3.3 特定资产操作 API

- `POST /projects/{project_id}/characters/{character_id}/portrait/{portrait_type}/generate`
  - 说明：触发单个角色肖像生成/重新生成
  - 请求：`prompt_override: Optional[str] = None`，`style_override: Optional[str] = None`
  - 响应：`{"message": "Character portrait generation initiated.", "status": "In Progress"}`

- `POST /projects/{project_id}/shots/{shot_id}/frames/{frame_type}/generate`
  - 说明：触发单个镜头帧生成/重新生成
  - 请求：`prompt_override: Optional[str] = None` 等
  - 响应：`{"message": "Frame generation initiated.", "status": "In Progress"}`

- `POST /projects/{project_id}/shots/{shot_id}/transition-video/generate`
  - 说明：触发单个过渡视频生成/重新生成
  - 请求：`prompt_override: Optional[str] = None` 等
  - 响应：`{"message": "Transition video generation initiated.", "status": "In Progress"}`

- `POST /projects/{project_id}/shots/{shot_id}/video/generate`
  - 说明：触发单个镜头视频生成/重新生成
  - 请求：`prompt_override: Optional[str] = None` 等
  - 响应：`{"message": "Shot video generation initiated.", "status": "In Progress"}`

- `POST /projects/{project_id}/final-video/concatenate`
  - 说明：触发最终视频拼接
  - 响应：`{"message": "Final video concatenation initiated.", "status": "In Progress"}`

- `GET /projects/{project_id}/final-video/download`
  - 说明：下载最终视频
  - 响应：视频文件流

- `GET /projects/{project_id}/assets/{asset_id}/download`
  - 说明：下载特定资产文件
  - 响应：文件流

---

## 4. 数据模型设计（数据库）

### 4.1 projects 表

用于存储工程级别的基本信息与总体状态。

| 字段名 | 类型 | 约束 | 备注 |
|---|---|---|---|
| `id` | UUID / VARCHAR | PRIMARY KEY | 工程唯一标识（`project_id`） |
| `name` | VARCHAR(255) | NOT NULL | 工程名称（用户自定义） |
| `created_at` | TIMESTAMP | NOT NULL | 创建时间 |
| `updated_at` | TIMESTAMP | NOT NULL | 最后更新时间 |
| `current_stage_id` | UUID / VARCHAR | FOREIGN KEY | 指向 `project_stages.id` |
| `status` | VARCHAR(50) | NOT NULL | 工程总体状态（如 `EDITING` / `ERROR` / `COMPLETED`） |
| `idea` | TEXT | NULLABLE | 用户输入创意 |
| `user_requirement` | TEXT | NULLABLE | 用户特别要求 |
| `style` | VARCHAR(100) | NULLABLE | 用户输入风格 |
| `root_working_dir` | VARCHAR(512) | NOT NULL | 工程根工作目录（如 `projects/<project_id>/`） |

### 4.2 project_stages 表

用于存储每个工程的各生成阶段详情与状态。

| 字段名 | 类型 | 约束 | 备注 |
|---|---|---|---|
| `id` | UUID / VARCHAR | PRIMARY KEY | 阶段唯一标识 |
| `project_id` | UUID / VARCHAR | FOREIGN KEY | 所属工程 ID |
| `stage_name` | VARCHAR(100) | NOT NULL | 阶段名称（如“用户输入/生成故事/角色肖像生成”） |
| `order_index` | INTEGER | NOT NULL | 阶段顺序 |
| `status` | VARCHAR(50) | NOT NULL | `PENDING` / `EDITING` / `IN_PROGRESS` / `COMPLETED` / `ERROR` / `APPROVED` |
| `output_data_path` | TEXT | NULLABLE | 阶段主输出数据文件路径 |
| `error_message` | TEXT | NULLABLE | 错误信息 |
| `start_time` | TIMESTAMP | NULLABLE | 开始时间 |
| `end_time` | TIMESTAMP | NULLABLE | 结束时间 |
| `editable_content` | TEXT | NULLABLE | `COMPLETED` 后可编辑内容（用于待确认保存） |

### 4.3 stage_assets 表

用于存储阶段生成的具体资产（尤其适用于生成多个子资产的阶段）。

| 字段名 | 类型 | 约束 | 备注 |
|---|---|---|---|
| `id` | UUID / VARCHAR | PRIMARY KEY | 资产唯一标识 |
| `project_id` | UUID / VARCHAR | FOREIGN KEY | 所属工程 ID |
| `stage_id` | UUID / VARCHAR | FOREIGN KEY | 所属阶段 ID |
| `asset_type` | VARCHAR(100) | NOT NULL | 资产类型（如 `character_portrait_front` / `first_frame`） |
| `asset_identifier` | VARCHAR(255) | NOT NULL | 阶段内唯一标识（如 `character_1_Alice_front` / `shot_0_ff`） |
| `file_path` | VARCHAR(512) | NOT NULL | 资产路径（相对或绝对） |
| `status` | VARCHAR(50) | NOT NULL | `PENDING` / `IN_PROGRESS` / `COMPLETED` / `ERROR` |
| `prompt_used` | TEXT | NULLABLE | 生成提示词 |
| `reference_images` | JSONB | NULLABLE | 参考图路径列表 |
| `error_message` | TEXT | NULLABLE | 错误信息 |
| `created_at` | TIMESTAMP | NOT NULL | 创建时间 |
| `updated_at` | TIMESTAMP | NOT NULL | 最后更新时间 |

---

## 5. 前后端交互与业务逻辑

### 5.1 前端职责

前端根据后端工程详情数据动态渲染 UI：

- 基于 `stages` 列表及其 `status`、`actions`、`output_data` / `assets` 渲染阶段卡片
- 在允许的状态下提供：编辑、确认、重新生成、单资产生成等操作入口

### 5.2 后端职责

后端负责状态机流转与任务调度：

1. 管理工程与阶段状态流转，确保业务逻辑正确。
2. 处理 API 请求，并调用 ViMax 内部管道或抽象生成函数。
3. 复用 ViMax 既有的异步处理、速率限制与重试机制，确保外部 AI 服务调用稳定。
4. 当某阶段从 `COMPLETED` 被用户“确认”进入 `APPROVED` 后，自动触发下一阶段的生成任务。

