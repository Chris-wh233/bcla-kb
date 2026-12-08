# Oracle Observability Exporter 2.5.1 / Debian

## Applicability

Repository: https://github.com/oracle/oracle-db-appdev-monitoring. Requested version: `2.5.1`. Source identity: `b578a3abc050113957f7aa50e0ae8f748095fd77`. Kind: `image`. Targets: `lcr.loongnix.cn/oracle/observability-exporter:2.5.1`.

- `lcr.loongnix.cn/oracle/observability-exporter:2.5.1`: runtime `lcr.loongnix.cn/library/debian:forky`, glibc; exporter executable is statically linked.

## Inputs and dependencies

- Go builder image: lcr.loongnix.cn/library/golang:1.27.4.
- Locked Go modules: Module versions in the pinned source go.mod and go.sum.

## Execution

Use Go 1.27.4 to populate vendor/ from unchanged upstream go.mod/go.sum in the exact source checkout. SOURCE_DIR names that checkout, WORKSPACE the parent, and the recorded image-context contains the checkout plus vendor and Dockerfile.loong64-goora as Dockerfile. Build exporter-goora with VERSION2.5.1, GOARCHloong64, TAGSgoora and CGO_ENABLED0. The runtime exposes9161 and retains /log,/wallet, default metrics and executable paths.

### Build step 1

Working directory: `$SOURCE_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "go": "1.27.4",
  "inputs": "Pinned go.mod and go.sum; unchanged",
  "platform": "linux/loong64",
  "source_commit": "b578a3abc050113957f7aa50e0ae8f748095fd77"
}
```

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go mod vendor
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "build_args": {
    "CGO_ENABLED": "0",
    "GOARCH": "loong64",
    "TAGS": "goora",
    "VERSION": "2.5.1"
  },
  "build_context": "image-context from the pinned v2.5.1 source with generated vendor/ and accepted Dockerfile",
  "builder_digest": "sha256:e8c36461507d13c459d5feb33efc523fae5a183684826d007ab06818f708a5a9",
  "builder_image": "lcr.loongnix.cn/library/golang:1.27.4",
  "builder_image_id": "sha256:fabb55b57dcf8eeb883653d796c449a388a6d802f521056f537d8b418f296c94",
  "platform": "linux/loong64",
  "runtime_base": "lcr.loongnix.cn/library/debian:forky",
  "runtime_base_digest": "sha256:f5ef929388a56fb070c8c86cd572e70b0241f13a227c624c36260ef067f43d2b",
  "runtime_base_image_id": "sha256:dca82dbba33d3cb7973ec5986793e834ff21abbd693126e304425e384af6a62a"
}
```

```sh
docker build --platform linux/loong64 --target exporter-goora --build-arg VERSION=2.5.1 --build-arg GOARCH=loong64 --build-arg TAGS=goora --build-arg CGO_ENABLED=0 -t lcr.loongnix.cn/oracle/observability-exporter:2.5.1 image-context
```

## Adaptations

Build with the pure-Go github.com/sijms/go-ora/v3 driver and -mod=vendor, not godror or Oracle Instant Client. Retain LCR golang1.27.4 and Debianforky bases plus the requested USTC APT mirror. Source module files are unchanged.

## Validation and limits

The dependency graph had no CgoFiles; ELF inspection confirmed a static LoongArch executable without godror. With smoke-config.yaml, /metrics returned HTTP 200 and build info, UID 1000 was used and SIGTERM exited0. No live database, SQL metrics, wallet/TLS or Vault integration was tested. Upstream marks go-ora experimental and recommends FAST+LOGIN=false for repeated physical connections with v3.0.1.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
image=lcr.loongnix.cn/oracle/observability-exporter:2.5.1
docker image inspect --format 'image_id={{.Id}} platform={{.Os}}/{{.Architecture}} size_bytes={{.Size}} entrypoint={{json .Config.Entrypoint}} user={{.Config.User}} ports={{json .Config.ExposedPorts}} env={{json .Config.Env}}' "$image"
probe=$(docker create "$image")
trap 'docker rm "$probe" >/dev/null' EXIT
docker cp "$probe":/oracledb_exporter artifacts/oracledb_exporter
go version -m artifacts/oracledb_exporter | tee smoke/binary-buildinfo.txt
printf 'ELF magic/class/data: '
od -An -tx1 -N6 artifacts/oracledb_exporter
printf 'ELF machine: '
od -An -tu2 -j18 -N2 artifacts/oracledb_exporter
ldd artifacts/oracledb_exporter > smoke/linkage.txt 2>&1 || true
cat smoke/linkage.txt
grep -q 'not a dynamic executable' smoke/linkage.txt
grep -q 'CGO_ENABLED=0' smoke/binary-buildinfo.txt
grep -q 'GOARCH=loong64' smoke/binary-buildinfo.txt
grep -q -- '-tags=goora' smoke/binary-buildinfo.txt
if grep -q 'github.com/godror/godror' smoke/binary-buildinfo.txt; then exit 1; fi
docker run --rm --entrypoint /bin/sh "$image" -c 'test -s /etc/ssl/certs/ca-certificates.crt; test -r /default-metrics.toml; test -w /log; test -w /wallet; id; cat /etc/os-release'

```

```text
cd image-context; CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go list -mod=vendor -tags goora -deps -f '{{if .CgoFiles}}{{.ImportPath}}: {{.CgoFiles}}{{end}}' . > ../smoke/cgo-dependencies.txt; test ! -s ../smoke/cgo-dependencies.txt
```

```text
set -eu
image=lcr.loongnix.cn/oracle/observability-exporter:2.5.1
name=bcla-obs251-smoke
docker run --rm "$image" --help > smoke/help.txt 2>&1
grep -q 'config.file' smoke/help.txt
docker run -d --name "$name" --mount type=bind,src="$WORKSPACE/smoke/config.yaml",dst=/config.yaml,readonly "$image" --config.file=/config.yaml >/dev/null
cleanup() { docker rm -f "$name" >/dev/null 2>&1 || true; }
trap cleanup EXIT
ready=0
for i in $(seq 1 30); do
 if docker logs "$name" 2>&1 | grep -q 'Listening on'; then ready=1; break; fi
 if [ "$(docker inspect --format '{{.State.Running}}' "$name")" != true ]; then docker logs "$name"; exit 1; fi
 sleep 1
done
docker logs "$name" > smoke/runtime.log 2>&1
cat smoke/runtime.log
test "$ready" -eq 1
docker exec "$name" /bin/bash -c 'exec 3<>/dev/tcp/127.0.0.1/9161; printf "GET /metrics HTTP/1.0\r\nHost: localhost\r\n\r\n" >&3; cat <&3' > smoke/metrics-response.txt
head -8 smoke/metrics-response.txt
grep -q 'HTTP/1.0 200\|HTTP/1.1 200' smoke/metrics-response.txt
grep 'oracledb_exporter_build_info{' smoke/metrics-response.txt
grep -q 'version="2.5.1"' smoke/metrics-response.txt
grep -q 'goarch="loong64"' smoke/metrics-response.txt
grep -q 'tags="goora"' smoke/metrics-response.txt
docker inspect --format 'container_image={{.Image}} user={{.Config.User}} environment={{json .Config.Env}}' "$name"
docker stop --time 15 "$name" >/dev/null
docker inspect --format 'exit_code={{.State.ExitCode}} oom_killed={{.State.OOMKilled}}' "$name"
test "$(docker inspect --format '{{.State.ExitCode}}' "$name")" = 0
printf 'HTTP_metrics_and_shutdown=PASS\n'

```
