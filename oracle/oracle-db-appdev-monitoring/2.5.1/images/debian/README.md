# Oracle Database Observability Exporter 2.5.1 — Debian / LoongArch64

This recipe records the verified lcr.loongnix.cn/oracle/observability-exporter:2.5.1 image from upstream tag v2.5.1, commit b578a3abc050113957f7aa50e0ae8f748095fd77.

## Route and inputs

The upstream exporter-goora target is built with TAGS=goora and CGO_ENABLED=0. This uses the pure Go github.com/sijms/go-ora/v3 driver and does not require Oracle Instant Client. The final runtime is LCR Debian forky; the image installs CA certificates and keeps the upstream executable path, default metrics file, UID 1000, /log, /wallet, and port 9161.

The successful task prepared its Go modules from the pinned, unchanged go.mod and go.sum using Go 1.27.4, then built with the generated vendor/ tree and -mod=vendor. The first in-Docker go mod download attempt failed during a TLS handshake to proxy.golang.org; the accepted and tested definition is the vendored route. Do not infer that the later, separately edited maker Dockerfile was rebuilt by this task.

## Build

Start from the exact upstream revision and prepare the dependency tree with Go 1.27.4 on LoongArch64 (or an equivalent helper that can run the Go module commands):

~~~sh
RECIPE_DIR=/path/to/oracle-db-appdev-monitoring/2.5.1/images/debian
git clone https://github.com/oracle/oracle-db-appdev-monitoring.git source
git -C source checkout --detach b578a3abc050113957f7aa50e0ae8f748095fd77
cd source
CGO_ENABLED=0 GOOS=linux GOARCH=loong64 go mod vendor
cp "$RECIPE_DIR/Dockerfile.loong64-goora" Dockerfile
docker build --platform linux/loong64 --target exporter-goora \
  --build-arg VERSION=2.5.1 \
  --build-arg GOARCH=loong64 \
  --build-arg TAGS=goora \
  --build-arg CGO_ENABLED=0 \
  -t lcr.loongnix.cn/oracle/observability-exporter:2.5.1 .
~~~

The accepted Dockerfile changes the runtime base to lcr.loongnix.cn/library/debian:forky, uses lcr.loongnix.cn/library/golang:1.27.4 for the build stage, and points Debian package index access at the requested USTC mirror. Go module access is needed when preparing vendor/; the Docker build itself consumes that prepared tree.

## Validation

The verified image ID is sha256:69ab47d7ade208d1e9055b5a6f76afa9386e403bb1ca97423ae0fb380eff93a1 (linux/loong64, 188,584,257 bytes). The executable is a static LoongArch ELF, built with Go 1.27.4, goora, and CGO_ENABLED=0; the selected dependency graph had no CgoFiles and the binary has no godror dependency.

The no-database smoke used the included smoke-config.yaml: the process ran as UID 1000, /metrics returned HTTP 200 with build info for version 2.5.1, loong64, and goora, and SIGTERM exited with code 0. No live Oracle database was available, so SQL metrics, wallet/TLS authentication, and Vault integration were not exercised.

Upstream describes go-ora as experimental. For repeated physical connections, the v2.5.1 documentation recommends setting FAST+LOGIN=false in the database URL for go-ora v3.0.1.

Task evidence: bcla-5848e00b2a624badb84104f8a6059905, revision 4. Successful build exec-67e5892df1844e308ec0d9e69078673c; binary/image inspection exec-25f11be6ea324616a19ee475acba4f51; dependency graph check exec-c98bb6593f544f78818d29ac73745419; runtime smoke exec-41bdb4fa31114ba6859cae3217c3294e.
