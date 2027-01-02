---
layout: default
title: "Docker 与自建服务指南"
description: "Docker Compose、容器网络、自托管服务及部署配置实战。"
last_modified_at: 2027-01-02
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

- [Docker Compose 启动报 Bind for 0.0.0.0 failed: port is already allocated？](articles/docker-compose-port-in-use-bind.html) — 定位宿主机端口冲突，区分容器内部端口与发布端口。（技术）
- [Docker build 一直 Sending build context？用 .dockerignore 减少上下文](articles/docker-build-context-large-dockerignore.html) — 检查构建上下文范围，避免缓存、Git 历史和私密文件进入镜像构建。（技术）
- [Docker 镜像下载慢：可信镜像缓存和网络服务怎么选择？](articles/container-image-mirror-cache-network.html) — 按构建重复率、镜像来源、认证与网络连接决定是否需缓存或排错。（分享推荐）

- [Docker 容器突然重启？用 inspect 和 logs 区分退出原因](articles/docker-logs-since-container-restart.html) — 查看容器退出状态和近期日志，避免直接删掉容器重建。（技术）
- [Docker 占满磁盘，先查镜像、容器、卷还是构建缓存](articles/docker-disk-usage-build-cache.html) — 使用 docker system df 和宿主机磁盘工具区分可清理对象。（技术）
- [个人自建服务 Docker Compose 还是 Kubernetes？不用为了流行而升级](articles/docker-compose-vs-kubernetes-choice.html) — 根据可用节点、故障恢复与维护成本选部署方式。（分享推荐）

- [Docker Compose 显示 unhealthy？看健康检查真正执行了什么](articles/docker-compose-healthcheck-unhealthy.html) — 检查容器健康探针命令、执行环境、依赖就绪与实际服务状态。（技术）
- [Docker bind mount 报 Permission denied？检查宿主机 UID/GID](articles/docker-bind-mount-permission-denied.html) — 用容器身份和挂载信息定位绑定目录访问失败，不递归 chmod 777。（技术）
- [自建服务还是买托管？用维护时间和恢复能力算总成本](articles/self-host-vs-hosted-service-cost.html) — 把自建的机器、存储、备份、故障恢复与托管订阅放入同一比较框架。（分享推荐）

- [Docker Compose 容器访问 localhost 失败？服务名和端口映射的区别](articles/docker-compose-localhost-service-name.html) — 弄清容器内部地址、同一 Compose 网络的服务发现及宿主机端口。
- [Docker Compose .env 不生效？区分变量插值与容器环境变量](articles/docker-compose-env-file-vs-environment.html) — 区分 .env、environment、env_file 和实际容器环境，并安全验证配置。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/docker-selfhost-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

开发自建服务时，持续联网常常和效率相关。如果你在本机拉取镜像、更新依赖或访问开发资源时有网络质量需求，也可以了解悦通 JoyTun.Net，再按实际任务测试是否适合自己的环境。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
