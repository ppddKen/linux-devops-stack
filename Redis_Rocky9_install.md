# 在Rocky 9服务器安装Redis步骤

## 第一步：安装依赖

首先需要安装编译工具和必要的依赖包

````base
# 安装开发工具组
dnf groupinstall -y "Development Tools"

# 安装 GCC 编译器和 jemalloc 内存分配库
dnf install -y gcc jemalloc-devel tcl
````

遇到网络问题，可以更换国内云地址

备份原有源（安全第一）

````base
cp -r /etc/yum.repos.d /etc/yum.repos.d.backup
````

替换为阿里云或腾讯云镜像

````base
sed -e 's|^mirrorlist=|#mirrorlist=|g' \
    -e 's|^#baseurl=http://dl.rockylinux.org/$contentdir|baseurl=https://mirrors.aliyun.com/rockylinux|g' \
    -i.bak \
    /etc/yum.repos.d/rocky*.repo

sudo sed -e 's|^mirrorlist=|#mirrorlist=|g' \
    -e 's|^#baseurl=http://dl.rockylinux.org/$contentdir|baseurl=https://mirrors.cloud.tencent.com/rocky|g' \
    -i.bak \
    /etc/yum.repos.d/rocky*.repo
````

更新缓存并安装：

````base
dnf clean all
dnf makecache
dnf groupinstall -y "Development Tools"
````

## 第二步：下载并编译 Redis 源码

### 1.创建工作目录

````base
mkdir -p /data/software
cd /data/software
````

### 2.下载源码包

可以从 Redis 官方网站下载，也可以选择其他镜像源。这里以官网地址为例

````base
wget https://github.com/redis/redis/archive/refs/tags/8.4.2.tar.gz
````

### 3.解压并编译

````base
tar -xzf redis-7.4.1.tar.gz
cd redis-7.4.1
make
````

等待编译完成即可

编译完成后，你还需要执行 make install 命令，将生成的二进制文件复制到系统路径（如 /usr/local/bin），这样你就可以在任意目录下直接使用 redis-server 等命令了

````base
# 进入 Redis 源码目录（如果当前不在）
cd /data/software/redis-8.4.2

# 执行安装（可能需要 root 权限）
sudo make install

# 执行后，会看到类似这样的输出，表示安装成功：
INSTALL redis-server
INSTALL redis-benchmark
INSTALL redis-cli
...
````

可选：运行测试

如果想确保编译的 Redis 在当前环境下完全稳定，可以运行 make test（耗时较长，且需要安装 tcl 依赖，一般生产环境可跳过）。

````base
# 安装 tcl（如果还没装）
sudo dnf install -y tcl

# 运行测试（在源码目录）
make test
````

## 第三步：配置 Redis

### 1. 创建配置和数据目录

参考脚本中的目录结构，创建对应的文件夹

````base
mkdir -p /data/redis
mkdir -p /data/redis/conf /data/redis/6379
````

### 2. 复制并修改配置文件

将源码包中的默认配置文件复制到指定位置

````base
cp redis.conf /data/redis/conf/6379.conf
````

然后，你可以使用 vim 等编辑器修改 /data/conf/6379.conf 文件，根据你的需求调整关键配置，例如：

- bind 0.0.0.0：如果需要允许外部连接，请修改此项（注意安全）

- daemonize yes：以守护进程方式运行

- port 6379：设置端口

- requirepass your-strong-password：务必设置一个强密码

- dir /data/redis/6379：设置数据持久化目录

- logfile "/data/redis/6379/redis_6379.log"：设置日志文件路径

### 3. 启动 Redis

````base
redis-server /data/conf/63920.conf
````

### 4. 验证连接

````base
redis-cli -p 6379 -a "你的密码" ping
````

如果返回 PONG，一切就绪。

停止Redis

````base
redis-cli -p 6379 -a "你的密码" shutdown
````

## 第四步：将 Redis 注册为 systemd 服务（推荐）

通过 systemd 管理，可以实现开机自启、异常退出后自动重启等功能。

### 1. 创建 systemd 服务单元文件

使用 root 权限创建 /etc/systemd/system/redis.service 文件：

````base
sudo vim /etc/systemd/system/redis.service
````

### 2. 创建service文件

根据安装路径和配置文件位置调整：

````base
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
# 如果配置文件中 daemonize 为 yes，使用 forking；如果 daemonize 为 no，使用 simple
Type=forking
ExecStart=/usr/local/bin/redis-server /data/redis/conf/63920.conf
ExecStop=/usr/local/bin/redis-cli -p 6379 -a "wnOTA2cZ1BpVZMJgK1ZB" shutdown
Restart=always
User=root
Group=root
RuntimeDirectory=redis  # systemd 会自动在 /run 下创建该目录。不要绝对路径
RuntimeDirectoryMode=0755
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
````

参数说明：

- Type=forking：适用于 Redis 配置了 daemonize yes（传统守护进程模式）。如果配置为 daemonize no，则应使用 Type=simple。
- ExecStart：启动命令，使用绝对路径。
- ExecStop：停止命令，使用 redis-cli 安全关闭。
- Restart=always：无论退出原因，总是自动重启（也可用 on-failure 仅在异常退出时重启）。
- User/Group：建议创建专用的 redis 用户来运行，增强安全性。
- RuntimeDirectory：创建 /run/redis 目录用于存放 PID 文件等。

### 3. 重新加载 systemd 并启动服务

````base
sudo systemctl daemon-reload
sudo systemctl start redis

# 查看服务状态
sudo systemctl status redis

# 查看日志
sudo journalctl -u redis -f

# 设置开机自启
sudo systemctl enable redis
````

## 第五步：补充

防火墙配置：如果你的服务器开启了防火墙（如 firewalld），记得放行你设置的 Redis 端口（如 6379）：

````base
firewall-cmd --zone=public --add-port=63920/tcp --permanent
firewall-cmd --reload
````

当前服务以 root 用户运行，虽然可行，但出于安全考虑，建议创建专用系统用户 redis：

````base
sudo useradd --system --user-group --no-create-home --shell /sbin/nologin redis

sudo chown -R redis:redis /data/redis/conf /data/redis/6379 # 调整数据目录权限
````

然后将服务文件中的 User 和 Group 改为 redis。

关于密码暴露

在 ExecStop 中明文写入密码可能不够安全，因为 systemctl status 或日志中可能暴露。可以考虑：

将密码写入受保护的配置文件，并通过 $(cat ...) 引用，但 systemd 不支持直接读取文件

或者使用环境文件（EnvironmentFile）指定密码，但需要确保文件权限为 600。

关于 Redis 配置文件的 daemonize 设置

如果配置文件中 daemonize yes，则 Type=forking 是正确的

如果 daemonize no，则应将 Type 改为 simple，并去掉 RuntimeDirectory 相关的设置（或保留但无影响）

日志

Redis 本身的日志可以配置在 redis.conf 中通过 logfile 指定，systemd 也会捕获标准输出到 journal