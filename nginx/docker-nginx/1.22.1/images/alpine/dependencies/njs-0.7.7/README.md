# Nginx 内部 njs 0.7.7
本模块由[父镜像 Dockerfile](../../README.md)下载、修补并通过 pkg-oss 构建，不是独立产物流程。

```sh
cd "$IMAGE_CONTEXT"
# 父 Dockerfile 内应用 WebCrypto 生命周期补丁，并兼容 GCC15 的特定告警。
docker build -t lcr.loongnix.cn/library/nginx:1.22.1-alpine .
```

补丁位于 patches/loongarch.patch，父目录的 njs-webcrypto.patch 为构建消费入口。已验证模块加载和 WebCrypto。父上下文、工具链与测试说明见 [recipe.md](recipe.md)。
