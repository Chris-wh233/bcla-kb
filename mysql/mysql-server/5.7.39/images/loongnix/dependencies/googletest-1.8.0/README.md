# MySQL 5.7.39 内部 GoogleTest1.8.0
本源码由[MySQL Generic构建](../../../../artifacts/generic/glibc/README.md)编译，供原生 gunit 使用，不进入运行镜像。

```sh
mkdir -p "$WORKSPACE/downloads"
curl -fL https://github.com/google/googletest/archive/release-1.8.0.zip -o "$WORKSPACE/downloads/googletest-release-1.8.0.zip"
```

在父构建中设置 WITH_GMOCK 为该 ZIP，DOWNLOAD_ROOT 为 WORKSPACE/deps/gtest，然后执行父配方的 CMake/CTest。不要独立安装另一版本系统测试库替代。已验证配置的29个CTest组，未运行完整MTR，详见 [recipe.md](recipe.md)。
