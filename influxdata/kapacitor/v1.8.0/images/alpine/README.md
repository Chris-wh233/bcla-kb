# Kapacitor v1.8.0 / Alpine
先按[二进制经验](../../artifacts/binary/musl-static/README.md)准备 out/kapacitord 和 out/kapacitor；也可使用已验证的同版本 musl 静态产物。设置 WORKSPACE、RECIPE_DIR。

```sh
cd "$WORKSPACE"
git clone https://github.com/influxdata/influxdata-docker influxdata-docker
git -C influxdata-docker checkout --detach 919cb35e19cfc9f48239b21455a5852f0ab4bd55
# 以原生静态产物替换官方 amd64 下载，保持配置和入口布局。
cp "$RECIPE_DIR/Dockerfile.loong64-alpine" .
docker build --pull=false -f Dockerfile.loong64-alpine -t kapacitor:1.8.0-alpine-loong64 .
docker run --rm --entrypoint /usr/bin/kapacitor kapacitor:1.8.0-alpine-loong64 version
docker run --rm kapacitor:1.8.0-alpine-loong64 kapacitord version
```

已验证程序版本、安装路径和配置存在；没有完整服务功能测试。二进制源码生产涉及 libflux 的前置缺口，详见 [recipe.md](recipe.md)。
