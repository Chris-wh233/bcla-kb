# Wasmtime v37.0.0 C API / Debian
原生 LoongArch64 glibc 环境，已验证 Rust/Cargo1.97.1、CMake4.3.4。设置 WORKSPACE。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/bytecodealliance/wasmtime "$WORKSPACE/wasmtime"
git -C "$WORKSPACE/wasmtime" checkout --detach 7b3d6ae79e9153a2477668062f5622c10333925f
cd "$WORKSPACE/wasmtime"
# 输出动态 C API 库，避免默认 crt-static 影响消费者加载。
export RUSTFLAGS='-C target-feature=-crt-static'
export CARGO_BUILD_JOBS=4
cargo build --locked --release --manifest-path crates/c-api/artifact/Cargo.toml
```

保存 libwasmtime.so 和 C API 头文件，按 APISIX 消费布局放到 runtime-stage/wasmtime-c-api/。已验证 ELF、动态库依赖及 C API 执行返回42；测试小程序未包含在本配方中，复测需准备等价程序。详见 [recipe.md](recipe.md)。
