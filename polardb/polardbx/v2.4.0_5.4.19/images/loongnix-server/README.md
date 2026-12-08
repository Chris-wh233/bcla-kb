# PolarDB-X v2.4.0_5.4.19 / Loongnix Server
目标为包含 CN、DN/GMS、CDC 的 all-in-one 镜像。使用原生 Loongnix Server23.3 辅助容器，准备 gcc、CMake、Maven、Ant 和 JDK11；Sigar 使用 JDK17 构建。
先按 [Protobuf](../../../../../protocolbuffers/protobuf/3.17.3/artifacts/binary/loongnix/README.md)及 [Sigar](../../../../../hyperic/sigar/1.6.4/artifacts/jni/loongnix/README.md)准备依赖。

PROJECT_DIR 使用已验证路径 /home/polarx/polardbx，BUILD_PATH 为其 build/，RECIPE_DIR 为本经验目录。生成 run 树时使用可访问该目录的 polarx 用户。完整系统依赖见 [recipe.md](recipe.md)。

```sh
git clone https://github.com/polardb/polardbx.git "$PROJECT_DIR"
git -C "$PROJECT_DIR" checkout --detach 13f1fed9d78d1b741ec9303d415c5345f5a83c1e
cd "$PROJECT_DIR"
mkdir -p build
git clone --branch polardbx-sql-5.4.19-20240428_17142882 https://github.com/polardb/polardbx-sql build/polardbx-sql
git clone --branch 2.4.0 https://github.com/polardb/polardbx-engine build/polardbx-engine
git clone --branch polardbx-cdc-5.4.19 https://github.com/polardb/polardbx-cdc build/polardbx-cdc
git -C build/polardbx-sql submodule update --init --recursive
# 补丁适配原子操作、平台映射、Maven/protoc 和 JNI 资源路径。
git apply "$RECIPE_DIR/patches/loongarch.patch"
# 准备好 Sigar JAR/SO 后，按 recipe.md 安装到 Maven 并复制给 CN/CDC。
cp "$RECIPE_DIR/Dockerfile" docker/Dockerfile
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export PATH="$JAVA_HOME/bin:$PATH"
# 显式使用已验证的本机 protoc，避免下载其它架构生成器。
export POLARDBX_PROTOC_COMMAND=/opt/protobuf-3.17.3/bin/protoc
make OS=Loongnix CPU_CORES=8 gms
make OS=Loongnix CPU_CORES=8 cn cdc
make BUILD_DIR="$BUILD_PATH" -o gms -o dn -o cdc -o cn configs polardb-x
cd "$PROJECT_DIR/docker"
bash image-build.sh "$BUILD_PATH"
```

输出镜像 polardbx-x:v2.4.0_5.4.19-loongarch64，已验证 GMS/CN SQL 及 Java 进程。不能省略 Sigar 的集成步骤；未覆盖完整分布式回归，依赖复测缺口及确切组件提交见 [recipe.md](recipe.md)。
