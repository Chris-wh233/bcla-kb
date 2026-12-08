# Nginx 1.22.1 / Alpine

## Applicability

Repository: https://github.com/nginx/docker-nginx. Requested version: `1.22.1`. Source identity: `fef51235521d1cdf8b05d8cb1378a526d2abf421`. Kind: `image`. Targets: `lcr.loongnix.cn/library/nginx:1.22.1-alpine`.

- `lcr.loongnix.cn/library/nginx:1.22.1-alpine`: runtime `lcr.loongnix.cn/library/alpine:3.24.4`, musl.

## Inputs and dependencies

- njs: [dependencies/njs-0.7.7](dependencies/njs-0.7.7/recipe.md). Use the referenced producer and validate integration.
- pkg-oss: https://github.com/nginx/pkg-oss.
- Alpine build and runtime packages: v3.24 signed LoongArch64 packages.

## Execution

RECIPE is this recipe directory and IMAGE_CONTEXT a clean context. Copy exactly the Dockerfile, .dockerignore, abuild-compat.conf, njs-webcrypto.patch and four entrypoint scripts listed by COPY. Compile and package inside the single-stage Dockerfile as nobody through official pkg-oss alpine make all. Inputs are nginx 1.22.1, njs 0.7.7 and pkg-oss commit 873a91379b6884c29e9cd00dc6a35a7c93102891. No prebuilt APK/rootfs cache is required. Generated APK signatures and upstream packaging integrity mechanisms remain part of the build.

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

Use LCR Alpine 3.24.4 and temporary TUNA v3.24 repositories restored before RUN completes. Preserve CFLAGS while demoting only GCC 15 unterminated-string-initialization. Apply upstream njs 85ce59830cd54186c0125982614ff9a61efdc5b0 to repair WebCrypto key-format pointer lifetime, then regenerate the packaging SHA512 for the patched archive. The IPv6 entrypoint uses apk --no-network manifest nginx. Build dependencies are removed and runtime APK selection preserves nginx, xslt, GeoIP, image-filter, njs.

## Validation and limits

Accepted image06fdb06b2cfec3cfaf6166fc054b9fefc7fc6937b16afc8e02a270db1639859f passed version/configuration inspection, six dynamic modules, WebCrypto AES-GCM/invalid key format, default/template HTTP 200 and SIGQUIT exit0. smoke/runtime.py contains the recorded HTTP/template/shutdown probe; smoke/run.sh is a broader suite whose njs handler/stub_status assertions are not included in that verified scope. verification/existing-evidence.json identifies the accepted image and evidence sources. codex-output identifiers are conversation evidence, not BCLA execution-table rows. Build timestamp, APK revisions and generated keys can vary.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --network none --entrypoint /bin/sh -v "$PWD/smoke/modules.conf:/etc/nginx/modules-test.conf:ro" -v "$PWD/smoke/test.js:/etc/nginx/test.js:ro" -v "$PWD/smoke/webcrypto.js:/webcrypto.js:ro" lcr.loongnix.cn/library/nginx:1.22.1-alpine -ec 'nginx -t -c /etc/nginx/modules-test.conf; njs /webcrypto.js'
```

```text
python3 smoke/runtime.py
```
