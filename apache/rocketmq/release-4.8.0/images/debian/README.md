# RocketMQ 4.8.0 / Debian
先按[发行包经验](../../artifacts/generic/debian/README.md)准备已替换原生 JAR 的 ZIP。原生 LoongArch64 Docker 环境，基础镜像为 LCR eclipse-temurin:8-jdk-forky。
RECIPE_DIR 为本目录，WORK_DIR 为工作区，ARTIFACT_DIR 为已准备发行包所在目录。

```sh
BUILD_CONTEXT="$WORK_DIR/build-context"
mkdir -p "$BUILD_CONTEXT/artifacts"
cp "$RECIPE_DIR/Dockerfile-debian" "$BUILD_CONTEXT/"
cp -a "$RECIPE_DIR/scripts" "$BUILD_CONTEXT/"
# 消费替换后的 Java 发行包；保留官方用户、端口和启动脚本。
cp "$ARTIFACT_DIR/rocketmq-all-4.8.0-bin-release-loongarch64.zip" "$BUILD_CONTEXT/artifacts/"
cd "$BUILD_CONTEXT"
docker build --pull=false --network=host --platform=linux/loong64 \
  --build-arg version=4.8.0 -f Dockerfile-debian -t apache/rocketmq:4.8.0-debian .
```

已验证 UID3000 下原生调用、TLS、NameServer/Broker 和消息收发。tests/ 保存所需 Java 程序及脚本，测试前还需原发行包作比较输入。没有完整回归或长时间压力测试；测试目录准备及适配说明见 [recipe.md](recipe.md)。
