# Sigar 1.6.4 build dependency

PolarDB-X CN and CDC consume Sigar Java classes and the JNI library. Clone the upstream `sigar-1.6.4` tag from `https://github.com/hyperic/sigar`, apply `patches/loongarch.patch` at the source root, and run `ant -f build.xml clean build` from `bindings/java`. The recorded Sigar build used JDK 17; the produced Java archive was subsequently loaded by the final JDK 11 toolchain.

The jar was installed into the task's Maven repository as `org.fusesource:sigar:1.6.4`. Copy `libsigar-loongarch64-linux.so` to both `polardbx-sql/polardbx-server/src/main/native/` and `polardbx-cdc/polardbx-cdc-assemble/src/main/resources/native/` before assembling those projects.

Verified source commit: `4b67f577f43d6508cbc423fc9d80f9e90f629dd9`. Output identities: jar SHA-256 `768eb9bd9349ee347bc2f7d019aaa16d339ae66bed40ad9fb69efc7ced9f4804`; shared library SHA-256 `8065cdce046bd536880938608ca0108019c1c6667e98f5ad20017bd71c104406`. The native library is ELF64 LoongArch Linux and links against glibc and `libtirpc.so.3`.

The clean Ant build passed in `exec-be4d295ef6594d8495663e286da59d86`. The integration execution `exec-33c04678d15c4d9f8507c57bacf2ef36` installed the jar, copied the JNI library into CN/CDC, loaded it through Java 11, and inspected its dynamic links with `ldd`. The temporary `SigarSmoke.java` source used for that load check was not retained.
