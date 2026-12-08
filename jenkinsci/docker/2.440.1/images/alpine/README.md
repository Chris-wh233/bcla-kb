# Jenkins 2.440.1 / Alpine
使用原生 LoongArch64 Docker 环境，设置 WORKSPACE 和 RECIPE_DIR；需要访问 Jenkins、GitHub 及 Alpine 软件源。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/jenkinsci/docker "$WORKSPACE/jenkins-docker"
cd "$WORKSPACE/jenkins-docker"
git checkout --detach 6fda6fcea4b9cb1696f485ab2b31cbbfa33fe374
mkdir -p artifacts
curl -fL https://repo.jenkins-ci.org/public/org/jenkins-ci/main/jenkins-war/2.440.1/jenkins-war-2.440.1.war -o artifacts/jenkins-2.440.1.war
curl -fL https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/2.12.15/jenkins-plugin-manager-2.12.15.jar -o artifacts/jenkins-plugin-manager-2.12.15.jar
# 使用已适配 Dockerfile，安装 LoongArch OpenJDK 17 Server VM 运行时。
cp "$RECIPE_DIR/Dockerfile.alpine-loongarch64" "17/alpine/hotspot/Dockerfile"
# 官方基础镜像名由本地别名指向原生 LCR Alpine。
docker pull --platform=linux/loong64 lcr.loongnix.cn/library/alpine:latest
docker tag lcr.loongnix.cn/library/alpine:latest alpine:latest
docker build --pull=false --network=host --platform=linux/loong64 \
  --build-arg JENKINS_VERSION=2.440.1 \
  --build-arg JENKINS_SHA=0a4dee3276867329745bc9d253dad8565fab00b4c2f06e1a22d492d6d464495d \
  --build-arg COMMIT_SHA=6fda6fcea4b9cb1696f485ab2b31cbbfa33fe374 \
  -f "17/alpine/hotspot/Dockerfile" -t jenkins:2.440.1-alpine-loongarch64 .
docker run --rm --entrypoint java jenkins:2.440.1-alpine-loongarch64 -version
```

预期为 OpenJDK 17 Server VM。已验证 /login 返回 HTTP200；Alpine latest 及软件包版本会变化。构建内的校验输入必须与保留 Dockerfile 一致，具体适配和验证范围见 [recipe.md](recipe.md)。
