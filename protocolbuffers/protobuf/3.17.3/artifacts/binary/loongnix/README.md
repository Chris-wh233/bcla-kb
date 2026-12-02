# Protobuf 3.17.3 build dependency

PolarDB-X CN's `polardbx-orc` module invokes this locally built `protoc` to generate Java sources. Acquire `https://github.com/protocolbuffers/protobuf/releases/download/v3.17.3/protobuf-cpp-3.17.3.tar.gz` and verify SHA-256 `51cec99f108b83422b7af1170afd7aeb2dd77d2bcbb7b6bad1f92509e9ccf8cb` before extraction.

The upstream 3.17.3 source configure scripts did not recognize LoongArch. The task copied `config.guess` and `config.sub` from `automake-1.16.5-4.lns23.noarch` into every matching path under the extracted source tree, preserving executable permissions. The exact saved scripts are `gnu-config/config.guess` and `gnu-config/config.sub`; their hashes and the archive/generator manifest are in `manifest.txt`.

From the extracted `protobuf-3.17.3` directory, run:

```sh
./configure --prefix=/opt/protobuf-3.17.3 --disable-shared --enable-static
make -j8
make install
/opt/protobuf-3.17.3/bin/protoc --version
```

The successful build/install and `protoc --version` check are recorded in execution `exec-c42794e817c74295ae797ffa4a702e38`. ORC Maven source generation using that executable passed in `exec-609ff7d918264e5db3ed4efb5816af0e`. The built generator's verified SHA-256 is `534e7ff688d135421093c87ef44c314b1355e1c2882777b91f4790e449765d1b`.
