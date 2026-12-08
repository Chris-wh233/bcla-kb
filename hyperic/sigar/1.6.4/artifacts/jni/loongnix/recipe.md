# Sigar 1.6.4 JNI / Loongnix

## Applicability

Repository: https://github.com/hyperic/sigar. Requested version: `1.6.4`. Source identity: `4b67f577f43d6508cbc423fc9d80f9e90f629dd9`. Kind: `artifact`. Targets: `sigar.jar`, `libsigar-loongarch64-linux.so`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Linux glibc; links libtirpc.so.3"}.

## Inputs and dependencies

- JDK: 17 for Ant build; 11 for application compatibility check.
- libtirpc: system.

## Execution

Use native Loongnix with JDK 17, Ant, a C compiler and libtirpc headers/library. The pinned sigar-1.6.4 checkout is4b67f577f43d6508cbc423fc9d80f9e90f629dd9. Apply patches/loongarch.patch at its source root before the Ant bindings/java clean build. Output sigar.jar and libsigar-loongarch64-linux.so under bindings/java/sigar-bin/lib. PROJECT_DIR in the integration commands names the PolarDB-X parent, whose build/sigar checkout produces these files. Install the JAR into Maven as org.fusesource:sigar:1.6.4 and copy the SO to CN src/main/native and CDC src/main/resources/native.

### Build step 1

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

### Build step 2

Working directory: `$PROJECT_DIR/build/sigar/bindings/java`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "jdk": "17",
  "target_architecture": "loong64"
}
```

```sh
ant -f build.xml clean build
```

### Build step 3

Working directory: `$PROJECT_DIR`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "java_coordinate": "org.fusesource:sigar:1.6.4"
}
```

```sh
mvn -q org.apache.maven.plugins:maven-install-plugin:3.1.3:install-file -Dfile=build/sigar/bindings/java/sigar-bin/lib/sigar.jar -DgroupId=org.fusesource -DartifactId=sigar -Dversion=1.6.4 -Dpackaging=jar -DgeneratePom=true; cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so build/polardbx-sql/polardbx-server/src/main/native/; cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so build/polardbx-cdc/polardbx-cdc-assemble/src/main/resources/native/
```

## Adaptations

The patch raises Java source/target to1.7, excludes x86-specific -m64 on LoongArch, adds tirpc include/link handling and GNU89 inline semantics, requires resolved linker symbols and includes sys/sysmacros.h. Preserve its native library naming so the JNI loader selects the LoongArch file.

## Validation and limits

Ant clean build passed; the produced Java archive and glibc/libtirpc.so.3 JNI library were loaded under Java11 and packaged in CN/CDC. The successful test invoked /tmp/SigarSmoke.java, whose source is not retained; the exact smoke cannot be repeated from this recipe alone.

### Required recovery before standalone reproduction

- Recover the SigarSmoke.java consumer test source, or supply and validate an equivalent test, before claiming the recorded JNI smoke procedure is self-contained.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
JAVA_HOME=/usr/lib/jvm/java-11-openjdk javac -cp build/sigar/bindings/java/sigar-bin/lib/sigar.jar -d /tmp /tmp/SigarSmoke.java; JAVA_HOME=/usr/lib/jvm/java-11-openjdk java -Djava.library.path=build/sigar/bindings/java/sigar-bin/lib -cp build/sigar/bindings/java/sigar-bin/lib/sigar.jar:/tmp SigarSmoke; ldd build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so
```
