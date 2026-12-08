# MySQL 8.4.0 / Loongnix Server23.3
需要[原生RPM配方](../../artifacts/rpm/loongnix/README.md)产出的6个运行包（8.4.0-1.lns23），以及 gosu.json 所述静态 gosu1.19。基础镜像身份见 runtime-base.json。
RECIPE 为本目录，WORKSPACE 为工作区，ARTIFACTS/rpms 为输入包目录，PREPARED_GOSU 为已准备文件。

```sh
mkdir -p "$WORKSPACE/image/rpms"
cp "$RECIPE/Dockerfile" "$RECIPE/docker-entrypoint.sh" "$WORKSPACE/image/"
cp "$PREPARED_GOSU" "$WORKSPACE/image/gosu"
# 仅复制消费清单中的6个RPM，不混入开发、调试或Router包。
python3 - "$RECIPE/mysql-packages.json" "$ARTIFACTS/rpms" "$WORKSPACE/image/rpms" <<'COPY_RPMS'
import json, shutil, sys
from pathlib import Path
for item in json.load(open(sys.argv[1])):
    source = Path(sys.argv[2]) / item['file']
    shutil.copy2(source, Path(sys.argv[3]) / source.name)
COPY_RPMS
chmod 755 "$WORKSPACE/image/docker-entrypoint.sh" "$WORKSPACE/image/gosu"
cd "$WORKSPACE"
docker build -t mysql:8.4.0-loongnix23.3 image
docker run --rm mysql:8.4.0-loongnix23.3 mysqld --version
```

使用空闲 mysql UID/GID27，避免基础镜像的999冲突。gosu 可从其来源镜像提取，但没有通用公开下载声明。已验证 SQL/TLS、初始化、dump/restore 和重启；完整 CTest 未全过，哈希分布质量及未验收范围见 [recipe.md](recipe.md)。
