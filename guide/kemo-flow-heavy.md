# kemo-flow-heavy：Rust 工作流宿主与桌面工作台

[kemo-flow-heavy](https://github.com/kesepain-KE/kemo-flow-heavy) 是 Kemo 生态中的独立工作流项目。它把可视化编排、Rust 运行时、Studio 工作台、桌面外壳和服务器部署收进同一条交付链路。

## 四种发行版本

| 版本 | 文件 | 适用场景 |
|---|---|---|
| Windows 安装版 | `kemo-flow-heavy-0.2.1-windows-x64-setup.exe` | 普通用户双击安装 |
| Windows 免安装版 | `kemo-flow-heavy-0.2.1-windows-x64-portable.zip` | 解压后直接运行 |
| Windows 服务器版 | `kemo-flow-heavy-0.2.1-server-windows-x64.zip` | Windows 服务器与局域网部署 |
| Linux 服务器版 | `kemo-flow-heavy-0.2.1-server-linux-x64.tar.gz` | Linux 长期后台运行 |

程序内置基础运行环境，不要求普通用户预先安装 Node.js 或 Rust 工具链。智能体运行器属于可选能力，可按需安装。

0.2.1 正式修复 Windows 任务栏固定入口的启动问题：桌面程序原生识别已绑定的便携部署，快捷方式直接启动 EXE，不再依赖 CMD 启动器；同时提供已有独立部署的正式绑定流程，并在配置、数据库与历史记录保护下完成发行包回归。

当前定位仍是单用户、单宿主隔离试运行，不是无人值守生产放行。长时间运行与异机恢复仍待验收；结果未知的外部操作需先核对网关记录和交付文件，不要直接重复运行。详见[可靠性与回退说明](https://github.com/kesepain-KE/kemo-flow-heavy/blob/main/docs/KEMO-RELIABILITY.md)与[Studio 工作台指南](https://github.com/kesepain-KE/kemo-flow-heavy/blob/main/docs/KEMO-STUDIO.md)。

## 获取与校验

当前正式版本为 [v0.2.1](https://github.com/kesepain-KE/kemo-flow-heavy/releases/tag/v0.2.1)。从该 Releases 页面下载所需发行物和 `SHA256SUMS.txt`，放在同一目录后执行：

```sh
sha256sum --strict --check SHA256SUMS.txt
```

主分支推送后，GitHub Actions 只生成 Actions Artifacts；推送 `v*` 标签会重新测试和打包，校验通过后生成 Release 草稿，由维护者核对附件并公开发布。`v0.2.1` 已正式发布，四份发行物的公开下载已逐项通过 SHA256 校验。当前安装程序没有代码签名，Windows 可能显示未知发布者提示。桌面自动更新尚未纳入范围，升级采用下载新版本后覆盖安装。

## 首次启动

安装版首次启动会打开配置向导，填写 Kemo 网关地址、API 密钥和数据保存位置。点击「测试连接」确认能够读取模型列表后，再进入工作台。

如果暂时没有网关，可以显式选择本机开发模式体验本地工作流。密钥通过系统凭据机制保护，不写入普通配置文件。

## 源码运行

```sh
git clone https://github.com/kesepain-KE/kemo-flow-heavy.git
cd kemo-flow-heavy
pnpm install --frozen-lockfile
pnpm test:full
```

完整本地验收包含 Rust 工作区测试、Studio 单元测试、类型检查、Clippy、前端构建和隔离端到端套件。发行包验收需要显式传入包类型与路径，不能作为无参测试套件运行。

## 与 Kemo 生态的关系

kemo-flow-heavy 复用 Kemo Gateway 的模型目录、协议和凭据边界，负责把模型能力编排为可持久化、可恢复、可部署的工作流。它可以独立运行，不替代 kemo-agent 的对话与记忆运行时，也不替代 kemo-graph 的外部知识服务。
