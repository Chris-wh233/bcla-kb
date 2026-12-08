# Flux v0.191.0 libflux / musl
使用原生 LoongArch64 Alpine/musl 环境，Rust/Cargo1.96.1。源码为 b9d6eb68390c18de9f4e33f176337656babfc8cf，位于 Go 模块缓存中的 flux@v0.191.0。

**前置缺口：**成功构建对 Cargo 锁文件使用了 libc0.2.172，但完整锁文件及更新命令未保存在此目录。需先恢复或验证该配置，不能把下面命令当成完整的从零流程。

```sh
cd "$GOMODCACHE/github.com/influxdata/flux@v0.191.0/libflux"
# 兼容当前 Rust 对该版本源码告警的处理；必须先满足上述锁文件条件。
RUSTFLAGS='--cap-lints allow' cargo build --release
```

输出 target/release/libflux.a 和 libflux.so，Kapacitor 消费静态库。已验证 Kapacitor 原生链接，不代表完整 Flux 功能通过。适用条件见 [recipe.md](recipe.md)。
