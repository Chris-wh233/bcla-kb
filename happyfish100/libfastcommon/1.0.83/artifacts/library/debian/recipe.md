# libfastcommon 1.0.83 / Debian

## Applicability

Repository: https://github.com/happyfish100/libfastcommon. Requested version: `1.0.83`. Source identity: `ccc84945d397762e9d043a8436048966b9f95fe4`. Kind: `artifact`. Targets: `libfastcommon`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"glibc / ELF64 LoongArch LP64D"}.

## Inputs and dependencies

- system compiler/libc: lcr.loongnix.cn/library/debian@sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b.

## Execution

Use the FastDFS native Debian/glibc build environment. WORKSPACE/deps/libfastcommon is pinned V1.0.83; ROOTFS is the shared writable install tree. Apply patches/loongarch.patch before ./make.sh. Install both into the helper for subsequent headers/linking and through DESTDIR into ROOTFS for image packaging. Preserve libfastcommon headers/library interfaces for libserverframe, FastDFS and nginx module consumers.

### Build step 1

Working directory: `$WORKSPACE/deps/libfastcommon`.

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
./make.sh && ./make.sh install && DESTDIR="$ROOTFS" ./make.sh install
```

## Adaptations

Backport upstream e009d750a5f2288fcdb6c1aba0a0a54a65f184f0 to supply free_queue_task_arg_offset and the matching task_alloc_init calculation. This is a common-code dependency correction needed by storage_dio.c; no additional architecture-specific C implementation is implied.

## Validation and limits

The library was compiled natively and used by libserverframe, FastDFS storage and nginx module; parent end-to-end file operations passed. It is verified with the parent's GCC 16.2.0/glibc2.43 environment, not a promise for unrelated ABI profiles.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
make -C deps/libfastcommon/src
```

```text
cmp smoke/payload.txt smoke/http-downloaded.txt
```
