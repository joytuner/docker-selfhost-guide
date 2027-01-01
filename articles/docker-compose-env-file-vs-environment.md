---
layout: default
title: "Docker Compose .env 不生效？区分变量插值与容器环境变量"
description: "区分 .env、environment、env_file 和实际容器环境，并安全验证配置。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Docker Compose .env 不生效？区分变量插值与容器环境变量

给 Compose 写了一个 .env，结果容器里面读取不到变量，原因往往是把两套机制混为一谈。.env 主要参与 Compose 文件的变量插值，它不一定自动向容器注入所有变量。

## 一个很小的示例

创建 .env：

```dotenv
APP_PORT=8080
APP_MODE=dev
```

Compose 文件中可以使用变量：

```yaml
services:
  app:
    image: your-app:latest
    ports:
      - "${APP_PORT}:80"
    environment:
      APP_MODE: "${APP_MODE}"
```

这里 APP_PORT 用于解析 Compose 配置，APP_MODE 则显式进入容器环境。your-app:latest 是示例镜像名，换成真实自己的应用才可以运行。

## 验证方式

```bash
docker compose config --quiet
docker compose config
```

第二条能查看最终解析效果，但可能包含敏感值，勿直接复制完整输出公开。如果项目使用多个环境文件、终端环境变量或者 Compose 覆盖文件，也要检查实际执行的目录和参数。修改环境变量后，已有容器通常需要按部署流程重新创建才能获得新值，先确认业务影响。

生产环境中不要把数据库密码和访问令牌提交进公开仓库；使用合适的密钥管理方式。

参考：[Docker 环境变量插值](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)、[容器环境变量设置](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/)。
