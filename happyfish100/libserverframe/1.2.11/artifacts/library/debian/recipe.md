# libserverframe 1.2.11 / Debian

## Applicability

Repository: https://github.com/happyfish100/libserverframe. Requested version: `1.2.11`. Source identity: `848077797b9de6cbb47abad14a472cce78896d41`. Kind: `artifact`. Targets: `libserverframe`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"glibc / ELF64 LoongArch LP64D"}.

## Inputs and dependencies

- libfastcommon: [../../../../../libfastcommon/1.0.83/artifacts/library/debian](../../../../../libfastcommon/1.0.83/artifacts/library/debian/recipe.md). Use the referenced producer and validate integration.

## Execution

Build the pinned V1.2.11 checkout in WORKSPACE/deps/libserverframe after installing the referenced compatible libfastcommon into the helper. ROOTFS is the same install tree used by FastDFS. Execute ./make.sh and install to both helper and DESTDIR so compilation and image packaging use the same outputs.

### Build step 1

Working directory: `$WORKSPACE/deps/libserverframe`.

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

No libserverframe source modification is recorded. Keep the validated libfastcommon backport and consistent native toolchain/ABI.

## Validation and limits

Native library loading and FastDFS/nginx integration passed through the parent file-transfer tests. No separate comprehensive libserverframe test suite is claimed.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
make -C deps/libserverframe/src
```

```text
cmp smoke/payload.txt smoke/http-downloaded.txt
```
