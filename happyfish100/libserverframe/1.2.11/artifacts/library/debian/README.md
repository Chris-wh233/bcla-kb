# libserverframe 1.2.11 / Debian
先准备[libfastcommon](../../../../../libfastcommon/1.0.83/artifacts/library/debian/README.md)，使用相同原生 Debian/glibc 工具链。WORKSPACE、ROOTFS 分别为工作区和共享安装树。

```sh
git clone --branch V1.2.11 https://github.com/happyfish100/libserverframe "$WORKSPACE/deps/libserverframe"
git -C "$WORKSPACE/deps/libserverframe" checkout --detach 848077797b9de6cbb47abad14a472cce78896d41
cd "$WORKSPACE/deps/libserverframe"
./make.sh
./make.sh install
DESTDIR="$ROOTFS" ./make.sh install
```

已验证由 FastDFS 和 Nginx 模块消费，无本项目源码补丁。依赖顺序与测试边界见 [recipe.md](recipe.md)。

