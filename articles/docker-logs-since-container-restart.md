---
layout: default
title: "Docker 容器突然重启？用 inspect 和 logs 区分退出原因"
description: "查看容器退出状态和近期日志，避免直接删掉容器重建。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# Docker 容器突然重启？用 inspect 和 logs 区分退出原因

compose ps 显示 Restarting 时，先别执行 down。应用日志和容器状态可能告诉你是退出、健康探针还是内存问题。

```bash
docker compose ps
docker inspect mycontainer
docker logs --since 20m --tail 200 mycontainer
```

替换容器名字。inspect 的 State 对象中的 ExitCode、OOMKilled、Error、StartedAt 与 FinishedAt 提供线索。OOMKilled 为 true 时，检查容器实际限制和宿主机内存；普通非零退出则从应用首次异常查起。若日志驱动不是支持本地读取的类型，docker logs 可能无法取得内容，应按已有日志系统查询。

修复配置后只重启相关服务，观察状态是否稳定。完整 inspect 可能包含环境变量。不要把环境变量、数据库连接串或 token 粘到 issue。重建前确认挂载数据与数据库备份。

## 参考与延伸

- [官方文档或技术标准](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Docker 占满磁盘，先查镜像、容器、卷还是构建缓存](https://joytuner.github.io/docker-selfhost-guide/articles/docker-disk-usage-build-cache.html)
