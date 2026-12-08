# MySQL 8.4.0 RPM / Loongnix

## Applicability

Repository: https://github.com/mysql/mysql-server. Requested version: `8.4.0`. Source identity: `dc86e412f18b36ce271f791026714e8caa0ec919`. Kind: `artifact`. Targets: `mysql-community-client`, `mysql-community-client-plugins`, `mysql-community-common`, `mysql-community-icu-data-files`, `mysql-community-libs`, `mysql-community-server`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Native ELF64 LoongArch, Loongnix Server23.3/glibc2.38; real installed-image loader and SQL consumers passed"}.

## Inputs and dependencies

- Official generic source RPM; Source0 and all original RPM packaging assets: https://cdn.mysql.com/archives/mysql-8.4/mysql-community-8.4.0-1.el8.src.rpm.
- Exact accepted source adaptations, GNU config and normalization tool: SOURCES/.
- Prebuilt system build libraries/tools; versions in toolchain.json: Loongnix 23.3 native repositories.

## Execution

Use native Loongnix 23.3 and its toolchain.json environment. DEP is this recipe; WORKSPACE contains rpmbuild. Install the complete official mysql-community8.4.0-1.el8.src.rpm so all upstream Sources are present, then overlay mysql.spec and all5SOURCES inputs. New builds leave repack_only/reuse_staging undefined and retain RPM post checks. Upstream SPEC builds Debug and RelWithDebInfo. Actual accepted packaging reused compiled and staged trees with the recorded macros in build-commands.json; the rpmbuild subprocess completed successfully and clean/rmbuild removed those trees. A wrapper's subsequent existence assertion failed after that cleanup; successful artifacts and consumer checks provide the production evidence. The clean guide's complete execution has not been independently recorded.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "base_image": "lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e",
  "architecture": "loongarch64",
  "toolchain": "toolchain.json",
  "WORKSPACE": "same-path mounted writable absolute directory"
}
```

```sh
for kind in debug release; do cmake -S "$WORKSPACE/rpmbuild/BUILD/mysql-8.4.0/mysql-8.4.0" -B "$WORKSPACE/rpmbuild/BUILD/mysql-8.4.0/$kind" -DPATCHELF_EXECUTABLE=/usr/bin/patchelf && cmake --build "$WORKSPACE/rpmbuild/BUILD/mysql-8.4.0/$kind" --parallel 64 || exit; done
```

### Build step 2

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "base_image": "lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e",
  "architecture": "loongarch64",
  "toolchain": "toolchain.json",
  "WORKSPACE": "same-path mounted writable absolute directory"
}
```

```sh
rpmbuild --define "_topdir $WORKSPACE/rpmbuild" --define '_smp_mflags -j64' --define '_lto_cflags %{nil}' --define 'with_mecab system' --define 'with_unittests 1' --define 'with_debuginfo 1' --define 'repack_only 1' --define 'with_unittests 0' --define 'reuse_staging 1' --define '__spec_install_pre %{___build_pre}' --define '__spec_install_post %{nil}' -ba "$WORKSPACE/rpmbuild/SPECS/mysql.spec"
```

## Adaptations

Use rdtime.d/routine 31 and calibrated monotonic timer tests, checked CSR version 0 for OpenSSL 3 and saved GNU config scripts. Use systemFIDO/MeCab/curl with real RPM dependencies, disable maintainer-mode and automatic distroLTO but retain hardening. Match private /usr/lib/mysql and /usr/lib/mysqlrouter layout while mysqlclient.pc goes to /usr/lib64/pkgconfig. Install patchelf before configuration; SOURCES/normalize-rpath.py removes empty/build RPATH entries, deduplicates and prefers $ORIGIN while retaining required private paths. Strict check-rpaths passed without relaxed QA_RPATHS. The two source patches are kept separately as consumed by SPEC and combined for inspection.

## Validation and limits

Accepted RPM version, architecture, native server ELF and adapted source-RPM payload were checked independently. The6 runtime packages passed DNF dependency resolution and real image SQL/TLS/restart consumption. Complete CTest was247/305 groups, including56Routergroups outside the final image; an extended InnoDB rerun had898 passed,32 skipped and only hash_uint64_pair_distribution failing. Preserve the unbenchmarked quality assertion limitation and no NDB/multi-node replication claim. Source-built bytes may vary; RPM process completion alone does not certify the full suite.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
rpm -K $ARTIFACTS/rpms/*.rpm; verify native versions/architecture and exact server ELF, compare source-RPM embedded SPEC/patch bytes
```

```text
cd "$ARTIFACTS/rpms" && sha256sum -c SHA256SUMS
```

```text
Final-image real consumer: install six local RPMs, dnf check, TCP/TLS SQL, transactions, disk temporary tables, backup/restore and restart
```
