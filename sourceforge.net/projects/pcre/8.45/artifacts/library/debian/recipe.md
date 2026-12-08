# PCRE 1 8.45 / Debian

## Applicability

Repository: https://sourceforge.net/projects/pcre. Requested version: `8.45`. Source identity: `archive-sha256:4e6ce03e0336e8b4a3d6c2b70b1c5e18590a5673a98186da90d4f33c23defc09`. Kind: `artifact`. Targets: `libpcre.so.1`.

Compatibility: {"architecture":"loongarch64","libc":"glibc","abi":"Debian/glibc, PCRE 1 JIT disabled"}.

## Inputs and dependencies

- GNU Autoconf build helpers: https://ftp.gnu.org/gnu/autoconf/autoconf-2.72.tar.xz.

## Execution

Use PCRE 1 archive8.45 and GNU Autoconf2.72 build-aux scripts in a Debian LoongArch64 helper. The original command's sources/deps paths represent these two extracted trees under WORKSPACE. Replace config.guess/config.sub before configuring, keep executable modes and install the shared PCRE library into /usr for the OpenResty consumer.

### Build step 1

Working directory: `$WORKSPACE`.

Recorded environment/context (only actual environment variables are exported):

```json
{
  "architecture": "native loong64",
  "abi": "Debian/glibc",
  "configure": "--enable-shared --disable-static; --enable-jit deliberately omitted",
  "source_archive_sha256": "4e6ce03e0336e8b4a3d6c2b70b1c5e18590a5673a98186da90d4f33c23defc09",
  "config_helpers": "GNU Autoconf 2.72 config.guess/config.sub"
}
```

```sh
src=sources/deps/pcre1/pcre-8.45; cfg=sources/deps/gnu-config-helpers/autoconf-2.72/build-aux; cd "$src"; cp "$OLDPWD/$cfg/config.guess" config.guess; cp "$OLDPWD/$cfg/config.sub" config.sub; chmod +x config.guess config.sub; ./configure --prefix=/usr --enable-shared --disable-static; make -j2; make check; make install; ldconfig
```

## Adaptations

PCRE 1 has no LoongArch JIT support in this route. Do not add --enable-jit to PCRE or --with-pcre-jit to OpenResty. Updated config scripts provide LoongArch host detection; there is no separate compiler/toolchain source build.

## Validation and limits

make check passed5/5; OpenResty configuration inspection confirmed no PCRE JIT flag. This is a shared glibc library route, not proof of musl or PCRE 2 compatibility.

Recorded checks below include command invocations and inspection criteria. They require the described consumer/setup; descriptive criteria are not shell scripts. Results prove only the stated scope. Traceability is retained in `experience.json`.

```text
set -eu
src=sources/deps/pcre1/pcre-8.45
cfg=sources/deps/gnu-config-helpers/autoconf-2.72/build-aux
cd "$src"
sha256sum config.guess config.sub > ../../pcre1-original-config.sha256
cp "$OLDPWD/$cfg/config.guess" config.guess
cp "$OLDPWD/$cfg/config.sub" config.sub
chmod +x config.guess config.sub
printf 'GNU Autoconf 2.72 helper hashes: '; sha256sum config.guess config.sub
printf 'Detected host: '; ./config.guess
printf 'Normalized host: '; ./config.sub loongarch64-linux-gnu
./configure --prefix=/usr --enable-shared --disable-static > ../../pcre1-configure.log 2>&1
make -j2 > ../../pcre1-make.log 2>&1
make check > ../../pcre1-check.log 2>&1
make install > ../../pcre1-install.log 2>&1
ldconfig
printf 'PCRE version: '; pcre-config --version
printf 'Installed headers: '; test -f /usr/include/pcre.h && echo yes
printf 'Installed libraries:\n'; ldconfig -p | grep -E 'libpcre\.so'
printf 'Test summary:\n'; tail -n 12 ../../pcre1-check.log
printf 'Original bundled scripts:\n'; cat ../../pcre1-original-config.sha256
```
