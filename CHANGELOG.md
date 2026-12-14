# 更新日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 变更

- 依赖升级到当前最新稳定版：内核 fastapi 0.168 / uvicorn 0.56 / websockets 17 / pytest 9 / httpx 0.29 / ruff 0.17；工作台 vue 3.5.47 / vue-router 5 / pinia 4 / vite 8.4 / tailwindcss 4.3.5 / vue-tsc 3.4；桌面壳 tauri 2.13.1 / tauri-build 2.8.1。
- 桌面壳 `rust-version` 随 tauri 2.13 提升到 1.92。
- `typescript` 停在 6.0.x、`lucide-vue-next` 停在 0.577.x：TS 7 移除了 `typescript/lib/tsc` 入口导致 `vue-tsc` 无法启动；`lucide-vue-next` 1.0 与 `fuxsto-design` 1.0.5 的 peer 约束（`^0.577.0`）冲突且已被标记 deprecated。

## [0.0.2-beta.1] - 2026-12-14

v0.0.2 系列的首个 beta：在反向 WS 之上补齐 ORBIT 正向外连，同时把「演示管线可开关」与「API 错误码/设置契约」这两条稳定化项落了地。

### 新增

- 集成 [ORBIT（星轨）](https://github.com/Kei7295/XingGui-ORBIT)：风箱作为 OneBot 客户端主动外连 ORBIT 正向 WS（与 MaiBot 同方向），无需在 ORBIT 中填写风箱地址。
- 实例页新增「接入 ORBIT」向导：地址/Token 探测、账号与版本展示、一键创建或复用实例并连接。
- 正向 WS 客户端：生命周期与心跳订阅、`self_id` 自动更新、消息进入统一归一化管线、1s→30s 指数退避重连、WS 不可用时 HTTP 动作回退。
- 新增 `POST /api/orbit/probe` 与 `POST /api/orbit/connect`。
- 新增 ORBIT 探测与正向客户端 pytest 用例（含本地假 ORBIT HTTP/WS 服务）。
- 设置页新增「演示管线」开关与「演示实例状态跟随」；关闭后 `mode=demo` 实例自动下线，重开自动恢复。

### 变更

- `forward_ws` 实例从 scaffold 变为可用模式；内核启动时会自动重连开启 `auto_reconnect` 的正向实例。
- 兼容 ORBIT 以字符串形式下发 `message` 事件。
- `GET/PUT /api/settings` 支持嵌套字典（如 `demo.enabled`、`appearance.theme`），内核自动把它拍平到 SQLite 的点号 key，设置页直接读写嵌套对象即可。

### 已知限制

- 独立 HTTP 接入模式仍未提供，HTTP 仅用于正向 WS 断线时的动作回退。
- 仍需自行启动 ORBIT；风箱不会内置 Node 或打包 ORBIT。

## [0.0.1-beta] - 2026-10-31

首个公开测试版本，仅覆盖「本机工作台 + OneBot v11 反向 WS + 演示管线」。

### 新增

- 单命令启动：`bash scripts/run.sh`，自动构建前端并启动 Python 内核（默认 `127.0.0.1:7801`）。
- 桌面式 App Shell：自定义标题栏、可折叠侧栏、亮/暗/跟随系统主题。
- 总览页：在线实例、今日消息/回复/Token、14 天趋势、事件流、告警。
- 实例管理：CRUD、连接/断开、能力探测、原始配置查看。
- OneBot v11 反向 WebSocket：`ws://127.0.0.1:7801/onebot/v11/ws/{instance_id}`，支持 Bearer Token 校验。
- 消息归一化与落库、`/api/events` 实时推送、消息控制台人工发送。
- 演示管线：每 11–18 秒生成入站消息与规则回复，无需真实 QQ 账号。
- 内容管理：会话列表与检索、人格 CRUD、Provider CRUD、记忆浏览/删除。
- 插件列表与开关、只读插件市场预览（运行时不加载）。
- 日志/审计检索、设置持久化。
- SQLite 持久化与首次种子数据（3 实例、6 会话、30 消息、14 天统计等）。
- AGPL-3.0 开源许可证。
- 新应用图标：由 trae-design 生成主图，`scripts/generate_icons.py` 派生 ICO/PNG 与 Web favicon。
- Windows 桌面版：Tauri 2 壳 + PyInstaller sidecar + NSIS 安装包，GitHub Actions 构建并归档。
- 秒启动：窗口先出现并显示带进度条的启动页，内核改用 onedir 打包免去解压，健康检查改为 80ms 起步短轮询。

### 已知限制

- 桌面版仅 Windows；安装包未签名，SmartScreen 会提示「未知发布者」；暂无自动更新。
- 未接入真实 LLM；Provider 测试为模拟探测，回复由规则引擎生成。
- 插件运行时未实现，开关仅更新数据库与审计日志。
- 仅支持反向 WS，正向 WS / HTTP 接入为 scaffold。
- 未实现钥匙串、自动记忆抽取、向量检索、MCP 与调度器。
- 登录/扫码由 NapCat / SnowLuma 完成，Bellows 不接管 QQ 登录协议。

### 变更

- 路由与 API 在 BETA 期间可能不兼容地调整，升级前请备份 `data/`。
