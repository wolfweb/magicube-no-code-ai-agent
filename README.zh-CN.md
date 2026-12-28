<div align="center">

# Magicube

**AI Agent 驱动的无代码开发平台——对话即建业务应用 · .NET 10 + Vue 3 · 私有化部署**

[![docs license](https://img.shields.io/badge/docs%20license-Apache%202.0-blue.svg)](LICENSE)
[![binaries license](https://img.shields.io/badge/binaries%20license-proprietary-lightgrey.svg)](LICENSE-BINARIES.md)
[![Release](https://img.shields.io/github/v/release/wolfweb/magicube-no-code-ai-agent?label=release&color=green)](https://github.com/wolfweb/magicube-no-code-ai-agent/releases/latest)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4.svg)](https://dotnet.microsoft.com)

![Magicube 门户首屏](docs/screenshots/zh-readme-hero.png)

![Magicube Agent 演示——批准待办、查数据看图表，全程同一会话](docs/media/agent-flow-highlight.gif)

<sub>完整 3 分钟成片（搭建 → 执行 → 展示 → 分析）：<a href="https://github.com/wolfweb/magicube-no-code-ai-agent/releases/tag/v1.3.0">Release v1.3.0</a></sub>

[English](README.md) · **简体中文**

**本仓库只提供二进制发行包与文档，不含应用源码。** 开源边界见 [这里开什么、不开什么 ↓](#这里开什么不开什么)

</div>

---

## 下载

下载对应系统的安装包，解压后直接运行：👉 **[前往 Releases 下载](https://github.com/wolfweb/magicube-no-code-ai-agent/releases/latest)**

包内自带 .NET 运行时，无需先安装 .NET 或其它依赖。

| 系统 | 安装包 | 运行方式 |
|------|--------|----------|
| Windows 64 位 | `basic-scd-win-x64.zip` | 解压后双击 `Host.exe` |
| Linux 64 位 | `basic-scd-linux-x64.tar.gz` | `tar -xzf basic-scd-linux-x64.tar.gz && cd basic-scd-linux-x64 && chmod +x Host && ./Host`（最小化安装的发行版需先装 libicu） |
| macOS · Apple 芯片（M1 及以上） | `basic-scd-osx-arm64.tar.gz` | `tar -xzf basic-scd-osx-arm64.tar.gz && cd basic-scd-osx-arm64 && chmod +x Host && ./Host` |
| macOS · Intel 芯片 | `basic-scd-osx-x64.tar.gz` | `tar -xzf basic-scd-osx-x64.tar.gz && cd basic-scd-osx-x64 && chmod +x Host && ./Host` |

**macOS 首次运行——执行 `./Host` 之前先看这段。** macOS 包未做 Apple 代码签名与公证，Gatekeeper 可能直接拦下（提示 `cannot be opened because the developer cannot be verified` 或 `killed: 9`）。先清一次下载隔离标记，再运行：

```bash
# 在解压包所在的目录执行
cd basic-scd-osx-arm64          # Intel 芯片改为 basic-scd-osx-x64
xattr -dr com.apple.quarantine .
chmod +x Host && ./Host
```

不想敲命令的话：右键 `Host` → **打开** → 在弹窗里再点 **打开**。目前不提供已签名/已公证的构建。

**Windows 首次运行。** Windows 包未做代码签名，SmartScreen 可能提示「Windows 已保护你的电脑」——点 **更多信息 → 仍要运行** 即可。

首次访问 `http://localhost:5000` 完成安装向导（选数据库 → 设置管理员账号）即可使用。

**在线门户：** 👉 **[magicube.runasp.net](http://magicube.runasp.net/)** —— 产品介绍、能力矩阵与版本选型；门户本身就跑在 Magicube 上。按「想干什么」找路的文档：**[magicube.runasp.net/help](http://magicube.runasp.net/help)**。想完整走一遍产品，请在本地跑基础版（数据留在自己机器上）。

---

## 这里开什么不开什么

| 内容 | 状态 | 许可 |
|---|---|---|
| 应用源码（C# / Vue） | **不公开** | 专有 |
| 发行二进制（基础版，四平台） | **免费自托管**，可用于生产——不设期限、不收授权费 | [专有二进制许可](LICENSE-BINARIES.md) |
| 专业版 / 企业版二进制 | 按部署提供 | [专有二进制许可](LICENSE-BINARIES.md) |
| 本 README、`docs/`、`skills/` 示例 | 公开 | [Apache License 2.0](LICENSE) |

两点说清楚，省得大家猜：

- **发行包里的程序集没有混淆、没有加密。** 你可以反编译、阅读、学习。二进制许可不允许的是：去掉品牌标识，把 Magicube 当作自己的产品再分发。
- **欢迎提 Bug 与文档修正；不接收源码 PR**，因为源码不在本仓库。如果需要配置、AI Agent 或模块/SDK 扩展点给不出的能力，请直接联系我们——那属于商务沟通，不是 GitHub issue。

---

## Magicube 是什么

Magicube 把「提需求 → 等排期 → 上线」压缩成一次对话。说明业务规则，AI Agent 直接把表单、审批、报表与工作流建好并发布；上线之后它继续参与运行——用大白话查数据、自动出图表、按规则自动走流程，企业版还提供业务预警。支持私有化部署，数据留在自己手里。

## 版本（Editions）

一套代码、三个版本。高版本完整包含低版本——差异只是装哪几个模块。

| 能力 | **基础版** | **专业版** | **企业版** |
|---|:-:|:-:|:-:|
| 表单引擎 & 可视化工作流设计器（零代码） | ✓ | ✓ | ✓ |
| AI Agent 工作台——对话建应用、查数据出图表、跑流程 | ✓ | ✓ | ✓ |
| 数据仪表盘 · 媒体中心 · 文件存储 | ✓ | ✓ | ✓ |
| 动态页——自定义网页零代码发布（草稿/回滚，沙箱运行，数据权限隔离） | ✓ | ✓ | ✓ |
| 用户与角色权限 · 站内通知 · 邮件 · 多语言 | ✓ | ✓ | ✓ |
| 定时任务——进程内后台任务（单节点） | ✓ | ✓ | ✓ |
| 全文检索（ElasticSearch） | — | ✓ | ✓ |
| 统计分析 & 指标 | — | ✓ | ✓ |
| 预测闭环 · 业务预警 | — | — | ✓ |
| 文档知识库 RAG 问答 | — | ✓ | ✓ |
| SSO / OpenID Connect · 支付中心 | — | ✓ | ✓ |
| 微信 / 支付宝集成 | — | ✓ | ✓ |
| 第三方社交登录（Google / GitHub / X 等） | — | ✓ | ✓ |
| 内容版本历史（页 / 表单 / 工作流定义） | — | ✓ | ✓ |
| 持久化调度（Quartz，多实例） | — | ✓ | ✓ |
| 数据库迁移工具 · 事件桥接 | — | ✓ | ✓ |
| AI 模型训练（13 种场景：分类 / 回归 / 异常检测 …） | — | — | ✓ |
| 爬虫服务 | — | — | ✓ |
| 分布式消息总线（Kafka / RabbitMQ / MQTT / Redis） | — | — | ✓ |
| 多节点集群——DB 中心注册、配置同步、gRPC 即时唤醒 | — | — | ✓ |

### 选哪个版本

| 版本 | 部署形态 | 适合谁 |
|---|---|---|
| **基础版**（永久免费） | 单节点 | 一个团队或部门，要表单、审批流、数据看板与 AI 对话建应用，不想折腾基础设施 |
| **专业版** | 单节点（多节点消息兜底） | 公司级内部系统，另需全文检索、知识库 RAG、指标分析、SSO、支付、微信/支付宝、版本回滚、持久调度、企微审批同步 |
| **企业版** | 多节点 | 需要多节点集群、分布式消息、AI 模型训练与预测闭环，或规模化爬虫采集 |

### 包含模块

- **基础版（22）**：安装向导、用户、角色、站点、主题、存储、缓存、CORS、系统设置、开放 API 文档、多语言、自动路由、AI Agent、MCP Server、仪表盘、表单、工作流、媒体中心、通知、邮件、进程内定时任务、动态页
- **专业版（+16）**：全文检索（Elasticsearch）、任务调度管理（Schedule）、Quartz 持久化调度、GraphQL、知识库 RAG、OpenId / SSO、支付中心、统计分析、内容版本历史、微信集成、支付宝集成、第三方社交登录、数据库迁移、AI 工作流节点、事件桥接、外部系统连接器
- **企业版（+4）**：AI 模型训练、爬虫、分布式消息总线（Kafka / RabbitMQ / MQTT / Redis）、多节点集群

### 获取专业版 / 企业版

Releases 当前提供**基础版**下载，且**基础版永久免费**——不收授权费、不设到期时间，可用于生产。专业版 / 企业版按部署交付与报价，没有公开价目表。想让第一次沟通就有结论，来信请附上：

1. **规模**——用户数；如需集群，另附节点数
2. **部署环境**——私有化还是云上，以及数据库（SQLite / MySQL / SQL Server / PostgreSQL / MongoDB / LiteDB / TiDB）
3. **需要的模块**——上面矩阵里哪些高版本能力你确实要用（检索、RAG、SSO、支付、训练、爬虫、分布式消息 …）
4. **时间**——先评估，还是要按目标日期上生产

联系方式：邮箱 [wolfweb@outlook.com](mailto:wolfweb@outlook.com?subject=Magicube%20%E4%B8%93%E4%B8%9A%E7%89%88%20%2F%20%E4%BC%81%E4%B8%9A%E7%89%88%E5%92%A8%E8%AF%A2)，或微信（下方二维码）。

<p align="center">
  <img src="docs/screenshots/wechat-qr.jpg" width="140" alt="微信二维码"/>
  <br/>
  <sub>微信扫码，直接聊业务</sub>
</p>

## 核心能力

- **对话即建应用**：自然语言 → 表单/审批/报表/工作流，当天上线，业务人员可自行调整
- **AI Agent 参与运行**：用大白话查数据、自动出图表、知识库问答、业务预警与自动处理（企业版）、AI 技能自演化（你的纠正会写回它的能力手册）
- **预测闭环**（企业版）：断货/流失/异常检测 → 自动发起流程 → 结论回流反哺模型（需企业版 AI 训练引擎）
- **分布式集群**（企业版）：DB 中心节点注册 + 配置自动同步 + gRPC 即时唤醒，多节点共享一套站点配置
- **模块化架构**：每个业务模块独立 DLL，版本由所装模块决定；SDK/模块/UI 三层解耦，开发者可按零代码方式继续扩展

## 技术栈

.NET 10 · ASP.NET Core · EF Core · Elsa Workflow 3.10.2 · Vue 3 · Element Plus · Vue Flow · ML.NET · ONNX Runtime · MagicOnion (gRPC) · SQLite / MySQL / SQL Server / PostgreSQL / MongoDB / LiteDB（TiDB 企业版）

![Magicube 后台工作台](docs/screenshots/zh-readme-admin.png)

---

## 反馈与贡献

- Bug 反馈与提问：[Issues](https://github.com/wolfweb/magicube-no-code-ai-agent/issues)
- 文档与 skills 示例的修正：欢迎提 issue 或 PR（Apache-2.0）
- 应用源码：不在本仓库，见 [这里开什么、不开什么](#这里开什么不开什么)

## 许可证

分层授权，与项目的实际分发方式一致：

- **本仓库的文档与示例**（`README`、`docs/`、`skills/`）——Apache License 2.0，见 [LICENSE](LICENSE)
- **发行二进制**（`.zip` / `.tar.gz` 安装包）——专有许可，可免费自托管并用于生产，未经书面许可不得去标再分发，见 [LICENSE-BINARIES.md](LICENSE-BINARIES.md)
- **应用源码**——不公开，保留所有权利

安装包内的第三方组件沿用其自身许可（Elsa、.NET 运行时、ONNX Runtime、ML.NET 等），完整清单可向我们索取。
