# Sigar 1.6.4 JNI / Loongnix
原生 LoongArch64 glibc 环境，准备 JDK17、Ant、C 工具链及 libtirpc 开发库。WORKSPACE 为工作区，RECIPE_DIR 为本目录。

```sh
mkdir -p "$WORKSPACE"
git clone --branch sigar-1.6.4 https://github.com/hyperic/sigar.git "$WORKSPACE/sigar"
git -C "$WORKSPACE/sigar" checkout --detach 4b67f577f43d6508cbc423fc9d80f9e90f629dd9
cd "$WORKSPACE/sigar"
# 调整 Java 级别、LoongArch 编译参数及 tirpc/JNI 链接。
git apply "$RECIPE_DIR/patches/loongarch.patch"
cd bindings/java
ant -f build.xml clean build
```

输出 sigar-bin/lib/sigar.jar 和 libsigar-loongarch64-linux.so。PolarDB-X 按 org.fusesource:sigar:1.6.4 安装 JAR，并将 SO 分别复制到 CN/CDC 的 native 目录。已验证 Java11 加载；原临时测试源码未保存，复测需准备等价程序。消费命令及限制见 [recipe.md](recipe.md)。
