<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-light.svg" width="100%" alt="YIBAIKAISHUI — AI-native developer tools: multimodal video and agent harnesses, security engines and developer tools" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Multimodal%20AI%20%26%20Agent%20Harnesses-171817?style=flat-square&labelColor=d8ff47" alt="Focus: Multimodal AI and Agent Harnesses" />
  <img src="https://img.shields.io/badge/Stack-TypeScript%20%C2%B7%20Go%20%C2%B7%20Python%20%C2%B7%20Rust-171817?style=flat-square&labelColor=b8c9ff" alt="Stack: TypeScript, Go, Python, Rust" />
  <img src="https://img.shields.io/badge/Featured-shotgraph%20%C3%97%20omniweave-171817?style=flat-square&labelColor=5eead4" alt="Featured: shotgraph × omniweave" />
</p>

<p align="center">
  <strong>把多模态 AI 生成与 Agent 编排，做成模型可替换、流程可验证、结果可审计的开发者工具。</strong>
</p>

<p align="center">
  <sub>AI-native developer tools with machine-readable contracts — multimodal video harnesses, agent-ready SDKs and security engines.</sub>
</p>

---

## About Me

专注于 **多模态 AI 视频 / 媒体编排**、**AI 知识库与 Agent 工具**、**网络安全引擎** 与 **全栈工程脚手架**。

相比写一次性的脚本或 Demo，我更在意一件事：

> **好的工具应该有清晰的输入输出契约——人可以直接上手，AI Agent 也能拿到结构化结果直接决策下一步。**

这条原则在最新的两个开源项目里体现得最集中：**shotgraph** 把「AI 视频做得对不对」从提示词里的软要求，变成 5 条可判定的代码级门禁；**omniweave** 把「生成任务跑没跑成」从各家 SDK 的差异，收敛成一份 `AIProvider` 契约。

---

## Featured · AI Media & Agent Harness

最新开源的两个 TypeScript 项目，合起来覆盖 AI 视频生产从 **决策** 到 **执行** 的两层——**shotgraph 负责编排，omniweave 负责供给**：

