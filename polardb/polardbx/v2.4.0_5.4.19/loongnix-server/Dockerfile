FROM lcr.loongnix.cn/loongnix-server/loongnix-server:23.3

ARG BUILD_PATH=/home/polarx/polardbx/build

RUN dnf install -y sudo hostname telnet net-tools vim-enhanced tree less file bc java-11-openjdk-devel && \
    dnf install -y openssl-devel ncurses-devel libaio-devel mysql snappy-devel libtirpc && \
    dnf clean all && rm -rf /var/cache/dnf /var/tmp/dnf-*

RUN useradd -ms /bin/bash polarx && \
    echo "polarx:polarx" | chpasswd && \
    echo "polarx    ALL=(ALL)    NOPASSWD: ALL" >> /etc/sudoers && \
    echo "export BUILD_PATH=$BUILD_PATH" >> /etc/profile && \
    echo "export JAVA_HOME=/usr/lib/jvm/java-11-openjdk" >> /etc/profile && \
    echo 'PATH="$BUILD_PATH/run/polardbx-engine/u01/mysql/bin:$BUILD_PATH/run/bin:$PATH"' >> /etc/profile && \
    echo "export PATH" >> /etc/profile

USER polarx
WORKDIR /home/polarx

ADD --chown=polarx run.tar.gz $BUILD_PATH
COPY --chown=polarx entrypoint.sh entrypoint.sh
COPY --chown=polarx watchdog.sh watchdog.sh

RUN echo t-polardbx-cdc-5.4.19-20240430_1234567.noarch.rpm > $BUILD_PATH/../../releaseNote;

ENV TZ Asia/Shanghai
ENV JAVA_HOME=/usr/lib/jvm/java-11-openjdk
ENV BUILD_PATH=$BUILD_PATH
ENV PATH=$JAVA_HOME/bin:$BUILD_PATH/run/polardbx-engine/u01/mysql/bin:$BUILD_PATH/run/bin:$PATH
ENTRYPOINT ["/home/polarx/entrypoint.sh"]
