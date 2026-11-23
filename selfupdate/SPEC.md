---
id: artex-selfupdate
type: module-design
title: selfupdate：一键更新换装
parent: artex-arch
status: draft
---

## Responsibility

页面一键更新：从 GitHub Release 拉取新版二进制、校验、暂存，下次启动时原子换装。与 `start.sh` / `start.bat` 守护脚本配合——脚本按退出码决定是否重新拉起（这是必须用 start.sh 而非直接跑 `./artex` 的原因）。支持私有 Release 更新源（`ARTEX_UPDATE_GITHUB_TOKEN`）。

## Boundary

- 叶子包：不依赖内部包；由 server 在启动与 `/api` 更新流程中编排。
- 换装是重启时动作：运行中不热替换二进制。
