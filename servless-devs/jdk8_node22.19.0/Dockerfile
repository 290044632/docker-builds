FROM ubuntu:24.04

ARG soft_install_dir=/usr/local/soft
ARG node_version=22.19.0

RUN  mkdir -p ${soft_install_dir}/jdk/jdk1.8.0_401 \
     && mkdir -p ${soft_install_dir}/maven/apache-maven-3.9.8

COPY --from=jdk.dir /jdk/jdk1.8.0_401 ${soft_install_dir}/jdk/jdk1.8.0_401
COPY --from=jdk.dir /apache-maven-3.9.8 ${soft_install_dir}/maven/apache-maven-3.9.8

RUN  cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak \
     && sed -i "s@http://.*archive.ubuntu.com@http://mirrors.tuna.tsinghua.edu.cn/@g" /etc/apt/sources.list.d/ubuntu.sources \
     && sed -i "s@http://.*security.ubuntu.com@http://mirrors.tuna.tsinghua.edu.cn/@g" /etc/apt/sources.list.d/ubuntu.sources \
     && apt-get update \
     && apt-get -y install wget \
     && apt-get install -y xz-utils \
     && wget -O node-v${node_version}-linux-x64.tar.xz https://nodejs.org/dist/v${node_version}/node-v${node_version}-linux-x64.tar.xz \
     && tar -xvf node-v${node_version}-linux-x64.tar.xz -C ${soft_install_dir}\
     && rm -f node-v${node_version}-linux-x64.tar.xz

ENV JAVA_HOME=${soft_install_dir}/jdk/jdk1.8.0_401
ENV M2_HOME=${soft_install_dir}/maven/apache-maven-3.9.8
ENV NODE_HOME=${soft_install_dir}/node-v${node_version}-linux-x64
ENV PATH=$JAVA_HOME/bin:$M2_HOME/bin:$NODE_HOME/bin:$PATH

RUN cd ${NODE_HOME} \
    && node -v \
    && npm -v \
    && npm install @serverless-devs/s -g \
    && s -v
