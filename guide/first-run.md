# 首次运行

首次启动会同时建立 Web 服务和 RuntimeHost。后者负责 Cron、消息路由与后台维护；默认监听 `127.0.0.1:1357`。

## 启动后先检查

1. 终端没有依赖、配置或 Provider 错误。
2. 浏览器能打开启动器输出的实际地址。
3. Web UI 能列出创建好的内部用户。
4. 设置页可读取脱敏配置，状态页能显示运行状态。

## 内部用户与 Web 登录不是一回事

内部用户对应 `users/<name>/` 工作空间，决定使用哪套人格、记忆、知识、历史和 Provider 配置。`WEB_USERNAME` / `WEB_PASSWORD` 则保护网页入口，两者不要混淆。

首次建档必须选择记忆模式：`companion` 管理事实、关系与状态，`work` 只处理事实域。交互式创建会直接询问；非交互创建使用 `python user_create.py --yes --profile companion` 或 `python user_create.py --yes --profile work`。已有档案不会在启动时重新选择或覆盖模式。

如果还没有内部用户，运行：

```bash
python user_create.py
```

## Provider 配置

每个用户的 `user_config.yaml` 可选择 `kemo` 或 `chat` Provider。用户文件中的 `provider.api_key` 优先；为空时才读取 `.env` 中对应的环境变量。

使用 `kemo` 模式前先启动 Kemo Gateway，并确认目标 Provider、模型和网关调用密钥均已配置。
当前网关默认协议根地址为 `http://127.0.0.1:7531`，不要附加 `/v1`。保存有效的 Kemo 配置后，
设置页会通过 `/model/models?task=llm` 获取当前密钥实际允许调用的模型；应从该目录选择完整的
公开模型名，而不是直接填写厂商原始模型名。

完整安装、鉴权、模型发现和排错步骤见 [接入 Kemo Gateway](/guide/kemo-gateway)。

::: danger 不要提交密钥
`.env` 和用户配置中的真实 API Key 都不应提交到 Git。示例文件只能使用占位值。
:::

## 第一次对话

选择用户后进入聊天页并发送一条简单消息。Kemo 模式建议先确认设置页显示“API 有效”且能读取
模型目录。如果模型请求失败，优先检查 Provider 类型、Base URL、完整公开模型名、网关调用
密钥、scope 和模型白名单，而不是反复重试。

成功对话会写入完整历史并参与后续记忆处理。Provider 失败或用户取消也会保存为带明确终态标记的轮次，便于下一轮继续，但不会伪装成成功答复、生成记忆或给记忆加权。
