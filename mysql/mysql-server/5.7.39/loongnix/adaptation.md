# Generic运行镜像适配

本目录Dockerfile为最终验收字节，来源为docker-library/mysql提交eb9697a801186d440355c55e81512e0441a5a854的5.7/Dockerfile.oracle；原始文件保存在upstream/，完整适配差异在patches/dockerfile.patch，官方入口脚本保持不变。

固定摘要的Loongnix Server23.3提供运行基础和原生DNF系统依赖，mysql使用UID/GID27。ADD原生Generic分发包到/usr/local/，保留版本目录，并创建/usr/local/mysql符号链接；PATH、库搜索路径、my.cnf均匹配该布局。my.cnf为此次本地编写并实际消费的配置文件，数据卷是/usr/local/mysql/data，安全文件目录为/usr/local/mysql/mysql-files。归档直接解包，压缩文件不留在镜像层。

MySQL会把@@basedir和@@plugin_dir解析为实际版本目录。检查时应比较readlink -f /usr/local/mysql的结果及其lib/plugin，而不是要求SQL返回字面的符号链接路径。源码计时器适配和Generic安装选项见dependencies/mysql-server-5.7.39/。
