# MySQL 8.4.0 / Debian
先按[DEB经验](../../artifacts/deb/debian/README.md)准备12个原生包，镜像仅消费9个运行包。还需要 runtime-dependencies.json 中70个系统 DEB；历史固定版本可能不再由当前源提供，缺失时应重新确认依赖和验收。
设置 RECIPE_DIR、WORKSPACE（DEB构建工作区）、IMAGE_CONTEXT（新目录）、RUNTIME_DEBS（系统包目录）。

```sh
mkdir -p "$IMAGE_CONTEXT/debs" "$IMAGE_CONTEXT/runtime-deps"
cp "$RECIPE_DIR/Dockerfile" "$RECIPE_DIR/docker-entrypoint.sh" "$IMAGE_CONTEXT/"
# 仅安装最终镜像需要的原生包，开发和测试包不进入镜像。
for pkg in libmysqlclient24 mysql-client mysql-common mysql-community-client-core mysql-community-client-plugins mysql-community-client mysql-community-server-core mysql-community-server mysql-server; do
  cp "$WORKSPACE/src/${pkg}_8.4.0-1debian14_loong64.deb" "$IMAGE_CONTEXT/debs/"
done
cp "$RUNTIME_DEBS/"*.deb "$IMAGE_CONTEXT/runtime-deps/"
cd "$IMAGE_CONTEXT"
docker build --network=none --tag mysql:8.4.0-loong64 .
docker run --rm mysql:8.4.0-loong64 mysqld --version
```

Dockerfile 使用准备好的本地 DEB 离线安装，保留官方入口。已验证 SQL/TLS、持久化和计时器；完整 CTest134/136 的限制仍保留。准备系统包的条件及详细测试见 [recipe.md](recipe.md)。
