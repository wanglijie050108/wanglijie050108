# Hi, I'm wanglijie050108 👋

西安电子科技大学在校生 ｜ 聚焦 **测试开发（SDET）/ 质量效能工程 / AI4SE**

## 核心关注方向

- **精准测试与质量门禁**：变更影响分析（RTS）、增量行/分支覆盖率、Diff 级 AST 变异测试、防 Flaky 乱序门禁
- **自动化与测试基础设施**：Playwright / pywinauto 桌面与 Web 自动化测试、断网 Docker 沙箱隔离、跨端契约与集成测试
- **AI4SE / 受控测试 Agent**：AST 分层上下文工程、差分 Test Oracle 鉴谎、有限状态机（FSM）编排与成本预算熔断

---

## 代表项目

| 项目 | 定位与核心工程实践 | 技术栈 |
| :--- | :--- | :--- |
| **[`diffguard`](https://github.com/wanglijie050108/diffguard)** | **主打项目**：Diff 级精准选测（RTS）+ 断网 Docker 沙箱受控 AI 自愈 + 11 类 AST 增量变异门禁 + FastAPI 质量看板；在 `pallets/click` 与 `encode/httpx` 实测平均缩减 **82.7%** 用例，增量覆盖率提升至 **100%** | `Python` `pytest` `coverage.py` `tree-sitter` `Docker` `FastAPI` |
| **[`desktop-operator-simulator`](https://github.com/wanglijie050108/desktop-operator-simulator)** | Windows 桌面自动化与可控软件代理，覆盖 OpenAPI/WebSocket 多端契约校验、跨进程集成测试、20/20 实机闭环验证与急停/白名单安全护栏 | `Python` `pywinauto` `TypeScript` `Playwright` `Fastify` `Vue 3` |
| **[`moneyflow-android`](https://github.com/wanglijie050108/moneyflow-android)** | 纯本地离线 Android 自动记账应用（零网络权限），具备系统化的真机验收清单、权限启动门及多渠道解析边界回归实践 | `Kotlin` `Jetpack Compose` `Room` `Android` |
| **[`DSH-Remote`](https://github.com/wanglijie050108/DSH-Remote)** | HarmonyOS / Flutter 远程控制客户端（WebRTC DataChannel 端到端隧道），包含跨语言契约实现与 G2 共享测试向量验证 | `Flutter` `Dart` `HarmonyOS` `WebRTC` |

---

## 技术栈

| 类别 | 工具与框架 |
| :--- | :--- |
| **编程语言** | `Python` · `TypeScript` · `Kotlin` · `SQL` |
| **测试与质量保障** | `pytest` · `coverage.py` · `Playwright` · `Vitest` · `pywinauto` · `ruff` · `mypy` · `Mutation Testing` |
| **工程基础设施** | `Docker` · `GitHub Actions` · `FastAPI` · `Fastify` · `SQLite` · `OpenAPI` |
