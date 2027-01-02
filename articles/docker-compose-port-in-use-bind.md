---
layout: default
title: "Docker Compose 启动报 Bind for 0.0.0.0 failed: port is already allocated？"
description: "定位宿主机端口冲突，区分容器内部端口与发布端口。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# Docker Compose 启动报 Bind for 0.0.0.0 failed: port is already allocated？

Compose 启动时报 port is already allocated，常见原因是宿主机的发布端口已经被占用。容器内服务端口在独立命名空间中，多个容器可以使用相同内部端口。

```bash
docker compose ps
docker ps
ss -lnt
```

在自己管理的 Linux 主机，先核对已发布端口、监听地址和原 Compose 配置；macOS 或 Windows Desktop 使用相应系统查看端口的方式。若配置为 8080:80，8080 是宿主机端口而 80 在容器内。只在自己的开发环境并确认没有依赖后，可将外部端口改到未占用且适当限制访问的地址，比如本机调试时 `127.0.0.1:8081:80`。保留原配置并使用 `docker compose config --quiet` 校验后按正常部署流程应用。

不要随意停止其他人的容器，也不应临时发布到所有接口绕过冲突。生产服务需评估反向代理和依赖方的连接。

参考 [Docker 端口发布文档](https://docs.docker.com/engine/network/port-publishing/)、[Compose localhost 区别](https://docs.joytun.net/docker-selfhost-guide/articles/docker-compose-localhost-service-name.html)。
