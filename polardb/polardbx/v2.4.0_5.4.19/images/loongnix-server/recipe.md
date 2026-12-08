# PolarDB-X v2.4.0_5.4.19 / Loongnix Server

## Applicability

Repository: https://github.com/polardb/polardbx. Requested version: `v2.4.0_5.4.19`. Source identity: `13f1fed9d78d1b741ec9303d415c5345f5a83c1e`. Kind: `image`. Targets: `all-in-one`.

- `all-in-one`: runtime `lcr.loongnix.cn/loongnix-server/loongnix-server:23.3`, glibc 2.38-8.lns23.loongarch64.

## Inputs and dependencies

- protobuf: [../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix](../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/recipe.md). polardbx-sql/polardbx-orc source generation
- sigar: [../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix](../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix/recipe.md). Use the referenced producer and validate integration.

## Execution

Use a native Loongnix Server23.3 helper with the recorded DNF build packages. JDK 11 builds/runs the application; JDK 17 and Ant produce Sigar. PROJECT_DIR=/home/polarx/polardbx and BUILD_PATH=PROJECT_DIR/build are the verified layout; BCLA_WORKSPACE is its parent acquisition workspace and PROTOBUF_SOURCE the extracted3.17.3 source. Parent commit 13f1fed9d78d1b741ec9303d415c5345f5a83c1e selects SQL db4d3a341d02747683264a895322f012a17a29a4, engine a6d70220d9f08ab651c3506707d84e6585b3592e, CDC23c874b4323284049af8253f885156e01f59779d and RPC2d9156d5b644fba55ec9540a6e8c8960cfb83f9f. The clone_tag helper in the command records means git clone --filter=blob:none --depth=1 --single-branch --branch TAG https://github.com/polardb/REPO.git build/REPO. Initialize RPC submodules before applying the combined patch. Prepare the referenced Protobuf/Sigar producers; install Sigar's JAR as org.fusesource:sigar:1.6.4 and copy its SO to CN/CDC native directories using the recorded integration command. Apply patches/loongarch.patch from the parent root and copy Dockerfile to docker/Dockerfile. Build GMS, CN, CDC with JDK 11 and POLARDBX_PROTOC_COMMAND, then assemble configs/run as polarx. The -o component flags reuse already built component outputs. image-build.sh consumes BUILD_PATH; offline Maven -o verification requires an already populated cache.

### Build step 1

Working directory: `$BCLA_WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "package_manager": "dnf"
}
```

```sh
dnf install -y gcc gcc-c++ make cmake autoconf automake bison openssl-devel ncurses-devel libaio-devel snappy-devel lz4-devel bzip2-devel libstdc++-static libarchive-devel java-11-openjdk-devel maven git tar gzip xz unzip perl python3
```

### Build step 2

Working directory: `$BCLA_WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "target_architecture": "loong64"
}
```

```sh
git clone --filter=blob:none --no-checkout https://github.com/polardb/polardbx.git source/polardbx; git -C source/polardbx fetch --depth=1 origin 13f1fed9d78d1b741ec9303d415c5345f5a83c1e; git -C source/polardbx checkout --detach FETCH_HEAD
```

### Build step 3

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "clone_options": "--filter=blob:none --depth=1 --single-branch"
}
```

```sh
clone_tag polardbx-sql polardbx-sql-5.4.19-20240428_17142882; clone_tag polardbx-engine 2.4.0; clone_tag polardbx-cdc polardbx-cdc-5.4.19
```

### Build step 4

Working directory: `$PROJECT_DIR`.

```sh
git -C build/polardbx-sql submodule update --init --recursive
```

### Build step 5

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "source_tag": "sigar-1.6.4"
}
```

```sh
git clone --filter=blob:none --depth=1 --single-branch --branch sigar-1.6.4 https://github.com/hyperic/sigar.git build/sigar
```

### Build step 6

Working directory: `$PROJECT_DIR/build/sigar/bindings/java`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "jdk": "17"
}
```

```sh
ant -f build.xml clean build
```

### Build step 7

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "jdk_for_application": "11"
}
```

```sh
mvn -q org.apache.maven.plugins:maven-install-plugin:3.1.3:install-file -Dfile=build/sigar/bindings/java/sigar-bin/lib/sigar.jar -DgroupId=org.fusesource -DartifactId=sigar -Dversion=1.6.4 -Dpackaging=jar -DgeneratePom=true; cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so build/polardbx-sql/polardbx-server/src/main/native/; cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so build/polardbx-cdc/polardbx-cdc-assemble/src/main/resources/native/
```

