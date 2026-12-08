# Jenkins 2.440.1 / Alpine

## Applicability

Repository: https://github.com/jenkinsci/docker. Requested version: `2.440.1`. Source identity: `6fda6fcea4b9cb1696f485ab2b31cbbfa33fe374`. Kind: `image`. Targets: `alpine-loongarch64`.

- `alpine-loongarch64`: runtime `alpine:latest`, musl.

## Inputs and dependencies

- Alpine LoongArch64 base image: lcr.loongnix.cn/library/alpine:latest.
- OpenJDK 17 LoongArch JRE packages: Alpine v3.24 main and community LoongArch APK repositories.
- Jenkins WAR: https://repo.jenkins-ci.org/public/org/jenkins-ci/main/jenkins-war/2.440.1/jenkins-war-2.440.1.war.
- Jenkins Plugin Installation Manager: https://github.com/jenkinsci/plugin-installation-manager-tool/releases/download/2.12.15/jenkins-plugin-manager-2.12.15.jar.

## Execution

Use the pinned Jenkins Docker checkout as context so all upstream support scripts and keys are present. WORKSPACE is its parent; RECIPE_DIR names this recipe. Populate artifacts/ with Jenkins2.440.1.war and Plugin Installation Manager2.12.15.jar from the recorded URLs. The Dockerfile uses alpine:latest, requiring a local alias of the native LCR image with --pull=false. JENKINS_SHA is the upstream WAR input; preserve its recorded value. Copy the accepted Dockerfile into 17/alpine/hotspot/Dockerfile and build from repository root.

### Build step 1

Working directory: `$WORKSPACE/jenkins-docker`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "loong64",
  "platform": "linux/loong64",
  "base_image": "alpine:latest",
  "observed_base_image_version": "Alpine 3.24.4",
  "observed_base_image_id": "sha256:dc0a951b7a78247d8b1f784390eaa54cc3b8180b2fc44b6105515fe971ee34d3",
  "base_image_source": "lcr.loongnix.cn/library/alpine:latest",
  "build_args": {
    "JENKINS_VERSION": "2.440.1",
    "JENKINS_SHA": "0a4dee3276867329745bc9d253dad8565fab00b4c2f06e1a22d492d6d464495d",
    "COMMIT_SHA": "6fda6fcea4b9cb1696f485ab2b31cbbfa33fe374"
  },
  "builder": "Docker legacy builder",
  "network": "host",
  "context": "Jenkins repository root",
  "required_inputs": [
    "17/alpine/hotspot/Dockerfile (adapted)",
    "jenkins-support",
    "jenkins.sh",
    "jenkins-plugin-cli.sh",
    "artifacts/jenkins-2.440.1.war",
    "artifacts/jenkins-plugin-manager-2.12.15.jar"
  ]
}
```

```sh
docker build --pull=false --network=host --platform=linux/loong64 --build-arg JENKINS_VERSION=2.440.1 --build-arg JENKINS_SHA=0a4dee3276867329745bc9d253dad8565fab00b4c2f06e1a22d492d6d464495d --build-arg COMMIT_SHA=6fda6fcea4b9cb1696f485ab2b31cbbfa33fe374 -f 17/alpine/hotspot/Dockerfile -t jenkins:2.440.1-alpine-loongarch64 .
```

## Adaptations

Install openjdk17-loongarch-jre-headless and its companion openjdk17-loongarch-jre from Alpine, preserving Jenkins user, home/reference directories, ports, volume and startup scripts. Replace the unsupported downloaded JDK/jlink production with the native packages; the Dockerfile retains its accepted input checks.

## Validation and limits

Native platform, Java Server VM and Jenkins2.440.1 were confirmed. Both JRE packages were17.0.17_p10-r0 on Alpine 3.24.4. The /login endpoint returned HTTP 200 with Sign in [Jenkins]. The verified scope is startup and runtime identity, not plugin compatibility or a production workload. A moving Alpine tag/package repository can change subsequent outputs.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker image inspect --format 'ID={{.Id}} OS={{.Os}} ARCH={{.Architecture}} Created={{.Created}} Entrypoint={{json .Config.Entrypoint}} Cmd={{json .Config.Cmd}} User={{.Config.User}} Env={{json .Config.Env}} Labels={{json .Config.Labels}}' jenkins:2.440.1-alpine-loongarch64; docker run --rm --entrypoint sh jenkins:2.440.1-alpine-loongarch64 -lc 'cat /etc/alpine-release; apk info -e openjdk17-loongarch-jre-headless openjdk17-loongarch-jre; java -XshowSettings:properties -version 2>&1 | grep -E "java.vm.name|java.version|os.arch"; java -version 2>&1; stat -c "%s %n" /usr/share/jenkins/jenkins.war /opt/jenkins-plugin-manager.jar; java -jar /usr/share/jenkins/jenkins.war --version 2>&1 | head -n 10'
```

```text
docker rm -f jenkins-24401-smoke >/dev/null 2>&1 || true; docker run -d --name jenkins-24401-smoke -e JAVA_OPTS=-Djenkins.install.runSetupWizard=false jenkins:2.440.1-alpine-loongarch64; for i in $(seq 1 120); do code=$(docker exec jenkins-24401-smoke curl --noproxy '*' -sS -o /tmp/login.html -w '%{http_code}' http://127.0.0.1:8080/login 2>/dev/null || true); if [ "$code" = 200 ] || [ "$code" = 302 ]; then echo "HTTP_STATUS=$code after ${i}s inside Jenkins container"; docker exec jenkins-24401-smoke grep -o '<title>[^<]*</title>' /tmp/login.html | head -n 1 || true; docker logs --tail 25 jenkins-24401-smoke 2>&1; exit 0; fi; state=$(docker inspect --format '{{.State.Status}}' jenkins-24401-smoke 2>/dev/null || true); if [ "$state" = exited ]; then echo 'CONTAINER_EXITED'; docker logs --tail 80 jenkins-24401-smoke 2>&1; exit 1; fi; sleep 1; done; echo "HTTP_STATUS=$code after timeout"; docker logs --tail 80 jenkins-24401-smoke 2>&1; exit 1
```
