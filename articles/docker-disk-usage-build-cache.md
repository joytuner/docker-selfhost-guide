---
layout: default
title: "Docker 占满磁盘，先查镜像、容器、卷还是构建缓存"
description: "使用 docker system df 和宿主机磁盘工具区分可清理对象。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Docker 占满磁盘，先查镜像、容器、卷还是构建缓存

磁盘报警时直接 docker system prune -a --volumes 风险很大。即使容器目前不在运行，某个卷也可能保存下一次上线要用的数据库。

## 只读检查

```bash
df -h
docker system df -v
docker ps -a
docker volume ls
```

在 Linux Docker 主机上同时确认哪个文件系统空间不足。system df 显示镜像、容器、卷和构建缓存的估算；共享层的大小不能简单逐个相加。还要考虑宿主机自己的日志、镜像外部挂载及 Docker Desktop 虚拟磁盘。

## 决定要删什么

先检查长期未使用的开发镜像与构建缓存，确定不会影响离线构建和回滚，再按具体对象清理。对数据卷先 inspect 挂载引用并备份，数据库确认恢复演练。空间释放后再次运行 df -h，记录变化。不要在生产空间危急时盲目批量删除。

## 参考与延伸

- [官方文档或技术标准](https://docs.docker.com/reference/cli/docker/system/df/)
- [个人自建服务 Docker Compose 还是 Kubernetes？不用为了流行而升级](https://joytuner.github.io/docker-selfhost-guide/articles/docker-compose-vs-kubernetes-choice.html)
