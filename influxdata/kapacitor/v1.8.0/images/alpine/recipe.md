# Kapacitor v1.8.0 / Alpine

## Applicability

Repository: https://github.com/influxdata/kapacitor. Requested version: `v1.8.0`. Source identity: `c5848b64d04a1dc4039611491891dd06872ef348`. Kind: `image`. Targets: `alpine`.

- `alpine`: runtime `lcr.loongnix.cn/library/alpine@sha256:27cd2f3391166f399fa38eba6fe63a662114d99c1ccc62838471e03b9f4a0394`, musl.

## Inputs and dependencies

- Alpine base: lcr.loongnix.cn/library/alpine@sha256:27cd2f3391166f399fa38eba6fe63a662114d99c1ccc62838471e03b9f4a0394.
- Go helper: LoongArch64 Alpine helper.
- flux-0.191.0: [../../../../flux/v0.191.0/artifacts/library/musl](../../../../flux/v0.191.0/artifacts/library/musl/recipe.md). Use the referenced producer and validate integration.
- Kapacitor binaries: [../../artifacts/binary/musl-static](../../artifacts/binary/musl-static/recipe.md). Use the referenced producer and validate integration.

## Execution

WORKSPACE contains out/kapacitord, out/kapacitor and the official influxdata-docker checkout at919cb35e19cfc9f48239b21455a5852f0ab4bd55. RECIPE_DIR names this recipe. Use the linked musl-static producer or accepted equivalent outputs, copy Dockerfile.loong64-alpine and build from WORKSPACE. The Dockerfile copies upstream kapacitor/1.8/alpine/entrypoint.sh and kapacitor.conf, installing binaries in /usr/bin. Runtime data is /var/lib/kapacitor and service port9092.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "base_image": "lcr.loongnix.cn/library/alpine@sha256:27cd2f3391166f399fa38eba6fe63a662114d99c1ccc62838471e03b9f4a0394",
  "runtime": "Alpine 3.24.2"
}
```

```sh
docker build --pull=false -f Dockerfile.loong64-alpine -t kapacitor:1.8.0-alpine-loong64 .
```

## Adaptations

Replace the amd64 archive route with prepared native static binaries, retain official Alpine runtime layout and use the saved LCR base. The output image contains no Rust/Go toolchain or module cache. No tracked Kapacitor source change is required.

## Validation and limits

Consumer checks confirmed executable/config/entrypoint presence and both version commands, as well as absence of helper proxy variables. This is basic packaging/version validation, not a complete daemon/Flux workload test. Source production depends on libflux's recorded setup gap.

### Required recovery before standalone reproduction

- For source reproduction, satisfy the linked Flux lockfile requirement. Image assembly can use already validated static binaries without reconstructing that producer.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
docker image inspect kapacitor:1.8.0-alpine-loong64 --format 'id={{.Id}} os={{.Os}} arch={{.Architecture}} entrypoint={{json .Config.Entrypoint}} cmd={{json .Config.Cmd}} env={{json .Config.Env}}'
```

```text
docker run --rm --entrypoint /bin/sh kapacitor:1.8.0-alpine-loong64 -c 'cat /etc/alpine-release; id kapacitor; test -x /usr/bin/kapacitord; test -s /etc/kapacitor/kapacitor.conf; test -x /entrypoint.sh; if env | grep -Eiq "(^|_)(http|https|all|no)_proxy=|GOPROXY"; then exit 1; fi' && docker run --rm --entrypoint /usr/bin/kapacitor kapacitor:1.8.0-alpine-loong64 version && docker run --rm kapacitor:1.8.0-alpine-loong64 kapacitord version
```
