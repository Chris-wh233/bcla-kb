# FastDFS 6.15.3 / Debian

## Applicability

Repository: https://github.com/happyfish100/fastdfs. Requested version: `v6.15.3`. Source identity: `3aa443ce6b2a65b4f60986c6f3943b8b2bf25631`. Kind: `image`. Targets: `fastdfs:6.15.3-loong64`, `happyfish100/fastdfs:6.15.3-loong64`.

- `fastdfs:6.15.3-loong64`: runtime `lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b`, glibc.
- `happyfish100/fastdfs:6.15.3-loong64`: runtime `lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b`, glibc.

## Inputs and dependencies

- libfastcommon: [../../../../libfastcommon/1.0.83/artifacts/library/debian](../../../../libfastcommon/1.0.83/artifacts/library/debian/recipe.md). Use the referenced producer and validate integration.
- libserverframe: [../../../../libserverframe/1.2.11/artifacts/library/debian](../../../../libserverframe/1.2.11/artifacts/library/debian/recipe.md). Use the referenced producer and validate integration.
- nginx: [dependencies/nginx-1.22.1](dependencies/nginx-1.22.1/recipe.md). Use the referenced producer and validate integration.
- fastdfs-nginx-module: [dependencies/fastdfs-nginx-module-e685b56bceb490c80368c57713686ebeb1729b55](dependencies/fastdfs-nginx-module-e685b56bceb490c80368c57713686ebeb1729b55/recipe.md). Use the referenced producer and validate integration.
- runtime base: lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b.

## Execution

Use a native Debian helper (GCC 16.2.0, Make4.4.1, glibc2.43) and the same absolute host/helper workspace for Docker mounts. RECIPE names this directory and WORKSPACE the build root. Populate source/, deps/libfastcommon, deps/libserverframe, deps/fastdfs-nginx-module and deps/nginx-1.22.1. FastDFS commit 3aa443ce6b2a65b4f60986c6f3943b8b2bf25631, libfastcommon ccc84945d397762e9d043a8436048966b9f95fe4, libserverframe848077797b9de6cbb47abad14a472cce78896d41 and module e685b56bceb490c80368c57713686ebeb1729b55 are the verified identities. Apply only the libfastcommon backport during source preparation. build-native.sh builds/install-stages libfastcommon, libserverframe, FastDFS and nginx+module in that order; artifacts/rootfs is the packaging interface. The final Dockerfile copies that tree without network or compilation.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "abi": "glibc 2.43, LP64D",
  "helper_base": "lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "compiler": "GCC 16.2.0 (Debian 16.2.0-4)",
  "make": "GNU Make 4.4.1"
}
```

```sh
./build-native.sh
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "abi": "glibc 2.43, LP64D",
  "helper_base": "lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "compiler": "GCC 16.2.0 (Debian 16.2.0-4)",
  "make": "GNU Make 4.4.1"
}
```

```sh
sed -i "s/^thread_stack_size[[:space:]]*=.*/thread_stack_size=512KB/" artifacts/rootfs/etc/fdfs/tracker.conf
```

### Build step 3

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native linux/loong64",
  "abi": "glibc 2.43, LP64D",
  "helper_base": "lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "compiler": "GCC 16.2.0 (Debian 16.2.0-4)",
  "make": "GNU Make 4.4.1"
}
```

```sh
DOCKER_BUILDKIT=0 docker build --network=none -t happyfish100/fastdfs:6.15.3-loong64 -t fastdfs:6.15.3-loong64 .
```

## Adaptations

Tracker thread_stack_size must be512KB because measured PTHREAD_STACK_MIN is131072bytes; build-native.sh sets it after copying upstream configuration, so do not reapply patches/loongarch.patch. Storage already uses512KB. Use Nginx1.22.1 with systemPCRE2. The libfastcommon upstream API backport supplies free_queue_task_arg_offset; keep that patch in its shared producer. The derived Dockerfile preserves official entrypoint, volume and ports on native Debian.

## Validation and limits

Native binaries and libraries were inspected; tracker/storage activation, nginx -t and real file upload/download/readback passed using the saved tests/read-write.sh with a fresh SMOKE_CONTAINER and self hostname fdfs-smoke. The accepted build-native.sh combines the source-build and required configuration operations; a single fresh execution of that consolidated script is not independently recorded. Output bytes may differ with timestamps or toolchain changes.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
artifacts/rootfs/usr/bin/fdfs_storaged -V; file artifacts/rootfs/usr/bin/fdfs_storaged
```

```text
docker exec "$SMOKE_CONTAINER" sh -c '/usr/local/nginx/sbin/nginx -t; /usr/bin/fdfs_monitor /etc/fdfs/client.conf'
```

```text
docker exec "$SMOKE_CONTAINER" sh /tmp/read-write.sh; cmp smoke/payload.txt smoke/http-downloaded.txt
```

```text
cmp artifacts/PROJECT-SHA256SUMS smoke/IMAGE-PROJECT-SHA256SUMS
```
