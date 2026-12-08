# EMQX Enterprise 6.3.0 / Debian

## Applicability

Repository: https://github.com/emqx/emqx. Requested version: `v6.3.0`. Source identity: `021c5ef13bf8c767058626ad9b760052c273736f`. Kind: `image`. Targets: `debian-14-slim`.

- `debian-14-slim`: runtime `lcr.loongnix.cn/library/debian:14-slim`, glibc.

## Inputs and dependencies

- EMQX Enterprise distribution: https://github.com/loongarch64-releases/emqx/releases/download/6.3.0/emqx-enterprise-6.3.0-debian-loongarch64.tar.gz.
- stunnel static curl: https://github.com/stunnel/static-curl/releases/download/8.20.0/curl-linux-loongarch64-glibc-8.20.0.tar.xz.
- Debian base image: lcr.loongnix.cn/library/debian:14-slim.

## Execution

Use a native LoongArch64 helper with Docker Buildx and a shared workspace. WORKSPACE is the parent of emqx-src; RECIPE_DIR names this recipe. Download the native EMQX archive and place it under the upstream builder_tgz expected Debian 13/loong64 filename even though the final runtime is Debian 14. Copy Dockerfile.loong64-debian14 to deploy/docker/Dockerfile, then use the recorded BUILD_FROM/RUN_FROM, SOURCE_TYPE, PROFILE and PKG_VSN overrides. The archive is acquired, not compiled. The static curl source is fetched by the retained Dockerfile.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "helper": "native LoongArch64 Debian helper based on the requested Debian 14 slim image",
  "docker_buildx": "0.29.1",
  "network": "BCLA direct=true; standard helper proxy overlay masked",
  "build_args": {
    "BUILD_FROM": "lcr.loongnix.cn/library/debian:14-slim",
    "RUN_FROM": "lcr.loongnix.cn/library/debian:14-slim",
    "SOURCE_TYPE": "tgz",
    "PROFILE": "emqx-enterprise",
    "PKG_VSN": "6.3.0"
  }
}
```

```sh
set -eu
src=emqx-src
pkg=emqx630-candidate/emqx-enterprise-6.3.0-debian-loongarch64.tar.gz
expected=fbf1f7a2df89598fc21b0ad0ba63de0677d28cd54f62f3283221286e7b43d48d
actual=$(sha256sum "$pkg" | cut -d ' ' -f1)
test "$actual" = "$expected"
test "$(sha256sum "$src/emqx-enterprise-6.3.0-debian13-loong64.tar.gz" | cut -d ' ' -f1)" = "$expected"
docker buildx build --load --progress=plain --platform linux/loong64 \
  --build-arg BUILD_FROM=lcr.loongnix.cn/library/debian:14-slim \
  --build-arg RUN_FROM=lcr.loongnix.cn/library/debian:14-slim \
  --build-arg SOURCE_TYPE=tgz \
  --build-arg PROFILE=emqx-enterprise \
  --build-arg PKG_VSN=6.3.0 \
  -t emqx-enterprise:6.3.0-loong64-debian14 \
  -f "$src/deploy/docker/Dockerfile" "$src"
```

## Adaptations

The Dockerfile maps bases to LCR, accepts the LoongArch distribution through the original stage interface and copies a static curl executable into the runtime. patches/loongarch.patch records the upstream delta. Tags and apt packages can move; record actual inputs when rebuilding.

## Validation and limits

Configuration checking and default-entrypoint startup passed; emqx ping returned pong and MQTT/TLS/WebSocket listeners appeared. The runtime falls back from RLOG to Mnesia and warns about the default Erlang cookie. These probes are not a full broker workload test. Artifact hashes in build evidence identify the verified inputs; the quick guide adds no discretionary checksum commands.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
img=emqx-enterprise:6.3.0-loong64-debian14
docker image inspect --format 'ID={{.Id}} OS={{.Os}} ARCH={{.Architecture}} USER={{.Config.User}} ENTRYPOINT={{json .Config.Entrypoint}} CMD={{json .Config.Cmd}} ENV={{json .Config.Env}}' "$img"
docker run --rm --platform linux/loong64 --entrypoint /opt/emqx/bin/emqx "$img" check_config
```

```text
set -eu
img=emqx-enterprise:6.3.0-loong64-debian14
name="bcla-emqx630-smoke-$$"
cleanup() { docker rm -f "$name" >/dev/null 2>&1 || true; }
trap cleanup EXIT
docker run -d --platform linux/loong64 --name "$name" "$img"
i=0
until [ "$i" -ge 45 ]; do
  state=$(docker inspect --format '{{.State.Status}}' "$name")
  if [ "$state" != running ]; then
    docker logs "$name"
    echo "container stopped before ready: $state" >&2
    exit 1
  fi
  if docker exec "$name" /opt/emqx/bin/emqx ping; then
    echo "DEFAULT_ENTRYPOINT_STARTUP=PASS"
    docker logs "$name" 2>&1 | tail -n 30
    exit 0
  fi
  i=$((i + 1))
  sleep 2
done
docker logs "$name"
echo "EMQX ping readiness timeout" >&2
exit 1
```
