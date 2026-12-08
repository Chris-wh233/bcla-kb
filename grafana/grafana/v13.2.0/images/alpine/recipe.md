# Grafana v13.2.0 / Alpine

## Applicability

Repository: https://github.com/grafana/grafana.git. Requested version: `v13.2.0`. Source identity: `f681b1359f6a0b8ecb9f2c49a88ac72b75bde73b`. Kind: `image`. Targets: `grafana image`.

- `grafana image`: runtime `lcr.loongnix.cn/library/alpine:3.24.1`, musl.

## Inputs and dependencies

- Alpine runtime/build base: lcr.loongnix.cn/library/alpine:3.24.1.
- Node.js frontend builder: lcr.loongnix.cn/library/node:24-alpine.
- Go backend builder: lcr.loongnix.cn/library/golang:1.26.7-alpine.
- Dockerfile frontend: lcr.loongnix.cn/docker/dockerfile:1.17.1.
- @swc/wasm: npm:@swc/wasm@1.13.3.
- docker-buildx: Debian unstable LoongArch system repository.

## Execution

WORKSPACE is a writable parent directory and RECIPE_DIR is this recipe directory. Fetch the exact source commit, apply patches/loongarch.patch once at the repository root and build final-alpine with Buildx --load and JS_PLATFORM=linux/loong64. Required source, lockfile and Dockerfile changes are in the patch. The build runs the official frontend Nx tasks and make build-go GO_BUILD_TAGS=oss WIRE_TAGS=oss. The accepted Dockerfile is also saved as Dockerfile.grafana-v13.2.0-loong64 for comparison.

### Build step 1

Working directory: `$WORKSPACE/grafana`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "platform": "linux/loong64",
  "emulation": false,
  "dockerfile_target": "final-alpine",
  "build_args": {
    "JS_PLATFORM": "linux/loong64"
  },
  "frontend": "native Node.js 24 Alpine; Yarn 4.17.1; Nx Grafana frontend target",
  "backend": "native Go 1.26.7 Alpine; GOOS=linux GOARCH=loong64",
  "base_images": [
    {
      "image": "lcr.loongnix.cn/library/alpine:3.24.1",
      "manifest_digest": "sha256:409547fe91e3200310b558482055d111b01d50f89b13e4cb7769e8844c3aeb99"
    },
    {
      "image": "lcr.loongnix.cn/library/node:24-alpine",
      "manifest_digest": "sha256:6800d7441c0ca15d2327df31a5a33c48ab2d4ac442f0ed3156f197f9b0f8efb3"
    },
    {
      "image": "lcr.loongnix.cn/library/golang:1.26.7-alpine",
      "manifest_digest": "sha256:74fb0c429745307ca7dd175f74ec1afcb4fd783d0bd9835d868858d9ec26d2a8"
    },
    {
      "image": "lcr.loongnix.cn/docker/dockerfile:1.17.1"
    }
  ]
}
```

```sh
docker buildx build --progress=plain --load --platform=linux/loong64 --target final-alpine --build-arg JS_PLATFORM=linux/loong64 -t grafana:13.2.0-loong64 .
```

## Adaptations

Use LCR Alpine 3.24.1, Node24-alpine, Go 1.26.7-alpine and the saved Dockerfile frontend. Replace unsupported COPY --parents with COPY . . for Go module inputs. Alias @swc/core1.13.3 to npm:@swc/wasm@1.13.3 in the manifests and Yarn lockfile; preserve frontend compiler API and upstream image-stage transfers. The Go version satisfies the module's1.26.6 minimum.

## Validation and limits

Frontend target and five dependent tasks completed; backend produced linux/loong64. Image inspection and native startup returned /api/health with database=ok, version 13.2.0 and commit=unknown. Only final-alpine was verified. The recorded startup command uses a quoted seq expansion, which performs one loop iteration; it must not be interpreted as evidence of a 60-attempt wait. No newly corrected polling script is claimed as tested.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
docker image inspect grafana:13.2.0-loong64 --format 'image={{.Id}} arch={{.Architecture}} os={{.Os}} user={{.Config.User}} ports={{json .Config.ExposedPorts}}'
docker run --rm --platform=linux/loong64 --entrypoint=/bin/sh grafana:13.2.0-loong64 -c 'uname -m; grafana server -v; od -An -tx1 -N20 /usr/share/grafana/bin/grafana'
```

```text
set -eu
docker rm -f bcla-grafana-13-2-0-smoke >/dev/null 2>&1 || true
docker run -d --name bcla-grafana-13-2-0-smoke -e GF_DATABASE_TYPE=sqlite3 -e GF_SECURITY_ADMIN_PASSWORD=admin grafana:13.2.0-loong64 >/tmp/grafana-container-id
for i in $(seq 1 60); do
  if docker exec bcla-grafana-13-2-0-smoke wget -qO- http://127.0.0.1:3000/api/health; then
    docker rm -f bcla-grafana-13-2-0-smoke >/dev/null
    exit 0
  fi
  sleep 2
done
docker logs bcla-grafana-13-2-0-smoke
docker rm -f bcla-grafana-13-2-0-smoke >/dev/null
exit 1
```
