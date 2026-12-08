# MySQL 5.7.39 Generic 镜像 / Loongnix
需要原生 LoongArch64 Docker、Loongnix Server23.3 基础镜像、[Generic包](../../artifacts/generic/glibc/README.md)及静态 gosu1.19。gosu 的可恢复来源见 gosu.json，没有声明公开下载地址。
设置 RECIPE、WORKSPACE、PREPARED_GENERIC_PACKAGE、PREPARED_GOSU。

```sh
mkdir -p "$WORKSPACE/image-generic"
cp "$RECIPE/Dockerfile" "$RECIPE/my.cnf" "$RECIPE/docker-entrypoint.sh" "$WORKSPACE/image-generic/"
# 保留原生 glibc2.38 Generic 目录结构，不替换为其它架构或打包路线。
cp "$PREPARED_GENERIC_PACKAGE" "$WORKSPACE/image-generic/mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz"
cp "$PREPARED_GOSU" "$WORKSPACE/image-generic/gosu"
chmod 755 "$WORKSPACE/image-generic/gosu" "$WORKSPACE/image-generic/docker-entrypoint.sh"
cd "$WORKSPACE"
docker --host unix:///var/run/docker.sock build -t mysql:5.7.39-loongnix23.3 image-generic
docker run --rm mysql:5.7.39-loongnix23.3 mysqld --version
```

数据卷挂载到 /usr/local/mysql/data；配置 /etc/my.cnf，socket /var/run/mysqld/mysqld.sock。
已验证初始化、SQL/TLS、dump/restore 和重启持久化。CTest29/29，未覆盖完整 MTR、多节点复制或独立 Shell。更多限制及计时器适配见 [recipe.md](recipe.md)。
