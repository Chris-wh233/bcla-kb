# Apache APISIX 3.12.0 / Debian

## Applicability

Repository: https://github.com/apache/apisix. Requested version: `3.12.0`. Source identity: `75d94c051fc940a174fbdba4ce0588c13fecf864`. Kind: `image`. Targets: `apache/apisix-runtime-deb:3.12.0`, `apache/apisix:3.12.0`.

- `apache/apisix-runtime-deb:3.12.0`: runtime `lcr.loongnix.cn/library/debian:forky@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b`, glibc.
- `apache/apisix:3.12.0`: runtime `apache/apisix-runtime-deb:3.12.0`, glibc.

## Inputs and dependencies

- APISIX runtime base image: [dependencies/apisix-runtime-deb-3.12.0](dependencies/apisix-runtime-deb-3.12.0/recipe.md). Required FROM base for Stage 2 apache/apisix:3.12.0
- Loongson LuaJIT: [../../../../../loongson/luajit2/v2.1-agentzh-loongarch64/artifacts/library/debian](../../../../../loongson/luajit2/v2.1-agentzh-loongarch64/artifacts/library/debian/recipe.md). OpenResty runtime JIT and Lua ABI
- PCRE 1: [../../../../../sourceforge.net/projects/pcre/8.45/artifacts/library/debian](../../../../../sourceforge.net/projects/pcre/8.45/artifacts/library/debian/recipe.md). OpenResty PCRE regex engine
- Wasmtime C API: [../../../../../bytecodealliance/wasmtime/v37.0.0/artifacts/library/debian](../../../../../bytecodealliance/wasmtime/v37.0.0/artifacts/library/debian/recipe.md). OpenResty wasm-nginx-module runtime
- APISIX application rootfs: https://github.com/apache/apisix@75d94c051fc940a174fbdba4ce0588c13fecf864.

## Execution

