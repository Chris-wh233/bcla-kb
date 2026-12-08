# PCRE1 8.45 / Debian
原生 LoongArch64 C 工具链环境中执行，WORKSPACE 为目录。此路线不启用 PCRE JIT。

```sh
mkdir -p "$WORKSPACE"
cd "$WORKSPACE"
curl -fL https://sourceforge.net/projects/pcre/files/pcre/8.45/pcre-8.45.tar.gz -o pcre-8.45.tar.gz
curl -fL https://ftp.gnu.org/gnu/autoconf/autoconf-2.72.tar.xz -o autoconf-2.72.tar.xz
tar -xzf pcre-8.45.tar.gz
tar -xJf autoconf-2.72.tar.xz
# 更新架构识别脚本，使 configure 能识别 LoongArch。
cp autoconf-2.72/build-aux/config.guess autoconf-2.72/build-aux/config.sub pcre-8.45/
cd pcre-8.45
chmod +x config.guess config.sub
./configure --prefix=/usr --enable-shared --disable-static
make -j2
make check
make install
ldconfig
```

已验证 make check 5/5 及 OpenResty 使用；输出为共享库。消费者同样不能启用 --with-pcre-jit，原因见 [recipe.md](recipe.md)。
