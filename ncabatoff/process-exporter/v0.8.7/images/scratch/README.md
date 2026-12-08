# process-exporter v0.8.7 / scratch
使用原生 LoongArch64 Docker BuildKit/Buildx，设置 WORKSPACE 和 RECIPE_DIR。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/ncabatoff/process-exporter "$WORKSPACE/process-exporter"
git -C "$WORKSPACE/process-exporter" checkout --detach e52ab0a1c03d6baf8ed60154c254ecc0008549f3
# 使用可运行的 LCR Go 1.27.4，保留官方编译和 scratch 阶段。
cp "$RECIPE_DIR/Dockerfile" "$WORKSPACE/process-exporter/Dockerfile"
cd "$WORKSPACE/process-exporter"
docker build --progress=plain --platform=linux/loong64 \
  -t lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 .
docker run --rm lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 --version
```

产物是镜像，二进制在阶段内生成。已验证版本及 /metrics 返回 namedprocess_namegroup_ 指标；完整测试使用上游 packaging/conf/all.yaml 并挂载 /proc。详见 [recipe.md](recipe.md)，未覆盖完整项目测试。
