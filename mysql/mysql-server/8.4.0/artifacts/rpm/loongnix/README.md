# MySQL 8.4.0 RPM / Loongnix
原生 Loongnix Server23.3、glibc2.38、GCC12，工具版本见 toolchain.json。DEP 为本目录，WORKSPACE 为辅助容器工作区。

```sh
dnf install -y --setopt=install_weak_deps=False \
  gcc gcc-c++ make cmake bison elfutils rpm-build cpio patch diffutils \
  python3 curl ca-certificates tar xz perl perl-JSON perl-Memoize \
  perl-Time-HiRes perl-English \
  'perl(File::Copy)' 'perl(Sys::Hostname)' 'perl(Time::localtime)' \
  time libaio-devel libtirpc-devel rpcgen krb5-devel ncurses-devel \
  numactl-devel openssl-devel zlib-devel systemd-devel cyrus-sasl-devel cyrus-sasl-gssapi \
  openldap-devel libcurl-devel libfido2-devel mecab-devel patchelf
mkdir -p "$WORKSPACE/downloads" "$WORKSPACE/rpmbuild"
cd "$WORKSPACE"
curl -fL 'https://cdn.mysql.com/archives/mysql-8.4/mysql-community-8.4.0-1.el8.src.rpm' -o downloads/mysql-community-8.4.0-1.el8.src.rpm
rpm -ivh --define "_topdir $WORKSPACE/rpmbuild" downloads/mysql-community-8.4.0-1.el8.src.rpm
# 使用已适配 SPEC：计时器、CSR、GNU config、系统依赖和严格 RPATH 处理。
cp "$DEP/mysql.spec" rpmbuild/SPECS/mysql.spec
cp "$DEP"/SOURCES/* rpmbuild/SOURCES/
# 新目录不启用 repack_only/reuse_staging；该完整流程尚无从头执行的独立验证。
rpmbuild --define "_topdir $WORKSPACE/rpmbuild" --define '_smp_mflags -j64' --define '_lto_cflags %{nil}' --define 'with_mecab system' --define 'with_unittests 1' --define 'with_debuginfo 1' -ba "$WORKSPACE/rpmbuild/SPECS/mysql.spec"
```

从 source RPM 安装完整上游 Source，再覆盖 SPEC 和 SOURCES/；不能仅下载源码 tarball。输出 RPMS/loongarch64/ 和 SRPMS/。最终镜像只消费 mysql-packages.json 所列6个运行 RPM，版本8.4.0-1.lns23。
已有验证采用完成的编译树及安装树封包；从空目录的完整流程未单独验证。实际条件、SPEC 开关和测试限制见 [recipe.md](recipe.md)。
