# EMQX Enterprise 6.3.0 / Debian
在原生 LoongArch64 辅助容器中执行，需 Docker Buildx。设置 WORKSPACE 为工作区、RECIPE_DIR 为本经验目录。

## 准备与构建
```sh
mkdir -p "$WORKSPACE"
cd "$WORKSPACE"
git clone --depth 1 --branch 6.3.0 https://github.com/emqx/emqx.git emqx-src
test "$(git -C emqx-src rev-parse HEAD)" = 021c5ef13bf8c767058626ad9b760052c273736f
curl -fL https://github.com/loongarch64-releases/emqx/releases/download/6.3.0/emqx-enterprise-6.3.0-debian-loongarch64.tar.gz -o emqx-src/emqx-enterprise-6.3.0-debian13-loong64.tar.gz
# 使用 LoongArch 成品及 LCR 基础镜像，保留官方阶段接口。
cp "$RECIPE_DIR/Dockerfile.loong64-debian14" emqx-src/deploy/docker/Dockerfile
docker buildx build --load --platform linux/loong64 \
  --build-arg BUILD_FROM=lcr.loongnix.cn/library/debian:14-slim \
  --build-arg RUN_FROM=lcr.loongnix.cn/library/debian:14-slim \
  --build-arg SOURCE_TYPE=tgz --build-arg PROFILE=emqx-enterprise --build-arg PKG_VSN=6.3.0 \
  -t emqx-enterprise:6.3.0-loong64-debian14 -f emqx-src/deploy/docker/Dockerfile emqx-src
```

## 验证与限制
```sh
docker run --rm --entrypoint /opt/emqx/bin/emqx emqx-enterprise:6.3.0-loong64-debian14 check_config
```
已验证默认入口启动及 ping 返回 pong；完整启动检查和适配原因见 [recipe.md](recipe.md)。RLOG 不兼容时回退 Mnesia；部署时配置 Erlang cookie。发行版软件包仓库可变化，不保证重建字节相同。
