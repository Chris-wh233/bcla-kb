# MySQL5.7.39 Linux Generic二进制包

使用原生LoongArch64 helper，基础镜像 `lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e`，GCC12.3.0/CMake3.30.5、glibc2.38和发行版OpenSSL1.1.1q。产物是本地源码构建的Community二进制分发，不是Oracle发布的现成文件。源码归档和内容摘要见source.json，Boost1.59头文件随源码提供；GoogleMock输入见平级 ../../../images/loongnix/dependencies/googletest-1.8.0/。

## 干净项目构建流程

DEP为本依赖目录，WORKSPACE为helper内可写绝对目录。以下流程按最终接受配置整理，生成经验时未重新编译。实际成功命令及执行ID见build-evidence.json。

```sh
dnf install -y --setopt=install_weak_deps=False gcc gcc-c++ cmake make bison \
  ncurses-devel libaio-devel libtirpc-devel rpcgen numactl-devel zlib-devel \
  openssl1.1-devel tar gzip xz patch diffutils file binutils curl ca-certificates
mkdir -p "$WORKSPACE/downloads" "$WORKSPACE/src" "$WORKSPACE/artifacts/generic"
cd "$WORKSPACE"
curl -fL 'https://cdn.mysql.com/archives/mysql-5.7/mysql-boost-5.7.39.tar.gz' -o downloads/mysql-boost-5.7.39.tar.gz
printf '%s  %s\n' '8206d24cb93c52d900ce67cd50618331a4cc071c0040b3a72bcb4b94fa45468f' downloads/mysql-boost-5.7.39.tar.gz | sha256sum -c -
tar -xzf downloads/mysql-boost-5.7.39.tar.gz -C src
patch -d src/mysql-5.7.39 -p1 < "$DEP/patches/loongarch.patch"
curl -fL https://github.com/google/googletest/archive/release-1.8.0.zip -o downloads/googletest-release-1.8.0.zip
printf '%s  %s\n' 'f3ed3b58511efd272eb074a3a6d6fb79d7c2e6a0e374323d1e6bcbcc1ef141bf' downloads/googletest-release-1.8.0.zip | sha256sum -c -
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

CPack按上游安装规则生成 `.tar.xz`，CPACK_PACKAGING_INSTALL_PREFIX=/ 使包内直接为单一版本目录及相对安装路径。CPACK_STRIP_FILES=ON去除调试符号，仍保留开发、测试、文档等完整分发内容。glibc2.38是实际构建环境，不能把文件改名为glibc2.28就声明兼容该基线。

## 产物和消费者证据

产物 `mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz`，32045888字节，SHA256 `597066af34d6792ae1dc540a161b6d7c653f858ee31555fede91a7d1c8dbc8a1`。根目录为 `mysql-5.7.39-linux-glibc2.38-loongarch64`；包含bin/mysqld、bin/mysql、lib/plugin、share、include、support-files、许可证等。mysqld为ELF64 LoongArch，SHA256 `e7a91e13401154cd0201d631b3dfd257e9f5107ff852d0e5ee93458252e7fd49`，见generic-package.json。

29/29配置CTest组通过，原有五个禁用gtest保持禁用，未运行完整MTR。独立归档迁移到/opt/mysql-generic、关闭默认配置、使用UID27及隔离临时数据目录/无网络后，成功初始化、执行InnoDB SQL、验证插件目录迁移及CYCLE，并正常关闭。该测试使用已有同基础环境镜像提供OS库，所有MySQL命令来自新解压包；准确环境身份见 ../../../images/loongnix/standalone-relocation.json。最终镜像另用全新数据卷验证，详情见 ../../../images/loongnix/verification.json。

系统库仍为外部运行依赖，包含OpenSSL1.1、libaio、numactl等，准确安装清单在变体Dockerfile；本包不是静态发行版。最终镜像通过ADD解包并保留原始Generic目录结构，见 ../../../images/loongnix/README.md。已有摘要匹配的分发包可直接复用，不必重新编译；来源任务artifacts/generic提供验收副本，二进制不存入知识库Git。重新构建可能因时间戳等产生不同摘要，记录的摘要用于识别已验收字节。
