# Kapacitor v1.8.0 静态二进制
原生 Alpine/musl 辅助容器，Go1.26.8、gcc、pkg-config。先准备[libflux](../../../../../flux/v0.191.0/artifacts/library/musl/README.md)，并处理其中锁文件缺口。WORKSPACE 为工作区。

```sh
git clone https://github.com/influxdata/kapacitor "$WORKSPACE/kapacitor"
git -C "$WORKSPACE/kapacitor" checkout --detach c5848b64d04a1dc4039611491891dd06872ef348
P="$(go env GOMODCACHE)/github.com/influxdata/flux@v0.191.0"
# cgo 静态构建需要 libflux 和对应 pkg-config 描述。
mkdir -p /tmp/flux-pkgconfig "$WORKSPACE/out"
cat >/tmp/flux-pkgconfig/flux.pc <<EOF
prefix=$P/libflux
libdir=$P/libflux/target/release
includedir=$P/libflux/include
Name: flux
Description: InfluxDB Flux C library
Version: 0.154.0
Libs: -L\${libdir} -lflux
Libs.private: -ldl -lpthread -lm
Cflags: -I\${includedir}
EOF
export PKG_CONFIG_PATH=/tmp/flux-pkgconfig
cd "$WORKSPACE/kapacitor"
go mod download
# 保留 Flux 功能，启用 cgo 和外部静态链接。
LDFLAGS='-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS'
CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags "$LDFLAGS" -o "$WORKSPACE/out/kapacitord" ./cmd/kapacitord
CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags "$LDFLAGS" -o "$WORKSPACE/out/kapacitor" ./cmd/kapacitor
```

输出 out/ 下两个 LoongArch 静态 ELF，已在[镜像消费者](../../../images/alpine/README.md)中通过版本检查，未完成完整功能测试。pkg-config 版本字段及依赖条件见 [recipe.md](recipe.md)。
