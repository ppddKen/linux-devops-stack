# 在Rocky 9服务器上安装MySQL数据库步骤

## 1. 准备工作：更新系统与安装依赖

首先，更新软件包缓存并安装必要的依赖工具。

````base
# 更新软件包索引
sudo dnf update -y
````

## 2. 安装MySQL

直接从Rocky Linux 9的默认软件源中安装MySQL 8.0版本，这是最简单也最适合国内网络环境的方式

执行安装命令：

````base
sudo dnf install mysql-server -y
````

这个命令会下载并安装MySQL服务器端及相关依赖包。-y 参数会自动确认安装，无需手动干预

## 3. 启动并管理MySQL服务

安装完成后，需要启动MySQL服务，并设置其为开机自启，这样服务器重启后数据库也会自动运行。

启动MySQL服务：

````base
sudo systemctl start mysqld
````

设置开机自启：

````base
sudo systemctl enable mysqld
````

检查服务状态：运行以下命令，看到 active (running) 就说明MySQL启动成功了。

````base
sudo systemctl status mysqld
````

## 4. 进行安全配置

MySQL附带了一个安全脚本，可以帮助我们设置root密码、移除匿名用户等，是保障数据库安全的关键一步

运行安全脚本：

````base
sudo mysql_secure_installation
````

根据提示进行配置：

- 设置密码验证插件：询问是否设置密码验证插件，用于检查密码强度。输入 Y 开启，或者按其他键跳过（建议开启）。
- 选择密码强度级别：如果开启了验证插件，需要选择密码策略级别：0（低）、1（中）、2（强）。根据你的安全需求选择，通常选择 1 即可。
- 设置root密码：输入并确认你为MySQL的root用户设置的密码。请务必牢记此密码。
- 后续配置：脚本会继续询问是否移除匿名用户、禁止root用户远程登录、移除测试数据库、重载权限表。为了安全，这些问题都建议输入 Y 确认。

## 5. 验证安装

可以登录MySQL，确认一切工作正常

登录MySQL：使用以下命令，输入刚才设置的root密码。

````base
mysql -u root -p
````

查看版本：成功登录后，在MySQL命令行中执行以下命令，可以看到当前MySQL的版本信息。

````base
SELECT VERSION();
````

退出：完成验证后，输入 exit 退出MySQL命令行。

## 6. 配置远程访问（可选）

如果你希望使用本地的Navicat、DBeaver等图形化工具连接数据库，需要进行一些额外配置

登录MySQL：

````base
mysql -u root -p
````

创建专用远程用户（不推荐直接使用root）：创建一个新用户（例如 remote_user）并设置密码，允许其从任何主机（%）连接。

````base
        CREATE USER 'remote_user'@'%' IDENTIFIED BY '你的强密码';
````

如果是远程服务器要为本地IP创建专用的root用户（推荐，最安全）：

````base
CREATE USER 'root'@'120.xxx.xxx.xxx' IDENTIFIED BY '你的密码';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'120.xxx.xxx.xxx' WITH GRANT OPTION;
FLUSH PRIVILEGES;
````

说明：这种方法仅允许你当前这个公网IP连接，安全性最高。

或者，如果你希望临时允许所有IP连接（仅建议测试用，用完请立刻删除）：

````base
CREATE USER 'root'@'%' IDENTIFIED BY '你的密码';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
````

授予权限：给新用户分配权限，下面的命令赋予了该用户对所有数据库的全部权限（生产环境请按需授权，避免权限过大）。

````base
GRANT ALL PRIVILEGES ON *.* TO 'remote_user'@'%' WITH GRANT OPTION;
````

刷新权限：

````base
FLUSH PRIVILEGES;
````

退出MySQL：

````base
exit
````

配置服务器内部防火墙：如果你的服务器内部开启了firewalld服务，还需要开放3306端口。

````base
sudo firewall-cmd --permanent --add-port=3306/tcp
sudo firewall-cmd --reload
````

## 7. 扩展：如果想安装特定版本或最新版

如果你有特殊需求，需要安装非软件源默认的MySQL版本，可以通过配置MySQL官方YUM仓库来实现。但由于网络原因，下载速度可能会比较慢。

下载并安装MySQL官方仓库配置包（适用于Rocky Linux 9）

````base
sudo dnf install https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm -y
````

安装MySQL社区服务器版

````base
sudo dnf install mysql-community-server -y
````

 后续的启动、安全配置等步骤与上述指南一致