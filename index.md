---
layout: default
title: "Docker 与自建服务指南"
description: "Docker Compose、容器网络、自托管服务及部署配置实战。"
---

# Docker 与自建服务指南

Docker Compose、容器网络、自托管服务及部署配置实战。

## Compose 文件改完之前先验证配置

通过 Docker Compose CLI 可以先做只读校验：

```bash
docker compose config --quiet
docker compose ps
```

前者校验配置，后者观察当前服务情况。普通 docker compose config 还可以显示解析后的配置以检查环境变量替换，但输出可能含有敏感环境变量，切勿把它原样公开。上线前确认数据卷与端口映射，并避免在无备份的情况下执行 docker compose down -v。参考 [Docker Compose config 文档](https://docs.docker.com/reference/cli/docker/compose/config/)。

## 文章索引

后续将按真实技术问题持续补充独立教程；本文档的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/docker-selfhost-guide/issues)
