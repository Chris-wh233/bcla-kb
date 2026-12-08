# RocketMQ 4.8.0 prepared Java distribution

## Applicability

Repository: https://github.com/apache/rocketmq. Requested version: `release-4.8.0`. Source identity: `39bb9386f10d5d8dfe81183c172a3a86f6d313bd`. Kind: `artifact`. Targets: `rocketmq-all-4.8.0-bin-release-loongarch64.zip`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Linux glibc, LoongArch ELF machine258; JDK 8 JNI; verified on Debian forky"}.

## Inputs and dependencies

- io.netty:netty-all:4.0.56.Final: https://maven.loongnix.cn/loongarch/maven/io/netty/netty-all/4.0.56.Final/netty-all-4.0.56.Final.jar.
- io.netty:netty-tcnative-boringssl-static:2.0.7.Final: https://maven.loongnix.cn/loongarch/maven/io/netty/netty-tcnative-boringssl-static/2.0.7.Final/netty-tcnative-boringssl-static-2.0.7.Final.jar.
- net.java.dev.jna:jna:4.2.2: https://maven.loongnix.cn/loongarch/maven/net/java/dev/jna/jna/4.2.2/jna-4.2.2.jar.

## Execution

WORK_DIR is the root mounted at the same absolute path for Docker. The script resolves Path.cwd()/rocketmq-docker/image-build/artifacts: place the original ZIP at rocketmq.zip, three replacement JARs under native/ and native-provenance.json as native/provenance.json. The official Apache archive and the recorded Huawei mirror supply the same4.8.0 input. Run prepare-zip.py through LCR python3.12-slim with --network none; dependencies are already downloaded. Its original input assertions and ZIP-content checks are preserved. Output rocketmq-all-4.8.0-bin-release-loongarch64.zip is the image consumer input; keep original.zip available separately when running the comparison tests.

### Build step 1

Working directory: `$WORK_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "platform": "linux/loong64",
  "preparation_image": "lcr.loongnix.cn/library/python:3.12-slim",
  "inputs": "Original RocketMQ4.8.0 ZIP plus3 verified Loongnix JARs; see README and native-provenance.json"
}
```

```sh
docker run --rm --network none -i -v "$PWD:$PWD" -w "$PWD" --entrypoint python3 lcr.loongnix.cn/library/python:3.12-slim - < "$RECIPE_DIR/prepare-zip.py"
```

## Adaptations

Replace jna4.2.2 with the same-version Loongnix native JAR, netty-all4.0.42.Final with4.0.56.Final and tcnative1.1.33.Fork26 with2.0.7.Final. The latter two are a verified pair. The script preserves archive names except replacement filenames, entry permissions, timestamps and all other file contents; it does not source-build RocketMQ.

## Validation and limits

Prepared output had100 entries,34 JARs and exactly3 replacements;87other regular files remained unchanged and CRC checks passed. Native libraries, JNI calls, epoll, BoringSSL, TLS and actual messages passed in the image consumer. These tests require that consumer's JDK/files/network setup; standalone repack success alone does not certify runtime behavior.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --network none -i -v "$PWD:$PWD" -w "$PWD" --entrypoint python3 lcr.loongnix.cn/library/python:3.12-slim - < "$RECIPE_DIR/prepare-zip.py"
```

```text
docker run --rm --network none --hostname rocketmq-native --add-host rocketmq-native:127.0.0.1 -v "$WORK_DIR/smoke:/smoke:ro" -v "$ARTIFACT_DIR/rocketmq.zip:/original.zip:ro" apache/rocketmq:4.8.0-debian sh /smoke/native-image-tests.sh
```
