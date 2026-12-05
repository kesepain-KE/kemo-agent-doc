# 感知开发

感知模块只做“采集 → 注入”的单向数据流，适合时间、设备或环境状态。需要执行外部操控时应使用拓展模块。

::: warning 2.0.0 起使用 module.yaml
旧 `sense.json` 清单自 2.0.0 起不再读取，框架不做自动迁移。已有模块需要把清单改写为 `module.yaml`，与拓展共用同一套清单校验器。
:::

## 框架入口

```text
sense/my_sense/
├── module.yaml
├── sense.md
├── data_update.py
└── internal/           # 可选，任意内部工程
```

这三个文件只是框架入口。模块内部可以自由增加任意层级、依赖包装、设备 SDK 或完整项目；框架不会自动执行未在 `module.yaml` 声明的文件。极小感知也不必为了模板额外拆分模块。

## module.yaml

```yaml
kind: sense
name: system_health
explain: 当前系统资源状态
input_open: true
input_file: sense.md
health: 异常
update_script: data_update.py
control_open: false
```

| 字段 | 规则 |
|---|---|
| `kind` | 固定为 `sense` |
| `name` | 非空模块名，建议与目录名一致 |
| `explain` | 非空的一句话职责说明 |
| `input_open` | 布尔值；关闭时不注入数据 |
| `input_file` | 模块内 `.md` 文件名，注入开启时必填且文件必须存在 |
| `recent_update` | 可省略或为 null，非空时为 `YYYY-MM-DD HH:MM:SS` |
| `health` | 只能是 `正常` 或 `异常` |
| `update_script` | 模块内 `.py` 文件名 |
| `control_open` | 固定为 false；感知不提供操控接口 |

清单拒绝未知字段；文件引用不得逃逸模块目录，不得经符号链接或目录联接跳出；单个模块损坏只进入诊断，不影响其他模块。刷新频率由全局 `task_cron_system.sense_update_rate` 统一声明，模块清单不保存调度频率字段。

## 注入规则

只有 `health == "正常"` 的模块会把 `input_file` 内容注入：

```text
[模块名]
感知数据正文
```

健康为 `异常` 时保留数据，并在数据前写明警告和最近成功时间，不把旧观测当作当前事实。刷新脚本运行在独立子进程中，受 `task_cron_system.module_update_timeout` 限制。感知数据可能对所有启用该模块的用户可见，因此不要写入单用户私有信息或凭据。

刷新入口优先提供零参数 `update()`，兼容零参数 `main()`；返回 `False`、`{ "ok": false }`、失败状态或抛出异常均视为失败。内部可以采集任意来源，但 `sense.md` 应只保留适合直接进入 Prompt 的紧凑文本；大型原始内容放在模块内部，由摘要提供按需读取线索。独立子进程负责期限和进程树回收，不构成文件或网络权限沙箱。

模块新增、修改和删除无需重启宿主，下一次扫描即生效（热加载）。

::: warning 全局作用域
当前感知只有 `sense/` 全局层。用户和共享范围的双向能力请建为拓展模块。
:::

## 用户配置面板

感知模块同样可以在目录旁挂 `module/panel.json`，在模块详情中生成用户配置区。与拓展相比有两点差异：

- **位置**：感知面板出现在选中模块的详情里，位于采集信息与提示词注入片段下方；
- **能力**：感知没有操控通道，面板中的动作只允许触发框架内置的刷新。

面板与 `sense.md` 是平行链路，面板里的值不会自动进入感知注入；容器、字段类型、密钥处理、布局与渲染边界与拓展一致，见[拓展开发](/dev/expand-dev)的「用户配置面板」。
