# Wasmtime v37.0.0 C API / Debian

## Applicability

Repository: https://github.com/bytecodealliance/wasmtime. Requested version: `v37.0.0`. Source identity: `7b3d6ae79e9153a2477668062f5622c10333925f`. Kind: `artifact`. Targets: `libwasmtime.so`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Debian/glibc; dynamic C API library with Pulley execution"}.

## Execution

WORKSPACE contains the pinned Wasmtime source tree; the recorded sources/deps/wasmtime/src-v37.0.0 path identifies it. Rust/Cargo 1.97.1 and CMake 4.3.4 were used. Build the C API artifact manifest with --locked --release. Stage the produced shared library and C API headers under the runtime-stage/wasmtime-c-api layout required by the APISIX runtime script, preserving include/lib directories.

### Build step 1

Working directory: `$WORKSPACE/sources/deps/wasmtime/src-v37.0.0`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native loong64",
  "rust": "1.97.1",
  "cargo": "1.97.1",
  "cmake": "4.3.4",
  "cargo_profile": "release",
  "features": "default C API artifact features"
}
```

```sh
export CARGO_NET_RETRY=5 CARGO_BUILD_JOBS=4 RUSTFLAGS="-C target-feature=-crt-static"; cargo build --locked --release --manifest-path crates/c-api/artifact/Cargo.toml
```

## Adaptations

Set -C target-feature=-crt-static for the dynamic glibc C API library and limit build jobs to4. No local Wasmtime source patch is recorded. Do not treat this shared library as a standalone runtime executable or a musl artifact.

## Validation and limits

ELF inspection confirmed native LoongArch64 with glibc dynamic dependencies. A compiled C API smoke program executed a WASM function returning42. The recorded test command needs its smoke source and exact include/link paths; these are not saved here.

### Required recovery before standalone reproduction

- Recover or supply the C API smoke program and its build invocation to repeat the recorded consumer check; the library compilation entrypoint alone is complete.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
cd sources/deps/wasmtime/src-v37.0.0
readelf -d target/release/libwasmtime.so | grep NEEDED
/tmp/wasmtime-pulley-smoke
```
