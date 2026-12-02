# GoogleTest/GoogleMock1.8.0

MySQL5.7 gunit实际使用上游release-1.8.0源码输入，由MySQL的CMake编译成原生测试库，不进入运行镜像。来源zip为 https://github.com/google/googletest/archive/release-1.8.0.zip ，下载字节SHA256为 f3ed3b58511efd272eb074a3a6d6fb79d7c2e6a0e374323d1e6bcbcc1ef141bf，对应标签解引用提交 ec44c6c1675c25b9827aacd08c02433cccde7780。

工作目录$WORKSPACE。按 ../../../../artifacts/generic/glibc/README.md 下载并校验zip，通过WITH_GMOCK=$WORKSPACE/downloads/googletest-release-1.8.0.zip、DOWNLOAD_ROOT=$WORKSPACE/deps/gtest交给MySQL配置；`cmake --build build --parallel 48` 构建，完整配置CTest29/29通过。无需独立安装gtest，也不使用不兼容版本的系统测试库替代该源码输入。
