English | [简体中文](README_CN.md)

# Hi, I'm Qing Li 👋

I build **self-hosted infrastructure for LLM agents** and the developer tools around them — gateways, workflow runners, coding workspaces and agent plugins — mostly in Go, Python and TypeScript. On the side, I'm bringing Android 13 to the Xiaomi Mi 9 Pro 5G, from the bootloader up.

## What I build

- 🧠 **LLM & agent infrastructure** — a multi-provider gateway, an agent workflow platform, multi-host AI coding workspaces, Codex / Claude Code plugins
- 🏠 **Self-hosted & homelab** — an app manager with a Git marketplace, a notification hub, router firmware, a 3D-printable SBC rack
- 📱 **Android bring-up** — U-Boot, a Linux 4.14 kernel, TWRP and PixelExperience 13 for crux, built on GitHub Actions
- ⚡ **Earlier work** — CUDA kernels, MPI/OpenMP, Spring Boot, full-stack web apps

## Featured projects

### LLM & agent infrastructure

| Project | What it is | Stack |
|---------|------------|-------|
| [prism](https://github.com/coachpo/prism) | LLM gateway: one endpoint for OpenAI, Anthropic and Gemini-style APIs, with model routing, failover, load balancing and per-request cost tracking | Go · React · PostgreSQL |
| [signaldeck](https://github.com/coachpo/signaldeck) | Agent workflow platform: YAML-defined agents and declarative DAGs, scheduled runs and full call evidence, executed on Temporal | Python · React · Temporal |
| [cloudex](https://github.com/coachpo/cloudex) | Multi-host AI coding workspaces: one worktree reachable from Codex Desktop, SSH or a web terminal; Codex runs through a control-plane gateway | Go · Next.js · Docker |
| [plugins](https://github.com/coachpo/plugins) | Codex & Claude Code plugin marketplace; `repo-craft` covers prompt polishing, review–fix goals, repo investigation, docs & rules, and project constraints | Agent skills |

### Self-hosted & homelab

| Project | What it is | Stack |
|---------|------------|-------|
| [duckyard](https://github.com/coachpo/duckyard) | App manager for a single-admin homelab: catalog, enrolled Linux host agents, install / configure / start / stop via Docker Compose; packages from [duckyard-apps](https://github.com/coachpo/duckyard-apps) | Go · React |
| [herald](https://github.com/coachpo/herald) | Notification inbox with durable, at-least-once forwarding to Bark, ntfy, MQTT and Gotify | Python · React · SQLite |
| [immortalwrt-firmware-builder](https://github.com/coachpo/immortalwrt-firmware-builder) | Reproducible ImmortalWrt images for Cudy TR3000 and Xiaomi CR6606 — seed configs, Docker build env, CI | Docker · GitHub Actions |
| [pi-rack](https://github.com/coachpo/pi-rack) | Parametric desktop SBC rack and Orange Pi 5 Max thermal plates, with [interactive 3D previews](https://coachpo.github.io/pi-rack/) | Python · CadQuery |

### Android bring-up — Xiaomi Mi 9 Pro 5G (crux, SM8150)

| Project | What it is | Stack |
|---------|------------|-------|
| [crux-uboot](https://github.com/coachpo/crux-uboot) | U-Boot for crux: the development boot menu for kernels and recoveries | C |
| [kernel_xiaomi_crux](https://github.com/coachpo/kernel_xiaomi_crux) | Self-maintained PixelExperience kernel ported from Cepheus, updated to Linux 4.14.357 | C |
| [android_device_xiaomi_crux_twrp](https://github.com/coachpo/android_device_xiaomi_crux_twrp) | TWRP 3.7.1 device tree, build and release tooling | Android build · CI |
| [device_xiaomi_crux](https://github.com/coachpo/device_xiaomi_crux) · [vendor](https://github.com/coachpo/vendor_xiaomi_crux) | Android 13 device tree and proprietary vendor blobs | AOSP |
| [crux-pe13-distributed](https://github.com/coachpo/crux-pe13-distributed) | PixelExperience 13 OTA builds split across standard GitHub Actions runners, with nightly source checks and releases | Python · Shell · GitHub Actions |

### Apps & earlier work

| Project | What it is | Stack |
|---------|------------|-------|
| [portrait-booth](https://github.com/coachpo/portrait-booth) | Portrait and passport / visa photo app: camera capture with face-angle guidance, template cropping, local export | React · FastAPI |
| [last-whisper](https://github.com/coachpo/last-whisper) | Dictation training: multi-provider TTS, WER-based scoring, offline-friendly PWA | FastAPI · React |
| [swiperflix](https://github.com/coachpo/swiperflix) | Swipe-style video player with playlists synced from OpenList | FastAPI · React |
| [galaxy-pair-cuda](https://github.com/coachpo/galaxy-pair-cuda) | CUDA kernels for two-point galaxy angular correlation | CUDA |
| [parallel-demos-suite](https://github.com/coachpo/parallel-demos-suite) | MPI and OpenMP demos: N-body, ring, matrix multiplication, sieve | C |
| [closure-table-spring-boot-demo](https://github.com/coachpo/closure-table-spring-boot-demo) | Folder trees with the closure-table pattern | Java · Spring Boot · MyBatis |

## How I work

Agent-first. Claude Code, Codex and pi write most of my code, steered by repo-level `AGENTS.md` rules, a fixed doc set (README · ARCHITECTURE · CONTRIBUTING · CHANGELOG · CONSTRAINTS) and review–fix loops — the workflow I package in [repo-craft](https://github.com/coachpo/plugins/tree/main/plugins/repo-craft). In 2026 that added up to 9,500+ GitHub contributions and 1,100+ logged agent sessions, part of them routed through my own Prism gateway.

## Toolbox

`Go` `Python` `TypeScript` `Java` `C/C++` `CUDA` `Rust` · `FastAPI` `React` `Next.js` `Spring Boot` · `PostgreSQL` `SQLite` `Temporal` · `Docker` `GitHub Actions` `Cloudflare Workers` · `AOSP` `U-Boot` `Linux kernel` `OpenWrt` · `Claude Code` `Codex` `pi`
