# Protobuf LoongArch configuration

The required generator is built from the upstream 3.17.3 source archive. Before configure, replace all copies of `config.guess` and `config.sub` beneath the extracted source tree with the saved GNU config scripts in `gnu-config/`, then ensure they are executable. Configure with the recorded `/opt/protobuf-3.17.3` prefix and static-library options. The result is a build-time `protoc` for the LoongArch Linux helper, used explicitly by the CN ORC Maven plugin.
