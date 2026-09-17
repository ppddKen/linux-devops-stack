# 在Rocky 9服务器安装Mongodb步骤

## 第一步：配置MongoDB仓库

Rocky Linux 9 的默认软件源不包含 MongoDB，因此需要手动添加官方仓库。在中国境内获得更快的下载速度，你可以选择使用清华大学开源软件镜像站的 MongoDB 源，（腾讯云和阿里云源中不包含 MongoDB）

更新所有现有软件包，以修复安全漏洞并确保兼容性：

````base
sudo dnf update -y
sudo dnf install -y curl wget
````

curl wget 软件包用于下载存储库配置

Rocky Linux 的默认软件仓库不包含 MongoDB；您需要添加 MongoDB 软件仓库才能获取最新版本

使用官方仓库（稳定通用）

````base
cat > /etc/yum.repos.d/mongodb.repo << 'EOF'
    [mongodb-org-7.0]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/9/mongodb-org/7.0/x86_64/
    gpgcheck=0
    enabled=1
    EOF
````

使用清华镜像源的配置如下

````base
cat > /etc/yum.repos.d/mongodb.repo << 'EOF'
    [mongodb-org-7.0]
    name=MongoDB Repository
    baseurl=https://mirrors.tuna.tsinghua.edu.cn/mongodb/yum/el9-7.0/
    gpgcheck=0
    enabled=1
    EOF
````

版本选择：可以将上述配置中的 7.0 替换为 8.0 或 6.0 来安装其他版本 

确认存储库已正确添加

````base
sudo dnf repolist | grep mongodb
````

## 第二步：安装MongoDB

仓库配置好后，就可以使用 dnf 命令进行安装了。

### 1.清理并更新缓存，使新仓库生效

````base
sudo dnf clean all
sudo dnf makecache
````

### 2.安装 mongodb-org 包，这将包含 MongoDB 的守护进程（mongod）、客户端 Shell（mongosh）和相关工具

````base
sudo dnf install -y mongodb-org
````

### 3.（重要）Rocky Linux 9 的兼容性处理

Rocky Linux 9 默认使用 OpenSSL 3，而默认安装的 mongosh 可能存在兼容性问题。建议运行以下命令进行替换 ：

````base
sudo dnf -y swap mongodb-mongosh mongodb-mongosh-shared-openssl3
````

## 第三步：启动MongoDB服务

安装完成后，通过 systemctl 来管理 MongoDB 服务。

### 1. 启动 MongoDB 服务，并设置为开机自启

````base
sudo systemctl start mongod
sudo systemctl enable mongod
````

### 2. 验证服务是否正在运行

````base
sudo systemctl status mongod

# 查看日志
sudo journalctl -u mongod -f
````

## 第四步：优化系统配置（推荐）

为了让 MongoDB 在生产环境中更稳定地运行，建议进行两项系统优化

### 1. 关闭透明大页（THP）：MongoDB 在 THP 开启时性能可能受影响

新建服务文件：

````base
sudo nano /etc/systemd/system/disable-thp.service
````

````base
[Unit]
Description=Disable Transparent Huge Pages (THP)

[Service]
Type=simple
ExecStart=/bin/sh -c "echo 'never' > /sys/kernel/mm/transparent_hugepage/enabled && echo 'never' > /sys/kernel/mm/transparent_hugepage/defrag"

[Install]
WantedBy=multi-user.target

# 启用并启动服务：
sudo systemctl enable --now disable-thp
````

### 2. 调整虚拟内存限制

编辑系统配置文件：

````base
sudo nano /etc/sysctl.conf
````

在文件末尾添加以下行并保存

````base
vm.max_map_count = 262144
vm.swappiness = 1
````

运行 sudo sysctl -p 使配置立即生效

## 第五步：创建管理员用户并启用认证

默认安装的 MongoDB 没有访问控制，非常危险。必须启用认证

### 1. 连接到 MongoDB 服务

````base
mongosh
````

### 2. 切换到 admin 数据库并创建管理员用户。这里为用户授予了管理所有数据库的 root 权限

````base
use admin
db.createUser(
    {
        user: "admin", // 可以替换成自己想要的管理员用户名
        pwd: passwordPrompt(), // 运行后会提示你输入密码
        roles: [ { role: "root", db: "admin" } ]
    }
)
````

命令执行后，输入一个强密码并按回车

### 3. 退出 MongoDB Shell

````base
exit
````

### 4. 编辑 MongoDB 主配置文件 vim /etc/mongod.conf，启用授权

找到 #security: 部分，取消注释并修改为：

````base
security:
    authorization: enabled
````

如果需要远程连接，配置指定IP或 0.0.0.0

````base
net:
    port: 27017
    bindIp: 127.0.0.1,192.168.1.100 # 绑定本地和指定 IP
    maxIncomingConnections: 1000 # 最大连接数
````

安全警告：绑定 0.0.0.0 操作会将 MongoDB 暴露在互联网上。请务必将其与防火墙规则和身份验证结合使用。

### 5. 验证安装和安全设置

使用管理员账户认证登录

````base
mongosh -u admin -p --authenticationDatabase admin
````

输入之前设置的密码

成功登录后，可以尝试运行 show dbs 等命令，应该能够正常执行

### 6.配置防火墙（如果需要远程连接）

如果需要从其他服务器连接这个数据库，需要在防火墙上开放端口 27017。请务必谨慎操作，仅允许受信的 IP 地址访问

````base
# 允许特定 IP 地址访问（推荐）
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<应用服务器IP>" port port="27017" protocol="tcp" accept'

# 重新加载防火墙使规则生效
sudo firewall-cmd --reload
````