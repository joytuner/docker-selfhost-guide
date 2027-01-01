---
layout: default
title: "个人自建服务 Docker Compose 还是 Kubernetes？不用为了流行而升级"
description: "根据可用节点、故障恢复与维护成本选部署方式。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# 个人自建服务 Docker Compose 还是 Kubernetes？不用为了流行而升级

三四个容器运行在一台小主机上时，不需要默认上 Kubernetes。首先看看你是真有多个节点的需求，还是只是希望服务重启后自动回来。

|需求|优先考虑|
|---|---|
|单台 Linux 主机，少量服务|Compose，配置和日志集中|
|多主机调度、滚动发布、声明式控制|评估 Kubernetes 及管理成本|
|只要一套个人应用，不想维护|找合适的托管平台|

Compose 不是高可用方案；单主机停电仍会导致全部服务不可用。Kubernetes 也不能凭部署名称自动解决备份、数据库一致性和监控。先写清服务依赖、存储、恢复流程，再比较技术选型。

如果频繁下载依赖或维护远程主机，先判断阻塞出在镜像站、服务器网络还是本机连接。悦通 JoyTun.Net 为本站自家网络服务，个人侧网络需求可以 [了解官网](https://joytun.net/)，它不替代容器托管、运维或集群服务。

## 参考与延伸

- [官方文档或技术标准](https://docs.docker.com/compose/)
- [Docker 容器突然重启？用 inspect 和 logs 区分退出原因](https://joytuner.github.io/docker-selfhost-guide/articles/docker-logs-since-container-restart.html)
