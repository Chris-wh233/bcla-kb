# RocketMQ 4.8.0 LoongArch Java 发行包
此流程替换上游发行包中的三个原生 JAR，不编译 RocketMQ。本目录保存实际准备脚本，需可访问原生 LoongArch64 Docker 和下载源。

设置 WORK_DIR 为工作区，RECIPE_DIR 为本目录。脚本固定消费 WORK_DIR/rocketmq-docker/image-build/artifacts。

```sh
mkdir -p "$WORK_DIR/rocketmq-docker/image-build/artifacts/native"
cd "$WORK_DIR"
ARTIFACT_DIR="$WORK_DIR/rocketmq-docker/image-build/artifacts"
curl -fL https://repo.huaweicloud.com/apache/rocketmq/4.8.0/rocketmq-all-4.8.0-bin-release.zip -o "$ARTIFACT_DIR/rocketmq.zip"
curl -fL https://maven.loongnix.cn/loongarch/maven/io/netty/netty-all/4.0.56.Final/netty-all-4.0.56.Final.jar -o "$ARTIFACT_DIR/native/netty-all-4.0.56.Final.jar"
curl -fL https://maven.loongnix.cn/loongarch/maven/io/netty/netty-tcnative-boringssl-static/2.0.7.Final/netty-tcnative-boringssl-static-2.0.7.Final.jar -o "$ARTIFACT_DIR/native/netty-tcnative-boringssl-static-2.0.7.Final.jar"
curl -fL https://maven.loongnix.cn/loongarch/maven/net/java/dev/jna/jna/4.2.2/jna-4.2.2.jar -o "$ARTIFACT_DIR/native/jna-4.2.2.jar"
cp "$RECIPE_DIR/native-provenance.json" "$ARTIFACT_DIR/native/provenance.json"
# 替换为已验证的 LoongArch JNA/Netty/tcnative，保留其它 ZIP 内容和权限。
docker run --rm --network none -i -v "$PWD:$PWD" -w "$PWD" \
  --entrypoint python3 lcr.loongnix.cn/library/python:3.12-slim - < "$RECIPE_DIR/prepare-zip.py"
```

输出 artifacts/rocketmq-all-4.8.0-bin-release-loongarch64.zip。Netty 与 tcnative 必须保持所列配对；已在[镜像消费者](../../../images/debian/README.md)验证原生调用、TLS 和消息收发。详细替换映射见 [recipe.md](recipe.md)。
