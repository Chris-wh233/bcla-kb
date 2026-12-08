# FastDFS 内部 fastdfs-nginx-module
此组件属于[FastDFS 镜像构建](../../README.md)，依赖同一辅助容器中已经安装的 libfastcommon、libserverframe 和 libfdfsclient。

```sh
cd "$WORKSPACE/deps/nginx-1.22.1"
# 将 FastDFS 模块静态编入 Nginx，使用父构建准备的头文件和库。
./configure --add-module="$WORKSPACE/deps/fastdfs-nginx-module/src"
make -j4
make install
make DESTDIR="$ROOTFS" install
```

ROOTFS 是父任务的安装树。输出由父镜像消费，不是独立模块包；已验证配置和实际文件访问，详见 [recipe.md](recipe.md)。
