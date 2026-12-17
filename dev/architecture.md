# 项目架构

kemo-agent 是事件驱动的多用户运行时。Web、CLI、消息和 Cron 最终都经过 `run/engine.py` 的稳定公共门面，并复用统一 `RunEvent`。

## 主要目录

| 路径 | 职责 |
|---|---|
| `run/` | 稳定引擎门面、对话编排、上下文、历史、记忆、任务存储与运行时宿主 |
| `provider/` | Kemo 与 Chat Provider 适配 |
| `plugins/` | 可执行工具及其 `SKILL.md` 清单 |
| `agents/` | 内置子代理与受信任运行时 |
| `cron/` | 时间计算、任务执行和调度线程 |
| `message/` | 平台无关消息契约、身份、幂等和路由 |
| `web/` | Python API 与 React/Vite 前端 |
| `config/` | 全局配置和安全底线 |
| `users/` | 用户独立配置、历史、记忆、知识、任务和文件 |
| `runtime/` | 自动生成的 SQLite 结构化运行日志，不纳入 Git |
| `global_knowledge/` / `shared_knowledge/` | 分层知识 |
| `sense/` | 全局感知模块 |
| `expand/global/` / `expand/share/` | 全局与共享拓展 |
| `template/` | 用户、代理、技能、拓展、感知和任务骨架 |
| `update/` | 更新板块实现（update.py 的 4 板块：core / agents / plugins / web） |
| `events.py` | 统一运行事件类型定义（text_delta / tool_call_result / usage / error / done） |
| `tests/template_tests/` | 按资源类型拆分的创建结果入口/出口合同验收基准 |

## Web 后端分层

Web 后端按“应用装配—路由—领域服务—公共契约”组织，避免把全部 API、文件操作和业务规则集中在单个上帝模块中：

| 路径 | 职责 |
|---|---|
| `web/app.py` | 创建 FastAPI 应用、装配共享运行时并注册路由；保留聊天流等核心入口 |
| `web/app_factory.py` | 应用装配细节 |
| `web/auth.py` | Web 认证与会话签名 |
| `web/routes/` | 按 identity、sessions、files、modules、settings、tasks 等功能域声明 HTTP 路由 |
| `web/service.py` | 对外兼容门面、聊天相关核心服务和既有测试兼容入口 |
| `web/services/` | 文件、用户、知识、记忆、模块、技能、任务、运行状态、模块面板与产物校验和找回等领域实现 |
| `web/schemas.py` | Web 请求与响应的数据模型 |
| `web/errors.py` | Web 层稳定异常类型与错误边界 |
| `web/constants.py` | 上传、预览、技能归档等共享限制和类型映射 |

路由层只处理 HTTP 输入输出，领域服务不依赖具体页面。原有调用方仍可通过兼容门面工作，因此此次拆分不改变公开 API 路径。

前端上下文用量由 `web/frontend/src/utils/contextUsage.ts` 统一计算，顶栏、上下文抽屉与输入框共用容量选择和 Token 格式化规则。容量优先采用模型声明窗口，其次采用明确的总窗口输入预算，最后才使用配置兜底；快照来自全局配置时不会把配置容量误标为模型窗口。知识编辑器通过显式重新读取刷新正文，文件预览依赖路径、修改时间、大小和来源判断是否重读。

## 主调用链

```text
入口（Web / CLI / Message / Cron）
  → run/engine.py 稳定公共门面
  → 加载全局默认与用户配置
  → 获取会话锁并准备历史工作区
  → 组装 PromptBundle 与工具注册表
  → 选择上下文并按需摘要
  → Provider ↔ 工具循环
  → 提交 completed / cancelled / failed 终态
  → 成功轮次执行记忆加权与提取游标
```

`RuntimeHost` 统一托管 Web 之外的后台组件，包括 Cron、消息路由和维护调度。

## 运行模块职责

`run/engine.py` 只保留稳定公共门面，其余按职责拆成目录：

| 目录 | 职责 |
|---|---|
| `run/conversation/` | 对话编排：请求准备、主循环、Provider 交换、引导邮箱与终态提交 |
| `run/context/` | 上下文选择、压缩与摘要 |
| `run/history/` | 历史窗口、会话生命周期、检索索引与摘要调度 |
| `run/memory/` | 记忆候选、加权证据、碎片与晋升 |
| `run/retry/` | 统一的重试策略与恢复 |
| `run/agents/` | 子代理运行、队列与调度 |
| `run/tasks/` | 任务计划存储、校验与执行 |
| `run/scheduler/` | RuntimeHost、Cron、维护与巡检 |
| `run/tools/` | 工具执行、后台作业与执行看门狗 |
| `run/extensions/` | 拓展与感知运行时、附件与媒体路由 |
| `run/config/` | 提示词来源、用户与知识配置 |
| `run/infra/` | 原子写、进程管理、日志与命令行基础设施 |
| `run/long_task/` | 会话级长任务状态机 |

