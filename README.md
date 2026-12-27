<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:171817,100:d8ff47&height=210&section=header&text=YIBAIKAISHUI&fontSize=60&fontColor=f5f5f0&animation=fadeIn&fontAlignY=38&desc=AI-Native%20Developer%20Tools%2C%20Security%20Engines%20%26%20Full-Stack%20Kits&descAlignY=58&descSize=17" width="100%" alt="YIBAIKAISHUI" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Agent--Ready%20Tools-171817?style=flat-square&labelColor=d8ff47&color=171817" alt="Agent-Ready Tools" />
  <img src="https://img.shields.io/badge/Stack-Go%20%C2%B7%20Python%20%C2%B7%20Rust%20%C2%B7%20TypeScript-171817?style=flat-square&labelColor=b8c9ff&color=171817" alt="Tech Stack" />
  <img src="https://img.shields.io/badge/Built%20For-CLI%20%26%20Full--Stack-171817?style=flat-square&labelColor=5eead4&color=171817" alt="CLI and Full-Stack" />
  <img src="https://komarev.com/ghpvc/?username=YIbaikaishui&label=Profile%20views&color=fbbf24&style=flat-square" alt="Profile views" />
</p>

<p align="center">
  <strong>把复杂工程、安全评估与项目脚手架，做成开发者开箱即用、AI Agent 可直接编排的产品。</strong>
</p>

---

## About Me

专注于 **Agent 系统工具**、**网络安全引擎** 与 **全栈开发脚手架**。

相比写一次性的脚本或 Demo，我更在意一件事：

> **好的工具应该有清晰的输入输出契约——人可以直接上手，AI Agent 也能拿到结构化结果直接决策下一步。**

---

## The Product Map

```text
                      YIBAIKAISHUI
                           │
          Tools with a machine-readable contract
                           │
      ┌────────────────────┴────────────────────┐
       │                                         │
  Recon & Security                        Proxy & Runtime
       │                                         │
  exposur                              PoolX
  basic-info-collector                        │
                            Browser & Notes  │   CLI Scaffolding
                                     │       │         │
                        domain-lock-pin      │   fastgen-cli
                     download-provenance      │   springboot-generator-cli
                   obsidian-journal-distiller
```

目前开源工具与产品套件主要围绕四条工具主线展开，外加一个可在线试玩的三维演示：

### 1. Recon & Security（授权范围内的资产发现）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**exposur**](https://github.com/YIbaikaishui/exposur) | 面向 AI Agent 的 Web 供给面发现引擎 | Go 1.23+ · 内置约 130 条高价值模式，返回 `severity / confidence / evidence / next_steps` 与 JSON Lines 输出契约，管道即用 |
| [**basic-info-collector**](https://github.com/YIbaikaishui/basic-info-collector) | 一次命令收齐一个目标的公开事实 | Python · v1.4.0 · 网站 / DNS 与邮件安全评级 / WHOIS / IP-ASN / TLS 套件 / 技术指纹 / 31 省 ICP / 联系方式 / 账号探测，派生确定性风险信号，输出统一 JSON 或中文 Markdown 尽调报告，内置 `doctor` 诊断；零 API key，410 条离线测试 |

> **安全边界**：`exposur` 与 `basic-info-collector` 仅限用于你拥有合法授权的目标（授权渗透测试、自有资产盘点），严禁对未授权目标使用；两者都只做公开信息聚合，不含泄露库、暴力破解与验证码绕过。

---

### 2. Proxy & Runtime（代理池控制面）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**PoolX**](https://github.com/YIbaikaishui/PoolX) | 把 Clash/Mihomo 节点组织成可复用代理池的控制面板 | Go + Gin + GORM / React · 配置文件或订阅导入节点、池化与多端口绑定、负载均衡 / 自动回退 / 延迟择优、内置 zashboard；当前仅支持 Mihomo 核心 |

> 沿用 Grok2API（MIT，Chenyme）与 Foam 脚手架（MIT，Arctel）的骨架，代理池领域层为自研，署名见仓库 NOTICE。

---

### 3. Browser & Notes Extensions（浏览器与笔记插件）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**domain-lock-pin**](https://github.com/YIbaikaishui/domain-lock-pin) | 让钉住的标签页永远待在自己的站点上 | Chrome MV3 · 跨域跳转自动回弹并在新标签页打开，子域规则与 SSO 白名单，纯本地无网络请求 |
| [**download-provenance**](https://github.com/YIbaikaishui/download-provenance) | 记住每个下载文件是从哪个页面来的 | Chrome MV3 · 来源页 URL / 标题 / 上下文片段 + 自定义备注与标签，本地存储，无后端无遥测 |
| [**obsidian-journal-distiller**](https://github.com/YIbaikaishui/obsidian-journal-distiller) | 把近期日记蒸馏成一篇主题摘要 | Obsidian 插件 · 支持任意 OpenAI 兼容接口或本地 `claude -p`，输出按主题分组并回链到原始笔记 |

---

### 4. CLI Scaffolding（AI 友好的项目生成器）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**fastgen-cli**](https://github.com/YIbaikaishui/fastgen-cli) | FastAPI 官方推荐目录结构的脚手架 CLI | Rust · 默认生成扁平 `app/`（`main/dependencies/routers/models/schemas`），支持 `make router / schema / resource`，保留 `--style modular` 兼容旧项目 |
| [**springboot-generator-cli**](https://github.com/YIbaikaishui/springboot-generator-cli) | 编译安全、AI 友好的 Spring Boot 脚手架 | TypeScript · 面向 Spring Boot 3.5.x / Java 21，内置 DDD 与 Modulith 目录规范及可安装 Codex Skill |

---

### 5. Interactive Web / Demos（浏览器里直接体验）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**tidal-arena**](https://github.com/YIbaikaishui/tidal-arena) · [在线试玩](https://yibaikaishui.github.io/tidal-arena/) | 潮汐场 · 8 万人专业足球场的 WebGL 三维演示 | three.js · 纯静态无构建步骤，8 万真实生成坐席、鞍面悬浮屋盖与昼夜光照，含第一人称漫游、疏散演练与建筑徽章任务 |

---

## Try in 30 Seconds

```bash
# 一条命令安装为 Agent Skill 并生成尽调报告
npx skills add YIbaikaishui/basic-info-collector
python scripts/cli.py collect dossier example.com --format md

# 快速体验 FastAPI 官方目录结构脚手架
pip install fastgen-cli
uvx fastgen-cli new demo && uvx fastgen-cli make router items
```

- **Agent 安全盘点**：查看 [exposur](https://github.com/YIbaikaishui/exposur) 的 JSON Lines 输出契约
- **代理池面板**：`cp config.example.yaml config.yaml && docker compose up -d`（见 [PoolX](https://github.com/YIbaikaishui/PoolX)）
- **三维演示**：[tidal-arena](https://yibaikaishui.github.io/tidal-arena/) —— 纯静态 WebGL 足球场，打开浏览器即玩

---

<p align="center">
  <strong>YIbaikaishui</strong> · <sub>Build sharp tools for humans and AI agents.</sub>
</p>

<p align="center">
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
  <a href="https://github.com/YIbaikaishui?tab=repositories">All Repositories</a>
</p>
