# process-exporter v0.8.7 / scratch

## Applicability

Repository: https://github.com/ncabatoff/process-exporter. Requested version: `v0.8.7`. Source identity: `e52ab0a1c03d6baf8ed60154c254ecc0008549f3`. Kind: `image`. Targets: `lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7`.

- `lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7`: runtime `scratch`, none; the executable was built with CGO_ENABLED=0 and netgo.

## Inputs and dependencies

- Go builder image: lcr.loongnix.cn/library/golang:1.27.4.

## Execution

WORKSPACE is the writable parent and RECIPE_DIR this recipe directory. Fetch the source revision, copy the retained Dockerfile to the checkout root and build the image with BuildKit/Buildx. The builder runs upstream make build with CGO_ENABLED=0 and TARGETARCH mapped to GOARCH. Dependencies are fetched from pinned go.mod/go.sum. Build timestamps and builder identity are embedded by upstream Make.

### Build step 1

Working directory: `$WORKSPACE/process-exporter`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "platform": "linux/loong64",
  "build_context": "Pinned process-exporter source repository root",
  "build_args": {
    "BUILDPLATFORM": "linux/loong64",
    "TARGETARCH": "loong64"
  },
  "builder_image": "lcr.loongnix.cn/library/golang:1.27.4",
  "observed_builder_image_id": "sha256:fabb55b57dcf8eeb883653d796c449a388a6d802f521056f537d8b418f296c94",
  "observed_builder_image_digest": "sha256:e8c36461507d13c459d5feb33efc523fae5a183684826d007ab06818f708a5a9",
  "required_inputs": [
    "Source checkout at e52ab0a1c03d6baf8ed60154c254ecc0008549f3",
    "This recipe's Dockerfile copied to the source repository root"
  ],
  "runtime_stage": "scratch",
  "notes": "Go dependencies are fetched during the Docker build from versions recorded by the pinned source checkout. The builder reference is a mutable tag; the recorded digest is what was used for this successful build."
}
```

```sh
docker build --progress=plain --platform=linux/loong64 -t lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 .
```

## Adaptations

Use LCR golang1.27.4 instead of the unavailable upstream builder. Preserve the multi-stage build and scratch runtime; no separately built executable is needed.

## Validation and limits

Reported versionv0.8.7, Go 1.27.4, linux/loong64 and netgo. Runtime testing mounted host /proc at /host/proc, used packaging/conf/all.yaml as /config.yaml and served9256; /metrics returned HTTP 200 with namedprocess_namegroup_ metrics. Requires a compatible Linux procfs. No full project test-suite claim.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
docker run --rm lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 --version
```

```text
set -eu
cfg="$PWD/packaging/conf/all.yaml"
docker rm -f process-exporter-http-check >/dev/null 2>&1 || true
docker run -d --name process-exporter-http-check -p 19256:9256 --mount type=bind,src="$cfg",dst=/config.yaml,readonly --mount type=bind,src=/proc,dst=/host/proc,readonly lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 --procfs=/host/proc --config.path=/config.yaml --web.listen-address=:9256 >/dev/null
cleanup() { docker rm -f process-exporter-http-check >/dev/null 2>&1 || true; }
trap cleanup EXIT
ip=$(docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' process-exporter-http-check)
echo "container_ip=$ip"
ready=0
for n in $(seq 1 20); do
  if curl -fsS "http://${ip}:9256/metrics" -o /tmp/process-exporter-metrics; then ready=1; break; fi
  sleep 1
done
test "$ready" -eq 1
rg -n -m 3 'process_exporter_build_info|namedprocess_namegroup_' /tmp/process-exporter-metrics
curl -fsS -o /dev/null -w 'http_status=%{http_code}\n' "http://${ip}:9256/metrics"
cleanup
trap - EXIT
```
