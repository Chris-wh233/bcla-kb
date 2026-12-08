# MySQL 8.4.0 / Loongnix

## Applicability

Repository: https://github.com/mysql/mysql-server. Requested version: `8.4.0`. Source identity: `dc86e412f18b36ce271f791026714e8caa0ec919`. Kind: `image`. Targets: `mysql:8.4.0-loongnix23.3`.

- `mysql:8.4.0-loongnix23.3`: runtime `lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e`, glibc 2.38.

## Inputs and dependencies

- Six native source-built runtime RPMs: [../../artifacts/rpm/loongnix](../../artifacts/rpm/loongnix/recipe.md). Six native source-built runtime RPMs
- Existing native static gosu, independently validated on runtime base: gosu.json.
- Exact runtime base; original native runtime repositories supply system dependencies: lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e.

## Execution

Use LoongnixServer23.3 pinned by runtime-base.json. RECIPE is this directory, WORKSPACE the helper workspace, ARTIFACTS/rpms holds the accepted6 runtime RPMs listed by mysql-packages.json and PREPARED_GOSU is native static gosu1.19. Extract gosu from the recorded existing source image /usr/sbin/gosu or accepted final image /usr/local/bin/gosu; no public download URL is asserted. Copy only the manifest-selected RPMs into image/rpms with the retained Dockerfile and official entrypoint. DNF supplies native system runtime dependencies. The producer's Debug/release setup and repacking scope are separate from image assembly.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "IMAGE_CONTEXT": "$WORKSPACE/image",
  "prepared_inputs": "Six checksum-matched runtime RPMs, native static gosu, exact accepted Dockerfile and entrypoint"
}
```

```sh
docker build -t mysql:8.4.0-loongnix23.3 image
```

## Adaptations

Use UID/GID 27 because999 is occupied. Install the Loongnix RPMs through nativeDNF instead of an incompatible upstream repository. Preserve socket, conf.d, data permissions, initialization and ports; disable the RPM log-error file setting so logs reach stderr. Keep native static gosu validated in the target base. Source timer/CSR/RPATH/SPEC adaptation belongs to the shared RPM producer.

## Validation and limits

Actual image dependency closure, ELF identity, official entrypoint and absence of proxyENV were checked. TCP/TLS, init scripts, transactions/rollback, ChineseJSON, index/join, disk temporary tables, timezones, dump/restore, PID1, restart persistence and exit0 passed. CYCLE99621890Hz and SLEEP0.2wait0.200818641996s passed. InnoDB/mysqlx/GroupReplication plugin loading passed, not multi-node/NDB clusters. Full raw CTest 247/305included56Routergroups; extended InnoDB898 passed,32 skipped, hash_uint64_pair_distribution remained failing. AHI defaultOFF and performance unbenchmarked. Shell/Router are outside this image. NUMA permission warnings remain without privileged execution.

### Required recovery before standalone reproduction

- Obtain the manifest-selected RPMs and recorded static gosu source; the checkout stores build evidence and definitions, not those binaries.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
Fresh official-entrypoint initialization; independent bridge TCP/TLS client, transactions/JSON/UTF8, indexed joins, disk temporary tables, timezones, backup/restore, restart persistence, nonroot PID1 and graceful shutdown
```

```text
SELECT TIMER_NAME,TIMER_FREQUENCY,TIMER_RESOLUTION FROM performance_schema.performance_timers WHERE TIMER_NAME='CYCLE'; SELECT SLEEP(0.2); verify WAIT timing and no CYCLE warning
```

```text
Verify installed mysqld SHA against native RPM, official entrypoint/gosu SHA, RPM dependency closure and runtime ELF loaders; no proxy ENV
```

```text
gzip -t mysql-8.4.0-loongnix23.3.tar.gz; verify archive SHA and exact image ID
```