拆分不改变调用方入口，目的是让状态、上下文、记忆和终态提交各自保持清晰边界。

## 状态边界

用户级持久状态始终落在 `users/<name>/`。工具上下文只获得运行所需的 root、user、source、session 和超时等字段，不自动得到主对话历史。

## 领域内部拆分与公共入口（2.3.2）

`run/config`、`run/memory`、`run/tools` 保留原有包级公共符号，内部实现按职责拆分：

| 领域 | 内部实现 | 保留的边界 |
|---|---|---|
| `run/config` | `parsing.py` 负责 YAML/JSON/.env 解析与错误类型；`merge.py` 负责深合并、用户归属和全局保留策略 | `load_config` 及既有配置助手仍从 `run.config` 导出；Provider 与用户资源不因全局配置产生隐式回退 |
| `run/memory` | `rules.py` 管理分层、晋升与预算；`validation.py` 管理正文和文件名；`clock.py` 管理时间 | `MemoryStore`、规则和异常仍从 `run.memory` 导出；域内实现直接使用具体模块，不重新取回整个门面 |
| `run/tools` | `registry.py` 负责发现与授权；`arguments.py` 负责入参和时限；`process.py` 负责隔离进程与退出确认 | `ToolRegistry`、`execute_tool` 等仍从 `run.tools` 导出；真实回执、取消与诊断由入口编排 |

`run.modules` 导出 `module_path`，`natural_path_key` 与 `SystemCronLease` 归入 `run.infra`，避免模块发现、记忆维护反向依赖配置或对话运行时。配置和工具的延迟导出使用显式名称映射，不再为查找一个符号遍历加载整组模块。

### 依赖预算

`python -m tests.support.run_dependencies` 提供只读领域依赖报告，覆盖模块顶层、函数内和类型检查分支，并单独列出动态导入线索。同域、总门面和外部适配器不计入领域间边；移入函数不等于解除依赖。

`tests/core/contracts/run_cycles.yaml` 是经复核的存量成环预算，每项记录来源、目标、依赖层级、理由和退出条件。新增回流、隐藏成环或与记录不符的层级会被阻断；边或整个环消失时必须删除失效条目，不能用扫描结果自动覆盖清单。执行契约测试验证预算，标准与 Full 后端检查都会收集，不需要额外的图数据库或独立服务。

## 消息回执与撤回事务

消息幂等表位于每用户 `history/cards.sqlite3`。`MessageReceipts` 在 CardStream 连接事务中完成批量查重与认领、完成前缺键检查、状态更新与容量清理；`ProcessedMessageStore` 只保留用户锁、键归一化、终态校验和中断不重放规则。清理不删除 `processing` 记录。

Web 撤回通过 `expected_integration_id`、轮数和原始输入共同定位目标。目标卡片的前台 VIEW 与 Token 占用被撤下，RAW 和整合记录保留；纯附件消息允许空 `prompt`。附件在撤回前和发送前分别校验，编辑、重试与重新生成从初始消息继承附件及 SHA-256。

## CLI Cron 所有权

交互循环持有自己的 `_InteractiveCron`，不再把调度器状态挂在函数对象上。`CronScheduler.running` 只表示扫描线程存活；`fully_stopped` 还要求系统维护与用户任务清空。停止未完成时拒绝重启并提示继续等待。显式 `/cron-stop` 请求停止共享采集，退出或启动失败收尾只调用采集监护器的 `detach()`。

## 分级验收边界（2.3.2）

- Quick 是开发反馈；覆盖不全时返回 `feedback` 并列出需要 Full 的路径，不作为提交门禁。
- CI `scoped` 只用于白名单静态改动，保留实际后端证据，不启动无关的进程树、协议、模板、类型或压力作业。
- Standard 是日常验收；运行时代码继续执行核心、领域、停止、协议、模板、类型与可用的跨系统检查。
- 前端通过映射选择 Vitest related 与守卫测试；叶组件用指定测试，共享样式、删除和未映射模块回到全量前端测试。
- Full 才覆盖全部正式检查与可用的隔离分发验收，并作为发布资格依据。未知路径、调度器自身、共享基础设施、存储和权限改动保守升级 Full。

每个 CI 计划都要求有通过的后端证据，并拒绝失败、取消和计划外跳过；Standard、Scoped 或普通 main 绿灯不能替代 Full。
