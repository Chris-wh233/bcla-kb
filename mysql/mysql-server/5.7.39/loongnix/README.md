# MySQL5.7.39 Generic / Loongnix Server23.3

来源任务 `bcla-00d0795c080a429ea81eaef7970fb0af`，revision16。目标 `mysql:5.7.39-loongnix23.3`，最终镜像 `sha256:54b95db2ad844d43cdc1cb95c077a06eaf2c86c0b06d33b6dff3a332e0baac16`，Linux/loong64，731055482字节。此经验仅描述原生Generic二进制包到镜像的有效构建链。源码及容器参考提交见source-provenance.json；实际运行基础镜像和glibc见runtime-base.json。

## 必需准备产物

- Generic包：`mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz`，来自本次MySQL原生源码构建；内容身份和架构见generic-package.json。可以从来源任务artifacts/generic取得摘要匹配副本，或按照dependencies/mysql-server-5.7.39/README.md的STANDALONE/CPack流程重建。整个包被最终Dockerfile消费。
- 静态gosu1.19：gosu.json记录原始资源来源、SHA256和消费者验证。可从已有来源镜像/usr/sbin/gosu或本次最终镜像/usr/local/bin/gosu恢复相同字节；相关镜像/归档须实际可得，没有公开下载地址声明。
- Dockerfile、my.cnf、docker-entrypoint.sh：本目录保存最终验收字节；官方入口脚本未改动，my.cnf是本任务生成的配置。
- 固定摘要的Loongnix23.3基础镜像及可用的原生系统源。构建和运行都需要原生LoongArch64 Linux Docker环境。

## 项目及镜像构建

首先按dependencies/mysql-server-5.7.39/README.md构建Generic包，或取得已验收副本。RECIPE为本经验目录，WORKSPACE为helper的可写绝对工作区，PREPARED_GENERIC_PACKAGE和PREPARED_GOSU为已准备文件。用以下流程组装干净镜像上下文：

```sh
mkdir -p "$WORKSPACE/image-generic"
cp "$RECIPE/Dockerfile" "$RECIPE/my.cnf" "$RECIPE/docker-entrypoint.sh" "$WORKSPACE/image-generic/"
cp "$PREPARED_GENERIC_PACKAGE" "$WORKSPACE/image-generic/mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz"
cp "$PREPARED_GOSU" "$WORKSPACE/image-generic/gosu"
chmod 755 "$WORKSPACE/image-generic/gosu" "$WORKSPACE/image-generic/docker-entrypoint.sh"
cd "$WORKSPACE"
docker --host unix:///var/run/docker.sock build -t mysql:5.7.39-loongnix23.3 image-generic
```

复用已验收副本时，应将Generic包和gosu与各自JSON记录的摘要比较；源码重建产生新摘要时应按该次构建的实际证据确认身份。实际最终镜像构建执行 `exec-27adcdb70e594029a06db28f1e137edd`，没有额外build-arg、target或命名context覆盖。复制上下文是按接受的输入整理的清晰准备流程，并未在本次经验生成时再执行一次镜像构建。

提取现成gosu可用 `docker create --name mysql-gosu-source IMAGE_ID`、`docker cp mysql-gosu-source:/usr/sbin/gosu "$PREPARED_GOSU"`、`docker rm mysql-gosu-source`；若IMAGE_ID是本次最终镜像则路径为/usr/local/bin/gosu。镜像来源/身份见gosu.json；只恢复该静态工具，不获取其中的MySQL程序。二进制包、gosu和镜像归档不存入Git。

## 布局及验证

镜像中的/usr/local/mysql指向/usr/local/mysql-5.7.39-linux-glibc2.38-loongarch64。可执行程序位于bin/，插件位于lib/plugin/，客户端头文件、库、mysql-test、文档等保留Generic分发结构。镜像731MB包含这些完整分发内容。数据卷必须挂载到 `/usr/local/mysql/data`，socket在/var/run/mysqld/mysqld.sock，配置为/etc/my.cnf及其conf.d包含目录。@@basedir和@@plugin_dir会解析为实际版本目录，属于正常符号链接行为；应比较readlink后的路径。

完整配置CTest29/29通过，原有五个禁用gtest未启用；不声称完整MTR通过。归档在/opt/mysql-generic迁移后成功初始化和执行真实SQL，见standalone-relocation.json。最终镜像另用全新数据卷通过官方入口初始化、独立TCP/TLS客户端、事务/回滚、中文JSON、空间基础功能、时区表、落盘临时表、dump/restore、UID27 PID1、重启持久化/仅初始化一次及正常退出0；见verification.json。原生包中的mysqld、官方入口、gosu与实际镜像字节一致，运行库闭包无缺失，镜像无代理ENV。

CYCLE频率99587064Hz、分辨率1，计时器缺失告警未出现。MySQLX及GroupReplication插件加载ACTIVE；GroupReplication测试实例设置TABLE master/relay仓库和server_id=1，并在重启前卸载测试插件，没有把这些测试前提写成默认配置，也未验收多节点复制。独立MySQL Shell、嵌入式开发库未包含；可选OCI/LDAP SASL客户端认证插件未配置，实际验证native-password/TLS。

Docker-save镜像归档身份、摘要及gzip/manifest验证见image-archive.json，不能与Generic二进制包混淆。经验生成使用既有远端执行证据，没有重新构建或重跑数据库；执行ID只定位来源任务本地证据，不是公开URL。
