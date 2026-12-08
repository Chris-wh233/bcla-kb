# MySQL 5.7.39 Generic image / Loongnix

## Applicability

Repository: https://github.com/mysql/mysql-server. Requested version: `5.7.39`. Source identity: `e081d4dc0f6f9ffc0e430a2417011edafaff7ca2`. Kind: `image`. Targets: `mysql:5.7.39-loongnix23.3`.

- `mysql:5.7.39-loongnix23.3`: runtime `lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e`, glibc 2.38.

## Inputs and dependencies

- Native Generic distribution producer: [../../artifacts/generic/glibc](../../artifacts/generic/glibc/recipe.md). Native Generic distribution producer
- Existing verified native static tool: gosu.json.
- Pinned final runtime base and native system repositories: lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e.
- googletest-1.8.0: [dependencies/googletest-1.8.0](dependencies/googletest-1.8.0/recipe.md). Use the referenced producer and validate integration.

## Execution

RECIPE names this recipe and WORKSPACE an identically mounted helper workspace. Prepare the shared Generic archive, plus static gosu1.19 available through the source image/archive recorded by gosu.json. No public gosu URL is established; recover /usr/sbin/gosu from that existing image or /usr/local/bin/gosu from an accepted final image. PREPARED_GENERIC_PACKAGE and PREPARED_GOSU are actual files. Assemble image-generic with Dockerfile, my.cnf, official docker-entrypoint.sh, gosu and the exact expected archive filename. Build with no additional build arguments or target-stage overrides. The Dockerfile installs required LoongnixOS libraries and preserves the Generic versioned tree linked from /usr/local/mysql.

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
docker --host unix:///var/run/docker.sock build -t mysql:5.7.39-loongnix23.3 image-generic
```

## Adaptations

The producer supplies rdtime.d/routine 29 and the adjusted monotonic unit test. Runtime uses a matching glibc2.38/OpenSSL 1.1 environment with UID 27 and required libraries. Keep Generic bin/lib/plugin/share/include/support-files contents, not just mysqld. /usr/local/mysql/data is the volume path and basedir/plugin_dir resolve to the real version directory. Optional OCI/LDAP SASL clients, embedded library and MySQL Shell are not configured.

## Validation and limits

Configured CTest 29/29 passed with5 gtests disabled; full MTR was not run. Relocated archive initialization/SQL/CYCLE/shutdown and separate final-image initialization, TCP/TLS, transactions, JSON, spatial basics, timezones, temp tables, dump/restore, UID 27PID1, restart persistence and exit0 passed. CYCLE99587064Hz was nonzero; MySQLX/GroupReplication plugins loaded but multi-node replication was not certified. standalone-relocation.json and verification.json provide actual scope; source-build timestamps may alter package bytes.

### Required recovery before standalone reproduction

- Obtain the native Generic archive and static gosu from their recorded producer/source. Binary artifacts are not embedded in this checkout.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
Fresh named data volume: official entrypoint initialization, canonical/resolved Generic paths, independent TCP/TLS SQL, transactions/UTF8/JSON, timezones, plugin loads, disk temporary tables, dump/restore, UID27, restart persistence/init once and shutdown0
```

```text
Installed mysqld SHA equals accepted Generic package; official entrypoint/gosu SHA match, runtime ldd closure complete, no proxy ENV
```

```text
docker save and gzip exit0; gzip -t; archive manifest config matches tested immutable image ID
```
