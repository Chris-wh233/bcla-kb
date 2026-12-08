# RocketMQ 4.8.0 / Debian

## Applicability

Repository: https://github.com/apache/rocketmq. Requested version: `release-4.8.0`. Source identity: `39bb9386f10d5d8dfe81183c172a3a86f6d313bd`. Kind: `image`. Targets: `apache/rocketmq:4.8.0-debian`.

- `apache/rocketmq:4.8.0-debian`: runtime `lcr.loongnix.cn/library/eclipse-temurin:8-jdk-forky`, glibc.

## Inputs and dependencies

- eclipse-temurin: lcr.loongnix.cn/library/eclipse-temurin:8-jdk-forky.
- io.netty:netty-all:4.0.56.Final: https://maven.loongnix.cn/loongarch/maven/io/netty/netty-all/4.0.56.Final/netty-all-4.0.56.Final.jar.
- io.netty:netty-tcnative-boringssl-static:2.0.7.Final: https://maven.loongnix.cn/loongarch/maven/io/netty/netty-tcnative-boringssl-static/2.0.7.Final/netty-tcnative-boringssl-static-2.0.7.Final.jar.
- net.java.dev.jna:jna:4.2.2: https://maven.loongnix.cn/loongarch/maven/net/java/dev/jna/jna/4.2.2/jna-4.2.2.jar.
- prepared RocketMQ distribution: [../../artifacts/generic/debian](../../artifacts/generic/debian/recipe.md). Use the referenced producer and validate integration.

## Execution

BUILD_CONTEXT is a minimal directory containing Dockerfile-debian, scripts/ and artifacts/rocketmq-all-4.8.0-bin-release-loongarch64.zip from the shared producer. The upstream container baseline is apache/rocketmq-docker commit 56bebfc4a6a3555e4fb1bdab9d8979eaa4d39c16, image-build/Dockerfile-ubuntu; RocketMQ source identity is39bb9386f10d5d8dfe81183c172a3a86f6d313bd. Both stages use LCR eclipse-temurin8-jdk-forky with JDK 8 Server VM. For consumer tests, WORK_DIR/smoke receives tests/*.java, tests/*.properties and native-image-tests.sh; WORK_DIR/verification receives run-broker-tests.sh. ARTIFACT_DIR/rocketmq.zip is mounted as /original.zip for the unchanged-file comparison; stage that original too before test. Follow the recorded test commands with those directory definitions.

### Build step 1

Working directory: `$BUILD_CONTEXT`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "platform": "linux/loong64",
  "version": "4.8.0",
  "base": "lcr.loongnix.cn/library/eclipse-temurin:8-jdk-forky",
  "base_digest": "sha256:70edd7f83966f2d9bc188f1f3239993efb4a1703fc453ee6da37f94db55244a8",
  "context": "Dockerfile-debian + scripts/ + artifacts/rocketmq-all-4.8.0-bin-release-loongarch64.zip; assembled using README"
}
```

```sh
docker build --pull=false --network=host --platform=linux/loong64 --build-arg version=4.8.0 -f Dockerfile-debian -t apache/rocketmq:4.8.0-debian .
```

## Adaptations

Retain the upstream two stages and startup scripts but extract the verified prepared ZIP instead of an incompatible native Java bundle. Runtime remains UID 3000 and preserves ports/layout. Java replacements belong to the artifact producer; the Dockerfile only consumes the completed ZIP. No RocketMQ application source patch is required.

## Validation and limits

Tests confirmed LoongArch native libraries and JNA mlock/madvise/munlock, epoll bind, BoringSSL availability, EpollEventLoopGroup/OpenSslServerContext and10 TLS round trips. Official NameServer/Broker started at V4_8_0 and producer SEND_OK plus identical consumer readback passed. File preheat/temporary pool native calls, G1/CMS and base-layer ancestry were checked. No full regression, stress test or feature omission is claimed.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --network none --hostname rocketmq-native --add-host rocketmq-native:127.0.0.1 -v "$WORK_DIR/smoke:/smoke:ro" -v "$ARTIFACT_DIR/rocketmq.zip:/original.zip:ro" apache/rocketmq:4.8.0-debian sh /smoke/native-image-tests.sh
```

```text
docker run --rm --network none apache/rocketmq:4.8.0-debian sh -c 'set -eu; java -XX:+UseG1GC -version; java -XX:+UseConcMarkSweepGC -version; test "$(id -u)" = 3000'
```

```text
sh verification/run-broker-tests.sh
```
