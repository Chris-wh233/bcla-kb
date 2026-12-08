# Nginx 1.22.1 in FastDFS

## Applicability

Repository: https://github.com/nginx/nginx. Requested version: `1.22.1`. Source identity: `archive-sha256:9ebb333a9e82b952acd3e2b4aeb1d4ff6406f72491bab6cd9fe69f0dea737f31`. Kind: `dependency`. Targets: `loong64`.

## Inputs and dependencies

- libfastcommon: [../../../../../../libfastcommon/1.0.83/artifacts/library/debian](../../../../../../libfastcommon/1.0.83/artifacts/library/debian/recipe.md). Use the referenced producer and validate integration.
- libserverframe: [../../../../../../libserverframe/1.2.11/artifacts/library/debian](../../../../../../libserverframe/1.2.11/artifacts/library/debian/recipe.md). Use the referenced producer and validate integration.
- libfdfsclient: parent FastDFS native build before nginx.
- fastdfs-nginx-module: [../fastdfs-nginx-module-e685b56bceb490c80368c57713686ebeb1729b55](../fastdfs-nginx-module-e685b56bceb490c80368c57713686ebeb1729b55/recipe.md). Use the referenced producer and validate integration.
- PCRE 2/zlib/libcrypt: Debian system development packages in parent README.

## Execution

Use the parent's native Debian helper with installed libfastcommon, libserverframe and libfdfsclient. WORKSPACE/deps/nginx-1.22.1 contains the nginx source and WORKSPACE/deps/fastdfs-nginx-module/src the pinned FastDFS addon. ROOTFS is the parent's staging tree. Configure nginx with --add-module, install into the helper and ROOTFS. This context recipe cannot be executed before FastDFS libraries are installed.

### Build step 1

Working directory: `$WORKSPACE/deps/nginx-1.22.1`.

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
./configure --add-module="$WORKSPACE/deps/fastdfs-nginx-module/src" && make -j4 && make install && make DESTDIR="$ROOTFS" install
```

## Adaptations

Use the module commit e685b56bceb490c80368c57713686ebeb1729b55 and upstream nginx 1.22.1. The module is statically compiled into nginx and is not a separately distributed binary. The parent's libfastcommon correction and native systemPCRE2/zlib/libcrypt are required.

## Validation and limits

Parent tests validated nginx configuration, module-backed HTTP access and FastDFS file operations. No standalone addon test or independent binary artifact is claimed.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
/usr/local/nginx/sbin/nginx -V
```

```text
cmp smoke/payload.txt smoke/http-downloaded.txt
```
