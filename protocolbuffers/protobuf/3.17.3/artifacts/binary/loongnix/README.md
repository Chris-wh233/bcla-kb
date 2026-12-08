# Protobuf 3.17.3 protoc / Loongnix
使用原生 LoongArch64 Loongnix 编译环境。WORKSPACE 为工作区，RECIPE_DIR 为本目录。

```sh
mkdir -p "$WORKSPACE"
cd "$WORKSPACE"
curl -fL https://github.com/protocolbuffers/protobuf/releases/download/v3.17.3/protobuf-cpp-3.17.3.tar.gz -o protobuf-cpp-3.17.3.tar.gz
tar -xzf protobuf-cpp-3.17.3.tar.gz
# 将各级 configure 的 GNU 架构识别脚本换为已验证的 LoongArch 版本。
find protobuf-3.17.3 -type f -name config.guess -exec cp "$RECIPE_DIR/gnu-config/config.guess" {} \;
find protobuf-3.17.3 -type f -name config.sub -exec cp "$RECIPE_DIR/gnu-config/config.sub" {} \;
find protobuf-3.17.3 -type f \( -name config.guess -o -name config.sub \) -exec chmod +x {} \;
cd protobuf-3.17.3
./configure --prefix=/opt/protobuf-3.17.3 --disable-shared --enable-static
make -j8
make install
/opt/protobuf-3.17.3/bin/protoc --version
```

预期 protoc 3.17.3；已验证 PolarDB-X ORC 的 Maven 源码生成。编译依赖和精确来源见 [recipe.md](recipe.md)。
