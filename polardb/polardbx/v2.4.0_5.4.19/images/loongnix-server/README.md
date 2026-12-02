# PolarDB-X v2.4.0_5.4.19 on LoongArch64

This recipe builds the upstream all-in-one PolarDB-X image containing CN, DN/GMS and CDC. It was verified for `linux/loong64` on the RPM-family `lcr.loongnix.cn/loongnix-server/loongnix-server:23.3` runtime base (digest `sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e`). The base uses DNF; the final image installs `java-11-openjdk-devel` (OpenJDK 11 Server VM), `libtirpc` and `bc`.

The accepted source revisions are parent `polardb/polardbx` commit `13f1fed9d78d1b741ec9303d415c5345f5a83c1e`; CN `polardbx-sql` tag `polardbx-sql-5.4.19-20240428_17142882`, commit `db4d3a341d02747683264a895322f012a17a29a4`; DN/GMS `polardbx-engine` tag `2.4.0`, commit `a6d70220d9f08ab651c3506707d84e6585b3592e`; CDC `polardbx-cdc` tag `polardbx-cdc-5.4.19`, commit `23c874b4323284049af8253f885156e01f59779d`; and RPC submodule commit `2d9156d5b644fba55ec9540a6e8c8960cfb83f9f`.

## Prepared artifacts

| Artifact | Acquisition and consumers |
|---|---|
| Protobuf 3.17.3 source archive | Download the upstream release archive and verify SHA-256 `51cec99f108b83422b7af1170afd7aeb2dd77d2bcbb7b6bad1f92509e9ccf8cb`. Build/install it as described in [`../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/README.md`](../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/README.md). Its `protoc` at `/opt/protobuf-3.17.3/bin/protoc` was used by `polardbx-sql/polardbx-orc` source generation; verified generator SHA-256 is `534e7ff688d135421093c87ef44c314b1355e1c2882777b91f4790e449765d1b`. |
| Sigar 1.6.4 | Build upstream source as described in [`../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix/README.md`](../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix/README.md). The Java archive is installed locally as Maven coordinate `org.fusesource:sigar:1.6.4`; `libsigar-loongarch64-linux.so` is copied into the CN assembly and CDC native resources. Its verified SHA-256 is `8065cdce046bd536880938608ca0108019c1c6667e98f5ad20017bd71c104406`. |

## Build flow

Run on a LoongArch64 Linux build host/helper with GCC, CMake, Ant, Maven, GNU make and the OpenJDK toolchains used below. The project root Makefile performs the upstream GMS, CN and CDC build; the upstream `docker/image-build.sh` assembles the final image from the generated `build/run` tree. The LoongArch source and final Dockerfile adaptations are retained in `patches/loongarch.patch`, `Dockerfile` and `adaptation.md`.

Set the directories used in the example:

```sh
export PROJECT_DIR=/home/polarx/polardbx
export BUILD_PATH=/home/polarx/polardbx/build
export RECIPE_DIR=/path/to/this/loongnix-server
```

The recorded RPM build helper installed the native and Java build packages with DNF (Ant and a JDK 17 were already available for the Sigar step):

```sh
dnf install -y gcc gcc-c++ make cmake autoconf automake bison openssl-devel ncurses-devel libaio-devel snappy-devel lz4-devel bzip2-devel libstdc++-static libarchive-devel java-11-openjdk-devel maven git tar gzip xz unzip perl python3
```

Fetch the parent revision and the component tags from the parent project root. Then initialize the pinned RPC submodule:

```sh
mkdir -p "$(dirname "$PROJECT_DIR")"
git clone --filter=blob:none --no-checkout https://github.com/polardb/polardbx.git "$PROJECT_DIR"
git -C "$PROJECT_DIR" fetch --depth=1 origin 13f1fed9d78d1b741ec9303d415c5345f5a83c1e
git -C "$PROJECT_DIR" checkout --detach FETCH_HEAD
cd "$PROJECT_DIR"

clone_tag() {
  repo=$1 tag=$2
  git clone --filter=blob:none --depth=1 --single-branch --branch "$tag" \
    "https://github.com/polardb/$repo.git" "build/$repo"
}
clone_tag polardbx-sql polardbx-sql-5.4.19-20240428_17142882
clone_tag polardbx-engine 2.4.0
clone_tag polardbx-cdc polardbx-cdc-5.4.19
git -C build/polardbx-sql submodule update --init --recursive
```

Build the two source dependencies before the application artifacts. For Protobuf, download the archive URL and replace every `config.guess` and `config.sub` in its extracted source tree with the saved copies in `../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/gnu-config/`; make those scripts executable. Configure, build and install to the recorded prefix:

