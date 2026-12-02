# process-exporter v0.8.7 LoongArch64 image

This recipe builds lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 for linux/loong64. It keeps the upstream v0.8.7 multi-stage Dockerfile and changes only its builder reference, from golang:1.23.8 to lcr.loongnix.cn/library/golang:1.27.4. The final stage remains scratch.

## Source and build inputs

- Repository: https://github.com/ncabatoff/process-exporter
- Requested version: v0.8.7
- Resolved source commit: e52ab0a1c03d6baf8ed60154c254ecc0008549f3
- Accepted Dockerfile: Dockerfile in this recipe
- Builder: lcr.loongnix.cn/library/golang:1.27.4, observed on LoongArch64 with Go 1.27.4 and GNU Make 4.4.1. During the recorded build it resolved to image ID sha256:fabb55b57dcf8eeb883653d796c449a388a6d802f521056f537d8b418f296c94 and registry digest sha256:e8c36461507d13c459d5feb33efc523fae5a183684826d007ab06818f708a5a9. The tag is mutable.
- Go dependencies are downloaded during docker build using the versions in the pinned source checkout.
- No standalone binary recipe is recorded: the executable was produced inside the Docker build stage and copied directly into the image.

## Prepare and build

Set WORKSPACE to a writable directory and BCLA_RECIPE_DIR to this recipe directory, then run:

    git clone https://github.com/ncabatoff/process-exporter "$WORKSPACE/process-exporter"
    git -C "$WORKSPACE/process-exporter" checkout --detach e52ab0a1c03d6baf8ed60154c254ecc0008549f3
    cp "$BCLA_RECIPE_DIR/Dockerfile" "$WORKSPACE/process-exporter/Dockerfile"
    cd "$WORKSPACE/process-exporter"
    docker build --progress=plain --platform=linux/loong64 -t lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 .

The Dockerfile sets CGO_ENABLED=0, uses Docker's TARGETARCH as GOARCH, and builds with the upstream make build target. The verified build used a LoongArch64 Docker daemon with BuildKit/Buildx. The build embeds a build timestamp and builder identity through the upstream Makefile, so a later build may produce a different image ID.

## Validation

The recorded image ID is sha256:05589792431061b3f595e020f6513173ed166841a98cd27d544f75840461f042.

Version and platform check:

    docker run --rm lcr.loongnix.cn/ncabatoff/process-exporter:v0.8.7 --version

It reported process-exporter v0.8.7, Go 1.27.4, platform linux/loong64, and tag netgo.

The smoke test used the upstream packaging/conf/all.yaml, mounted host /proc at /host/proc, and ran the image with --procfs=/host/proc --config.path=/config.yaml --web.listen-address=:9256. /metrics returned HTTP 200 and included namedprocess_namegroup_ metrics. The test waits for startup before checking the endpoint; its first connection attempt can arrive before the server is ready.

These checks validate image startup, reported version/platform and the metrics endpoint. They do not represent the project's full test suite. The image was built and tested locally and was not pushed.
