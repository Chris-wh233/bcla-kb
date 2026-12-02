# RocketMQ 4.8.0 Debian / LoongArch64

最终目标为 `apache/rocketmq:4.8.0-debian`。复用 RocketMQ 4.8.0 上游二进制发行包，在本地完成三个原生依赖 JAR 的替换并重新打包，然后用官方容器模板派生的 Dockerfile 构建镜像。RocketMQ 本体无需源码编译。

项目版本为 `release-4.8.0`，源码 commit 为 `39bb9386f10d5d8dfe81183c172a3a86f6d313bd`。容器模板为 [apache/rocketmq-docker](https://github.com/apache/rocketmq-docker/tree/56bebfc4a6a3555e4fb1bdab9d8979eaa4d39c16/image-build)，commit `56bebfc4a6a3555e4fb1bdab9d8979eaa4d39c16` 的 `Dockerfile-ubuntu`；最终文件为本目录的 `Dockerfile-debian`。官方三个启动脚本按原字节保存在 `scripts/`。

两个构建阶段均使用 `lcr.loongnix.cn/library/eclipse-temurin:8-jdk-forky`。验证时摘要为 `sha256:70edd7f83966f2d9bc188f1f3239993efb4a1703fc453ee6da37f94db55244a8`，提供 Debian forky/sid、glibc、JDK 8u492 和 OpenJDK 64-Bit Server VM。基础镜像需提供 JDK 8 Server VM，本次直接使用该已验证镜像。

**准备二进制 ZIP。** 按[产物经验](../../artifacts/generic/debian/README.md)准备已替换原生 JAR 的发行包，或复用已验证产物。原包及替换过程归产物经验，最终镜像消费准备后的 ZIP。

```sh
export WORK_DIR=/absolute/path/to/rocketmq-work
export RECIPE_DIR=/absolute/path/to/images/debian
export ARTIFACT_DIR="$WORK_DIR/rocketmq-docker/image-build/artifacts"
export BUILD_CONTEXT="$WORK_DIR/build-context"
```

**构建最终镜像。** 构建上下文由预处理 ZIP、最终 Dockerfile 和官方启动脚本组成。以下流程与成功构建采用的最小上下文一致。

```sh
mkdir -p "$BUILD_CONTEXT/artifacts"
cp "$RECIPE_DIR/Dockerfile-debian" "$BUILD_CONTEXT/Dockerfile-debian"
cp -a "$RECIPE_DIR/scripts" "$BUILD_CONTEXT/"
cp "$ARTIFACT_DIR/rocketmq-all-4.8.0-bin-release-loongarch64.zip" "$BUILD_CONTEXT/artifacts/"
cd "$BUILD_CONTEXT"
docker build --pull=false --network=host --platform=linux/loong64 \
  --build-arg version=4.8.0 -f Dockerfile-debian \
  -t apache/rocketmq:4.8.0-debian .
```

Dockerfile 的 builder 阶段安装 unzip，COPY 本地 ZIP 并解压；运行阶段沿用官方用户 UID 3000、端口和启动脚本。依赖准备已在 ZIP 产物阶段完成。最终 Dockerfile 按任务约定只消费该 ZIP，不执行哈希或签名校验。

**验证最终镜像。** `tests/` 保存最终通过的原生库、TLS、消息收发检查及配置。测试脚本的目录和容器名称已归一化；测试逻辑与成功执行记录一致。

```sh
mkdir -p "$WORK_DIR/smoke" "$WORK_DIR/verification"
cp "$RECIPE_DIR/tests/"*.java "$WORK_DIR/smoke/"
cp "$RECIPE_DIR/tests/"*.properties "$WORK_DIR/smoke/"
cp "$RECIPE_DIR/tests/native-image-tests.sh" "$WORK_DIR/smoke/"
cp "$RECIPE_DIR/tests/run-broker-tests.sh" "$WORK_DIR/verification/"
cd "$WORK_DIR"
docker run --rm --network none \
  --hostname rocketmq-native --add-host rocketmq-native:127.0.0.1 \
  -v "$PWD/smoke:/smoke:ro" \
  -v "$ARTIFACT_DIR/rocketmq.zip:/original.zip:ro" \
  apache/rocketmq:4.8.0-debian sh /smoke/native-image-tests.sh
sh verification/run-broker-tests.sh
```

最终已验证的镜像 ID 为 `sha256:31374b062fc36961b2b9d34e0a8e3bed29b9d2e6794a1aa976cbd88deaf756db`，平台 `linux/loong64`。验证结果包括：

- 34 个 JAR 的文件集合和内容身份正确，31 个保持上游原样；三个原生组件均包含 LoongArch ELF。
- 默认用户 UID 3000 下，JNA 的 mlock、madvise、munlock 返回 0，原生 epoll 成功绑定端口，BoringSSL 可用。
- RocketMQ 使用 EpollEventLoopGroup 和 OpenSslServerContext，连续 10 次 TLS 请求往返通过。
- 官方 NameServer、Broker 启动成功，集群版本 V4_8_0，生产者 SEND_OK，消费者读回完全相同的消息。
- 开启文件预热、临时存储池后，commitlog 的 mlock、madvise 返回 0；JDK 的 G1/CMS 可用，基础镜像层继承关系正确。

本次未进行完整回归、长时间压力测试或镜像发布，没有功能省略。执行 ID 仅标识本地任务证据；可复用命令和输入地址均已在此给出。
