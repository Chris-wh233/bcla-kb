# Kapacitor v1.8.0 native static binaries

Source commit c5848b64d04a1dc4039611491891dd06872ef348; native LoongArch64 musl, Go 1.26.8, Rust/Cargo 1.96.1 and a compatible C toolchain. The actual libflux dependency is referenced in experience.json.


Run the following from a LoongArch64 Alpine helper with `WORKSPACE` set to the build workspace. The commands use the actual successful build entrypoints; paths are expressed through variables so they are not tied to a task directory.

```sh
set -eu
cd "$WORKSPACE"
P="$(go env GOMODCACHE)/github.com/influxdata/flux@v0.191.0"

# Prepare native Flux/libflux through the referenced artifact recipe.

# Temporary pkg-config description for Flux's cgo bridge
FLUX_LIB="$P/libflux/target/release"
FLUX_INC="$P/libflux/include"
mkdir -p /tmp/flux-pkgconfig
cat >/tmp/flux-pkgconfig/flux.pc <<EOF
prefix=$P/libflux
libdir=$FLUX_LIB
includedir=$FLUX_INC
Name: flux
Description: InfluxDB Flux C library
Version: 0.154.0
Libs: -L\${libdir} -lflux
Libs.private: -ldl -lpthread -lm
Cflags: -I\${includedir}
EOF
export PKG_CONFIG_PATH=/tmp/flux-pkgconfig

# Kapacitor binaries
cd "$WORKSPACE/kapacitor"
go mod download
LDFLAGS='-s -linkmode external -extldflags "-static" -X main.version=1.8.0 -X main.branch=v1.8.0 -X main.commit=c5848b64d04a1dc4039611491891dd06872ef348 -X main.platform=OSS'
CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc \
  go build -trimpath -tags 'netgo osusergo static_build' \
  -ldflags "$LDFLAGS" -o "$WORKSPACE/out/kapacitord" ./cmd/kapacitord
CGO_ENABLED=1 GOOS=linux GOARCH=loong64 CC=gcc \
  go build -trimpath -tags 'netgo osusergo static_build' \
  -ldflags "$LDFLAGS" -o "$WORKSPACE/out/kapacitor" ./cmd/kapacitor

```

Both binaries passed the version probes in the [actual image consumer](../../../images/alpine/README.md). This is not a full Kapacitor/Flux functional test; migration did not rebuild or run new tests.
