# RocketMQ 4.8.0 LoongArch Java 发行包准备

本配方只替换并重新打包现有上游发行包，不是 RocketMQ 源码编译。

 在有 LoongArch64 Docker daemon 访问权限的辅助环境中执行。将本经验目录复制到工作区，设置变量；工作区在宿主机和辅助容器中的绝对路径应一致。

```sh
export WORK_DIR=/absolute/path/to/rocketmq-work
export RECIPE_DIR="$WORK_DIR/recipe"
export ARTIFACT_DIR="$WORK_DIR/rocketmq-docker/image-build/artifacts"
export BUILD_CONTEXT="$WORK_DIR/build-context"
mkdir -p "$ARTIFACT_DIR/native"
cp "$RECIPE_DIR/native-provenance.json" "$ARTIFACT_DIR/native/provenance.json"
```

从 [Apache 归档](https://archive.apache.org/dist/rocketmq/4.8.0/rocketmq-all-4.8.0-bin-release.zip)或本次实际使用的 [华为云镜像](https://repo.huaweicloud.com/apache/rocketmq/4.8.0/rocketmq-all-4.8.0-bin-release.zip)取得原包，保存为 `$ARTIFACT_DIR/rocketmq.zip`。其 SHA256 为 `56bce195af3843a234f77e4248657d0f72d5da0f7f44923bd820762e7d35c548`。

从 Loongnix Maven 仓库取得以下三个 JAR，按下载文件原名放到 `$ARTIFACT_DIR/native/`。表内哈希用于识别本次已验证的准备输入。

| Maven 坐标 | 获取地址 | SHA256 |
| --- | --- | --- |
| `io.netty:netty-all:4.0.56.Final` | [下载 JAR](https://maven.loongnix.cn/loongarch/maven/io/netty/netty-all/4.0.56.Final/netty-all-4.0.56.Final.jar) | `5b0778b89f3e48837ac17ae7bca6dc69a63f30a172473fa007db097fb6509536` |
| `io.netty:netty-tcnative-boringssl-static:2.0.7.Final` | [下载 JAR](https://maven.loongnix.cn/loongarch/maven/io/netty/netty-tcnative-boringssl-static/2.0.7.Final/netty-tcnative-boringssl-static-2.0.7.Final.jar) | `ca9ac670d92b699792f5498562b0ade1cded5a629cd8f7cc069ef5b3d2e0188c` |
| `net.java.dev.jna:jna:4.2.2` | [下载 JAR](https://maven.loongnix.cn/loongarch/maven/net/java/dev/jna/jna/4.2.2/jna-4.2.2.jar) | `d41e251fff61b2bcd23e59abef30e13517c931e17587ea9b7865abaa32266218` |

Netty 与 tcnative 使用上述已验证的配对。JNA 版本保持 4.2.2，使用其中包含 LoongArch 原生库的构建。执行记录中实际采用的重打包算法已提取为 `prepare-zip.py`；该脚本保留 ZIP 目录结构、文件权限和时间戳，并检查其余文件内容。

```sh
cd "$WORK_DIR"
docker run --rm --network none -i -v "$PWD:$PWD" -w "$PWD" \
  --entrypoint python3 lcr.loongnix.cn/library/python:3.12-slim \
  - < "$RECIPE_DIR/prepare-zip.py"
```

输出为 `$ARTIFACT_DIR/rocketmq-all-4.8.0-bin-release-loongarch64.zip`，是镜像构建必需的独立二进制产物。它包含 34 个 JAR，恰好三个替换，另 87 个普通文件及条目权限、时间戳保持一致；ZIP 共 100 个条目，CRC 检查通过。本次文件大小为 12,204,062 字节，SHA256 为 `4850543dd1e378fbb061d88d3a8bbdda42b5fa7ff84b350eea6e0ae1a956d00e`。完整来源和替换映射见 `prepared-artifact.json`。

知识库保存准备方法和产物身份，ZIP 二进制另行提供。已有这一预处理 ZIP 时，可直接将它作为制作镜像或扁平项目的输入。


实际原生库、TLS 和消息消费者验证见 [镜像经验](../../../images/debian/README.md)。本次迁移没有重跑准备或测试。下列 tests 保留实际执行证据及其镜像消费上下文。
