# Loongson LuaJIT 2.1 / Debian
使用原生 LoongArch64 Debian 构建环境及 C 工具链，WORKSPACE 为工作目录。

```sh
mkdir -p "$WORKSPACE"
cd "$WORKSPACE"
# LoongArch 专用分支提供原生后端；固定到已验证提交。
git clone --branch v2.1-agentzh-loongarch64 https://github.com/loongson/luajit2.git luajit2-loongarch64
git -C luajit2-loongarch64 checkout --detach 99cd1bd492c480c8dc7bec44309ca29df86b82b5
# 保留 APISIX/OpenResty 所需数值模式和 Lua5.2 兼容接口。
make -C luajit2-loongarch64 -j"$(nproc)" XCFLAGS='-DLUAJIT_NUMMODE=2 -DLUAJIT_ENABLE_LUA52COMPAT'
make -C luajit2-loongarch64 install PREFIX=/tmp/loongson-luajit-stage
LD_LIBRARY_PATH=/tmp/loongson-luajit-stage/lib /tmp/loongson-luajit-stage/bin/luajit -e 'print(jit.arch, jit.version)'
```

安装输出在 /tmp/loongson-luajit-stage；需要长期保存时转存产物。已验证架构、数值循环以及 OpenResty 消费。集成路径和验证范围见 [recipe.md](recipe.md)。
