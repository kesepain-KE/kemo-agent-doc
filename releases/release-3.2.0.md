# kemo-agent 3.2.0

## 这一版在解决什么

3.2.0 把工具层收回到一份模型工具契约：file、shell、network 与全部内置插件的参数和返回结构统一，模型可见的 Schema 描述精简到只留必要信息，嵌套超时设置与契约结果字段补齐。工具审批退为预留接口，执行路径不再按返回值拦截，也不捕获异常转成错误码。

执行侧新增根执行标识的贯通，工具执行与用量之间建立双向关联，并补齐重放决策表与回归测试。隐藏会话保留用量归因，只有清除换代时才解绑。CardStream 升级到 v13。

版本面为 `3.2.0`，`core`、`agents`、`plugins`、`web` 四个组件同步。配套网关基线为 `kemo-adapter-api 2.3.0`，线路协议继续使用 Kemo 2.0。记忆数据库仍为 schema v6。

## 工具契约收敛

第一批落地统一契约地基，file、shell、network 迁移到新的模型工具模型；随后 memory_manage、history_search、web_search、multimodal、subagent_dispatch、task_plan、task_time、graph 系列、creater 系列与 external_message 依次迁移。最后补齐简单工具契约：attach_media、时间、expand_call、市场、Todo、用户决策与条件等待。

契约结果字段与嵌套超时设置在这一版补齐，同时保持对发布 YAML 解析的兼容。模型可见的工具 Schema 描述做了精简，并补充统计记录与基线对比。

## 执行归因与用量

根执行标识贯通整条调用链，工具执行记录和用量记录互相可查。隐藏会话不再丢弃用量归因，会话报表按匿名汇总呈现，只有清除换代时才真正解绑。

CardStream v13 的迁移是增量式的：`usage_events` 补归因列，`usage_detach` 触发器重建后只在换代时清理。旧版本程序不能直接打开升级后的历史库。

## 网页、Shell 与能力市场

强制停止会话时保留持久后台 Shell；停止确认与后台 Shell 结果回执之间的竞态已消除；后台任务完成通知交付后的过期依赖快照问题已修复。网页端恢复运行控制与停止状态，背景图接受标准 8K 并保留像素保护。

能力市场安装代理获得完整权限并注入问卷答案。

## 安装与升级

Windows、Linux、npm 与 Docker 继续共用同一份应用 ZIP。Release 包含预构建前端，目标机不要求单独安装 Node；npm 通过 Release 资产直装，Docker 镜像内嵌同一份 ZIP。

本版涉及 CardStream v11 → v13 的迁移。升级前停止全部写进程，备份配置、用户目录、历史数据库及 WAL/SHM。源码更新器与 `deploy/` 是两套独立入口，不应交替管理同一安装。记忆 schema 仍为 v6，记忆控制水位须与库一起核验。

正式发布页：[GitHub Release v3.2.0](https://github.com/kesepain-KE/kemo-agent/releases/tag/v3.2.0)。安装与升级见[安装部署](/guide/installation)。
