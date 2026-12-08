# MySQL 8.4.0 DEB / Debian
原生 Debian forky/loong64 环境；使用 GCC14。RECIPE_DIR 为本目录，WORKSPACE 为新工作区。

```sh
apt-get update
apt-get install -y --no-install-recommends build-essential gcc-14 g++-14 cmake make debhelper bison libaio-dev libncurses-dev libjson-perl libldap-dev libsasl2-dev zlib1g-dev po-debconf psmisc elfutils lsb-release fakeroot libnuma-dev libmecab-dev libssl-dev pkg-config python3 file binutils patch xz-utils libtirpc-dev rpcsvc-proto libkrb5-dev libfido2-dev tzdata-legacy
mkdir -p "$WORKSPACE/downloads" "$WORKSPACE/src"
cd "$WORKSPACE"
curl -fL https://cdn.mysql.com/archives/mysql-8.4/mysql-8.4.0.tar.gz -o downloads/mysql-8.4.0.tar.gz
tar -xzf downloads/mysql-8.4.0.tar.gz -C src
# 为 LoongArch 增加稳定计数器，并适配 OpenSSL3 CSR，详见 recipe.md。
patch -d src/mysql-8.4.0 -p1 < "$RECIPE_DIR/patches/loongarch.patch"
# 两份捆绑库的 configure 需要识别 LoongArch，使用已保存的 GNU config 文件。
for subdir in extra/tirpc/libtirpc-1.3.3 extra/icu/icu-release-73-1/source; do
  cp "$RECIPE_DIR/inputs/config.guess" "src/mysql-8.4.0/$subdir/config.guess"
  cp "$RECIPE_DIR/inputs/config.sub" "src/mysql-8.4.0/$subdir/config.sub"
done
cp "$RECIPE_DIR/configure-deb.sh" "$RECIPE_DIR/build-debs.sh" "$RECIPE_DIR/resume-debs.sh" .
# 配置脚本固定 GCC14/CMake 兼容选项、系统认证库及 Debian 打包布局。
bash configure-deb.sh
cp -a deb-config/debian src/mysql-8.4.0/debian
cp "$RECIPE_DIR"/packaging/* src/mysql-8.4.0/debian/
chmod +x src/mysql-8.4.0/debian/rules
(cd src/mysql-8.4.0 && dpkg-checkbuilddeps)
bash build-debs.sh
```

输出 src/ 下12个 DEB，版本8.4.0-1debian14；镜像消费者仅安装其中9个运行包。源码构建和最终服务包重封装已验证，但本段完整新目录流程没有独立从头执行记录。resume-debs.sh 只适用于已有有效 release/ 构建树。
计时器、CSR、认证及 SQL/TLS/持久化通过；完整 CTest134/136，哈希分布断言等限制不能省略。构建和测试边界见 [recipe.md](recipe.md)。
