# Derived from docker-library/mysql 5.7/Dockerfile.oracle at
# eb9697a801186d440355c55e81512e0441a5a854; native Loongnix 23.3 adaptation.

ARG MYSQL_BASE_IMAGE=lcr.loongnix.cn/loongnix-server/loongnix-server:23.3@sha256:54c61a0ca717f1688fa5a6252a7e36a6e55f429c4d4bf00b4c9a97964b0b8e4e
FROM ${MYSQL_BASE_IMAGE}

RUN set -eux; \
	groupadd --system --gid 27 mysql; \
	useradd --system --uid 27 --gid 27 --home-dir /usr/local/mysql --no-create-home mysql

# Native static gosu reused from the verified BCLA MySQL runtime.
ENV GOSU_VERSION 1.19
COPY gosu /usr/local/bin/gosu
RUN set -eux; \
	chmod +x /usr/local/bin/gosu; \
	gosu --version; \
	gosu nobody true

RUN set -eux; \
	dnf install -y --setopt=install_weak_deps=False \
		bzip2 \
		gzip \
		openssl \
		xz \
		zstd \
		findutils \
		tzdata \
		openssl1.1 \
		ncurses-libs \
		libaio \
		numactl-libs \
		libatomic \
		libstdc++ \
		libtirpc \
		zlib \
	; \
	dnf clean all

ENV MYSQL_MAJOR 5.7
ENV MYSQL_VERSION 5.7.39

# Native Linux Generic distribution built with upstream STANDALONE layout.
ADD mysql-5.7.39-linux-glibc2.38-loongarch64.tar.xz /usr/local/
ENV PATH /usr/local/mysql/bin:$PATH
COPY my.cnf /etc/my.cnf
RUN set -eux; \
	ln -s mysql-5.7.39-linux-glibc2.38-loongarch64 /usr/local/mysql; \
	echo '/usr/local/mysql/lib' > /etc/ld.so.conf.d/mysql.conf; \
	ldconfig; \
	mkdir -p /etc/mysql/conf.d /etc/mysql/mysql.conf.d; \
	mkdir -p /usr/local/mysql/data /usr/local/mysql/mysql-files /var/run/mysqld; \
	chown mysql:mysql /usr/local/mysql/data /usr/local/mysql/mysql-files /var/run/mysqld; \
	chmod 750 /usr/local/mysql/mysql-files; \
	chmod 1777 /usr/local/mysql/data /var/run/mysqld; \
	mkdir /docker-entrypoint-initdb.d; \
	mysqld --version; \
	mysql --version

# MySQL Shell is a separate product and is not part of this server image.

VOLUME /usr/local/mysql/data

COPY docker-entrypoint.sh /usr/local/bin/
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat
ENTRYPOINT ["docker-entrypoint.sh"]

EXPOSE 3306 33060
CMD ["mysqld"]
