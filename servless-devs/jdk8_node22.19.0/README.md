# 基于Ubuntu 24.04构建Servless-devs开发环境的Docker镜像

## 参数变量

- `soft_install_dir`：依赖项安装目录，默认`/usr/local/soft`
- `node_version`：nodejs安装版本，默认`22.19.0`
- `jdk.dir`：依赖项jdk、maven宿主主机安装目录，在构建时通过`--build-context jdk.dir=xxxx`参数指定

## 依赖项

> 依赖项使用了`FROM`命令，构建时需要满足以下条件：

- ### jdk1.8.0_401

> 宿主主机安装目录必须为：`${jdk.dir}/jdk/jdk1.8.0_401`

- ### apache-maven-3.9.8

> 宿主主机安装目录必须为：`${jdk.dir}/apache-maven-3.9.8`

## 构建命令

```shell
# jdk.dir和-t参数的值根据实际情况替换

docker build --build-context jdk.dir=/usr/local/soft/ -t servless-devs:jdk8-node22 .

```
## 推送命令

```shell
docker psuh 290044632/servless-devs:jdk8-node22
```

## 拉取命令

```shell
docker pull 290044632/servless-devs:jdk8-node22
```
