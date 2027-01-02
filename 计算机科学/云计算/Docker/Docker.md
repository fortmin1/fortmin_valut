# 容器技术
# Docker简介
## Docker 技术基础
Docker 使用 [Go 语言](https://golang.google.cn/)开发，基于 Linux 内核的以下技术：
- [**Namespace**](https://en.wikipedia.org/wiki/Linux_namespaces)：实现资源隔离 (进程、网络、文件系统等)
- [**Cgroups**](https://zh.wikipedia.org/wiki/Cgroups)：实现资源限制 (CPU、内存、I/O 等)
- [**Union FS**](https://en.wikipedia.org/wiki/Union_mount)：实现分层存储 (如 OverlayFS)
- chroot：给进程绑定一个专属的根目录，让程序只能在根目录的范围内读写文件
- LXC：Linux container，独立文件系统、设备、网络、CPU等底层资源，被称为 **操作系统层虚拟化（OS-level virtualization）**
- Docker：结合chroot和lxc的优点
## Docker 架构演进
Docker 的底层实现经历了多次演进：
- **LXC** (2013)：Docker 最初基于 Linux Containers
- **libcontainer** (2014，v0.7)：Docker 自研的容器运行时
- **runC** (2015，v1.11)：捐献给 OCI 的标准容器运行时
- **containerd**：高级容器运行时，管理容器生命周期
Docker 架构
> `runc` 是一个 Linux 命令行工具，用于根据 [OCI 容器运行时规范](https://github.com/opencontainers/runtime-spec)创建和运行容器。
> `containerd` 是一个守护程序，它管理容器生命周期，提供了在一个节点上执行容器和管理镜像的最小功能集。
![](assets/Docker/file-20270102140847258.png)
# 基本概念
**Docker** 包括三个基本概念：
- **镜像** (`Image`)：Docker 镜像是一个特殊的文件系统，除了提供容器运行时所需的程序、库、资源、配置等文件外，还包含了一些为运行时准备的一些配置参数 (如匿名卷、环境变量、用户等)。镜像不包含任何动态数据，其内容在构建之后也不会被改变。
- **容器** (`Container`)：镜像 (`Image`) 和容器 (`Container`) 的关系，就像是面向对象程序设计中的 `类` 和 `实例` 一样，镜像是静态的定义，容器是镜像运行时的实体。容器可以被创建、启动、停止、删除、暂停等。
- **仓库** (`Repository`)：镜像构建完成后，可以很容易的在当前宿主机上运行，但是，如果需要在其它服务器上使用这个镜像，我们就需要一个集中的存储、分发镜像的服务，Docker Registry 就是这样的服务。
## 镜像
### 镜像与操作系统的关系
我们都知道，操作系统分为 **内核** 和 **用户空间**：
![](assets/Docker/file-20261225164805993.png)
对于 Linux 而言，内核启动后会挂载 `root` 文件系统来提供用户空间支持。**Docker 镜像** 本质上就是一个 `root` 文件系统。
例如，官方镜像 `ubuntu:24.04` 包含了一套完整的 Ubuntu 24.04 最小系统的 root 文件系统——但 **不包含 Linux 内核** (因为容器共享宿主机的内核)。
### 镜像的组成部分
Docker 镜像是一个特殊的文件系统，包含：

| 内容类型     | 示例                      |
| -------- | ----------------------- |
| **程序文件** | 应用二进制文件、Python/Node 解释器 |
| **库文件**  | libc、OpenSSL、各种依赖库      |
| **配置文件** | nginx.conf、my.cnf 等     |
| **环境变量** | PATH、LANG 等预设值          |
| **元数据**  | 启动命令、暴露端口、数据卷定义         |

### 分层存储
### 镜像的标识
格式：`[Registry/][Namespace/]Repository[:Tag|@Digest]`
```yml
## 完整格式

registry.example.com/myproject/myapp:v1.2.3

## 简写（使用 Docker Hub）

nginx:1.25
ubuntu:24.04

## 省略标签（默认使用 latest）

nginx  # 等同于 nginx:latest
```
### 镜像的来源

| 方式                  | 说明           | 示例                      |
| ------------------- | ------------ | ----------------------- |
| **从 Registry 拉取**   | 最常用的方式       | docker pull nginx       |
| **从 Dockerfile 构建** | 自定义镜像        | docker build -t myapp . |
| **从容器提交**           | 保存容器状态 (不推荐) | docker commit           |
| **从文件导入**           | 离线传输         | docker load < image.tar |

## 容器
## 仓库

# 数据管理
挂载时指定只读（`:ro` 或 `--mount type=bind,...,readonly`）**针对的是容器侧的写操作**，不影响宿主机对挂载目录的修改；在 Linux 原生环境下，宿主机改完后容器内读取到的也是最新内容。
## 数据卷
![](assets/Docker/file-20261225164805991.png)
### 基本操作
```sh
## 创建数据卷
$ docker volume create my-vol
## 列出所有数据卷
$ docker volume ls
DRIVER    VOLUME NAME
local     my-vol
local     postgres_data
local     redis_data
## 查看数据卷详情
$ docker volume inspect my-vol
[
    {
        "CreatedAt": "2026-01-15T10:00:00Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/my-vol/_data",
        "Name": "my-vol",
        "Options": null,
        "Scope": "local"
    }
]
## 删除指定数据卷（仍被容器引用时会报错）
$ docker volume rm my-vol
## 删除容器时同时删除其匿名卷（命名卷不受影响）
$ docker rm -v container_name
## 查看未被任何容器使用的数据卷，包括命名卷
$ docker volume ls -f dangling=true
## 删除未使用的匿名卷
$ docker volume prune
## 删除所有未使用的卷，包括命名卷
$ docker volume prune -a
```
### 挂载数据卷
```sh
$ docker run -d \
    -v my-vol:/usr/share/nginx/html \
    nginx:1.30-alpine
```
如果镜像在挂载点已有文件，挂载后看到的内容取决于[挂载类型和卷是否为空](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data)：
![](assets/Docker/file-20270102235250079.png)
上面这几种情况保证了挂载后宿主机和容器对应的挂载目录看到的内容是完全一致的。
同时，**Docker 数据卷（Volume）和绑定挂载（Bind Mount）并不是靠“后台同步任务”复制文件，而是让宿主机和容器直接指向同一份底层存储/目录**。因此，在 **Linux 原生环境**下，双向变更都是**立刻可见**的，且挂载点内容是**强一致**的；
## 挂载主机目录
### 绑定挂载
绑定挂载 (Bind Mount) 把 **Docker 守护进程所在主机** 上的目录或文件直接挂载到容器中，容器默认可以读写。
![](assets/Docker/file-20270103001232926.png)
### Bind Mount vs Volume
![](assets/Docker/file-20270103001332510.png)
### 基本语法
```sh
$ docker run -d \
    -v /宿主机路径:/容器路径 \
    nginx:1.30-alpine
```
### 权限问题
在 Linux 上，绑定挂载保留宿主机文件的属主和权限，容器内的用户按 UID、GID 判断能否访问：
```shz
## 方法1：让容器进程使用宿主机当前用户的 UID 和 GID

$ docker run -u "$(id -u):$(id -g)" ...

## 方法2：把目录的属主改为容器内用户的 UID（以 1000 为例）

$ sudo chown -R 1000:1000 /path/to/data
```
不要为此改用 root 运行容器，或把目录权限放宽到 777。
## tmpfs挂载
`tmpfs` 挂载把数据放在内存中，不写入容器可写层或数据卷，只适用于 Linux 容器。