RECIPE_DIR names this recipe and WORKSPACE contains image-context/ with runtime-rootfs/ and apisix-rootfs/. Runtime production is described by the parent-bound API7 runtime note and shared LuaJIT, PCRE, Wasmtime artifact recipes. APISIX source commit 75d94c051fc940a174fbdba4ce0588c13fecf864 and official Dockerfile commitb96636c559c05a118b4bfed1f193288bbad912a0 are the baselines. The recorded application preparation ran lua5.1 /usr/local/openresty/luajit/bin/luarocks install apisix-master-0.rockspec --tree=/usr/local/apisix/deps --only-deps, then make install ENV_INST_PREFIX=/usr/local ENV_INST_BINDIR=/usr/bin ENV_NGINX_EXEC=/usr/local/openresty/bin/openresty. Stage the resulting installed tree at apisix-rootfs, preserving expected absolute destinations. Build the runtime image first, then final APISIX from it. The two image-context Dockerfiles and startup/test configuration are saved.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "base": "lcr.loongnix.cn/library/debian:forky@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "stage": "1/2; independently builds the required runtime image before APISIX",
  "prepared_input": "image-context/runtime-rootfs; deterministic tar sha256 0bc44c4d446a599bdbc923d940859ae9a1a809e5b90a22aee5a11fcb54628752"
}
```

```sh
docker build -f image-context/Dockerfile.runtime -t apache/apisix-runtime-deb:3.12.0 image-context
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "stage": "2/2; Dockerfile starts FROM apache/apisix-runtime-deb:3.12.0",
  "prepared_input": "image-context/apisix-rootfs; deterministic tar sha256 392eed1ed3a411a66921af6758d529f96e74736b47e319ad7e82e8725f9cca1f",
  "dockerfile_note": "The saved Dockerfile was used by the successful image build."
}
```

```sh
docker build -f image-context/Dockerfile -t apache/apisix:3.12.0 image-context
```

## Adaptations

Use the configured Loongson LuaJIT branch, non-JIT PCRE 1 and native Wasmtime C API. The final Dockerfile guards ngx.re JIT stack sizing on LoongArch, matching the retained source patch. Keep /usr/local/openresty and /usr/local/apisix layout and LuaRocks consumer paths.

## Validation and limits

Both native images were built. Tests confirmed OpenResty 1.27.1.1, Loongson LuaJIT 2.1.1783997243, jit.arch=loongarch64, resolved shared libraries and openresty -t. APISIX stayed running without JIT allocation failures or worker crashes; HTTP 503 was expected for the unavailable web1 fixture and does not validate a live backend.

### Required recovery before standalone reproduction

- The two prepared installed trees are external inputs. Recreate or recover their complete staging/install context before a fresh-workspace build; copying the saved Dockerfiles alone is insufficient.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
printf '%s\n' '--- runtime image identity ---'
docker image inspect apache/apisix-runtime-deb:3.12.0 --format '{{.Id}} {{.Os}}/{{.Architecture}} size={{.Size}} title={{index .Config.Labels "org.opencontainers.image.title"}}'
printf '%s\n' '--- final image identity and parent ---'
docker image inspect apache/apisix:3.12.0 --format '{{.Id}} {{.Os}}/{{.Architecture}} size={{.Size}} parent={{.Parent}}'
printf '%s\n' '--- runtime consumer checks ---'
docker run --rm --entrypoint sh apache/apisix-runtime-deb:3.12.0 -ec 'luajit -e '\''assert(jit.arch == "loongarch64"); print(jit.arch, jit.version)'\''; openresty -V 2>&1 | head -n 3; ! ldd /usr/local/openresty/nginx/sbin/nginx | grep -F "not found"'
printf '%s\n' '--- final image consumer checks ---'
docker run --rm --entrypoint sh apache/apisix:3.12.0 -ec 'apisix version; luajit -e '\''assert(jit.arch == "loongarch64"); print(jit.arch, jit.version)'\''; openresty -t'
printf '%s\n' '--- final history begins from runtime ---'
docker history --no-trunc apache/apisix:3.12.0 | head -n 5
```

```text
set -eu
name=apisix312-runtime-base-smoke
docker rm -f "$name" >/dev/null 2>&1 || true
trap 'docker rm -f "$name" >/dev/null 2>&1 || true' EXIT
docker run -d --name "$name" \
  -v "$PWD/image-context/test-config/config.yaml:/usr/local/apisix/conf/config.yaml:ro" \
  -v "$PWD/image-context/test-config/apisix.yaml:/usr/local/apisix/conf/apisix.yaml:ro" \
  apache/apisix:3.12.0 >/dev/null
sleep 5
state=$(docker inspect "$name" --format '{{.State.Status}}')
test "$state" = running
printf 'state=%s\n' "$state"
docker exec "$name" /usr/local/openresty/luajit/bin/luajit -e 'local socket=require("socket"); local s=assert(socket.tcp()); s:settimeout(5); assert(s:connect("127.0.0.1",9080)); assert(s:send("GET /get HTTP/1.0\r\nHost: localhost\r\n\r\n")); local line=assert(s:receive("*l")); print(line); assert(line:find("503",1,true), "expected unavailable web1 upstream HTTP 503"); s:close()'
if docker logs "$name" 2>&1 | grep -Ei 'SIGSEGV|segmentation fault|pcre jit stack allocation failed'; then exit 1; fi
printf '%s\n' 'startup smoke passed: YAML route responded; APISIX remained running without PCRE JIT or worker crash'

```

```text
set -eu
for image in apache/apisix-runtime-deb:3.12.0 apache/apisix:3.12.0; do
  docker image inspect "$image" --format 'image={{index .RepoTags 0}} id={{.Id}} os={{.Os}} arch={{.Architecture}} size={{.Size}} layers={{len .RootFS.Layers}} env={{json .Config.Env}}'
done
```
