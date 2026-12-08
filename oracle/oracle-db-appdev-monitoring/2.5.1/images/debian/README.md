# Oracle Observability Exporter 2.5.1 / Debian
路线为 goora，使用 Go 1.27.4 和原生 LoongArch64 Docker 环境，无需 Oracle Instant Client。设置 WORKSPACE、RECIPE_DIR。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/oracle/oracle-db-appdev-monitoring.git "$WORKSPACE/source"
git -C "$WORKSPACE/source" checkout --detach b578a3abc050113957f7aa50e0ae8f748095fd77
cd "$WORKSPACE/source"
# 按锁定的 Go 模块生成 vendor；编译阶段使用 -mod=vendor。
CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go mod vendor
# 使用 LCR Go/Debian 镜像及纯 Go 驱动，避免本地 Oracle 客户端依赖。
cp "$RECIPE_DIR/Dockerfile.loong64-goora" Dockerfile
docker build --platform linux/loong64 --target exporter-goora \
  --build-arg VERSION=2.5.1 --build-arg GOARCH=loong64 \
  --build-arg TAGS=goora --build-arg CGO_ENABLED=0 \
  -t lcr.loongnix.cn/oracle/observability-exporter:2.5.1 .
```

已验证静态 LoongArch ELF、UID1000、/metrics 返回版本信息及 SIGTERM 正常退出。未连接真实 Oracle，SQL 指标、钱包/TLS 和 Vault 未验收。go-ora 属于上游实验路线，详见 [recipe.md](recipe.md)。
