# 接入 Kemo Gateway

[Kemo Gateway](https://github.com/kesepain-KE/kemo-adapter-api) 是 `provider.type=kemo` 对应的原生模型网关，当前版本 `2.3.0`。它把不同厂商的鉴权、请求格式、流式事件、工具调用、错误和 Token 计量统一封装在内置适配器与高级插件中；kemo-agent 只面对 Kemo Protocol `2.0`。

本页只说明 **kemo-agent 如何连接网关**。网关部署、连接管理和完整公开协议以
[网关 README](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/README.md)、
[公开 API 文档](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/api.md) 与
[智能体操作指南](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/agent/_doc/README.md) 为准。

## 调用关系

```text
kemo-agent
  ├─ GET  /model/models?task=llm              获取当前密钥可用模型
  ├─ GET  <catalog.capabilities_url>           读取所选模型能力
  │          └─ /model/capabilities?model=...  旧路径兼容
  └─ POST /model/responses                    文本、流式与工具调用
              │
              ▼
       Kemo Gateway（gateway/ 运行时）
              │
              ▼
  内置适配器 / 高级插件 / Kemo 上游          厂商私有协议与计量
```

kemo-agent 负责组织多轮输入、执行本地工具并把工具结果送入下一次模型请求。网关和厂商适配器只负责声明与翻译工具调用，不会替智能体执行工具。

网关 2.x 的配置统一为 `gateway.yaml`（参考 `gateway.yaml.example`），网页控制台与智能体使用同一份配置。模型目录由 catalog 子包管理，调用密钥与权限由 access 子包管理；上游连接集中维护提供商地址、密钥与附加参数，六十余家提供商预置模板开箱可用。高级插件可以把已授权的本机 CLI、账号或其他模型来源接入同一模型目录；其他 Kemo 2.0 网关或归档 1.0 服务也可以作为上游导入能力。

## 总览与请求趋势

总览先加载请求次数、Token 总量、缓存命中率和成功率，再加载默认 26 周的请求趋势。页面可见时每 60 秒依次刷新控制台状态、统计卡片和当前时段；刷新期间保留已显示的数据，固定历史时段不自动刷新。

趋势聚合结果在网关进程内短暂复用，同一范围的并发请求共用一次计算。缓存到期后先检查是否有新的业务调用，没有变化时不再扫描历史用量正文；点击“刷新”会主动重新查询所选时段。统计仍直接基于持久化 Attempt，重试分别计数，模型测试和能力探测不计入业务趋势。

## 连接前提

连接前至少确认：

1. Kemo Gateway 已启动，且模型目录中存在至少一个已启用、可用的 LLM 模型；
2. 使用的是网关 **模型调用密钥**，并具有 `model:invoke` 或 `owner` scope；
3. 密钥的 `allowed_models` 白名单允许目标模型；
4. kemo-agent 能访问网关的协议根地址；
5. 模型名来自网关模型目录，而不是直接填写厂商原始模型名。

::: warning 三类凭据不能混用
网关模型调用密钥、网关 Web 管理凭据和 `STATUS_TOKEN` 用途不同。kemo-agent 的
`provider.api_key` / `KEMO_API_KEY` 必须填写模型调用密钥，不能填写 Web Token 或状态 Token。
:::

## Base URL

当前 Kemo Gateway 默认监听 `http://127.0.0.1:7531`。kemo-agent 仍保留
`http://127.0.0.1:8741` 作为历史内置兜底值，因此接入当前网关时应显式配置：

```dotenv
KEMO_BASE_URL=http://127.0.0.1:7531
```

这里必须填写 **协议根地址**：

- 正确：`http://127.0.0.1:7531`
- 正确：`https://gateway.example.com`
- 错误：`http://127.0.0.1:7531/v1`
- 错误：`http://127.0.0.1:7531/model/responses`

kemo-agent 会自行追加 `/model/models`、`/model/capabilities` 和 `/model/responses`。Kemo 模式不会像 `chat` 模式一样自动补全 `/v1`。

如果网关部署在另一台设备、容器或反向代理后，`127.0.0.1` 指向的是 kemo-agent 自己所在的环境，必须改成 kemo-agent 实际可访问的网关地址。网关控制台显示的外部地址只用于帮助复制，不会替 kemo-agent 自动修改配置。

## 推荐配置

### 使用环境变量保存密钥

在 kemo-agent 的 `.env` 中填写：

```dotenv
KEMO_API_KEY=replace-with-your-gateway-key
KEMO_BASE_URL=http://127.0.0.1:7531
KEMO_MODEL=deepseek-deepseek-v4-flash
```

不要把包含真实密钥的 `.env` 提交到 Git。

### 用户 Provider 配置

`users/<name>/user_config.yaml` 中的配置示例（2.0.0 起用户配置使用 YAML，旧 `user_config.json` 不再读取）：

```yaml
provider:
  type: kemo
  base_url: http://127.0.0.1:7531
  api_key: ""
  api_key_env: KEMO_API_KEY
  model: deepseek-deepseek-v4-flash
  stream: true
  reasoning_effort: medium
  input_modalities:
    - text
```

用户配置中的 `api_key` 优先级高于 `api_key_env`。留空并通过 `.env` 提供密钥通常更不容易误提交。`model` 必须使用网关公开模型名（通常为 `<连接标识>-<厂商原始模型名>`，以模型目录实际返回为准）。

## 保存配置与获取模型

kemo-agent 不会在任意草稿状态下探测外部地址。Web 设置页只有同时满足以下条件才拉取模型：

1. Provider 配置已经成功保存到当前用户配置；
2. 已保存的 `provider.type` 为 `kemo`；
3. Base URL 和 API Key 可以解析；
4. 网关鉴权成功，并返回有效的 Kemo 模型目录。

随后框架请求：

```http
GET /model/models?task=llm
Authorization: Bearer <gateway-key>
X-Kemo-Protocol-Version: 2.0
```

结果是当前密钥视角的可用模型，会同时受到以下条件影响：

- 密钥 `allowed_models` 白名单；
- `model:invoke` / `owner` scope；
- 连接和模型的全局启停状态；
- 上游的真实能力声明。

因此“网关注册了模型”不代表每个密钥都能看到它。`chat` 模式、未保存配置、凭据缺失、鉴权失败或响应协议无效时，框架一律不拉取模型，也不会退回未经验证的静态列表。

## 动态思考能力

模型目录中的每个 LLM 条目可以提供自己的 `capabilities_url`。kemo-agent 优先访问该地址，并校验它仍与已配置的网关同源，避免把 Bearer 密钥发送到目录声明的外部地址；目录未提供时才使用旧接口：

```http
GET /model/capabilities?model=<model>
Authorization: Bearer <gateway-key>
X-Kemo-Protocol-Version: 2.0
```

响应的 `reasoning.supported` 和 `reasoning.efforts` 决定界面实际显示哪些思考档位。客户端只提交用户选择的 Kemo 逻辑档位，实际到厂商档位的转换由网关适配器完成。网关 2.1.0 的能力探测会单独验证指定工具选择，并以更长预算核对推理档位；responses 适配器按连接配置映射推理档位并支持 thinking 风格，anthropic-messages 支持 json_schema 结构化输出。

模型不支持推理时，主对话和子代理都不会发送 `reasoning`；能力接口失败且没有历史成功缓存时也不会假定模型支持固定五档。能力声明表示协议能力，不代表上游此刻一定可达，实时 400、限流和网络错误仍应按调用故障排查。

## 文本、流式和工具调用

选择模型后，kemo-agent 使用 `POST /model/responses`，并发送 Kemo Protocol `2.0`、Bearer 鉴权、`Idempotency-Key` 和请求 ID。普通文本、SSE 流式、推理档位或工具调用能否使用，最终取决于目标连接对该模型的真实声明与实现。

工具调用链路为：

```text
模型返回 tool_call
  → 网关转换为 Kemo 工具事件
  → kemo-agent 校验并执行本地插件工具
  → kemo-agent 将 tool_result 送入下一次模型请求
  → 模型继续回答
```

网关不执行工具；kemo-agent 也不会绕过网关能力声明猜测模型支持工具。

### 2.3.0 的工具续接与传输修复

网关 2.3.0 收紧工具调用的续接合同：原生调用 ID 或名称缺失、重复，或已发布参数片段后身份发生变化，都会明确拒绝，不再生成可执行的半截工具调用。输出被截断或终态不完整时，不会发布 `tool_call.completed`；空白正文、只有推理摘要或缺失工具调用的响应也不再误判为成功完成。

对声明支持推理内容回放的单一路由，网关可按目录版本绑定推理与工具续接上下文；路由、凭据或调用方变化时拒绝沿用旧作用域，不跨会话、客户端或模型静默重放。

上游 SSE 解析按单个事件限制体积，正确处理跨 HTTP 分片的 CR/LF 分隔符、多事件合并和注释心跳，避免把分片边界误判为截断或超限。Kemo 对外协议仍为 `2.0`。

## 凭据冷却与路由

网关 2.1.0 的多密钥轮换按真实故障冷却：网络异常不触发凭据冷却，单启用密钥不冷却，全冷却时放行最早一个，避免把瞬时断网放大成整体不可用。上游超时返回明确文案；同一模型配置多个来源时按优先级与权重切换。分片回传用量不提前发出用量事件，也不截断增量。

## 传输稳定性

当前 Kemo Gateway 在生产中默认启用以下传输稳定性特性：

**SSE 心跳**：流空闲时周期性发送注释心跳，保持代理/CDN/隧道连接活跃；心跳不推进协议 sequence。

**持久化执行存储**：幂等记录、响应终态和 SSE 事件持久化到 SQLite WAL 数据库。连接断开后，客户端可使用相同请求正文、`request_id` 和 `Last-Event-ID` 从下一事件续传。流式成功明细延迟到后台落盘，停机前等待写入完成；执行记录幂等插入，追踪快照不改写原始交换记录。

**执行超时与并发上限**：模型执行受核心时限保护，超时返回 `GATEWAY_TIMEOUT`；单进程并行执行超上限时返回 503 `GATEWAY_OVERLOADED`。

**Producer 隔离**：调用方取消不会杀死已在运行的上游执行，网关进程重启后未结束的执行被确定性终结。

详细边界与超时/容量/错误码/续传规则见 [公开 API 文档](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/api.md)。

## 网关运行状态拓展

kemo-agent 内置全局拓展 `expand/global/kemo_gateway_status/`，用于消费网关公开的只读 `GET /status`。它与主 Provider 的模型调用链路相互独立，默认未激活；安装、拉取或更新 kemo-agent 不会自动连接网关。

### 网关侧配置

在 Kemo Gateway 配置独立状态 Token（`gateway.yaml` 或对应环境变量 `STATUS_TOKEN`），修改后重启网关。`STATUS_TOKEN` 不能与模型调用密钥、Web Token 或其他管理凭据相同。

### 激活

用户明确要求“激活 Kemo 网关状态拓展”并提供网关根地址与状态 Token 后，主智能体执行等价调用：

```text
expand_call(
  scope="global",
  module="kemo_gateway_status",
  command="activate",
  params={
    "base_url": "http://127.0.0.1:7531",
    "status_token": "<独立 STATUS_TOKEN>"
  }
)
```

拓展会先验证 `/status` 和响应合同，成功后才保存本地配置并打开状态注入。采集产物包括：

- 适合进入 Prompt 的简短 Markdown 摘要；
- 严格字段白名单过滤后的脱敏 JSON 快照；
- 展示运行、版本、上游与路由、调用、延迟和 Token 数据的 `1600×900` PNG 图表。

本地配置文件、运行诊断、快照和图表均被 Git 忽略。摘要和图表不会包含状态 Token、模型调用密钥、上游密钥、系统提示词、请求正文或原始错误正文。

### 后续命令

| 命令 | 说明 |
| --- | --- |
| `refresh` | 立即刷新状态；可指定 `date=YYYY-MM-DD` |
| `configuration_status` | 只查看本地激活状态，不联网、不返回 Token |
| `deactivate` | 删除本地凭据和产物、关闭注入，不改变网关 |

反向代理、容器或 FRP 部署必须直接填写 kemo-agent 实际可访问的最终根地址。状态客户端拒绝 HTTP 重定向，避免把 Token 发送到配置地址之外的主机。

## 管理控制台与智能体操作

网关网页控制台与智能体使用同一份 `gateway.yaml` 配置：登录、模型编辑、密钥、路由、上游、诊断、日志与高级插件页面按统一结构组织，双语界面完整。浏览器登录使用 HttpOnly Cookie，密钥列表只返回安全掩码，完整密钥的短暂查看与复制都需要 owner 权限并经独立端点确认。

智能体可以直接帮助用户添加提供商、更新上游密钥、发现和添加模型、调整路由、创建与停用调用密钥、维护启动配置并完成重启。操作方式从 [agent/_doc/README.md](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/agent/_doc/README.md) 开始，按任务说明连接认证、执行修改与验证结果。

重启链路先由独立预检进程验证待生效配置、前端产物、依赖和后端装配，预检失败时旧网关继续运行；成功后旧实例优雅退出，replacement 等待旧 PID 与端口释放再拉起新实例，并以新的 `instance_id` 通过健康检查才算成功。Windows 重启不再使用分离进程标志。

## 网关自更新

Kemo Gateway 的日常更新推荐入口：

```powershell
python update.py
```

运行后按菜单选择即可。更新器锁定精确远端提交并建立冷备份，保护部署端私有数据（网关配置、密钥、storage 数据库、日志与备份）；只有 Git 状态干净、源码编译、前端产物与启动预检全部通过才报告成功，任一步失败自动恢复更新前状态。不要直接 `git pull` 或手工复制远端源码，这些操作无法保护部署端私有数据。

内置资源（提供商预置模板、分词器等）可独立更新，不必等待整仓升级；详见网关仓库 `update/` 与智能体操作指南的资源维护章节。

## 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 连接被拒绝 | 网关是否启动；Base URL 主机和端口是否可达 |
| 请求路径出现 `/v1/model/...` | Kemo Base URL 错误包含了 `/v1` |
| `401` | 是否误用了 Web Token/`STATUS_TOKEN`，或模型调用密钥不正确 |
| `403` | 密钥 scope、模型白名单或资源授权 |
| `404` 模型不存在 | 是否使用完整公开模型名；连接/模型是否已注册并启用 |
| API 有效但模型目录为空 | `allowed_models`、scope、任务类型和能力声明 |
| `503` | 网关并发已满或上游不可用，稍后重试并检查网关诊断页 |
| 上游超时 | 网关返回明确超时文案；检查上游地址、网络与模型负载 |

更多故障排查见网关 [公开 API 文档](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/api.md) 与 [智能体操作指南](https://github.com/kesepain-KE/kemo-adapter-api/blob/main/agent/_doc/README.md)。
