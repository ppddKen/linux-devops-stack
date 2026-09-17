# 在Rocky 9服务器上安装RabbitMQ步骤

## 1. 准备工作

更新系统与安装依赖

首先，更新软件包缓存并安装必要的依赖工具

````base
# 更新软件包索引
sudo dnf update -y

# 安装 curl、socat 等工具，socat是RabbitMQ的依赖
sudo dnf install -y curl socat
````

## 2. 添加RabbitMQ和Erlang仓库

RabbitMQ依赖于Erlang，因此需要同时添加两者的官方仓库。可以使用PackageCloud的脚本，它会自动配置好仓库源，在国内也能稳定访问

**添加Erlang仓库：**

````base
curl -s https://packagecloud.io/install/repositories/rabbitmq/erlang/script.rpm.sh | sudo bash
````

**添加RabbitMQ服务器仓库：**

````base
curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash
````

执行完这两条命令后，系统就知道从哪里下载最新的RabbitMQ和兼容的Erlang了

## 3. 安装Erlang和RabbitMQ

现在，只需一条命令即可同时安装Erlang和RabbitMQ服务器

````base
sudo dnf install -y erlang rabbitmq-server
````

到这一步如果在国内网络环境下，可能会遇到最常见的网络问题，（Cannot download, all mirrors were already tried without success）通常意味着服务器在尝试从配置的软件源下载软件包时所有镜像都连接失败了，原因是默认的官方源连接速度慢或不稳定

这时候可以将系统的 DNF 源更换为国内的阿里云、腾讯云等镜像源，一般国内的镜像站都有针对 Rocky Linux 的专门镜像，且在国内访问速度很快

### 3.1. 备份当前源配置（一个好习惯）

在进行任何更改前，建议先备份，以便出问题时可以恢复

````base
sudo cp -r /etc/yum.repos.d /etc/yum.repos.d.backup
````

### 3.2. 替换为国内镜像源

执行以下命令来一键替换仓库配置,这个命令会注释掉原来的 mirrorlist，并将 baseurl 修改为国内的镜像地址

**# 注意：Rocky Linux 9 的仓库文件前缀是小写的 'rocky'[citation:6]**

**# 阿里云、腾讯云其中一个就可以**

> **阿里云**

````base
sudo sed -e 's|^mirrorlist=|#mirrorlist=|g' \
        -e 's|^#baseurl=http://dl.rockylinux.org/$contentdir|baseurl=https://mirrors.aliyun.com/rockylinux|g' \
        -i.bak \
        /etc/yum.repos.d/rocky-*.repo
````

> **腾讯云**

````base
sudo sed -e 's|^mirrorlist=|#mirrorlist=|g' \
    -e 's|^#baseurl=http://dl.rockylinux.org/$contentdir|baseurl=https://mirrors.tencent.com/rocky|g' \
    -i.bak \
    /etc/yum.repos.d/rocky*.repo
````

### 3.3. 清理并重建缓存

源更换后，需要清理旧的缓存并生成新的缓存，让系统识别到新的下载地址

````base
# 清理缓存
sudo dnf clean all

# 生成新缓存
sudo dnf makecache
````

### 3.4. 重新尝试安装 RabbitMQ

现在，再次执行你之前失败的安装命令，这次应该就能从镜像顺利下载了

````base
sudo dnf install -y erlang rabbitmq-server
````

## 4. 启动RabbitMQ并设置开机自启

安装完成后，启动RabbitMQ服务，并设置为开机自动启动

````base
# 启动服务并启用开机自启
sudo systemctl enable --now rabbitmq-server

# 检查服务状态，确保是 active (running)
sudo systemctl status rabbitmq-server

# 其他 systemctl 命令
sudo systemctl daemon-reload
# 启动
sudo systemctl start rabbitmq-server
# 停止  
sudo systemctl stop rabbitmq-server
# 查看日志
sudo journalctl -u consul -f
````

## 5. 开启Web管理插件

RabbitMQ提供了一个非常方便的Web管理界面，通过以下命令启用它

````base
sudo rabbitmq-plugins enable rabbitmq_management
````

启用后，管理界面会监听在15672端口

## 6. 配置防火墙

为了让外部可以访问RabbitMQ的服务和管理界面，在服务器内部的防火墙（firewalld）开放以下端口：

- 5672：RabbitMQ的主端口，用于应用程序连接
- 15672：Web管理界面端口
- 25672：用于节点间通信和rabbitmqctl等命令行工具

在服务器内部执行以下命令开放端口：

````base
sudo firewall-cmd --permanent --add-port={5672,15672,25672}/tcp
sudo firewall-cmd --reload
````

## 7. 创建管理员用户

出于安全考虑，RabbitMQ默认的guest用户只能在本地访问。需要创建一个管理员用户用于远程登录和管理

将下面命令中的your_admin_user和your_strong_password替换为自定义的用户名和密码

````base
# 添加用户
sudo rabbitmqctl add_user your_admin_user your_strong_password

# 设置用户为管理员
sudo rabbitmqctl set_user_tags your_admin_user administrator

# 授予该用户对所有虚拟主机的全部权限
sudo rabbitmqctl set_permissions -p / your_admin_user ".*" ".*" ".*"
````

## 8. 验证安装

- 检查服务：再次运行 sudo systemctl status rabbitmq-server，确保状态为 active (running)
- 访问Web界面：打开浏览器，访问 http://<服务器IP>:15672。使用上一步创建的管理员用户登录
- 查看日志：如果遇到问题，可以查看日志文件 /var/log/rabbitmq/ 下的内容进行排查

## 9. 后续配置建议

RabbitMQ的主配置文件位于 /etc/rabbitmq/rabbitmq.conf。可以根据服务器性能，在此文件中设置内存、磁盘等限制。修改配置后，需要执行 sudo systemctl restart rabbitmq-server 重启服务才能生效