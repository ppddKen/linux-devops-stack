在Rocky 9服务器安装Apollo步骤

# 第一步：环境检查
在开始之前，确认服务器已经准备好：

Java环境：java -version，需要 JDK 1.8+ 

MySQL环境：mysql --version，需要 5.6.5+

网络检查：确保服务器防火墙开放了以下端口（8080, 8090, 8070），以便后续访问。

# 第二步：初始化数据库
Apollo 需要两个数据库来分别存储自己的配置和用户门户信息。

**1.下载SQL脚本：**

从 Apollo 的GitHub仓库获取两个初始化SQL文件：

apolloconfigdb.sql (用于ConfigDB)   https://github.com/apolloconfig/apollo/blob/master/scripts/sql/src/apolloconfigdb.sql

apolloportaldb.sql (用于PortalDB)   https://github.com/apolloconfig/apollo/blob/master/scripts/sql/src/apolloportaldb.sql

也可以在 Apollo(https://github.com/apolloconfig/apollo) 官方源码的 scripts/sql 目录下找到它们 。

**2.创建并导入数据库：**

登录你的MySQL，执行以下命令（假设你已将SQL文件上传至服务器 /tmp/ 目录）：
```bash
# 创建并导入 ConfigDB
mysql -u root -p -e "CREATE DATABASE ApolloConfigDB DEFAULT CHARACTER SET utf8mb4;"
mysql -u root -p ApolloConfigDB < /tmp/apolloconfigdb.sql

# 创建并导入 PortalDB
mysql -u root -p -e "CREATE DATABASE ApolloPortalDB DEFAULT CHARACTER SET utf8mb4;"
mysql -u root -p ApolloPortalDB < /tmp/apolloportaldb.sql
```

**3.验证：**

-- 验证ConfigDB
```bash
SELECT `Key`, `Value` FROM ApolloConfigDB.ServerConfig LIMIT 5;
-- 验证PortalDB
SELECT `Key`, `Value` FROM ApolloPortalDB.ServerConfig LIMIT 5;
```

# 第三步：安装与启动服务
Apollo 由三个服务组成，启动顺序不能错：Config Service -> Admin Service -> Portal 。

**1. 获取安装包**

从 Apollo Releases 页面下载最新版本的 jar 包（以 v2.5.0 为例）：

```bash
# 创建一个目录存放所有jar包
mkdir /opt/apollo && cd /opt/apollo
```

下载三个核心服务
```bash
wget https://github.com/apolloconfig/apollo/releases/download/v2.5.0/apollo-configservice-2.5.0-github.zip
wget https://github.com/apolloconfig/apollo/releases/download/v2.5.0/apollo-adminservice-2.5.0-github.zip
wget https://github.com/apolloconfig/apollo/releases/download/v2.5.0/apollo-portal-2.5.0-github.zip
```

解压
```bash
sudo tar -xzf apollo-configservice-2.5.0-github.zip -C /opt/apollo/configservice --strip-components=1
sudo tar -xzf apollo-adminservice-2.5.0-github.zip -C /opt/apollo/adminservice --strip-components=1
sudo tar -xzf apollo-portal-2.5.0-github.zip -C /opt/apollo/portal --strip-components=1
```

**2. 使用 systemd 创建 Apollo 服务**

为每个服务创建一个独立的 service 文件

2.1. 启动 Config Service (配置服务)，这是其他服务的注册中心（内嵌Eureka），必须第一个启动。
```bash
sudo vim /etc/systemd/system/apollo-configservice.service

[Unit]
Description=Apollo Config Service
After=network.target mysql.service
Wants=mysql.service

[Service]
Type=simple
User=root  # 建议使用非 root 用户运行，此处仅为示例
Group=root
WorkingDirectory=/opt/apollo/configservice
ExecStart=java -jar /opt/apollo/configservice/apollo-configservice-2.5.0.jar \
--spring.datasource.url="jdbc:mysql://localhost:3306/apolloconfigdb?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
--spring.datasource.username='数据库账号' \
--spring.datasource.password='数据库密码'
SuccessExitStatus=143
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

#### 参数说明
- After 和 Wants 确保在网络和 MySQL 启动后再启动 Apollo。
- ExecStart 中的命令与之前手动启动的命令一致，但注意密码中的特殊字符需要正确转义。这里用单引号括起来可以避免 shell 解析，但在 systemd 中也可直接写。如果启动失败，请检查 journal 日志（journalctl -u apollo-configservice）。
- Restart=on-failure 表示程序异常退出时自动重启。
- SuccessExitStatus=143 表示当 systemd 发送 SIGTERM 信号（128+15=143）正常终止时，不视为错误。

重新加载 systemd 配置并启动服务
```bash
sudo systemctl daemon-reload
sudo systemctl start apollo-configservice
sudo systemctl status apollo-configservice   # 查看状态，确保 active (running)
sudo systemctl enable apollo-configservice   # 设置开机自启
# 其他命令
sudo systemctl stop apollo-configservice	# 停止
sudo systemctl restart apollo-configservice	# 重启
sudo journalctl -u apollo-configservice -f	# 查看日志
```

**默认端口：** 8080

**验证：** 访问 http://服务器IP:8080，应该能看到Eureka注册中心页面。

2.2. 启动 Admin Service (管理服务)
```bash
sudo vim /etc/systemd/system/apollo-adminservice.service

[Unit]
Description=Apollo Admin Service
After=network.target mysql.service apollo-configservice.service
Wants=mysql.service

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/opt/apollo/apollo-adminservice
ExecStart=java -jar /opt/apollo/apollo-adminservice/apollo-adminservice-2.5.0.jar \
--spring.datasource.url="jdbc:mysql://bj-cdb-gpz2wjl0.sql.tencentcdb.com:28987/apolloconfigdb?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
--spring.datasource.username='数据库账号' \
--spring.datasource.password='数据库密码'
SuccessExitStatus=143
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**默认端口：** 8090

**验证：** 观察日志，确保它成功注册到了Config Service的Eureka上。

2.3. 启动 Portal (管理界面)，这是Web UI。它连接的是ApolloPortalDB

```bash
sudo vim /etc/systemd/system/apollo-portal.service

[Unit]
Description=Apollo Admin Service
After=network.target mysql.service apollo-configservice.service apollo-adminservice.service
Wants=mysql.service

[Service]
Type=simple
User=root
Group=root
WorkingDirectory=/opt/apollo/apollo-portal
ExecStart=java -jar /opt/apollo/apollo-portal/apollo-portal-2.5.0.jar \
--spring.datasource.url="jdbc:mysql://bj-cdb-gpz2wjl0.sql.tencentcdb.com:28987/apolloportaldb?characterEncoding=utf8&serverTimezone=Asia/Shanghai" \
--spring.datasource.username='数据库账号' \
--spring.datasource.password='数据库密码'
SuccessExitStatus=143
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**默认端口：** 8070

**验证：** 访问 http://服务器IP:8070，使用默认账号 apollo/admin 登录

# 第四步：验证安装
登录Portal后，你可以尝试创建一个测试项目（AppId随意，如 sample-app），添加一个配置项（如 timeout=100）并发布。如果一切顺利，Apollo 配置中心已成功运行！
