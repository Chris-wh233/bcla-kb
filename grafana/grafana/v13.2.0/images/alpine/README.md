# Grafana v13.2.0 / Alpine
使用原生 LoongArch64 Docker/Buildx 环境。WORKSPACE 为工作区，RECIPE_DIR 为本目录。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/grafana/grafana.git "$WORKSPACE/grafana"
git -C "$WORKSPACE/grafana" checkout --detach f681b1359f6a0b8ecb9f2c49a88ac72b75bde73b
cd "$WORKSPACE/grafana"
# 映射 LCR 镜像、适配 COPY，并用同版本 SWC WASM 实现替换缺失的原生编译器。
git apply "$RECIPE_DIR/patches/loongarch.patch"
docker buildx build --load --platform=linux/loong64 --target final-alpine \
  --build-arg JS_PLATFORM=linux/loong64 -t grafana:13.2.0-loong64 .
docker run --rm --entrypoint /bin/sh grafana:13.2.0-loong64 -c 'grafana server -v'
```

前端和 Go 后端均在 Dockerfile 阶段内构建，无需额外提供前端包。已验证 /api/health 返回 database=ok、version=13.2.0；commit=unknown。仅覆盖 final-alpine，不代表 Ubuntu 或 distroless 目标通过。详细条件及检查见 [recipe.md](recipe.md)。
