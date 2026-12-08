# MySQL 8.4.0 / Debian

## Applicability

Repository: https://github.com/mysql/mysql-server. Requested version: `8.4.0`. Source identity: `dc86e412f18b36ce271f791026714e8caa0ec919`. Kind: `image`. Targets: `mysql:8.4.0-loong64`.

- `mysql:8.4.0-loong64`: runtime `lcr.loongnix.cn/library/debian:forky@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b`, glibc.

## Inputs and dependencies

- native twelve DEB producer; nine consumed by image: [../../artifacts/deb/debian](../../artifacts/deb/debian/recipe.md). native twelve DEB producer; nine consumed by image
- immutable runtime base: lcr.loongnix.cn/library/debian:forky@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b.
- seventy prebuilt forky system DEBs; exact SHA256 and versions: runtime-dependencies.json.

## Execution

Use native Debianforky and the official entrypoint saved here. RECIPE_DIR names this recipe, WORKSPACE the DEB producer workspace, and IMAGE_CONTEXT the offline context. Obtain9 runtime MySQL 8.4.0-1debian14 DEBs from the shared producer and the70prebuilt system DEBs listed by exact package/version in runtime-dependencies.json. Stage them in debs/ and runtime-deps/ with Dockerfile/docker-entrypoint.sh. RUNTIME_DEBS names the prepared system-package directory. The accepted build used --network=none and a retained validated cache. The recorded tag mysql:8.4.0-loong64-timerfix was verified then published locally under mysql:8.4.0-loong64. An independently verified fresh mirror reacquisition of that exact historical package set is not recorded.

### Build step 1

Working directory: `$IMAGE_CONTEXT`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "DOCKER_HOST": "unix:///var/run/docker.sock",
  "prepared_inputs": "nine MySQL DEBs and seventy runtime OS DEBs, exact accepted Dockerfile/entrypoint"
}
```

```sh
docker build --network=none --tag mysql:8.4.0-loong64-timerfix .
```

## Adaptations

Native source adaptation belongs to the DEB producer:stable rdtime.d timer, OpenSSL 3CSR and GNU config handling plus Debian packaging. This recipe assembles its outputs while preserving upstream initialization, UID 999, service/tmpfiles and client library closure. Do not copy source build chains or unrelated RPM packaging into the image flow.

## Validation and limits

Official initialization, version 8.4.0, dpkg audit, TCP/TLS, InnoDBtransactions/rollback, JSON/utf8mb4, index/join/temp tables, timezones, plugin load, dump/restore, restart persistence and shutdown passed. Timer99800995Hz and SLEEP0.2measurement0.20046488952s passed without a CYCLE warning. Full CTest 134/136 is not all passing; hash-distribution quality remains a limit and full NDB/multi-node replication is untested. Shell/Router are omitted. verification.json/unit-rechecks.json record scope.

### Required recovery before standalone reproduction

- Prepare all9MySQLruntime DEBs and70system DEBs. If exact system package versions cannot be reacquired, resolve and verify a new compatible set rather than claiming the accepted output identity.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --network none --tmpfs /tmp:rw,exec,nosuid,size=512m --mount "type=bind,src=$WORKSPACE,dst=$WORKSPACE,readonly" --workdir /tmp --entrypoint "$WORKSPACE/src/mysql-8.4.0/release/runtime_output_directory/merge_small_tests-t" "$IMAGE_ID" --gtest_filter=RDTimeStampCounter.*
```

```text
docker run --rm --network none --tmpfs /tmp:rw,exec,nosuid,size=512m --mount "type=bind,src=$WORKSPACE,dst=$WORKSPACE,readonly" --workdir /tmp --entrypoint "$WORKSPACE/src/mysql-8.4.0/release/runtime_output_directory/merge_small_tests-t" "$IMAGE_ID" --gtest_filter=Mysys.CreateTempFile
```

```text
docker run --rm --network none --tmpfs /tmp:rw,exec,nosuid,size=512m --mount "type=bind,src=$WORKSPACE,dst=$WORKSPACE,readonly" --workdir /tmp --entrypoint "$WORKSPACE/src/mysql-8.4.0/release/runtime_output_directory/merge_large_tests-t" "$IMAGE_ID" --gtest_filter=LogTimestampTest.iso8601
```

```text
docker run --rm --network none --tmpfs /tmp:rw,exec,nosuid,size=512m --mount "type=bind,src=$WORKSPACE,dst=$WORKSPACE,readonly" --workdir /tmp --entrypoint "$WORKSPACE/src/mysql-8.4.0/release/runtime_output_directory/NodeCertificate-t" "$IMAGE_ID"
```

```text
SELECT VERSION(); SELECT TIMER_NAME,TIMER_FREQUENCY,TIMER_RESOLUTION FROM performance_schema.performance_timers WHERE TIMER_NAME='CYCLE'; SELECT SLEEP(0.2);
```

```text
sha256sum -c SHA256SUMS && gzip -t mysql-8.4.0-loong64.tar.gz
```
