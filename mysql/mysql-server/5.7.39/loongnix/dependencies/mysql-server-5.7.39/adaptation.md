# MySQL5.7.39 Generic源码适配

补丁入口 patches/loongarch.patch 合并两个实际消费的精确源码补丁，不包含Dockerfile或生成文件。loongarch-timer.patch 给 my_timer_cycles 增加原生 rdtime.d 稳定计数器和routine29，保持上游频率校准。loongarch-timer-test.patch 仅调整LoongArch的TestCycle：允许同tick相等，要求无倒退、全部非零且最终前进。此次重建保留这两项适配，29个配置的CTest组全部通过。

布局通过上游 INSTALL_LAYOUT=STANDALONE、CMAKE_INSTALL_PREFIX=/usr/local/mysql 设置，目录值见build-config.json。用上游CPack的TXZ生成单一版本根目录的Generic二进制包，不手工移动服务端或共享库。包中的bin、lib/plugin、share、include、support-files等均来自该安装布局。

使用发行版openssl1.1-devel的1.1.1q头文件和库，系统tirpc头文件通过两个 -I/usr/include/tirpc 标志进入构建。WITH_EMBEDDED_SERVER=OFF排除独立嵌入式开发库；标准server/client、引擎、MySQLX和GroupReplication保留。MySQL Shell为独立项目，未包含。可选OCI/LDAP SASL客户端认证插件未配置。
