# Protobuf 3.17.3 protoc / Loongnix

## Applicability

Repository: https://github.com/protocolbuffers/protobuf. Requested version: `3.17.3`. Source identity: `909a0f36a10075c4b4bc70fdee2c7e32dd612a72`. Kind: `artifact`. Targets: `protoc`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"LoongArch Linux build helper; executable and used for ORC generation"}.

## Inputs and dependencies

- automake: 1.16.5-4.lns23.noarch.
- GNU make/compiler/autoconf toolchain: system.
- protobuf-cpp-3.17.3.tar.gz: https://github.com/protocolbuffers/protobuf/releases/download/v3.17.3/protobuf-cpp-3.17.3.tar.gz.

## Execution

Use the upstream protobuf-cpp3.17.3 release archive and a native Loongnix compiler/make environment. WORKSPACE contains its extracted protobuf-3.17.3 tree; PROTOBUF_SOURCE refers to that directory. RECIPE_DIR contains exact GNU config helpers from automake1.16.5-4.lns23.noarch. Replace every config.guess/config.sub below the source before configure and preserve executable permission. Configure with --prefix=/opt/protobuf-3.17.3 --disable-shared --enable-static, then build/install.

### Build step 1

Working directory: `$PROTOBUF_SOURCE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "configure": "./configure --prefix=/opt/protobuf-3.17.3 --disable-shared --enable-static",
  "prefix": "/opt/protobuf-3.17.3",
  "target_architecture": "loong64"
}
```

```sh
make -j8 && make install
```

## Adaptations

The release's bundled host-detection scripts do not recognize LoongArch. Use the retained gnu-config files rather than changing generator version. PolarDB-X explicitly selects /opt/protobuf-3.17.3/bin/protoc for ORC Java generation.

## Validation and limits

protoc --version reported3.17.3 and the actual polardbx-orc Maven generate-sources consumer passed. This is native build-time generator verification, not full Protobuf language/runtime conformance.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
/opt/protobuf-3.17.3/bin/protoc --version
```

```text
mvn -ntp -pl polardbx-orc -am generate-sources -DskipTests
```
