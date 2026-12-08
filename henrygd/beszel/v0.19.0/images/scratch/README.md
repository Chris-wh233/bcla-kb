# Beszel Hub v0.19.0 / scratch
需要原生 LoongArch64 Docker 环境，以及用户提供的 v0.19.0 前端静态 ZIP。ZIP 根目录须直接包含 index.html、assets/、static/，不能额外套一层目录。设置 WORKSPACE、RECIPE_DIR 和 ASSET_ZIP。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/henrygd/beszel.git "$WORKSPACE/beszel"
git -C "$WORKSPACE/beszel" checkout --detach ffcdb041670a501611727848649d28d886beb231
mkdir -p "$WORKSPACE/beszel/internal/site/dist"
unzip -q "$ASSET_ZIP" -d "$WORKSPACE/beszel/internal/site/dist"
test -s "$WORKSPACE/beszel/internal/site/dist/index.html"
# 使用 LoongArch Go 镜像，修正官方根构建上下文的 COPY 路径。
cp "$RECIPE_DIR/Dockerfile.hub" "$WORKSPACE/beszel/internal/dockerfile_hub"
cd "$WORKSPACE/beszel"
docker build --build-arg TARGETOS=linux --build-arg TARGETARCH=loong64 \
  -f internal/dockerfile_hub -t beszel:0.19.0-loong64 .
```

静态资源被 Go embed 编入 Hub；本流程不生成前端资源。已验证服务启动、8090 端口返回 HTML，运行时可持久化 /beszel_data。仅覆盖 Hub，前置资源来源及完整冒烟检查见 [recipe.md](recipe.md)。
