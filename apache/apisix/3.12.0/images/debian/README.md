# Apache APISIX 3.12.0 / Debian
使用原生 LoongArch64 Debian 辅助容器和 Docker。设置 RECIPE_DIR 为本目录，WORKSPACE 为工作区。
先按[运行环境说明](dependencies/apisix-runtime-deb-3.12.0/README.md)准备 runtime-rootfs，并按下述条件准备 apisix-rootfs。

必需输入：image-context/runtime-rootfs/（OpenResty、LuaJIT 和运行库）、image-context/apisix-rootfs/（APISIX 及 rockspec 依赖）。这些安装树不随知识库提供；完整前置条件见 [recipe.md](recipe.md)。

```sh
mkdir -p "$WORKSPACE"
cp -a "$RECIPE_DIR/image-context" "$WORKSPACE/"
# 将准备好的两个安装树放入 image-context，再构建独立运行基础镜像。
cd "$WORKSPACE"
docker build -f image-context/Dockerfile.runtime -t apache/apisix-runtime-deb:3.12.0 image-context
# APISIX 基于上述镜像；Dockerfile 已包含不支持 PCRE JIT 的 LoongArch 保护。
docker build -f image-context/Dockerfile -t apache/apisix:3.12.0 image-context
```

已验证 OpenResty 配置、LuaJIT 架构及 APISIX 启动。测试配置中的 web1 不可达，预期 HTTP503；这不代表真实上游转发成功。源码准备、依赖和测试范围见 [recipe.md](recipe.md)。
