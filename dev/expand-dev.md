# 拓展开发

拓展模块把外部数据和可选操控能力组织为标准目录。它可以位于全局、共享或用户层，但内置创建工具只创建 `shared` 或 `user` 作用域。

::: warning 2.0.0 起使用 module.yaml
旧 `expand.json` 清单自 2.0.0 起不再读取，框架不做自动迁移。已有模块需要把清单改写为 `module.yaml`；`module/panel.json`、`module/status.json` 和 `_runtime.json` 是运行协议或状态文件，继续使用 JSON。
:::

## 框架入口

```text
my_expand/
├── module.yaml
├── input_data.md
├── expand_control.md
├── data_update.py
├── start_expand.py
├── src/               # 可选，内部工程结构由模块决定
├── data/              # 可选
└── vendor_project/    # 可选，可保留完整开源项目
```

前五个文件是常见的框架入口，不是完整工程模板。模块可以自由添加任意文件和目录，也可以删除未启用能力对应的入口。框架只根据 `module.yaml` 读取或调用声明项，其他内部代码不会自动注册、注入或执行；也不会因为文件未出现在模板中就被拒绝或删除。

## module.yaml

```yaml
kind: expand
name: room_light
explain: 读取并控制房间灯光状态
input_open: true
input_file: input_data.md
health: 异常
update_script: data_update.py
control_open: true
control_script: start_expand.py
control_entry: expand_control.md
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `kind` | string | 固定为 `expand`，须与所在目录类型一致 |
| `name` | string | 非空，建议与目录名一致 |
| `explain` | string | 非空的一句话职责说明 |
| `input_open` | boolean | 是否允许状态数据进入 Prompt |
| `input_file` | string | 模块内 `.md` 数据文件 |
| `health` | string | 只能是 `正常` 或 `异常` |
| `update_script` | string | 模块内 `.py` 采集入口 |
| `control_open` | boolean | 是否开放操控能力 |
| `control_script` | string | 操控开启时必填，模块内 `.py` 操控入口 |
| `control_entry` | string | 模块内 `.md` 操作说明 |
| `recent_update` | string 或 null，可选 | 非空时为 `YYYY-MM-DD HH:MM:SS` |
| `ui` | object，可选 | `workspace` 指向模块内工作台 JSON |

清单由统一校验器处理：拒绝未知字段和重复键；数据或操控开启时对应文件必须存在，关闭时可省略；拓展至少开启数据或操控之一。采集、Prompt 数据和操控入口只接受模块直接子级文件名。路径不得是绝对路径、不得包含 `..`，不得经符号链接或目录联接跳出模块目录。无效模块进入诊断（含 `reason` 与 `field`），不影响其他模块。

`expand_control.md` 必须包含 `## 注入层` 与 `## 操作层` 两节：注入层内容可进入提示词并附真实操作说明路径；操作层逐项写清命令、参数、返回值、失败格式、权限和副作用，由智能体按需读取，不自动全部注入。

## 热加载

注册根目录后，每次查询都重新发现直接子目录并读取当前清单；新增、修改和删除模块无需重启宿主。定时采集下一次扫描使用新入口；操控与手动刷新每次启动独立子进程并读取最新源码，不复用旧字节码。正在执行的子进程按原有超时、取消和执行锁结束，文件更新不主动中断它。

## 采集入口

`data_update.py` 优先提供同步零参数 `update()`，兼容零参数 `main()`。函数内部可以直接采集小数据，也可以调用模块目录内的浏览器工程、设备 SDK、数据库、Markdown 处理器或第三方项目。返回 `False`、`{ "ok": false }`、失败状态或抛出异常均视为失败；入口必须在超时内自行结束，禁止无限循环、常驻线程或守护进程。

`input_data.md` 是面向 Prompt 的小型状态摘要，不是唯一数据存储。完整 JSON、CSV、HTML、图片、音视频和大型日志应保存在模块目录内部，并在摘要中给出按需读取线索。成功结果可以包含：

```json
{
  "ok": true,
  "resources": [
    { "path": "data/latest.json", "kind": "json", "label": "最新采集数据" }
  ]
}
```

资源路径必须位于模块目录内。框架只把受限索引写入运行状态，不复制正文，也不会自动注入大型文件。

新建模块初始为 `health: 异常` 且没有 `recent_update`；系统刷新器在首次成功后把健康状态设为 `正常` 并写入真实采集时间，失败时设为 `异常` 并保留上一次成功时间。健康为 `异常` 时数据保留，但注入时会在数据前写明警告和最近成功时间。

