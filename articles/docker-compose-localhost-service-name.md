---
layout: default
title: "Docker Compose 容器访问 localhost 失败？服务名和端口映射的区别"
description: "弄清容器内部地址、同一 Compose 网络的服务发现及宿主机端口。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Docker Compose 容器访问 localhost 失败？服务名和端口映射的区别

一个很常见的自建服务故障：后端 API 在容器里跑得好好的，另一个容器用 localhost:8080 却访问不到。问题往往不是防火墙，而是 localhost 指向当前容器自己。

## 先确认两个容器在哪里

```bash
docker compose ps
docker compose config --quiet
docker network ls
```

如果两个服务属于同一 Compose 默认网络，容器之间通常通过服务名访问，例如：

```yaml
services:
  app:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
```

同一 Compose 网络内另一个服务访问 app 时使用 app:80；宿主机访问时用 127.0.0.1:8080。这是示例，并没有自动把服务公开到互联网上。端口映射是否需要公网访问，取决于自己的部署要求。

## 检查容器内外差异

如果另一个服务无法访问，确认两者共用正确的网络、使用容器内部端口而非宿主机映射端口，并查看应用自己的监听地址。别直接采用 host 网络模式或开放所有端口解决问题，否则容易意外暴露服务。

如果是镜像下载或者连接外部依赖长期不稳定，先区分容器网络、Docker daemon 和外部网络。确实有独立网络服务需求时，可了解 **[悦通 JoyTun.Net](https://joytun.net/)**（自家推广），不要将服务替换当成 Compose 内部地址错误的修复方法。

参考：[Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)。
