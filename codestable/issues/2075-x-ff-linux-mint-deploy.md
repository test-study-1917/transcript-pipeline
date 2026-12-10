---
kind: issue
title: 原生 Docker 部署兼容 Linux Mint 22.x
type: ff
status: closed
created: 2026-12-09
---

# 原生 Docker 部署兼容 Linux Mint 22.x

- 改动：`scripts/deploy_docker_linux.sh` 识别 Ubuntu 24.04 基底的 Mint 22.x，使用 Docker 的 `noble` 套件；保留原 Ubuntu 套件与 Docker/NVIDIA 安装边界。
- 文档：同步 README、Docker 部署和新机安装入口。
- 验证：全量 pytest 1043 通过，覆盖 Mint 22 预检、22.1 全新安装命令和拒绝错误基底；Ubuntu 26.04.1 实机只读预检通过，Docker `noble` amd64 索引包含所需软件包。Mint 实机安装待目标主机验收。
- CodeStable：无现有规格需要更新。
