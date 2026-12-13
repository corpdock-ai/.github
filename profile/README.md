<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/corpdock-ai/.github/main/profile/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/corpdock-ai/.github/main/profile/header-light.svg">
  <img alt="corpdock-ai — Self-Hosted Enterprise AI Agent Infrastructure" src="https://raw.githubusercontent.com/corpdock-ai/.github/main/profile/header-light.svg" width="100%">
</picture>

<h1 align="center">corpdock-ai — 开源企业级 AI Agent 基础设施</h1>

<p align="center">
  <samp>
    <a href="https://github.com/corpdock-ai/corpdock">CorpDock 企坞</a> ·
    <a href="https://github.com/corpdock-ai/dockbridge">DockBridge 坞桥</a> ·
    <a href="https://github.com/corpdock-ai/tencent-fde-tccp-prep">腾讯云 FDE/TCCP 刷题系统</a> ·
    <a href="https://github.com/leo-chen-ai">Maintainer @leo-chen-ai</a>
  </samp>
</p>

**corpdock-ai** 致力于为中小团队与工程师打造**轻量、可控、100% 开源可私有化部署**的 AI Agent 与协作基础设施。我们坚持数据归企业自己掌控、零第三方云端中转，并坚持单机 Docker Compose 开箱即用。

### 开源项目矩阵（Open Source Ecosystem）

| 项目 | 定位与核心能力 | 技术栈 | 协议 |
| :--- | :--- | :--- | :--- |
| **[CorpDock（企坞）](https://github.com/corpdock-ai/corpdock)** | 企业级开源 AI 办公工作台：Go 受信任控制面 + 断网容器沙箱 + `pgvector` 知识库 + 33+ 工具 / `MCP` + 飞书/钉钉/企微三端融合 | `Go 1.26` · `React 19` · `PostgreSQL 17` | Apache-2.0 |
| **[DockBridge（坞桥）](https://github.com/corpdock-ai/dockbridge)** | 零 Hook、零云端中转的企业微信自托管无障碍 IM 网关：原生 Android Kotlin + Go WebSocket Hub + 标准 REST/Webhook 多模态桥接 | `Kotlin` · `Go 1.26` · `WebSocket` | Apache-2.0 |
| **[tencent-fde-tccp-prep](https://github.com/corpdock-ai/tencent-fde-tccp-prep)** | 腾讯云人工智能前沿部署工程师（FDE / TCCP）开源刷题与模拟考试系统：800 题全量开源 · 5 套全真模考 · 10 章高频速记 | `React 18` · `Node.js 22` · `SQLite` | MIT |

### 工程理念（Design Principles）

- **轻量私有化优先**：不绑架重型 Kubernetes 集群，单台 4C8G 服务器通过 Docker Compose 3 分钟跑起生产级 AI 工作台。
- **权限与安全硬隔离**：「大脑在外、沙盒在内」——企业密钥、部门 RBAC 权限与预算熔断留在受信任 Go 控制面，代码执行与文件生成隔离在断网容器中。
- **100% 真开源透明**：全栈源码开放、无暗桩、不经第三方云端中转业务聊天数据。

### 参与共建 & 联系我们

- 有功能建议或部署疑问，欢迎直接在对应仓库的 **Issues / Discussions** 交流。
- 发起人与核心维护者：**[Leo.chen (@leo-chen-ai)](https://github.com/leo-chen-ai)**（Email: [373471664@qq.com](mailto:373471664@qq.com)）
