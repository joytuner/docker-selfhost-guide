---
layout: default
title: "Docker build 一直 Sending build context？用 .dockerignore 减少上下文"
description: "检查构建上下文范围，避免缓存、Git 历史和私密文件进入镜像构建。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# Docker build 一直 Sending build context？用 .dockerignore 减少上下文

Docker build 开始后还没跑到 Dockerfile 指令就花很久，可能是构建上下文太大。如果项目目录包含依赖、虚拟环境、测试样本和 Git 历史，构建工具需要处理大量不相关文件。

```bash
du -sh .
du -sh .git node_modules 2>/dev/null
```

在自己的项目根目录运行查看。检查 Dockerfile 的 COPY 实际需要哪些路径，再在对应构建上下文根目录使用 .dockerignore，例如：

```text
.git
node_modules
.env
*.log
```

这只是示例。若镜像确实依赖预构建文件，不应机械排除。对敏感文件永远不能只靠 ignore；还要检查 Dockerfile、构建 secret 的传递和镜像历史。不要把密钥放入 ARG 或复制到镜像层。

修改后用同一 Dockerfile 和正常构建方式对比 context 大小和构建耗时。缓存状态变化会影响总时长，所以先看上下文本身。参考 [Docker build context](https://docs.docker.com/build/concepts/context/)、[Docker 构建缓存与磁盘](https://docs.joytun.net/docker-selfhost-guide/articles/docker-disk-usage-build-cache.html)。