| 层 | 项目 | 一句话职责 |
| --- | --- | --- |
| 编排 Harness | [**shotgraph**](https://github.com/YIbaikaishui/shotgraph) | 决定**做什么**：把故事或参考视频物化成节点图，并判定**是否过关** |
| 多模态 Provider SDK | [**omniweave**](https://github.com/YIbaikaishui/omniweave) | 把物化出的每个 image / video / audio 生成节点**可靠地跑出来** |

两者**零硬依赖**：可以各自独立使用，也可以在你的执行器里按需组合。

### [shotgraph](https://github.com/YIbaikaishui/shotgraph) · 编排 Harness

<p>
  <a href="https://www.npmjs.com/package/shotgraph"><img src="https://img.shields.io/npm/v/shotgraph?style=flat-square&label=shotgraph&labelColor=d8ff47&color=171817" alt="shotgraph on npm: v0.1.0" /></a>
  <img src="https://img.shields.io/badge/TypeScript-LangGraph-171817?style=flat-square&labelColor=b8c9ff" alt="TypeScript, LangGraph" />
  <img src="https://img.shields.io/badge/Model-BYO%20%C2%B7%204%20Ports-171817?style=flat-square&labelColor=5eead4" alt="BYO model, four ports" />
  <img src="https://img.shields.io/badge/License-MIT-171817?style=flat-square&labelColor=fbbf24" alt="MIT License" />
</p>

**AI 视频生产的「导演 + 质检」层。** 框架无关、BYO-Model 的 TypeScript 库，基于 LangGraph：把一个故事或参考视频，变成一张经过校验、可直接执行的节点图，再用确定性 QA 门禁与有界返工循环兜底。库本身零供应商 SDK、零数据库驱动、零 ffmpeg 绑定、零网络调用。

- **3 条显式状态机，4 种生产模式** — 原创故事、参考视频改编（`adapt_video`）、参考视频启发新故事（`new_story_with_characters`）各走一条 LangGraph 状态机；固定模板路径（`createReferenceFixedAndStart()`）保留原片镜头节奏、只重写内容。
- **角色防串脸** — 每个角色先生成一张三视图角色卡（`charcard-N`）；`config.image_urls` 参考图预算硬上限 3 张，其中每个镜头最多注入 2 张角色卡，另留 1 个场景参考位。`rewritePromptRefs()` 把 `@角色名` 重写为 `@图片N角色名`，编号与 `image_urls` 顺序严格 1:1，并由 QA 规则强制校验。
- **5 条规则代码级 QA 门禁** — `verifyStoryboardWorkflow()` 用纯函数检查 `video-outputs`、`execution-status`、`shot-parameters`、`character-references`、`compose-graph`，输出 `passed / score / issues[]`；`score = clamp(0, 100, 100 − 20 × errors − 5 × warnings)`。
- **有界返工循环** — `runQaReworkLoop()` 按「验证 → 修复 → 再验证」推进，硬上限 `maxRounds`（默认 2），停止原因只可能是 `passed`、`max-rounds` 或 `rework-error`，每一轮都保留候选与报告。
- **四个 Port 接入你的一切** — `LlmPort`、`ModelSelectionPort`、`MediaPort`、`WorkflowStorePort` 全部由调用方实现：LLM、模型路由、渲染器（如 ffmpeg）、存储都可替换；运行时只依赖 `@langchain/core`、`@langchain/langgraph`、`@langchain/langgraph-checkpoint` 与 `zod`。

### [omniweave](https://github.com/YIbaikaishui/omniweave) · 多模态 Provider SDK

<p>
  <a href="https://www.npmjs.com/package/omniweave"><img src="https://img.shields.io/npm/v/omniweave?style=flat-square&label=omniweave&labelColor=d8ff47&color=171817" alt="omniweave on npm: v0.1.0" /></a>
  <img src="https://img.shields.io/badge/TypeScript-Zero%20Runtime%20Deps-171817?style=flat-square&labelColor=b8c9ff" alt="TypeScript, zero runtime dependencies" />
  <img src="https://img.shields.io/badge/Providers-6%20Bundled%20%2B%20Plugins-171817?style=flat-square&labelColor=5eead4" alt="Six bundled providers plus plugins" />
  <img src="https://img.shields.io/badge/License-MIT-171817?style=flat-square&labelColor=fbbf24" alt="MIT License" />
</p>

**AI 媒体生成的「执行 + 供给」层。** 零运行时依赖的 TypeScript SDK：把图片、视频与语音（TTS）供应商统一到一份 `AIProvider` 契约后面，自带声明式降级链、异步任务生命周期、预算护栏、用量记账与可读的上游诊断。

- **媒体优先的统一任务模型** — 一个 `AIProvider` 契约覆盖图片、视频（同步 / 异步）与 TTS：`process` 为核心，可选 `queryStatus` 与 `cancel`。
- **声明式降级链** — 错误分为 `recoverable` 与 `terminal`，缺少 key 的绑定自动跳过；`maxAttempts` 与 `budgetPoints` 拦住失控重试，每次尝试记录 `tier` 与 `fallbackFrom`。
- **异步生命周期 Runner** — `runTask()` 负责「提交 → 指数退避轮询 → 终态」，支持 `AbortSignal` 取消、超时、远端取消与进度回调。
- **上游取证** — `readUpstreamJson` 把 HTML 200 页面、空响应体、`null` 与 `{}` 变成可读错误，附带状态码、Content-Type、URL 与首 80 字节。
- **零运行时依赖，按需加装** — 核心只用 `fetch`、`FormData`、`AbortController`；内置 6 个适配器（Ark、Wanx / DashScope、LLMS.BEST、Agnes、SenseNova、MiniMax TTS）与 `defineProvider` 自定义插件、JSON 模型目录、`omniweave/testing` 测试替身，以及可选的 `omniweave/nest` NestJS 适配（`@nestjs/common` 只是可选 peer）。

### 如何互补：一个管「做什么、过不过」，一个管「跑得成、花多少」

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/omniweave-shotgraph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/omniweave-shotgraph-light.svg">
    <img src="assets/omniweave-shotgraph-light.svg" width="100%" alt="两层架构图：shotgraph 负责 plan → materialize → verify → bounded rework；物化出的 image / video / audio 节点由 omniweave 的 runTask、ProviderChain、UsageRecorder 与 readUpstreamJson 负责执行" />
  </picture>
</p>

| 关注点 | 归属 |
| --- | --- |
| 故事规划、提示词模板、节点图物化、5 条规则 QA 门禁、有界返工循环 | **shotgraph** |
| 执行物化后的 `image` / `video` / `audio` 生成节点：降级链、轮询、预算护栏、用量记账 | **omniweave**（由你的执行器按需调用） |
| `MediaPort`：源视频探测、裁剪、抽帧 | 你的媒体适配器（如 FFmpeg / ffprobe） |
| 最终 `compose` 节点的拼接 | 你的渲染器（如 ffmpeg） |

> **边界**：shotgraph 不点名任何供应商，也不内置 omniweave；omniweave 的内置适配器只生成媒体，不实现 `COMPOSE_VIDEO`。你的执行器遍历 shotgraph 物化出的 `payload.nodes`，把每个生成节点翻译成一个 omniweave 任务即可——**组合是可选装配，不是硬依赖**。完整的对接示例见 shotgraph 仓库的 [Optional: running generation with omniweave](https://github.com/YIbaikaishui/shotgraph#optional-running-generation-with-omniweave)。

---

## The Product Map

开源版图围绕五条线展开——**AI Media & Agent Harness** 是新增的主力方向，其余四条线持续维护：

```text
YIBAIKAISHUI · tools with a machine-readable contract
│
├── AI Media & Agent Harness
│   ├── shotgraph   orchestration harness · plan → materialize → 5-rule QA gate → bounded rework
│   └── omniweave   multimodal provider SDK · fallback chain → submit / poll / cancel → usage
│
├── AI Knowledge & Info Tools
│   ├── knowledge                    private RAG · hybrid retrieval + RRF · stdio MCP server
│   ├── basic-info-collector         public-fact due diligence · Python · Agent Skill
│   └── obsidian-journal-distiller   journal → themed digest · Obsidian plugin
│
├── Security & Network Engines
│   ├── exposur   web attack-surface discovery for AI agents · Go
│   └── PoolX     Clash / Mihomo proxy-pool control panel · Go + React
│
├── Engineering Scaffolding CLIs
│   ├── fastgen-cli                FastAPI official-layout scaffold · Rust
│   └── springboot-generator-cli   compile-verified Spring Boot DDD / Modulith scaffold · TypeScript
│
├── Creative & Browser Utilities
│   ├── tidal-arena            80,000-seat stadium WebGL demo · three.js
│   ├── download-provenance    remember where each download came from · Chrome MV3
│   └── domain-lock-pin        keep pinned tabs on their own site · Chrome MV3
│
└── Personal Site
    └── yibaikaishui.github.io   project index, notes & AI tool directory
```

---

### AI Knowledge & Information Tools（知识库与信息工具）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**knowledge**](https://github.com/YIbaikaishui/knowledge) | 企业自建 RAG 知识库 | FastAPI + PostgreSQL / pgvector + Vue 3 · 混合检索 Hybrid + RRF(k=60)，`hybrid / vector / keyword` 可切换且每条命中带双路名次；Chat Memory 分层记忆（L0 原始 / L1 事实 / L2 偏好·决策）；API Key 访问控制；增量同步与检索评测 CLI（Recall@K / MRR@K / NDCG@K）；stdio MCP Server 7 个工具，Claude Code / Codex 可直接挂载；零云依赖，可私有化部署 |
| [**basic-info-collector**](https://github.com/YIbaikaishui/basic-info-collector) | 一次命令收齐一个目标的公开事实 | Python · v1.4.0 · 网站 / DNS 与邮件安全评级 / WHOIS / IP-ASN / TLS 套件 / 技术指纹 / 31 省 ICP / 联系方式 / 账号探测，派生确定性风险信号，输出统一 JSON 或中文 Markdown 尽调报告，内置 `doctor` 诊断；零 API key，410 条离线测试 |
| [**obsidian-journal-distiller**](https://github.com/YIbaikaishui/obsidian-journal-distiller) | 把近期日记蒸馏成一篇主题摘要 | Obsidian 插件 · 支持任意 OpenAI 兼容接口或本地 `claude -p`，输出按主题分组并回链到原始笔记 |

---

### Security & Network Engines（安全与网络引擎）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**exposur**](https://github.com/YIbaikaishui/exposur) | 面向 AI Agent 的 Web 供给面发现引擎 | Go 1.23+ · 内置约 130 条高价值模式，返回 `severity / confidence / evidence / next_steps` 与 JSON Lines 输出契约，管道即用 |
| [**PoolX**](https://github.com/YIbaikaishui/PoolX) | 适合个人代理池与自建爬虫的 Clash / Mihomo 代理池控制面板 | Go 1.26 + Gin + GORM / React 19 · 订阅或配置文件导入节点 → 节点池 → 端口配置（可监听 mixed / socks / http）；新建端口默认 `rotation` 连接级轮询（`load-balance` + `round-robin`），另有 `select / url-test / fallback / load-balance`；支持代理池一键导出订阅 YAML、按协议筛选与按延迟排序，内置 zashboard；仅支持 Mihomo 内核 |

> **安全边界**：`exposur` 与 `basic-info-collector` 仅限用于你拥有合法授权的目标（授权渗透测试、自有资产盘点），严禁对未授权目标使用；两者都只做公开信息聚合，不含泄露库、暴力破解与验证码绕过。

> **PoolX 署名**：基于上游 Rain-kl/PoolX（MIT）分叉，沿用 Grok2API（MIT，Chenyme）管理端骨架与 Foam（MIT，Arctel）脚手架；`rotation` 轮换策略、订阅 YAML 导出、协议筛选与延迟排序等为本仓库新增改动，完整署名见仓库 NOTICE。

---

### Engineering Scaffolding CLIs（工程脚手架）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**fastgen-cli**](https://github.com/YIbaikaishui/fastgen-cli) | FastAPI 官方推荐目录结构的脚手架 CLI | Rust · 默认生成扁平 `app/`（`main / dependencies / routers / models / schemas`），`make router / schema / resource` 生成可用代码，`doctor` 检查路由注册表与未挂载路由，保留 `--style modular` 兼容旧项目 |
| [**springboot-generator-cli**](https://github.com/YIbaikaishui/springboot-generator-cli) | 编译安全、AI 友好的 Spring Boot 脚手架 | TypeScript · 面向 Spring Boot 3.5.x / Java 21 · `sg new` 初始化 DDD / Modulith 项目，`sg g module` 生成分层业务模块，内置 team-auth-core 团队黄金路径 preset（Security / OpenAPI / 统一响应 / 全局异常 / JPA 审计）与可安装 Codex Skill |

---

### Creative & Browser Utilities（创意与浏览器小工具）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**tidal-arena**](https://github.com/YIbaikaishui/tidal-arena) · [在线试玩](https://yibaikaishui.github.io/tidal-arena/) | 潮汐场 · 8 万人专业足球场的 WebGL 三维演示 | three.js · 纯静态无构建步骤，8 万真实生成坐席、鞍面悬浮屋盖与昼夜光照，含第一人称漫游、疏散演练与建筑徽章任务 |
| [**download-provenance**](https://github.com/YIbaikaishui/download-provenance) | 记住每个下载文件是从哪个页面来的 | Chrome MV3 · 来源页 URL / 标题 / 上下文片段 + 自定义备注与标签，本地存储，无后端无遥测 |
| [**domain-lock-pin**](https://github.com/YIbaikaishui/domain-lock-pin) | 让钉住的标签页永远待在自己的站点上 | Chrome MV3 · 跨域跳转自动回弹并在新标签页打开，子域规则与 SSO 白名单，纯本地无网络请求 |

---

## Try in 30 Seconds

```bash
# 从 npm 安装正式发布版本（v0.1.0，ESM + CJS）
npm install shotgraph
npm install omniweave

# shotgraph：从源码离线跑通 4 种生产模式 + QA 门禁与有界返工（无需 API key）
git clone https://github.com/YIbaikaishui/shotgraph.git && cd shotgraph
npm install && npm run demo

# omniweave：从源码离线跑通 主供应商 503 → 备选接单 → 轮询成功 → 用量记账（无需 API key）
git clone https://github.com/YIbaikaishui/omniweave.git && cd omniweave
npm install && npm run build && npm run example:mock

# basic-info-collector：安装为 Agent Skill 并生成尽调报告
npx skills add YIbaikaishui/basic-info-collector
python scripts/cli.py collect dossier example.com --format md
```

- **看两者如何对接**：[shotgraph · Optional: running generation with omniweave](https://github.com/YIbaikaishui/shotgraph#optional-running-generation-with-omniweave) 给出了用 omniweave 执行 shotgraph 物化节点的完整示例
- **Agent 安全盘点**：查看 [exposur](https://github.com/YIbaikaishui/exposur) 的 JSON Lines 输出契约
- **代理池面板**：[PoolX](https://github.com/YIbaikaishui/PoolX) —— 填好 `.env` 三个必填项后 `docker compose up -d --build`，详见仓库「快速开始」
- **FastAPI 脚手架**：[fastgen-cli](https://github.com/YIbaikaishui/fastgen-cli) —— Rust 编写的 FastAPI 官方目录结构脚手架，安装与用法见仓库 README
- **三维演示**：[tidal-arena](https://yibaikaishui.github.io/tidal-arena/) —— 纯静态 WebGL 足球场，打开浏览器即玩

---

## Personal Site

[yibaikaishui.github.io](https://yibaikaishui.github.io/) —— 个人作品与 AI 工具导航站：汇总开源项目、安全工具、CLI 脚手架与技术笔记。

---

<p align="center">
  <strong>YIbaikaishui</strong> · <sub>Build sharp tools for humans and AI agents.</sub>
</p>

<p align="center">
  <a href="https://github.com/YIbaikaishui/shotgraph">shotgraph</a>
  ·
  <a href="https://github.com/YIbaikaishui/omniweave">omniweave</a>
  ·
  <a href="https://github.com/YIbaikaishui/knowledge">knowledge</a>
  ·
  <a href="https://github.com/YIbaikaishui/exposur">exposur</a>
  ·
  <a href="https://github.com/YIbaikaishui/basic-info-collector">basic-info-collector</a>
  ·
  <a href="https://github.com/YIbaikaishui/PoolX">PoolX</a>
  ·
  <a href="https://github.com/YIbaikaishui/fastgen-cli">fastgen-cli</a>
  ·
  <a href="https://github.com/YIbaikaishui/springboot-generator-cli">springboot-generator-cli</a>
  ·
  <a href="https://yibaikaishui.github.io/">Website</a>
  ·
  <a href="https://github.com/YIbaikaishui?tab=repositories">All Repositories</a>
</p>
