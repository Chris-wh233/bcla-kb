# Nginx 1.22.1 / Alpine
需要原生 LoongArch64 Docker 环境及网络。设置 RECIPE 为本目录，IMAGE_CONTEXT 为新的构建目录。

```sh
mkdir -p "$IMAGE_CONTEXT"
cp "$RECIPE/Dockerfile" "$RECIPE/.dockerignore" "$RECIPE/abuild-compat.conf" "$RECIPE/njs-webcrypto.patch" "$IMAGE_CONTEXT/"
cp "$RECIPE/docker-entrypoint.sh" "$RECIPE/10-listen-on-ipv6-by-default.sh" "$RECIPE/20-envsubst-on-templates.sh" "$RECIPE/30-tune-worker-processes.sh" "$IMAGE_CONTEXT/"
cd "$IMAGE_CONTEXT"
chmod +x docker-entrypoint.sh 10-listen-on-ipv6-by-default.sh 20-envsubst-on-templates.sh 30-tune-worker-processes.sh
# 单阶段内构建原生 APK；保留 njs WebCrypto 修复及 GCC15 特定告警兼容参数。
docker build -t lcr.loongnix.cn/library/nginx:1.22.1-alpine .
docker run --rm lcr.loongnix.cn/library/nginx:1.22.1-alpine nginx -v
```

Dockerfile 从固定 pkg-oss 提交获取打包逻辑并构建 nginx/njs，使用 LCR Alpine3.24.4。无需额外 APK 缓存或本地二进制。
已验证六个动态模块加载、WebCrypto、HTTP、模板替换和正常退出；完整测试边界及原因见 [recipe.md](recipe.md)。
