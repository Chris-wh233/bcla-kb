# libfastcommon 1.0.83 / Debian
在与 FastDFS 一致的原生 Debian/glibc 辅助容器中执行。WORKSPACE 为工作区，RECIPE_DIR 为本目录，ROOTFS 为可写安装树。

```sh
mkdir -p "$WORKSPACE/deps" "$ROOTFS"
git clone --branch V1.0.83 https://github.com/happyfish100/libfastcommon "$WORKSPACE/deps/libfastcommon"
git -C "$WORKSPACE/deps/libfastcommon" checkout --detach ccc84945d397762e9d043a8436048966b9f95fe4
cd "$WORKSPACE/deps/libfastcommon"
# 回移上游接口修复，提供 FastDFS storage 使用的 free_queue_task_arg_offset。
git apply "$RECIPE_DIR/patches/loongarch.patch"
./make.sh
./make.sh install
DESTDIR="$ROOTFS" ./make.sh install
```

同时安装到辅助环境和 ROOTFS，分别供后续编译及最终打包使用。已通过 FastDFS/Nginx 消费验证；适配依据及输出范围见 [recipe.md](recipe.md)。