### Build step 8

Working directory: `$PROTOBUF_SOURCE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "prefix": "/opt/protobuf-3.17.3",
  "target_architecture": "loong64"
}
```

```sh
make -j8 && make install
```

### Build step 9

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "JAVA_HOME": "/usr/lib/jvm/java-11-openjdk",
  "POLARDBX_PROTOC_COMMAND": "/opt/protobuf-3.17.3/bin/protoc"
}
```

```sh
make OS=Loongnix CPU_CORES=8 gms
```

### Build step 10

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "JAVA_HOME": "/usr/lib/jvm/java-11-openjdk",
  "POLARDBX_PROTOC_COMMAND": "/opt/protobuf-3.17.3/bin/protoc"
}
```

```sh
make OS=Loongnix CPU_CORES=8 cn cdc
```

### Build step 11

Working directory: `$PROJECT_DIR/build/polardbx-sql`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "JAVA_HOME": "/usr/lib/jvm/java-11-openjdk"
}
```

```sh
mvn -ntp -o -pl polardbx-server -am install -Dmaven.test.skip=true -DfailIfNoTests=false -P release
```

### Build step 12

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "JAVA_HOME": "/usr/lib/jvm/java-11-openjdk",
  "run_as": "polarx"
}
```

```sh
make BUILD_DIR=/home/polarx/polardbx/build -o gms -o dn -o cdc -o cn configs polardb-x
```

### Build step 13

Working directory: `$PROJECT_DIR/docker`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "base": "lcr.loongnix.cn/loongnix-server/loongnix-server:23.3",
  "runtime_dockerfile": "Dockerfile"
}
```

```sh
bash image-build.sh /home/polarx/polardbx/build
```

## Adaptations

The parent patch selects systemOpenSSL for GMS; engine changes handle LoongArch atomics/events and portability in ICU, PolarX RPC, Lizard RPL, NDB. CN configures Loongnix Maven, local protoc and compatible gRPC assembly dependencies; CDC removes unsupported platform detection and both package Sigar. Patch paths are relative to the parent with build/polardbx-* children. Runtime Dockerfile maps to Loongnix Server23.3/DNF with OpenJDK11, libtirpc and bc, retaining run.tar.gz, entrypoint and watchdog.

## Validation and limits

Protobuf ORC generation, CN release reactor, Sigar Java11 loading and GMS/CN SQL probes passed. The final image and Java processes were inspected. Maven compile with skipped tests is not a complete regression suite; no distributed reliability/performance certification is implied. The referenced Sigar exact smoke source is missing and must not be treated as a self-contained test.

### Required recovery before standalone reproduction

- Satisfy the Sigar recipe's consumer-test source requirement for exact JNI smoke reproduction; populate Maven dependencies before repeating offline reactor checks.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
/opt/protobuf-3.17.3/bin/protoc --version
```

```text
mvn -ntp -pl polardbx-orc -am generate-sources -DskipTests
```

```text
mvn -ntp -o -pl polardbx-server -am install -Dmaven.test.skip=true -DfailIfNoTests=false -P release
```

```text
JAVA_HOME=/usr/lib/jvm/java-11-openjdk javac -cp build/sigar/bindings/java/sigar-bin/lib/sigar.jar -d /tmp /tmp/SigarSmoke.java; JAVA_HOME=/usr/lib/jvm/java-11-openjdk java -Djava.library.path=build/sigar/bindings/java/sigar-bin/lib -cp build/sigar/bindings/java/sigar-bin/lib/sigar.jar:/tmp SigarSmoke; ldd build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so
```

```text
docker image inspect polardbx-x:v2.4.0_5.4.19-loongarch64; docker run --rm --entrypoint /bin/sh polardbx-x:v2.4.0_5.4.19-loongarch64 -c "rpm -q bc java-11-openjdk-devel; java -version"
```

```text
docker exec "$SMOKE_CONTAINER" bash -lc 'mysql -h127.0.0.1 -P4886 -uroot -Nse "show databases"'; docker exec "$SMOKE_CONTAINER" bash -lc 'mysql -h127.0.0.1 -P8527 -upolardbx_root -p123456 -Nse "select 1"'
```

```text
docker exec "$SMOKE_CONTAINER" bash -lc "jcmd -l"
```
