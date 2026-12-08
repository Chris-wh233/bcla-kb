# Kapacitor v1.8.0 static binaries / musl

## Applicability

Repository: https://github.com/influxdata/kapacitor. Requested version: `v1.8.0`. Source identity: `c5848b64d04a1dc4039611491891dd06872ef348`. Kind: `artifact`. Targets: `kapacitord`, `kapacitor`.

Compatibility: {"architecture":"loong64","libc":"musl","abi":"musl static ELF"}.

## Inputs and dependencies

- libflux: [../../../../../flux/v0.191.0/artifacts/library/musl](../../../../../flux/v0.191.0/artifacts/library/musl/recipe.md). Use the referenced producer and validate integration.

## Execution

Use WORKSPACE/kapacitor pinned toc5848b64d04a1dc4039611491891dd06872ef348. Prepare native libflux using the linked artifact recipe before compilation. P points to its Go module-cache directory. Create /tmp/flux-pkgconfig/flux.pc exactly as shown in the Chinese guide: prefix=P/libflux, libdir=target/release, includedir=include, Libs=-L${libdir} -lflux, Libs.private=-ldl -lpthread -lm, Cflags=-I${includedir}. The recorded pc Version is0.154.0 even though the module version isv0.191.0; it is a bridge field, not a claim that the module is0.154.0. Set PKG_CONFIG_PATH, create WORKSPACE/out and use the recorded cgo/static flags and version ldflags for both binaries.

### Build step 1

Working directory: `$WORKSPACE/kapacitor`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "go": "1.26.8",
  "architecture": "loong64",
  "cgo": "enabled",
  "pkg_config": "temporary flux.pc for native libflux",
  "network": "helper module access configured outside this recipe"
}
```

```sh
go mod download && CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags '-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS' -o ../out/kapacitord ./cmd/kapacitord && CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc go build -trimpath -tags 'netgo osusergo static_build' -ldflags '-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS' -o ../out/kapacitor ./cmd/kapacitor
```

## Adaptations

CGO_ENABLED=1 is required for libflux.Options; disabling cgo would remove the required build path. Keep static_build, netgo, osusergo and external -static linking so both produced ELFs have no dynamic section. The library's toolchain/Cargo setup is a dependency precondition, not a Kapacitor source patch.

## Validation and limits

The actual image consumer ran kapacitor version and kapacitord version successfully and inspected its install layout. Those probes do not certify complete Kapacitor/Flux behavior. Independent reproduction is conditional on recovery of libflux's missing effective lockfile setup.

### Required recovery before standalone reproduction

- Complete the referenced Flux recipe's lockfile prerequisite before treating this producer as fully reproducible.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker run --rm --entrypoint /bin/sh kapacitor:1.8.0-alpine-loong64 -c 'cat /etc/alpine-release; id kapacitor; test -x /usr/bin/kapacitord; test -s /etc/kapacitor/kapacitor.conf; test -x /entrypoint.sh; if env | grep -Eiq "(^|_)(http|https|all|no)_proxy=|GOPROXY"; then exit 1; fi' && docker run --rm --entrypoint /usr/bin/kapacitor kapacitor:1.8.0-alpine-loong64 version && docker run --rm kapacitor:1.8.0-alpine-loong64 kapacitord version
```
