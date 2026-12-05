[English](README.md) | 简体中文

# 你好，我是 Qing Li 👋

我构建**面向 LLM Agent 的自托管基础设施**及其周边开发者工具——网关、工作流运行平台、编程工作区和 Agent 插件，主要使用 Go、Python 和 TypeScript。业余时间在给小米 9 Pro 5G 从 bootloader 开始移植 Android 13。

## 我在做的方向

- 🧠 **LLM 与 Agent 基础设施** —— 多供应商网关、Agent 工作流平台、多主机 AI 编程工作区、Codex / Claude Code 插件
- 🏠 **自托管与家庭实验室** —— 带 Git 应用市场的应用管理器、通知中枢、路由器固件、可 3D 打印的单板机机架
- 📱 **Android 设备移植** —— crux 的 U-Boot、Linux 4.14 内核、TWRP 与 PixelExperience 13，在 GitHub Actions 上构建
- ⚡ **早期项目** —— CUDA 核函数、MPI/OpenMP、Spring Boot、全栈 Web 应用

## 精选项目

### LLM 与 Agent 基础设施

| 项目 | 简介 | 技术栈 |
|------|------|--------|
| [prism](https://github.com/coachpo/prism) | LLM 网关：一个入口兼容 OpenAI、Anthropic 和 Gemini 风格的 API，支持模型路由、故障转移、负载均衡和逐请求费用统计 | Go · React · PostgreSQL |
| [signaldeck](https://github.com/coachpo/signaldeck) | Agent 工作流平台：用 YAML 定义 Agent 和声明式 DAG，支持定时执行和完整调用证据，基于 Temporal 运行 | Python · React · Temporal |
| [cloudex](https://github.com/coachpo/cloudex) | 多主机 AI 编程工作区：同一工作树可从 Codex Desktop、SSH 或 Web 终端进入，Codex 经控制面网关运行 | Go · Next.js · Docker |
| [plugins](https://github.com/coachpo/plugins) | Codex 与 Claude Code 插件市场；`repo-craft` 提供提示词润色、审查修复目标、仓库调查、文档与规则维护、项目约束管理 | Agent 技能 |

### 自托管与家庭实验室

| 项目 | 简介 | 技术栈 |
|------|------|--------|
| [duckyard](https://github.com/coachpo/duckyard) | 单管理员家庭实验室的应用管理器：应用目录、已注册的 Linux 主机 Agent，通过 Docker Compose 安装、配置、启停应用；应用包来自 [duckyard-apps](https://github.com/coachpo/duckyard-apps) | Go · React |
| [herald](https://github.com/coachpo/herald) | 通知收件箱：持久化、至少一次投递，转发到 Bark、ntfy、MQTT 和 Gotify | Python · React · SQLite |
| [immortalwrt-firmware-builder](https://github.com/coachpo/immortalwrt-firmware-builder) | 为 Cudy TR3000 和小米 CR6606 可复现地构建 ImmortalWrt 固件——种子配置、Docker 构建环境、CI | Docker · GitHub Actions |
| [pi-rack](https://github.com/coachpo/pi-rack) | 参数化桌面单板机机架与 Orange Pi 5 Max 散热板，附[在线 3D 交互预览](https://coachpo.github.io/pi-rack/) | Python · CadQuery |

### Android 设备移植——小米 9 Pro 5G（crux，SM8150）

| 项目 | 简介 | 技术栈 |
|------|------|--------|
| [crux-uboot](https://github.com/coachpo/crux-uboot) | crux 的 U-Boot：内核与 Recovery 开发用的启动菜单 | C |
| [kernel_xiaomi_crux](https://github.com/coachpo/kernel_xiaomi_crux) | 自维护的 PixelExperience 内核，从 Cepheus 移植并更新到 Linux 4.14.357 | C |
| [android_device_xiaomi_crux_twrp](https://github.com/coachpo/android_device_xiaomi_crux_twrp) | TWRP 3.7.1 设备树、构建与发布工具 | Android 构建 · CI |
| [device_xiaomi_crux](https://github.com/coachpo/device_xiaomi_crux) · [vendor](https://github.com/coachpo/vendor_xiaomi_crux) | Android 13 设备树与专有 vendor 文件 | AOSP |
| [crux-pe13-distributed](https://github.com/coachpo/crux-pe13-distributed) | 把 PixelExperience 13 OTA 构建拆分到标准 GitHub Actions 运行器上，每晚检查源码并发布 | Python · Shell · GitHub Actions |

### 应用与早期项目

| 项目 | 简介 | 技术栈 |
|------|------|--------|
| [portrait-booth](https://github.com/coachpo/portrait-booth) | 人像与护照、签证证件照应用：带面部角度引导的拍摄、模板裁剪、本地导出 | React · FastAPI |
| [last-whisper](https://github.com/coachpo/last-whisper) | 听写训练：多供应商 TTS、基于 WER 的评分、支持离线的 PWA | FastAPI · React |
| [swiperflix](https://github.com/coachpo/swiperflix) | 滑动式视频播放器，播放列表从 OpenList 同步 | FastAPI · React |
| [galaxy-pair-cuda](https://github.com/coachpo/galaxy-pair-cuda) | 星系两点角相关函数的 CUDA 核函数实现 | CUDA |
| [parallel-demos-suite](https://github.com/coachpo/parallel-demos-suite) | MPI 与 OpenMP 示例：N 体、环形通信、矩阵乘法、素数筛 | C |
| [closure-table-spring-boot-demo](https://github.com/coachpo/closure-table-spring-boot-demo) | 用 closure table 模式实现文件夹树 | Java · Spring Boot · MyBatis |

## 我的工作方式

Agent 优先。我的大部分代码由 Claude Code、Codex 和 pi 编写，用仓库级 `AGENTS.md` 规则、固定的文档结构（README · ARCHITECTURE · CONTRIBUTING · CHANGELOG · CONSTRAINTS）和审查—修复循环来约束——这套流程打包在 [repo-craft](https://github.com/coachpo/plugins/tree/main/plugins/repo-craft) 里。2026 年累计 9,500+ 次 GitHub 贡献、1,100+ 个有记录的 Agent 会话，其中一部分经由我自己的 Prism 网关路由。

## 工具箱

`Go` `Python` `TypeScript` `Java` `C/C++` `CUDA` `Rust` · `FastAPI` `React` `Next.js` `Spring Boot` · `PostgreSQL` `SQLite` `Temporal` · `Docker` `GitHub Actions` `Cloudflare Workers` · `AOSP` `U-Boot` `Linux kernel` `OpenWrt` · `Claude Code` `Codex` `pi`
