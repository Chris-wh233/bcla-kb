# GoogleTest 1.8.0 in MySQL 5.7.39

## Applicability

Repository: https://github.com/google/googletest. Requested version: `1.8.0`. Source identity: `ec44c6c1675c25b9827aacd08c02433cccde7780`. Kind: `dependency`. Targets: `MySQL 5.7.39 native gunit libraries`.

## Execution

Use the MySQL 5.7.39 Generic producer's native Loongnix helper. Place upstream release 1.8.0 ZIP under WORKSPACE/downloads and pass its absolute path to WITH_GMOCK, with DOWNLOAD_ROOT=WORKSPACE/deps/gtest. The tag resolves toec44c6c1675c25b9827aacd08c02433cccde7780. MySQL's CMake compiles gtest/gmock into its own build; the context note has no independent library-install step.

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

## Adaptations

Keep the upstream1.8.0 source input compatible with MySQL 5.7's tests. Do not replace it with an unrelated system version. Architecture settings come from the parent compiler configuration.

## Validation and limits

Configured MySQLCTest29/29 passed;5upstream-disabled gtests remain disabled and complete MTR was not run. This validates the parent test build, not a standalone GoogleTest distribution.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
ctest --test-dir build --output-on-failure --parallel 16 --timeout 300 --output-junit "$PWD/artifacts/generic/ctest-results.xml"
```
