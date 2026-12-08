# Jenkins 2.583 / Alpine

## Applicability

Repository: https://github.com/jenkinsci/docker. Requested version: `2.583`. Source identity: `42ea8b6681fac34a1a8b447644728e70b3eeaae0`. Kind: `image`. Targets: `alpine-loongarch64`.

- `alpine-loongarch64`: runtime `lcr.loongnix.cn/library/alpine:latest`, musl.

## Inputs and dependencies

- Alpine LoongArch64 base image: lcr.loongnix.cn/library/alpine:latest.
- OpenJDK 25 LoongArch JRE packages: Configured Alpine v3.24 main/community LoongArch APK repositories.
- Jenkins WAR: https://mirrors.xmission.com/jenkins/war/2.583/jenkins.war.
- Jenkins Plugin Installation Manager: https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/2.15.0/jenkins-plugin-manager-2.15.0.jar.

## Execution

Use the pinned Jenkins Docker checkout as context so all upstream support scripts and keys are present. WORKSPACE is its parent; RECIPE_DIR names this recipe. Populate artifacts/ with Jenkins2.583.war and Plugin Installation Manager2.15.0.jar from the recorded URLs. The Dockerfile also consumes official WAR checksum/signature and plugin-manager checksum sidecars plus jenkins.io-2026.key from the checkout. Copy the accepted Dockerfile into alpine/hotspot/Dockerfile and build from repository root.

### Build step 1

Working directory: `$WORKSPACE/jenkins-docker`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "platform": "linux/loong64",
  "base_image": "lcr.loongnix.cn/library/alpine:latest",
  "observed_base_image_version": "Alpine 3.24.3",
  "observed_base_image_id": "sha256:5f5123bece66cb4de60b6d4bbb31c6b03bfe43d930d02381dfd67b6ad5e9bc7a",
  "observed_base_image_digest": "sha256:6fd5d99e0bd67d9f59333d6c60b893989d96164ccc0a0c9ca61b38631f24aa49",
  "build_args": {
    "JENKINS_VERSION": "2.583",
    "COMMIT_SHA": "42ea8b6681fac34a1a8b447644728e70b3eeaae0"
  },
  "builder": "Docker legacy builder",
  "network": "host",
  "context": "Jenkins repository root",
  "required_inputs": [
    "jenkins.io-2026.key",
    "artifacts/jenkins-2.583.war",
    "artifacts/jenkins-2.583.war.sha256",
    "artifacts/jenkins-2.583.war.asc",
    "artifacts/jenkins-plugin-manager-2.15.0.jar",
    "artifacts/jenkins-plugin-manager-2.15.0.jar.sha256"
  ]
}
```

```sh
docker build --network=host -f alpine/hotspot/Dockerfile -t jenkins:2.583-alpine-loongarch64 --build-arg JENKINS_VERSION=2.583 --build-arg COMMIT_SHA=42ea8b6681fac34a1a8b447644728e70b3eeaae0 .
```

## Adaptations

Install openjdk25-loongarch-jre-headless and its companion openjdk25-loongarch-jre from Alpine, preserving Jenkins user, home/reference directories, ports, volume and startup scripts. Use the LCR Alpine base in both stages; the companion JRE supplies libfontmanager.so.

## Validation and limits

Native platform, Java Server VM and Jenkins2.583 were confirmed. Both JRE packages were25.0.1_p8-r1 on Alpine 3.24.3. With networking disabled, /login returned HTTP 200 and Jenkins logged full startup. The verified scope is startup and runtime identity, not plugin compatibility or a production workload. A moving Alpine tag/package repository can change subsequent outputs.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
docker image inspect -f 'id={{.Id}} platform={{.Os}}/{{.Architecture}} user={{.Config.User}} entrypoint={{json .Config.Entrypoint}} env={{json .Config.Env}}' jenkins:2.583-alpine-loongarch64
docker run --rm --entrypoint /bin/sh jenkins:2.583-alpine-loongarch64 -c 'set -eu; java -version; java -XshowSettings:properties -version 2>&1 | grep -F "java.vm.name = OpenJDK 64-Bit Server VM"; apk info -e openjdk25-loongarch-jre-headless; apk info -e openjdk25-loongarch-jre; test -r /usr/lib/jvm/java-25-openjdk/lib/server/libjvm.so; test -r /usr/lib/jvm/java-25-openjdk/lib/libfontmanager.so; java -jar /usr/share/jenkins/jenkins.war --version'
```

```text
set -eu
name=jenkins-2583-smoke
trap 'docker rm -fv "$name" >/dev/null 2>&1 || true' EXIT
docker rm -fv "$name" >/dev/null 2>&1 || true
docker run -d --name "$name" --network none -e JAVA_OPTS=-Djenkins.install.runSetupWizard=false -e JENKINS_OPTS=--httpPort=8080 jenkins:2.583-alpine-loongarch64 >/dev/null
ready=0
for i in $(seq 1 90); do
  code=$(docker exec "$name" curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:8080/login 2>/dev/null || true)
  if [ "$code" = 200 ] || [ "$code" = 403 ]; then
    echo "Jenkins HTTP /login returned $code"
    ready=1
    break
  fi
  if [ "$(docker inspect -f '{{.State.Running}}' "$name" 2>/dev/null || true)" != true ]; then
    echo 'Jenkins container exited before readiness'
    docker logs "$name" 2>&1 || true
    exit 1
  fi
  sleep 2
done
if [ "$ready" != 1 ]; then
  echo 'Jenkins did not become ready within 180 seconds'
  docker logs "$name" 2>&1 || true
  exit 1
fi
docker logs "$name" 2>&1 | tail -n 80
docker logs "$name" 2>&1 | grep -F 'Jenkins is fully up and running' >/dev/null
```
