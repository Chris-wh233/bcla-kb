# Flux v0.191.0 libflux / musl

## Applicability

Repository: https://github.com/influxdata/flux. Requested version: `v0.191.0`. Source identity: `b9d6eb68390c18de9f4e33f176337656babfc8cf`. Kind: `artifact`. Targets: `libflux.a`, `libflux.so`.

Compatibility: {"architecture":"loongarch64","libc":"musl","abi":"musl"}.

## Inputs and dependencies

- libc: Cargo lock update in helper cache.

## Execution

Use an Alpine LoongArch64 musl helper with Rust/Cargo 1.96.1. GOMODCACHE is the path returned by go env GOMODCACHE; the Flux module is github.com/influxdata/flux@v0.191.0 at the recorded commit. Build from libflux after restoring the effective Cargo dependency state with libc 0.2.172. Output libflux.a/libflux.so in target/release and headers under libflux/include; Kapacitor static_build uses a pkg-config bridge to consume libflux.a.

### Build step 1

Working directory: `$GOMODCACHE/github.com/influxdata/flux@v0.191.0/libflux`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "host": "loongarch64-alpine-linux-musl",
  "rust": "1.96.1",
  "libc": "0.2.172",
  "network": "helper module access configured outside this recipe"
}
```

```sh
RUSTFLAGS='--cap-lints allow' cargo build --release
```

## Adaptations

RUSTFLAGS=--cap-lints allow lets this Flux release compile with the recorded Rust toolchain. The helper Cargo lock used libc 0.2.172. That dependency change affected the accepted output and is a required setup fact, even though it is outside tracked Kapacitor source.

## Validation and limits

Output file checks passed and Kapacitor's actual cgo static link succeeded. Only the static library has a recorded real-consumer link; the shared library is a produced output without equivalent runtime feature coverage. No full Flux runtime suite or complete fresh-cache reproduction is established.

### Required recovery before standalone reproduction

- The complete effective Cargo.lock and its exact modification/update procedure are absent. Recover them or independently validate the dependency configuration before claiming standalone reproduction.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
ls -lh target/release/libflux.a target/release/libflux.so
```

```text
go mod download && CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags '-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS' -o ../out/kapacitord ./cmd/kapacitord && CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags '-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS' -o ../out/kapacitor ./cmd/kapacitor
```

actual Kapacitor static consumer link; not a full Flux runtime feature test
