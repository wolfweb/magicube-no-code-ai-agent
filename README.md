<div align="center">

# Magicube

**The AI agent & no-code platform that builds business apps from a conversation · .NET 10 + Vue 3 · Self-hosted**

[![Docs license](https://img.shields.io/badge/docs%20license-Apache%202.0-blue.svg)](LICENSE)
[![Binaries license](https://img.shields.io/badge/binaries%20license-proprietary-lightgrey.svg)](LICENSE-BINARIES.md)
[![Release](https://img.shields.io/github/v/release/wolfweb/magicube-no-code-ai-agent?label=release&color=green)](https://github.com/wolfweb/magicube-no-code-ai-agent/releases/latest)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4.svg)](https://dotnet.microsoft.com)

![Magicube no-code AI agent platform home screen](docs/screenshots/en-readme-hero.png)

![Magicube agent demo — approve a task, query data, read charts, all in one conversation](docs/media/agent-flow-highlight.gif)

<sub>Full 3-minute demo (build → execute → display → analyze): <a href="https://github.com/wolfweb/magicube-no-code-ai-agent/releases/tag/v1.3.0">Release v1.3.0</a></sub>

**English** · [简体中文](README.zh-CN.md)

**Binaries only.** This repository ships ready-to-run releases and documentation — the application source code is not published. [What's open and what isn't ↓](#whats-open-and-what-isnt)

</div>

---

## Download

Grab the package for your OS, unzip and run: 👉 **[Latest Releases](https://github.com/wolfweb/magicube-no-code-ai-agent/releases/latest)**

The packages are self-contained — the .NET runtime is bundled, so there is nothing to install first.

| OS | Package | Run |
|----|---------|-----|
| Windows x64 | `basic-scd-win-x64.zip` | unzip, double-click `Host.exe` |
| Linux x64 | `basic-scd-linux-x64.tar.gz` | `tar -xzf basic-scd-linux-x64.tar.gz && cd basic-scd-linux-x64 && chmod +x Host && ./Host` (minimal distributions need libicu installed) |
| macOS · Apple silicon (M1 and later) | `basic-scd-osx-arm64.tar.gz` | `tar -xzf basic-scd-osx-arm64.tar.gz && cd basic-scd-osx-arm64 && chmod +x Host && ./Host` |
| macOS · Intel | `basic-scd-osx-x64.tar.gz` | `tar -xzf basic-scd-osx-x64.tar.gz && cd basic-scd-osx-x64 && chmod +x Host && ./Host` |

**macOS first run — read this before you type `./Host`.** The macOS packages are not signed or notarized by Apple, so Gatekeeper may refuse to start the binary (`cannot be opened because the developer cannot be verified` or `killed: 9`). Clear the download quarantine flag once, then run again:

```bash
# from the folder that contains the extracted package
cd basic-scd-osx-arm64          # use basic-scd-osx-x64 on Intel Macs
xattr -dr com.apple.quarantine .
chmod +x Host && ./Host
```

If you prefer the UI: right-click `Host` → **Open** → **Open** in the dialog. Signed and notarized builds are not available at this time.

**Windows first run.** The Windows binaries are not code-signed, so SmartScreen may show "Windows protected your PC" — choose **More info → Run anyway**.

First visit `http://localhost:5000` → setup wizard (pick a database → create admin account) → you're running.

**Live portal:** 👉 **[magicube.runasp.net](http://magicube.runasp.net/)** — product overview, capability matrix and edition guide; the portal itself runs on Magicube. Task-oriented documentation: **[magicube.runasp.net/help](http://magicube.runasp.net/help)**. For the full end-to-end experience, run the Basic package locally — your data stays on your machine.

---

## What's open and what isn't

| What | Status | License |
|---|---|---|
| Application source code (C# / Vue) | **Not published** | proprietary |
| Release binaries (Basic, 4 platforms) | **Free to self-host** in production — no licence fee, permanently | [proprietary binary license](LICENSE-BINARIES.md) |
| Professional / Enterprise binaries | provided on request, per deployment | [proprietary binary license](LICENSE-BINARIES.md) |
| This README, `docs/`, `skills/` examples | public | [Apache License 2.0](LICENSE) |

Two things we want to be precise about, so nobody has to guess:

- **The shipped assemblies are not obfuscated and not encrypted.** You can decompile them, read them, and learn from them. What the binary license does not allow is stripping the branding and shipping Magicube as your own product.
- **Bug reports and documentation fixes are welcome here; source-code pull requests are not possible**, because the source is not in this repository. If you need behaviour that configuration, the AI agent, or the module/SDK extension points cannot give you, contact us — that is a commercial conversation, not a GitHub issue.

---

## What is Magicube

Magicube compresses "request → wait for dev schedule → ship" into a single conversation. Describe your business rules and the AI agent builds the forms, approvals, dashboards and workflows for you — then keeps participating at runtime: answers questions with charts, raises early warnings (Enterprise), and runs the follow-up flows automatically. Self-hosted; your data stays yours.

## Editions

One codebase, three editions. Each edition fully contains the one below it — the difference is only which modules are installed.

| Capability | **Basic** | **Professional** | **Enterprise** |
|---|:-:|:-:|:-:|
| Forms engine & visual workflow designer (no-code) | ✓ | ✓ | ✓ |
| AI Agent workbench — build apps by conversation, query data with charts, run flows | ✓ | ✓ | ✓ |
| Dashboards · media center · file storage | ✓ | ✓ | ✓ |
| Dynamic pages — custom web pages with draft / publish / rollback, sandboxed and data-scoped | ✓ | ✓ | ✓ |
| Users & role permissions · in-site notifications · email · i18n | ✓ | ✓ | ✓ |
| Scheduling — in-process background tasks (single node) | ✓ | ✓ | ✓ |
| Full-text search (ElasticSearch) | — | ✓ | ✓ |
| Analytics & metrics | — | ✓ | ✓ |
| Prediction closed loop · business warnings | — | — | ✓ |
| Document knowledge base with RAG Q&A | — | ✓ | ✓ |
| SSO / OpenID Connect · payment center | — | ✓ | ✓ |
| WeChat / Alipay integration | — | ✓ | ✓ |
| Third-party social login (Google / GitHub / X …) | — | ✓ | ✓ |
| Content version history (pages / forms / workflows) | — | ✓ | ✓ |
| Persistent scheduling (Quartz, multi-instance) | — | ✓ | ✓ |
| Database migration tooling · event bridge | — | ✓ | ✓ |
| AI model training (13 scenarios: classification / regression / anomaly detection …) | — | — | ✓ |
| Web crawler service | — | — | ✓ |
| Distributed messaging (Kafka / RabbitMQ / MQTT / Redis) | — | — | ✓ |
| Multi-node clustering — DB-centered registry, config sync, gRPC wake-up | — | — | ✓ |

### Which edition fits

| Edition | Deployment shape | Typical fit |
|---|---|---|
| **Basic** (free, permanently) | single node | One team or department that needs forms, approvals, dashboards and the AI agent without infrastructure work |
| **Professional** | single node (multi-node messaging fallback) | Company-wide internal tools that also need full-text search, knowledge-base RAG, metrics, SSO, payments, WeChat/Alipay, version rollback, persistent scheduling, WeCom approval sync |
| **Enterprise** | multi-node | Organizations that need clustering, distributed messaging, AI model training with the prediction closed loop, or crawler-based collection at scale |

### Modules included

- **Basic (22)**: Setup, Users, Roles, Site, Themes, Storages, Caching, CORS, Settings, Open API Docs, Localization, Auto-route, AI Agent, MCP server, Dashboard, Forms, Workflow, Media Center, Notifications, Email, in-process scheduling, dynamic pages
- **Professional (+16)**: full-text search (Elasticsearch), task scheduling management (Schedule), persistent scheduling (Quartz), GraphQL, knowledge base with RAG, OpenId / SSO, payment center, analytics & metrics, content version history, WeChat integration, Alipay integration, third-party social login, database migration, AI workflow nodes, event bridge, external system connectors
- **Enterprise (+4)**: AI model training, web crawler, distributed messaging (Kafka / RabbitMQ / MQTT / Redis), multi-node clustering

### Getting Professional or Enterprise

Releases ship **Basic** today, and Basic is free permanently — no licence fee, no expiry, production use included. Professional and Enterprise are delivered and quoted per deployment — there is no public price list. To get a concrete answer in the first reply, include:

1. **Scale** — number of users, and number of nodes if you need clustering
2. **Deployment** — on-premises or cloud, and which database (SQLite / MySQL / SQL Server / PostgreSQL / MongoDB / LiteDB / TiDB)
3. **Modules** — which of the edition-exclusive capabilities you actually need (search, RAG, SSO, payments, training, crawler, distributed messaging …)
4. **Timeline** — evaluation first, or a production rollout with a target date

Contact: email [wolfweb@outlook.com](mailto:wolfweb@outlook.com?subject=Magicube%20Professional%20%2F%20Enterprise%20enquiry), or WeChat (QR below).

<p align="center">
  <img src="docs/screenshots/wechat-qr.jpg" width="140" alt="WeChat QR code"/>
  <br/>
  <sub>Scan with WeChat to talk to us</sub>
</p>

## Highlights

- **Conversation → App**: natural language to forms/approvals/dashboards/workflows, live the same day — business users can adjust them without code
- **AI agent in the loop**: Q&A over data and knowledge bases, early warning & auto-handling (Enterprise), and skills that evolve as the agent learns from your corrections
- **Prediction closed loop (Enterprise)**: stockout / churn / anomaly detection → auto-started workflows → outcomes fed back to the model (requires the AI training engine)
- **Distributed clustering** (Enterprise): DB-centered node registry, automatic site config sync, gRPC instant wake-up — multiple nodes share one site configuration
- **Modular by design**: every business module is an independent DLL; editions differ only by which modules are installed; SDK/module/UI three-layer decoupling lets developers extend it in a no-code style

## Tech stack

.NET 10 · ASP.NET Core · EF Core · Elsa Workflow 3.10.2 · Vue 3 · Element Plus · Vue Flow · ML.NET · ONNX Runtime · MagicOnion (gRPC) · SQLite / MySQL / SQL Server / PostgreSQL / MongoDB / LiteDB (TiDB in Enterprise)

![Magicube admin workbench](docs/screenshots/en-readme-admin.png)

---

## Contributing & Feedback

- Bug reports & questions: [Issues](https://github.com/wolfweb/magicube-no-code-ai-agent/issues)
- Documentation and skill-example corrections: issues and pull requests are welcome (Apache-2.0)
- Application code: not hosted here — see [What's open and what isn't](#whats-open-and-what-isnt)

## License

Layered, to match how the project is actually distributed:

- **Documentation and examples** in this repository (`README`, `docs/`, `skills/`) — Apache License 2.0, see [LICENSE](LICENSE)
- **Release binaries** (the `.zip` / `.tar.gz` packages) — proprietary, free to self-host including in production, no rebranding or redistribution without written permission, see [LICENSE-BINARIES.md](LICENSE-BINARIES.md)
- **Application source code** — not published, all rights reserved

Third-party components inside the packages keep their own licenses (Elsa, .NET runtime, ONNX Runtime, ML.NET and others); the full notice list is available on request.
