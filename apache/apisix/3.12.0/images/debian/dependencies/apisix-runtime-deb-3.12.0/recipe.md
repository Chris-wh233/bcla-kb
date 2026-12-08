# API7 runtime 1.3.0 for APISIX

## Applicability

Repository: https://github.com/apache/apisix. Requested version: `3.12.0`. Source identity: `75d94c051fc940a174fbdba4ce0588c13fecf864`. Kind: `dependency`. Targets: `apache/apisix-runtime-deb:3.12.0`.

## Inputs and dependencies

- Debian Forky base: lcr.loongnix.cn/library/debian.
- Loongson LuaJIT: [../../../../../../../loongson/luajit2/v2.1-agentzh-loongarch64/artifacts/library/debian](../../../../../../../loongson/luajit2/v2.1-agentzh-loongarch64/artifacts/library/debian/recipe.md). OpenResty LuaJIT runtime
- PCRE 1: [../../../../../../../sourceforge.net/projects/pcre/8.45/artifacts/library/debian](../../../../../../../sourceforge.net/projects/pcre/8.45/artifacts/library/debian/recipe.md). OpenResty regex engine; JIT disabled
- Wasmtime C API: [../../../../../../../bytecodealliance/wasmtime/v37.0.0/artifacts/library/debian](../../../../../../../bytecodealliance/wasmtime/v37.0.0/artifacts/library/debian/recipe.md). wasm-nginx-module runtime

## Execution

Use API7 apisix-runtime/1.3.0 commit 0cd7a9b31cb7b03320c98b724c8b88335b9029da in a prepared native Debian helper. RUNTIME_SOURCE is that checkout and RECIPE_DIR this context note. Run the saved build-apisix-runtime-debian-loong64.sh with runtime_version=1.3.0 after supplying its Loongson LuaJIT checkout, native Wasmtime staging, PCRE and OpenSSL 3.2.0 prefix. Its OR_PREFIX defaults to /usr/local/openresty. Stage the installed runtime under the parent's image-context/runtime-rootfs and build image-context/Dockerfile.runtime from the parent WORKSPACE. This note is parent-bound because it relies on those prepared prefixes and staging.

### Build step 1

Working directory: `$WORKSPACE/sources/deps/apisix-runtime`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "source_repository": "https://github.com/api7/apisix-build-tools",
  "source_tag": "apisix-runtime/1.3.0",
  "source_commit": "0cd7a9b31cb7b03320c98b724c8b88335b9029da",
  "adaptation": "Saved exact LoongArch builder script and complete patch; uses staged Loongson LuaJIT and Wasmtime; reuses verified OpenSSL 3.2.0 prefix; no PCRE JIT"
}
```

```sh
runtime_version=1.3.0 bash build-apisix-runtime-debian-loong64.sh
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "base": "lcr.loongnix.cn/library/debian:forky@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "prepared_input": "image-context/runtime-rootfs; deterministic tar sha256 0bc44c4d446a599bdbc923d940859ae9a1a809e5b90a22aee5a11fcb54628752"
}
```

```sh
docker build -f image-context/Dockerfile.runtime -t apache/apisix-runtime-deb:3.12.0 image-context
```

## Adaptations

The complete effective builder delta is loongarch.patch; use it alone with the saved upstream script when reproducing the source edit. Use Loongson LuaJIT, disable PCRE 1/OpenResty JIT, stage Wasmtime and reuse the verified OpenSSL prefix. The script avoids sudo and omits etcdctl, which is not part of the official Debian APISIX image.

## Validation and limits

Runtime image production and native OpenResty/LuaJIT/configuration checks passed. Required prefixes and staged files must be present; the saved command is not a standalone bootstrap of every dependency.

### Required recovery before standalone reproduction

- Recover the complete external OpenSSL/runtime staging and script-specific source layout before treating this as a from-scratch runtime builder.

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
set -e; git -C sources/deps/luajit2-loongarch64 rev-parse --abbrev-ref HEAD; git -C sources/deps/luajit2-loongarch64 rev-parse HEAD; LD_LIBRARY_PATH=/usr/local/openresty/luajit/lib /usr/local/openresty/luajit/bin/luajit -e 'print(jit.arch, jit.version); local s=0; for i=1,1000000 do s=s+i end; print(s)'; ldd /usr/local/openresty/nginx/sbin/nginx | grep -i luajit; /usr/local/openresty/bin/openresty -t; /usr/local/openresty/bin/openresty -V 2>&1 | grep -q -- '--with-pcre-jit' && { echo 'ERROR: PCRE JIT enabled'; exit 1; } || echo 'Nginx PCRE JIT flag is absent'
```
