# 在Rocky 9服务器上安装PostgreSQL数据库步骤

## 方式一：通过系统自带源安装（安装旧版）

这是最便捷的方法，使用系统自带的AppStream源安装PostgreSQL，版本通常是13或15（默认为13）

````base
# 更新系统软件包
sudo dnf update -y

# 安装 PostgreSQL 服务器和客户端
sudo dnf install -y postgresql-server postgresql

# 初始化数据库
sudo postgresql-setup --initdb

# 启动 PostgreSQL 服务并设置开机自启
sudo systemctl enable --now postgresql

# 验证服务状态
sudo systemctl status postgresql
````

## 方式二：通过PostgreSQL官方源安装（安装新版）

如果需要安装特定版本（如14、15、16、17、18），或者希望获取最新更新，建议使用此方法。

````base
# 添加 PostgreSQL 官方 YUM 仓库
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm

# 禁用系统自带的 PostgreSQL 模块
sudo dnf -qy module disable postgresql

# 安装指定版本，这里已18版本为例
sudo dnf install -y postgresql18-server postgresqlXX-contrib

# 初始化数据库
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb

# 启动服务并设置开机自启
sudo systemctl enable --now postgresql-18

# 验证服务状态
sudo systemctl status postgresql-18
````

基础设置：

### 1.修改 PostgreSQL 监听地址

确保 PostgreSQL 监听在所有网络接口上（或至少监听公网 IP），否则外部无法访问。

编辑 postgresql.conf 文件（如果你按之前的官方源安装，版本号可能是 17、18 等）

````base
sudo vim /var/lib/pgsql/18/data/postgresql.conf

# 通常路径为 
/var/lib/pgsql/18/data/postgresql.conf 或 /etc/postgresql/18/main/postgresql.conf
````

打开文件，找到 listen_addresses 这一行，修改为：listen_addresses = '*'

### 2.配置客户端认证（pg_hba.conf）

这是关键步骤。你需要编辑 pg_hba.conf，添加一条规则允许你的本地 IP 通过密码认证连接。

同样找到 pg_hba.conf 路径，通常与 postgresql.conf 在同一目录

````base
sudo vim /var/lib/pgsql/18/data/pg_hba.conf
````

在文件末尾添加如下行：

允许来自 xx.xx.xx.xx 的连接，使用 md5 密码认证

````base
host    all             all             xx.xx.xx.xx/32        md5
````

如果你希望允许所有IP使用密码连接，可以写：

````base
host    all             all             0.0.0.0/0           md5
````

请注意：开放所有IP访问存在安全风险，生产环境建议指定具体的客户端IP。

### 3.重载配置或重启服务

重载配置（不中断现有连接）

````base
sudo systemctl reload postgresql-18   # 注意版本号
````

如果 reload 不支持，就重启服务

````base
sudo systemctl restart postgresql-18
````

### 4.设置PostgreSQL用户密码

````base
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD '密码';"
````

安装并启动服务后，可以用以下命令快速测试数据库是否正常运行：

````base
sudo -u postgres psql -c "SELECT version();"
````

如果命令成功执行并返回了PostgreSQL的版本信息，就说明安装和配置已经成功。

### 5.开放防火墙端口

````base
# 检查防火墙状态
sudo firewall-cmd --list-all

# 如果未开放 5432，则添加规则
sudo firewall-cmd --permanent --add-port=5432/tcp
sudo firewall-cmd --reload
````