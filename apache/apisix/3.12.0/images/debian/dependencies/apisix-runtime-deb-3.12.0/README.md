# APISIX 专用运行环境
此配方服务于[APISIX 3.12.0](../../README.md)，使用 API7 runtime1.3.0 提交 0cd7a9b31cb7b03320c98b724c8b88335b9029da。需先准备 Loongson LuaJIT、PCRE1、Wasmtime 及 OpenSSL3.2.0 前缀。

```sh
cd "$RUNTIME_SOURCE"
# 该脚本使用 LoongArch LuaJIT、关闭 PCRE JIT，并消费已准备的 Wasmtime/OpenSSL。
runtime_version=1.3.0 bash "$RECIPE_DIR/build-apisix-runtime-debian-loong64.sh"
```

RUNTIME_SOURCE 为已准备的 API7 源码目录，RECIPE_DIR 为本目录。必须满足脚本内的实际路径和依赖前缀，不能仅克隆源码就假定环境齐全。将安装树放入父上下文 runtime-rootfs 后，按父指南构建 apache/apisix-runtime-deb:3.12.0。已通过 OpenResty/LuaJIT 检查，细节见 [recipe.md](recipe.md)。
