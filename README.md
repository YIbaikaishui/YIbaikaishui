<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:171817,100:d8ff47&height=210&section=header&text=YIBAIKAISHUI&fontSize=60&fontColor=f5f5f0&animation=fadeIn&fontAlignY=38&desc=AI-Native%20Developer%20Tools%2C%20Security%20Engines%20%26%20Full-Stack%20Kits&descAlignY=58&descSize=17" width="100%" alt="YIBAIKAISHUI" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Agent--Ready%20Tools-171817?style=flat-square&labelColor=d8ff47&color=171817" alt="Agent-Ready Tools" />
  <img src="https://img.shields.io/badge/Stack-Go%20%C2%B7%20Rust%20%C2%B7%20TypeScript-171817?style=flat-square&labelColor=b8c9ff&color=171817" alt="Tech Stack" />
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
           AI-Native Tools & Production Kits
                           │
      ┌────────────────────┴──────────────────┐
      │                                       │
  Security & Workflow          CLI Scaffolding
      │                                       │
   exposur                     fastgen-cli
   dsh-fix                     springboot-cli
```

目前开源工具与产品套件主要围绕两条线展开：

### 1. Security & Dev Workflow（安全引擎与效率工具）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**exposur**](https://github.com/YIbaikaishui/exposur) | 面向 AI Agent 的 Web 供给面发现引擎 | Go 1.23+ · 内置约 130 条高价值模式，返回 `severity / confidence / evidence / next_steps` 与 JSON Lines 输出契约，管道即用 |
| [**dsh-vscode-electron-run-as-node**](https://github.com/YIbaikaishui/dsh-vscode-electron-run-as-node) | Electron 启动故障根因分析与修复方案 | 定位并解决 Windows 下 `ELECTRON_RUN_AS_NODE=1` 污染导致 VS Code 只弹终端不开窗口的问题 |

> **安全边界**：`exposur` 仅限用于你拥有合法授权的目标（授权渗透测试、自有资产盘点），严禁对未授权目标使用。

---

### 2. CLI Scaffolding（AI 友好的项目生成器）

| 产品 | 定位 | 核心能力与技术栈 |
| --- | --- | --- |
| [**fastgen-cli**](https://github.com/YIbaikaishui/fastgen-cli) | NestJS 风格的 FastAPI 模块管理器 | Rust · 支持 `pip install fastgen-cli` / `uvx fastgen-cli make module`，管理垂直切片模块与自动路由挂载 |
| [**springboot-generator-cli**](https://github.com/YIbaikaishui/springboot-generator-cli) | 编译安全、AI 友好的 Spring Boot 脚手架 | TypeScript · 面向 Spring Boot 3.5.x / Java 21，内置 DDD 与 Modulith 目录规范及可安装 Codex Skill |

---

## Try in 30 Seconds

```bash
# 快速体验 FastAPI 模块化脚手架
pip install fastgen-cli
uvx fastgen-cli make module
```

- **Agent 安全盘点**：查看 [exposur](https://github.com/YIbaikaishui/exposur) 的 JSON Lines 输出契约

---

<p align="center">
  <strong>YIbaikaishui</strong> · <sub>Build sharp tools for humans and AI agents.</sub>
</p>

<p align="center">
  <a href="https://github.com/YIbaikaishui/exposur">exposur</a>
  ·
  <a href="https://github.com/YIbaikaishui/fastgen-cli">fastgen-cli</a>
  ·
  <a href="https://github.com/YIbaikaishui/springboot-generator-cli">springboot-generator-cli</a>
  ·
  <a href="https://github.com/YIbaikaishui?tab=repositories">All Repositories</a>
</p>