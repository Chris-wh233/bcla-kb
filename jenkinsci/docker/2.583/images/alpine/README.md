# Jenkins 2.583 / Alpine
使用原生 LoongArch64 Docker 环境，设置 WORKSPACE 和 RECIPE_DIR；需要访问 Jenkins、GitHub 及 Alpine 软件源。

```sh
mkdir -p "$WORKSPACE"
git clone https://github.com/jenkinsci/docker "$WORKSPACE/jenkins-docker"
cd "$WORKSPACE/jenkins-docker"
git checkout --detach 42ea8b6681fac34a1a8b447644728e70b3eeaae0
mkdir -p artifacts
curl -fL https://mirrors.xmission.com/jenkins/war/2.583/jenkins.war -o artifacts/jenkins-2.583.war
curl -fL https://get.jenkins.io/war/2.583/jenkins.war.sha256 -o artifacts/jenkins-2.583.war.sha256
curl -fL https://get.jenkins.io/war/2.583/jenkins.war.asc -o artifacts/jenkins-2.583.war.asc
curl -fL https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/2.15.0/jenkins-plugin-manager-2.15.0.jar -o artifacts/jenkins-plugin-manager-2.15.0.jar
curl -fL https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/2.15.0/jenkins-plugin-manager-2.15.0.jar.sha256 -o artifacts/jenkins-plugin-manager-2.15.0.jar.sha256
# 使用已适配 Dockerfile，安装 LoongArch OpenJDK 25 Server VM 运行时。
cp "$RECIPE_DIR/Dockerfile.alpine-loongarch64" "alpine/hotspot/Dockerfile"
docker build --pull=false --network=host --platform=linux/loong64 \
  --build-arg JENKINS_VERSION=2.583 \
  --build-arg COMMIT_SHA=42ea8b6681fac34a1a8b447644728e70b3eeaae0 \
  -f "alpine/hotspot/Dockerfile" -t jenkins:2.583-alpine-loongarch64 .
docker run --rm --entrypoint java jenkins:2.583-alpine-loongarch64 -version
```

预期为 OpenJDK 25 Server VM。已验证 /login 返回 HTTP200；Alpine latest 及软件包版本会变化。构建内的校验输入必须与保留 Dockerfile 一致，具体适配和验证范围见 [recipe.md](recipe.md)。
