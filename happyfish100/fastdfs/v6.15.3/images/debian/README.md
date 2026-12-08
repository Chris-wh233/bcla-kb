# FastDFS 6.15.3 / Debian
原生 LoongArch64 Debian 辅助容器，已验证 GCC16.2.0、glibc2.43。设置 WORKSPACE、RECIPE（本目录）。先安装 build-essential、libpcre2-dev、zlib1g-dev、libssl-dev、libcrypt-dev 及 git/curl。

```sh
mkdir -p "$WORKSPACE/deps" "$WORKSPACE/patches"
cd "$WORKSPACE"
git clone --branch V6.15.3 https://github.com/happyfish100/fastdfs source
git clone --branch V1.0.83 https://github.com/happyfish100/libfastcommon deps/libfastcommon
git clone --branch V1.2.11 https://github.com/happyfish100/libserverframe deps/libserverframe
git clone https://github.com/happyfish100/fastdfs-nginx-module deps/fastdfs-nginx-module
git -C deps/fastdfs-nginx-module checkout e685b56bceb490c80368c57713686ebeb1729b55
curl -fL https://nginx.org/download/nginx-1.22.1.tar.gz -o deps/nginx-1.22.1.tar.gz
tar -xzf deps/nginx-1.22.1.tar.gz -C deps
# 提供 storage 所需接口修复，使用共享 libfastcommon 配方的精确补丁。
cp "$RECIPE/../../../../libfastcommon/1.0.83/artifacts/library/debian/patches/loongarch.patch" patches/libfastcommon-applied.patch
git -C deps/libfastcommon apply ../../patches/libfastcommon-applied.patch
cp "$RECIPE/build-native.sh" "$RECIPE/Dockerfile" "$RECIPE/.dockerignore" .
# 脚本按依赖顺序安装并保存 rootfs，已包含 LoongArch tracker 栈大小调整。
bash build-native.sh
DOCKER_BUILDKIT=0 docker build --network=none -t happyfish100/fastdfs:6.15.3-loong64 -t fastdfs:6.15.3-loong64 .
```

产物为 artifacts/rootfs 和两个镜像标签。不要再次应用 tracker 配置补丁。已验证 tracker/storage、HTTP 以及上传下载；需使用正确 IP/主机名配置，测试及精确源码提交见 [recipe.md](recipe.md)。
