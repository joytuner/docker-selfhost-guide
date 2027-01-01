---
layout: default
title: "Docker Compose 显示 unhealthy？看健康检查真正执行了什么"
description: "检查容器健康探针命令、执行环境、依赖就绪与实际服务状态。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Docker Compose 显示 unhealthy？看健康检查真正执行了什么

容器状态 running，不等于应用已经可以处理请求。数据库还在初始化时，Web 容器就开始连接它，很容易出现启动后立刻失败。

## 查看探针与容器日志

```bash
docker compose ps
docker compose logs --tail 80 db
docker inspect --format '{{json .State.Health}}' "$(docker compose ps -q db)"
```

db 是示例服务名。最后一条要在 shell 支持命令替换且容器存在时使用。看探针运行的命令、退出码、错误输出：有时只是镜像内没有指定命令，并不是数据库真的坏了。

## 用实际就绪条件安排依赖

```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy
  db:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
```

这是未启用认证的 Redis 局部示例，实际应用还需定义镜像等配置；有认证，应按镜像官方方式设计探针并保护凭据。不要只靠拉长睡眠时间。健康检查成功只是就绪条件之一，应用依然应正确处理运行时断连。

参考：[Docker Compose 启动顺序](https://docs.docker.com/compose/how-tos/startup-order)、[服务配置](https://docs.docker.com/reference/compose-file/services/)。
