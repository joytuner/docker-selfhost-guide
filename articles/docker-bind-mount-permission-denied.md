---
layout: default
title: "Docker bind mount 报 Permission denied？检查宿主机 UID/GID"
description: "用容器身份和挂载信息定位绑定目录访问失败，不递归 chmod 777。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Docker bind mount 报 Permission denied？检查宿主机 UID/GID

本地目录挂到容器以后，应用却不能读文件或写数据。尤其 Linux 上，宿主机文件权限与容器中进程的数字身份需要对应；镜像里叫 app 的用户，不一定是宿主机同名用户。

## 只读查看权限和挂载

```bash
ls -ld ./data
ls -ln ./data
docker compose exec app id
docker inspect --format '{{json .Mounts}}' "$(docker compose ps -q app)"
```

app 和 data 改成实际服务与约定目录。检查挂载是不是只读、路径是否存在、容器实际 UID/GID、主机是否使用 SELinux。Docker Desktop 的文件共享又与原生 Linux 不完全相同。

## 先弄清谁应该拥有数据

如果镜像要求以指定 UID 运行，根据它的官方文档为自己专用数据目录设置合适所有者或权限，改动前留备份。不要把宿主机全局目录暴露给容器，不盲目修改 /home、/var 等路径，也不要关闭 SELinux 或改成 777 来掩盖问题。需要只读配置时显式使用 ro。

参考：[Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)、[Docker 数据存储](https://docs.docker.com/engine/storage)。