```sh
cd /tmp
curl -fLO https://github.com/protocolbuffers/protobuf/releases/download/v3.17.3/protobuf-cpp-3.17.3.tar.gz
echo '51cec99f108b83422b7af1170afd7aeb2dd77d2bcbb7b6bad1f92509e9ccf8cb  protobuf-cpp-3.17.3.tar.gz' | sha256sum -c
tar -xzf protobuf-cpp-3.17.3.tar.gz
for script in config.guess config.sub; do
  while IFS= read -r -d '' destination; do
    install -m 755 "$RECIPE_DIR/../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/gnu-config/$script" "$destination"
  done < <(find protobuf-3.17.3 -type f -name "$script" -print0)
done
cd protobuf-3.17.3
./configure --prefix=/opt/protobuf-3.17.3 --disable-shared --enable-static
make -j8
make install
```

Build Sigar from its upstream `sigar-1.6.4` tag, apply the saved patch from the Sigar source root, then run Ant in the Java binding directory. In the recorded integration, Sigar was compiled with JDK 17; the PolarDB-X Maven build and final image use JDK 11. Install the resulting jar into the local Maven repository and place the native library in both consumer source trees:

```sh
cd "$PROJECT_DIR"
git clone --filter=blob:none --depth=1 --single-branch --branch sigar-1.6.4 \
  https://github.com/hyperic/sigar.git build/sigar
(cd build/sigar && git apply "$RECIPE_DIR/../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix/patches/loongarch.patch")
(cd build/sigar/bindings/java && ant -f build.xml clean build)
mvn -q org.apache.maven.plugins:maven-install-plugin:3.1.3:install-file \
  -Dfile=build/sigar/bindings/java/sigar-bin/lib/sigar.jar \
  -DgroupId=org.fusesource -DartifactId=sigar -Dversion=1.6.4 \
  -Dpackaging=jar -DgeneratePom=true
cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so \
  build/polardbx-sql/polardbx-server/src/main/native/
cp build/sigar/bindings/java/sigar-bin/lib/libsigar-loongarch64-linux.so \
  build/polardbx-cdc/polardbx-cdc-assemble/src/main/resources/native/
```

Apply the project source adaptations and use the exact accepted runtime Dockerfile:

```sh
cd "$PROJECT_DIR"
git apply "$RECIPE_DIR/patches/loongarch.patch"
cp "$RECIPE_DIR/Dockerfile" docker/Dockerfile
```

The Protobuf generator is selected explicitly by the CN source patch. Build all components with the project Makefile and the verified task variables:

```sh
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export PATH="$JAVA_HOME/bin:$PATH"
export POLARDBX_PROTOC_COMMAND=/opt/protobuf-3.17.3/bin/protoc
cd "$PROJECT_DIR"
make OS=Loongnix CPU_CORES=8 gms
make OS=Loongnix CPU_CORES=8 cn cdc
```

The completed CN release reactor was also verified with Maven from `build/polardbx-sql`:

```sh
cd "$PROJECT_DIR/build/polardbx-sql"
mvn -ntp -o -pl polardbx-server -am install \
  -Dmaven.test.skip=true -DfailIfNoTests=false -P release
```

That verification used the task's populated Maven cache (`-o`). A clean helper needs the Maven dependencies available from the configured Maven repositories. Generate the canonical all-in-one run tree with JDK 11 and the fixed build path, then run the upstream image builder from the Docker directory:

```sh
cd "$PROJECT_DIR"
make BUILD_DIR="$BUILD_PATH" -o gms -o dn -o cdc -o cn configs polardb-x
cd "$PROJECT_DIR/docker"
bash image-build.sh "$BUILD_PATH"
```

The recorded image-builder invocation ran as root in its helper and temporarily supplied a pass-through `sudo` command on `PATH` because that helper lacked `sudo`; the shim was removed after the upstream script finished. On a normal build host, run with Docker access and the `sudo` behavior expected by `docker/image-build.sh`.

## Verified result

The resulting image ID was `sha256:3eab5884558268256f6f1e41c30d19dde54325f138b144a7b724ffb30e63fce3`. It was tagged `polardbx-x:v2.4.0_5.4.19-loongarch64`, `polardbx-all-in-one:v2.4.0_5.4.19-loongarch64` and `all-in-one:latest`; Docker reported `linux/loong64`, user `polarx`, and size 3,847,533,079 bytes. Image inspection confirmed OpenJDK 11 64-Bit Server VM and the expected `bc` and `java-11-openjdk-devel` packages.

Runtime smoke checks passed: GMS answered `show databases`, CN answered `select 1`, and CDC Dumper, Task and Daemon processes were present. The Maven release build skipped the project test suite (`-Dmaven.test.skip=true`); the runtime checks above were performed against the final image. The temporary Sigar smoke-test Java source used during the task was not retained; the Sigar recipe records the exact source patch, output hashes, successful Ant build, Java load check and `ldd` evidence.
