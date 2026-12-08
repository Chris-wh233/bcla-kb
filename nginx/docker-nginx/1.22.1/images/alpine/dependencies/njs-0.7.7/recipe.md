# njs 0.7.7 in Nginx

## Applicability

Repository: https://github.com/nginx/njs. Requested version: `0.7.7`. Source identity: `6af74b6c5e120595e11df74ca8749021e5f2a7e1`. Kind: `dependency`. Targets: `njs CLI and nginx HTTP/stream modules for nginx 1.22.1 Alpine 3.24.4 loong64`.

## Inputs and dependencies

- Alpine system dependencies: Parent Dockerfile signed Alpine v3.24 repositories.

## Execution

Use the complete parent Nginx recipe context at IMAGE_CONTEXT. The parent Dockerfile downloads njs 0.7.7 at source identity6af74b6c5e120595e11df74ca8749021e5f2a7e1, applies njs-webcrypto.patch and repacks before official pkg-oss make all. This recipe is parent-bound and does not provide an independent CLI/library build. Keep the matching abuild-compat.conf and parent runtime package selection.

### Build step 1

Working directory: `${IMAGE_CONTEXT}`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "platform": "linux/loong64",
  "base": "lcr.loongnix.cn/library/alpine:3.24.4",
  "compiler": "GCC 15.2.0",
  "libc": "musl 1.2.6",
  "network": "Required during image build for pinned source downloads and signed Alpine v3.24 packages"
}
```

```sh
docker build -t lcr.loongnix.cn/library/nginx:1.22.1-alpine .
```

## Adaptations

patches/loongarch.patch is the upstream85ce598 WebCrypto key-format lifetime fix; the parent's flat njs-webcrypto.patch is the consumed copy. Append only -Wno-error=unterminated-string-initialization to existing CFLAGS. Recompute the official packaging SHA512 for the patched archive instead of reusing a different archive identity.

## Validation and limits

Parent image validation covers module loading and WebCrypto AES-GCM plus invalid key-format handling. It does not certify an independent njs binary distribution. Use the parent smoke files and documented scope.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --network none --entrypoint /bin/sh -v "$PWD/smoke/modules.conf:/etc/nginx/modules-test.conf:ro" -v "$PWD/smoke/test.js:/etc/nginx/test.js:ro" -v "$PWD/smoke/webcrypto.js:/webcrypto.js:ro" lcr.loongnix.cn/library/nginx:1.22.1-alpine -ec 'nginx -t -c /etc/nginx/modules-test.conf; njs /webcrypto.js'
```
