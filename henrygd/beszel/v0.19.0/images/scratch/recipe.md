# Beszel Hub v0.19.0 / scratch

## Applicability

Repository: https://github.com/henrygd/beszel. Requested version: `v0.19.0`. Source identity: `ffcdb041670a501611727848649d28d886beb231`. Kind: `image`. Targets: `hub`.

- `hub`: runtime `scratch`, none.

## Inputs and dependencies

- Beszel Hub frontend static output: User-supplied x86_64-generated archive beszel-hub-static-assets-v0.19.0.zip; no public archive URL was supplied.
- Go builder base image: lcr.loongnix.cn/library/golang:1.27.1-alpine.
- Go module graph: https://github.com/henrygd/beszel/tree/ffcdb041670a501611727848649d28d886beb231.

## Execution

Set WORKSPACE, RECIPE_DIR and ASSET_ZIP before source preparation. Use the exact commit, unzip the supplied v0.19.0 frontend output directly to internal/site/dist and copy Dockerfile.hub to internal/dockerfile_hub. The accepted archive contains83 regular files,3041236 uncompressed bytes. The Go builder is LCR golang1.27.1-alpine, observed Alpine 3.24.2. Build from repository-root context; the output embeds the supplied assets and copies the CGO-disabled Hub into scratch.

### Build step 1

Working directory: `$WORKSPACE/beszel`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "helper": "Native LoongArch64 Debian forky helper with Docker socket; unzip 6.0-31 used to extract the supplied frontend ZIP.",
  "docker_cli": "28.5.2 using the legacy builder",
  "docker_server": "25.0.3, linux/loongarch64",
  "builder_image": "lcr.loongnix.cn/library/golang:1.27.1-alpine",
  "builder_manifest_digest": "sha256:b1fdf1c4395bc47cc2e5be5398822742b92128ac2f4acde206912f6b5979a677",
  "go": "1.27.1 linux/loong64",
  "alpine": "3.24.2",
  "cgo": "disabled",
  "build_args": {
    "TARGETOS": "linux",
    "TARGETARCH": "loong64"
  }
}
```

```sh
docker build --build-arg TARGETOS=linux --build-arg TARGETARCH=loong64 -f internal/dockerfile_hub -t beszel:0.19.0-loong64 .
```

## Adaptations

Map the Go image to LCR and remove the incompatible platform selector. Use COPY go.mod go.sum ./ with the official repository-root context. Application Go source is unchanged. Frontend generation is external; do not substitute an empty dist directory.

## Validation and limits

Native image inspection and an HTTP sidecar request to8090 passed with a1214-byte HTML response; startup logs reported0.0.0.0:8090. The image entrypoint is /beszel, default command serve --http=0.0.0.0:8090. Hub startup does not certify the Agent target or full application behavior.

### Required recovery before standalone reproduction

- The frontend ZIP is an external prerequisite and is not stored in this checkout; obtain v0.19.0 output with the documented root layout before building.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
image_meta=$(docker image inspect --format '{{.Id}}|{{.Os}}/{{.Architecture}}|{{.Size}}|{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' beszel:0.19.0-loong64)
printf 'IMAGE=%s\n' "$image_meta"
case "$image_meta" in *'|linux/loong64|'*) ;; *) echo 'unexpected image platform' >&2; exit 1 ;; esac
docker run -d --rm --name beszel-hub-smoke --tmpfs /beszel_data beszel:0.19.0-loong64
trap 'docker rm -f beszel-hub-smoke >/dev/null 2>&1 || true' EXIT
docker run --rm --network container:beszel-hub-smoke --entrypoint /bin/sh lcr.loongnix.cn/library/golang:1.27.1-alpine -c 'i=0; until wget -q -T 2 -O /tmp/beszel-index.html http://127.0.0.1:8090/; do i=$((i+1)); if [ "$i" -ge 30 ]; then echo "Hub did not return HTTP 200" >&2; exit 1; fi; sleep 1; done; test -s /tmp/beszel-index.html; grep -qi "<!doctype html" /tmp/beszel-index.html; echo "HTTP 200; HTML bytes=$(wc -c </tmp/beszel-index.html)"; head -c 240 /tmp/beszel-index.html; echo'
docker logs beszel-hub-smoke
```
