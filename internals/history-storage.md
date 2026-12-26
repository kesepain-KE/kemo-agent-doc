# 历史存储

从 `v0.10.0` 起，历史正文和会话状态使用每用户独立的 SQLite 数据库。2.0.0 起统一为 CardStream，路径为：

```text
users/<user>/history/cards.sqlite3
```

3.1.0 使用 CardStream schema v11。数据库启用 WAL、外键检查和 busy timeout；业务写入使用 `synchronous=FULL`，运行期只读查询连接用于减少长会话锁竞争。旧式 `history.sqlite3` 与历史窗口不作为新版运行合同，也不会自动导入。

请求级 Token 用量保存在独立的 `users/<user>/runtime/token_usage.sqlite3`，schema v1；没有所属会话的独立任务也进入该库，不因此创建或迁移主历史库。两份库都应按同一用户备份和恢复。

## 数据表

| 表 | 内容 |
|---|---|
| `card_sessions` | source/session 身份、generation、生命周期、分页 seq 与活跃 Token 水位 |
| `context_cards` | 不可变 RAW 与可变 VIEW，保存用户正文、智能体正文、工具调用和工具结果 |
| `card_integrations` | 一次输入整合的运行态、回执水位、模型请求占用与终态 |
| `card_request_diagnostics` | 按整合保存的 zlib 压缩请求诊断，不进入普通历史列表 |
| `card_native_checkpoints`、`card_reasoning_batches` | 原生续接检查点与推理批次 |
| `card_tool_executions` | 工具调用身份、执行状态与最后结果位置 |
| `card_text_fts` | RAW 正文的 FTS 检索索引 |

VIEW 与 RAW 完全相同时使用 `view_uses_raw` 引用，不重复保存正文。删除或清空只失活前台 VIEW 与身份，不删除 RAW；迟到写入不能复活旧身份。

## 查询与整理

Web 历史按 `integration_id` 与 `seq` 从 RAW 分页投影。标题、摘要、正文和工具轨迹检索在 SQLite 内完成，列表与状态刷新避免读取无关大 JSON。

`run.cards.optimize` 可对停写后的历史副本做只读整理：先备份，再压缩重复副本，并校验逻辑摘要、完整性、外键和 FTS。`final` 模式用于停机后的最终核验，不替换活动数据库，也不自动 VACUUM。

## 恢复和备份

v9、v10 及更早库首次普通打开时会先备份再事务迁移到 v11，旧正文不批量改写。v9/v10 会补齐引用字段、诊断表和计量结构；旧整合仅按已有登记回填一次历史估算，不从正文推算缺失请求。旧版程序不能直接打开已升级数据库；回滚必须使用匹配时间点的完整备份，不能只降程序或恢复部分库。

运行中备份应使用 SQLite backup API。若使用普通文件复制，必须先停止框架，并同时处理 `cards.sqlite3`、`cards.sqlite3-wal` 和 `cards.sqlite3-shm`。记忆数据库还必须与 `improve/memory.control` 控制水位一起备份和恢复。
