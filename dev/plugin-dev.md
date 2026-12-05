# 插件开发

插件是 kemo-agent 中唯一能够向 Provider 注册真实可执行工具的扩展类型。每个插件位于 `plugins/<name>/`，2.0.0 起由 `plugin.yaml` 声明工具合同，`SKILL.md` 提供发现摘要与使用说明。

::: warning 2.0.0 起使用 plugin.yaml
旧版把工具 JSON 写在 `SKILL.md` 的 `## Tool` 段内的方式已废弃。工具元数据统一由 `plugin.yaml` 承载；`SKILL.md` 只保留人类与智能体可读的说明，不再注册工具。
:::

## 目录结构

```text
plugins/my_tool/
├── plugin.yaml
├── SKILL.md
├── tool.py
├── src/           # 可选
├── references/    # 可选
└── assets/        # 可选
```

目录只规定清单和清单声明的入口，不限制实现规模。插件既可以是单文件工具，也可以包含完整 Python 包、协议定义、静态资源和第三方工程；只有 `plugin.yaml` 的 `entrypoint` 会被工具注册器调用。

## plugin.yaml 清单

```yaml
name: my_tool
description: 完成一项明确操作
input_schema:
  type: object
  properties:
    value:
      type: string
  required:
    - value
  additionalProperties: false
version: 1.0.0
enabled: true
entrypoint: tool.py:run
permission: read
origin: builtin
```

必填字段是 `name`、`description`、`input_schema`、`version`、`enabled`、`entrypoint`。`input_schema.type` 必须为 `object`；入口必须使用同目录 `file.py:function`，不能路径逃逸。

### 权限类别

每个插件声明自己的权限类别 `permission`：`read`、`write`、`delete` 或 `external`。该元数据在本地校验与拦截，不发送给 Provider：

- 用户可在 `plugins.permissions` 收窄可用类别，留空表示全部开启；
- 子代理清单可在 `tools.plugins.permissions` 进一步限定；
- 子代理声明显式插件白名单时，改名或未知工具会让启动校验直接失败，而不是静默跳过。

`origin: user` 的用户自建插件按归属规则保留：发布打包排除该目录，独立部署不覆盖、不删除这些文件。插件元数据读取失败时明确中止，不会降级成可覆盖的内置插件。

## 实现入口

```python
def run(value: str, **context):
    return {"ok": True, "value": value}
```

参数会先按 JSON Schema 校验。执行受有效工具超时、最大迭代数、连续相同调用限制和取消信号控制。

## 超时与取消

- `argument_or_default`：普通插件应使用此默认策略。Schema 声明且调用显式提供有效 `timeout` 时采用该值，否则采用全局 `tools.timeout`。
- `agent_runtime`：仅适合本身负责调度子代理整体运行的工具，以 `agent_runtime.default_timeout` 为外层期限。普通插件不应借此绕开工具超时。
- 运行时会在 `context["tool_timeout"]` 中提供最终期限，并在 `context["cancel_event"]` 中提供工具专属取消信号。长循环、阻塞轮询和子进程等待应定期检查取消状态并主动清理。

Python 线程无法安全强杀，因此超时看门狗不能替代插件自己的可取消设计。

::: warning 命名一致性
插件目录名、`plugin.yaml` 的 `name` 和 `SKILL.md` 一级标题应保持一致。共享技能与用户技能即使包含 `## Tool`，也不会注册真实工具。
:::