## 操控入口

启用 `control_open` 时，`start_expand.py` 提供统一入口：

```python
def execute(command: str, params: dict | None = None) -> dict:
    """返回结构化结果；成功与失败都必须有明确状态。"""
```

主智能体通过 `expand_call` 传入明确的 `scope`、模块名、命令和 JSON 参数。框架检查用户白名单、`control_open`、路径和符号链接后，通过 stdin 把请求交给隔离 Python 子进程，不使用 Shell 拼接；同一模块的自动采集、Web 手动刷新和操控串行执行，等待执行锁也计入本次超时。

大型结果先写到模块目录，再从返回值的 `artifacts` 数组声明：

```json
{
  "ok": true,
  "data": { "count": 2 },
  "state_changed": false,
  "artifacts": [
    { "path": "artifacts/report.pdf", "name": "设备报告.pdf", "kind": "file" }
  ]
}
```

框架会校验路径、文件类型、大小和媒体内容，再复制到当前用户 `download` 并返回安全资产描述。单次最多 32 个产物，单文件最多 512 MB，总计最多 1024 MB。操控结果直接属于当前工具调用，不经过 `input_data.md`。

若用户配置了非空 `plugins.whitelist`，须把 `expand_call` 加入插件白名单。子代理默认没有此能力，只有自身 `agent-config.json` 明确授权后才能执行具有外部副作用的拓展操作。

## 刷新和验证

创建工具会先在临时目录写完最小入口，再按真实运行时契约校验，失败则回滚。自动采集和操控都在隔离子进程运行并受超时限制；Windows 后台启动时由框架隐藏终端窗口，模块不需要自行设置终端参数。

框架在模块 `_runtime.json` 中分别记录最近一次 `update` 与 `control` 的状态、耗时、错误摘要、资源或产物数量。该文件由框架维护，模块不要自行覆盖。操控失败不会把 `health` 改为异常——一次命令参数错误不代表采集数据已失效。

::: tip 安全默认值
新模块的 `start_expand.py` 应默认明确返回未实现错误，不要伪造成功。清单、资源与产物路径必须留在模块目录内，也不能经过符号链接或目录联接。隔离子进程提供崩溃隔离、超时与进程树回收，不是权限沙箱，只能运行受信任代码。
:::

## 用户配置面板

拓展可以在自己目录旁挂 `module/panel.json`，网页端会据此在该拓展详情区生成一个「用户配置」页签，用来展示状态、修改配置和触发少量动作。

```text
my_expand/
├── module.yaml
├── input_data.md
├── expand_control.md
├── data_update.py
├── start_expand.py
└── module/                  # 可选，用户配置面板
    ├── panel.json           # 面板声明
    ├── panel.values.json    # 配置值，由框架读写
    ├── status.json          # 状态数据，由模块写入
    └── README.md
```

面板与 `input_data.md` 是**平行链路**：面板里的配置值和状态**不会自动进入提示词**、记忆、历史或知识库。只有模块自己更新原有数据文件，才可能按原规则影响提示词。

### 三种容器

| 容器 | 用途 |
|---|---|
| `status` | 只读展示，从 `status.json` 取值 |
| `config` | 读写配置，保存写入 `panel.values.json`，支持预设一键套用 |
| `action` | 触发动作；拓展走既有 `expand_call` 通道 |

输入字段支持 `string`、`number`、`boolean`、`enum`、`text`；状态展示支持 `text`、`badge`、`keyvalue`、`markdown`。未声明的 key、类型错误、超范围数字、非法枚举和必填缺失都会被拒绝；配置 key 与动作命令在面板内必须唯一。

### 密钥字段

标记为 masked 的字段可以明文保存在模块自己的值文件里，但接口与悬浮预览只返回「已设置 / 未设置」，明文不下发浏览器。保存时省略该字段会保留旧值，只有显式清空才会删除。密钥不得写入 `input_data.md`。

### 布局与边界

面板使用 12 列网格，卡片宽度四档（1/4、1/3、1/2、全宽），高度两档；内容溢出时在卡片内部滚动，悬停或键盘聚焦可查看完整预览。

面板完全由框架渲染，**不接受模块自带的 HTML、CSS、JavaScript、iframe 或事件处理器**。需要专属网页界面时使用 `ui.workspace` 声明模块工作台。面板只声明允许操作的命令，模块入口必须再次做权限与失败语义校验。

新增或修改 `panel.json` 无需重启后端，下一次打开面板或刷新页面即可生效。
