# MySQL 5.7.39 Generic / glibc

## Applicability

Repository: https://github.com/mysql/mysql-server. Requested version: `5.7.39`. Source identity: `e081d4dc0f6f9ffc0e430a2417011edafaff7ca2`. Kind: `artifact`. Targets: `mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"ELF64 LoongArch, glibc2.38/OpenSSL 1.1; runtime ldd closure, relocated native SQL and final image consumers passed"}.

## Inputs and dependencies

- Source-built native gunit dependency: [../../../images/loongnix/dependencies/googletest-1.8.0](../../../images/loongnix/dependencies/googletest-1.8.0/recipe.md). Source-built native gunit dependency
- Official source including bundled Boost1.59 headers: https://cdn.mysql.com/archives/mysql-5.7/mysql-boost-5.7.39.tar.gz.
- GCC 12.3.0/CMake 3.30.5 and system development libraries, including openssl1.1-devel: Loongnix 23.3 native repositories.

## Execution

Use Loongnix Server23.3, glibc2.38, GCC 12.3.0, CMake 3.30.5 and OpenSSL 1.1.1q. DEP names this recipe and WORKSPACE a helper workspace. Fetch mysql-boost5.7.39 (bundled Boost1.59 headers), use the saved patches and GoogleTest1.8.0 ZIP, then configure exactly as the Chinese guide/build-config.json. Build at WORKSPACE/build, run configured CTest and use upstream CPack TXZ with packaging prefix/, single top-level directory, stripfiles and8CPack threads. Output is mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz; source commit e081d4dc0f6f9ffc0e430a2417011edafaff7ca2. build-evidence.json distinguishes configured native-build/packaging commands; the complete fresh-workspace guide is assembled from accepted inputs rather than a separately recorded clean-run execution.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loongarch64",
  "base_image": "lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e",
  "libc": "glibc 2.38",
  "gcc": "12.3.0",
  "cmake": "3.30.5",
  "WORKSPACE": "Writable absolute directory inside native helper"
}
```

```sh
cmake --build build --parallel 48
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loongarch64",
  "base_image": "lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e",
  "libc": "glibc 2.38",
  "gcc": "12.3.0",
  "cmake": "3.30.5",
  "WORKSPACE": "Writable absolute directory inside native helper"
}
```

```sh
cpack --config build/CPackConfig.cmake -G TXZ -B "$PWD/artifacts/generic" -D CPACK_PACKAGING_INSTALL_PREFIX=/ -D CPACK_INCLUDE_TOPLEVEL_DIRECTORY=ON -D CPACK_STRIP_FILES=ON -D CPACK_THREADS=8
```

## Adaptations

The timer patch adds native rdtime.d with routine 29 and upstream calibration. TestCycle permits equal readings but requires no regression, nonzero values and eventual progress. Use upstream INSTALL_LAYOUT=STANDALONE/CMAKE_INSTALL_PREFIX=/usr/local/mysql rather than moving server/library files manually. System tirpc requires -I/usr/include/tirpc in C/CXX flags. WITH_EMBEDDED_SERVER=OFF excludes the optional embedded library; MySQL Shell and optional OCI/LDAP SASL clients are not included. Standard server/client, engines, MySQLX and GroupReplication remain.

## Validation and limits

Configured CTest passed29/29;5disabled gtests remain disabled and full MTR was not run. The archive was extracted to /opt/mysql-generic and passed isolated UID 27 initialization, InnoDB SQL, plugin relocation, CYCLE and shutdown using the same-family consumer image's OS libraries. This verifies relocatability under the tested glibc2.38 environment, not static linkage or an older libc baseline. See image consumer standalone-relocation.json and verification.json. Packaging timestamps may change output bytes.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
ctest --test-dir build --output-on-failure --parallel 16 --timeout 300 --output-junit "$PWD/artifacts/generic/ctest-results.xml"
```

```text
Extract accepted Generic package at /opt/mysql-generic; --no-defaults initialize/start isolated database; native SQL/InnoDB, relocated plugin path, CYCLE and clean shutdown
```

```text
Final image native payload identity, runtime library closure and real SQL/TLS/backup/restore/restart consumers
```
