# Loongson LuaJIT 2.1 / Debian

## Applicability

Repository: https://github.com/loongson/luajit2. Requested version: `v2.1-agentzh-loongarch64`. Source identity: `99cd1bd492c480c8dc7bec44309ca29df86b82b5`. Kind: `artifact`. Targets: `libluajit-5.1.so.2`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Debian/glibc"}.

## Execution

Use a native Debian LoongArch64 helper with a compiler/make. WORKSPACE contains luajit2-loongarch64 pinned to99cd1bd492c480c8dc7bec44309ca29df86b82b5. The recorded staging PREFIX is /tmp/loongson-luajit-stage; preserve library/headers and executable before ephemeral storage is removed. APISIX runtime uses the configured Loongson branch and the saved consumer script determines its integrated prefix.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native loong64",
  "abi": "Debian/glibc",
  "xcflags": "-DLUAJIT_NUMMODE=2 -DLUAJIT_ENABLE_LUA52COMPAT"
}
```

```sh
git clone --depth=1 --branch v2.1-agentzh-loongarch64 https://github.com/loongson/luajit2.git luajit2-loongarch64 && make -C luajit2-loongarch64 clean && make -C luajit2-loongarch64 -j$(nproc) XCFLAGS="-DLUAJIT_NUMMODE=2 -DLUAJIT_ENABLE_LUA52COMPAT" && rm -rf /tmp/loongson-luajit-stage && make -C luajit2-loongarch64 install PREFIX=/tmp/loongson-luajit-stage
```

## Adaptations

Use the Loongson v2.1-agentzh-loongarch64 source. Keep XCFLAGS=-DLUAJIT_NUMMODE=2 -DLUAJIT_ENABLE_LUA52COMPAT for the OpenResty consumer. No additional local source patch is recorded.

## Validation and limits

Runtime reported loongarch64 and LuaJIT 2.1.1783997243, completed a million-iteration numeric loop, resolved libluajit-5.1.so.2 and passed openresty -t in the runtime consumer. No general LuaJIT conformance suite is recorded.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
git clone --depth=1 --branch v2.1-agentzh-loongarch64 https://github.com/loongson/luajit2.git luajit2-loongarch64 && make -C luajit2-loongarch64 clean && make -C luajit2-loongarch64 -j$(nproc) XCFLAGS='-DLUAJIT_NUMMODE=2 -DLUAJIT_ENABLE_LUA52COMPAT' && rm -rf /tmp/loongson-luajit-stage && make -C luajit2-loongarch64 install PREFIX=/tmp/loongson-luajit-stage && LD_LIBRARY_PATH=/tmp/loongson-luajit-stage/lib /tmp/loongson-luajit-stage/bin/luajit -v && LD_LIBRARY_PATH=/tmp/loongson-luajit-stage/lib /tmp/loongson-luajit-stage/bin/luajit -e 'print(jit.arch, jit.version); local s=0; for i=1,1000000 do s=s+i end; print(s)'
```

```text
set -e; git -C sources/deps/luajit2-loongarch64 rev-parse --abbrev-ref HEAD; git -C sources/deps/luajit2-loongarch64 rev-parse HEAD; LD_LIBRARY_PATH=/usr/local/openresty/luajit/lib /usr/local/openresty/luajit/bin/luajit -e 'print(jit.arch, jit.version); local s=0; for i=1,1000000 do s=s+i end; print(s)'; ldd /usr/local/openresty/nginx/sbin/nginx | grep -i luajit; /usr/local/openresty/bin/openresty -t; /usr/local/openresty/bin/openresty -V 2>&1 | grep -q -- '--with-pcre-jit' && { echo 'ERROR: PCRE JIT enabled'; exit 1; } || echo 'Nginx PCRE JIT flag is absent'
```
