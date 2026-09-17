# 在Rocky 9服务器安装Kibana步骤

## 安装注意事项

Elasticsearch 版本匹配：Kibana 必须与 Elasticsearch 大版本一致（例如同为 8.x），否则可能无法正常连接。确保先安装好对应版本的 Elasticsearch。

## 第一步：配置 Elastic YUM 仓库

### 1. 导入 GPG 密钥。这用于确保接下来安装的软件包是官方发布且未被篡改的

````base
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
````

### 2. 创建 /etc/yum.repos.d/elastic.repo 文件，并添加以下内容。如果希望使用国内镜像加速（如华为云、阿里云），可以将 baseurl 替换为对应的镜像地址

````base
sudo cat > /etc/yum.repos.d/elastic.repo <<EOF
    [elastic-8.x]
    name=Elastic repository for 8.x packages
    baseurl=https://artifacts.elastic.co/packages/8.x/yum
    gpgcheck=1
    gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
    enabled=1
    autorefresh=1
    type=rpm-md
````

上面是 Elastic 官方 YUM 仓库，国内访问会网络不稳定，可以更新国内云，目前国内云提供的最新版本是8.x，最新版本需要到Elasticsearch官方下载

阿里云镜像（推荐）

**baseurl=https://mirrors.aliyun.com/elasticstack/yum/elastic-8.x**

清华云镜像

**baseurl=https://mirrors.tuna.tsinghua.edu.cn/elasticstack/yum/elastic-8.x/**

腾讯云镜像目前尚未提供 Elastic 仓库

GPG 密钥：虽然保留了官方的 gpgkey 地址，但也可以使用国内镜像提供的密钥文件（例如 https://mirrors.aliyun.com/elasticstack/GPG-KEY-elasticsearch），不过官方地址通常不影响速度，因为密钥文件极小

## 第二步：更新缓存并安装 Kibana

清除缓存

````base
sudo dnf clean all
sudo dnf makecache
````

执行以下命令即可开始安装：

````base
sudo dnf install -y kibana
````

若需要指定版本（如 8.6.0），可执行：

````base
sudo dnf install -y kibana-8.6.0
````

## 第三步：配置 Kibana

编辑配置文件 /etc/kibana/kibana.yml，至少修改以下两项：

````base
sudo vim /etc/kibana/kibana.yml
````

允许外部访问：

将 #server.host: "localhost" 改为 server.host: "0.0.0.0"

指定 Elasticsearch 地址：

根据实际情况设置 elasticsearch.hosts，例如与 Kibana 同机安装则保持默认 ["http://localhost:9200"]

如需更多自定义（如启用安全认证、设置中文界面），可参考官方文档。

## 第四步：启动 Kibana 并设置开机自启

### 1. 重新加载 systemd 管理器配置，使系统识别新安装的 Kibana 服务

````base
sudo systemctl daemon-reload
````

### 2. 设置 Kibana 开机自启动

````base
sudo systemctl enable kibana
````

### 3. 立即启动 Kibana 服务

````base
sudo systemctl start kibana
````

你也可以将 enable 和 start 命令合并为一句执行：

````base
sudo systemctl enable --now kibana
````

查看运行状态

````base
sudo systemctl status kibana
````

查看日志

````base
sudo journalctl -u kibana -f
````

## 第五步：验证安装

防火墙放行 Kibana 端口（默认 5601）

````base
sudo firewall-cmd --permanent --add-port=5601/tcp
sudo firewall-cmd --reload
````

访问 Kibana：

在浏览器中打开 http://<服务器IP>:5601。如果 Elasticsearch 已安装且正常运行，即可看到 Kibana 界面。

默认登录账号和密码是Elasticsearch自动设置的
