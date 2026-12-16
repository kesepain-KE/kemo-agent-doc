# kemo-flow-heavy：Rust 工作流宿主与桌面工作台

[kemo-flow-heavy](https://github.com/kesepain-KE/kemo-flow-heavy) 是 Kemo 生态中的独立工作流项目。它把可视化编排、Rust 运行时、Studio 工作台、桌面外壳和服务器部署收进同一条交付链路。

## 四种发行版本

| 版本 | 文件 | 适用场景 |
|---|---|---|
| Windows 安装版 | `kemo-flow-heavy-0.1.0-windows-x64-setup.exe` | 普通用户双击安装 |
| Windows 免安装版 | `kemo-flow-heavy-0.1.0-windows-x64-portable.zip` | 解压后直接运行 |
| Windows 服务器版 | `kemo-flow-heavy-0.1.0-server-windows-x64.zip` | Windows 服务器与局域网部署 |
| Linux 服务器版 | `kemo-flow-heavy-0.1.0-server-linux-x64.tar.gz` | Linux 长期后台运行 |

程序内置基础运行环境，不要求普通用户预先安装 Node.js 或 Rust 工具链。智能体运行器属于可选能力，可按需安装。

## 获取与校验

主分支推送后，GitHub Actions 会执行测试、多平台打包、隔离安装验收和 SHA256 校验，并把发行物保存为 Actions Artifacts：

- Windows 工件：`kemo-flow-heavy-windows-x64`
- Linux 工件：`kemo-flow-heavy-linux-x64`
- 校验和工件：`release-checksums`

从[最新 Distribution 运行](https://github.com/kesepain-KE/kemo-flow-heavy/actions/workflows/tauri.yml)进入对应提交，下载全部三个工件并合并到同一目录，然后执行：

```sh
sha256sum --strict --check SHA256SUMS.txt
```

`v*` 版本标签才会额外生成 Draft Release；普通主分支推送不会自动公开发布。当前安装程序没有代码签名，Windows 可能显示未知发布者提示。桌面自动更新尚未纳入范围，升级采用下载新版本后覆盖安装。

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
