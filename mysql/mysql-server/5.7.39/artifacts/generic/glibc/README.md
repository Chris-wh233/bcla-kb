# MySQL 5.7.39 Generic / glibc
原生 Loongnix Server23.3，glibc2.38、GCC12.3.0、CMake3.30.5、OpenSSL1.1.1q。DEP 为本目录，WORKSPACE 为辅助容器内工作区。

```sh
dnf install -y --setopt=install_weak_deps=False gcc gcc-c++ cmake make bison \
  ncurses-devel libaio-devel libtirpc-devel rpcgen numactl-devel zlib-devel \
  openssl1.1-devel tar gzip xz patch diffutils file binutils curl ca-certificates
mkdir -p "$WORKSPACE/downloads" "$WORKSPACE/src" "$WORKSPACE/artifacts/generic"
cd "$WORKSPACE"
curl -fL 'https://cdn.mysql.com/archives/mysql-5.7/mysql-boost-5.7.39.tar.gz' -o downloads/mysql-boost-5.7.39.tar.gz
tar -xzf downloads/mysql-boost-5.7.39.tar.gz -C src
# LoongArch 稳定计数器及对应单元测试适配，原因见 recipe.md。
patch -d src/mysql-5.7.39 -p1 < "$DEP/patches/loongarch.patch"
curl -fL https://github.com/google/googletest/archive/release-1.8.0.zip -o downloads/googletest-release-1.8.0.zip
# 使用上游 STANDALONE 布局；tirpc 头文件路径适配发行版，保留原生测试。
cmake -S src/mysql-5.7.39 -B build \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_INSTALL_PREFIX=/usr/local/mysql \
 -DINSTALL_LAYOUT=STANDALONE -DMYSQL_DATADIR=/usr/local/mysql/data \
 -DSYSCONFDIR=/usr/local/mysql/etc -DMYSQL_UNIX_ADDR=/tmp/mysql.sock \
 -DWITH_BOOST="$PWD/src/mysql-5.7.39/boost" \
 -DWITH_SSL=system -DWITH_ZLIB=system -DWITH_NUMA=ON \
 -DWITH_UNIT_TESTS=ON -DWITH_EMBEDDED_SERVER=OFF -DMYSQL_MAINTAINER_MODE=OFF \
 -DCMAKE_C_FLAGS='-I/usr/include/tirpc' -DCMAKE_CXX_FLAGS='-I/usr/include/tirpc' \
 -DWITH_GMOCK="$PWD/downloads/googletest-release-1.8.0.zip" \
 -DDOWNLOAD_ROOT="$PWD/deps/gtest" \
 -DCPACK_PACKAGE_FILE_NAME=mysql-5.7.39-linux-glibc2.38-loongarch64
cmake --build build --parallel 48
ctest --test-dir build --output-on-failure --parallel 16 --timeout 300 --output-junit "$PWD/artifacts/generic/ctest-results.xml"
cpack --config build/CPackConfig.cmake -G TXZ -B "$PWD/artifacts/generic" -D CPACK_PACKAGING_INSTALL_PREFIX=/ -D CPACK_INCLUDE_TOPLEVEL_DIRECTORY=ON -D CPACK_STRIP_FILES=ON -D CPACK_THREADS=8
```

输出 artifacts/generic/mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz，含服务器、客户端、插件和开发文件。它依赖系统 OpenSSL1.1、libaio 等，不是静态发行版，也不声明 glibc2.28 兼容。
已验证配置的 CTest29/29 及归档换目录后的初始化和 SQL；未运行完整 MTR，5个禁用 gtest 保持禁用。安装布局、功能省略和复现范围见 [recipe.md](recipe.md)。
