# 在Rocky 9服务器安装Logstash步骤

### 前提条件

Java 环境：Logstash 依赖 Java 8 或 11+，确保安装好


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

**阿里云镜像（推荐）
baseurl=https://mirrors.aliyun.com/elasticstack/yum/elastic-8.x**

**清华云镜像
baseurl=https://mirrors.tuna.tsinghua.edu.cn/elasticstack/yum/elastic-8.x/**

腾讯云镜像目前尚未提供 Elastic 仓库

GPG 密钥：虽然保留了官方的 gpgkey 地址，但也可以使用国内镜像提供的密钥文件（例如 https://mirrors.aliyun.com/elasticstack/GPG-KEY-elasticsearch），不过官方地址通常不影响速度，因为密钥文件极小

### 第二步：安装 Logstash

清除缓存

````base
sudo dnf clean all
sudo dnf makecache
````

执行以下命令即可开始安装：

````base
sudo dnf install -y Elastic
````

## 第三步：启动并启用 Logstash 服务

### 1. 重新加载 systemd 管理器配置，使系统识别新安装的 Logstash 服务

````base
        sudo systemctl daemon-reload
````

### 2. 设置 Logstash 开机自启动

````base
sudo systemctl enable logstash
````

### 3. 立即启动 Logstash 服务

````base
sudo systemctl start logstash
````

你也可以将 enable 和 start 命令合并为一句执行：

````base
sudo systemctl enable --now logstash
````

查看运行状态

````base
sudo systemctl status logstash
````

查看日志

````base
sudo journalctl -u logstash -f
````

## 第四步：验证安装

### 1. 测试 Logstash（简单管道示例）

````base
sudo /usr/share/logstash/bin/logstash -e 'input { stdin { } } output { stdout { codec => rubydebug } }'
````

输入任意文本，Logstash 将格式化输出。

依赖冲突：如果遇到 failed dependencies 错误，尝试安装缺失的依赖（如 which、shadow-utils 等）：

````base
sudo dnf install -y which shadow-utils
````

### 2. 简单的配置Logstash 与 Elasticsearch 协同工作

在 Logstash 安装目录下的 config/ 文件夹（或自定义位置），创建一个名为 test-es.conf 的文件。

````base
sudo vi /etc/logstash/conf.d/test-es.conf
````

写入配置,这个配置从标准输入（键盘）读取数据，然后直接输出到 Elasticsearch

````base
input {
    stdin { }
}

output {
    elasticsearch {
    # Elasticsearch 集群地址，如果是集群，可以写多个
    hosts => ["http://ES IP:9200"] 
    # 如果 Elasticsearch 开启了安全认证，需要填写用户名和密码
    # user => "your_username"
    # password => "your_password"
    # 索引名称，可以自定义
    index => "test-logstash-%{+YYYY.MM.dd}"
    }
    # 同时在终端输出，方便调试
    stdout { codec => rubydebug }
}
````

关键参数说明：
- hosts：你的 Elasticsearch 访问地址。如果是在腾讯云内网，建议使用内网IP地址，速度更快且稳定

- index：数据在 Elasticsearch 中存放的索引名称。%{+YYYY.MM.dd} 这部分会自动按天生成索引，方便后续管理

- user/password：如果你的 ES 开启了安全功能，这两项是必填的

### 3. 启动 Logstash 进行测试

````base
# 使用 -f 指定我们刚创建的配置文件
sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/test-es.conf
````

启动后，控制台会显示"Successfully started"等信息。此时你输入任何文本并回车，Logstash 就会将其格式化并发送到 Elasticsearch。如果配置正确，你会在控制台看到详细的输出，并且在 Elasticsearch 中也能查询到对应的 test-logstash-* 索引。

### 4. 配置Nginx 访问日志场景

假设你需要将 /var/log/nginx/access.log 的内容同步到 Elasticsearch

创建配置文件 nginx-logs.conf：

````base
input {
    file {
    # 日志文件路径
    path => "/var/log/nginx/access.log"
    # 从头开始读取
    start_position => "beginning"
    # 使用json编码，如果日志本身就是json格式
    # codec => json 
    }
}

# filter插件可以对日志进行拆分、结构化和清洗
filter {
    # 如果日志不是json格式，可以使用grok插件进行正则匹配拆分
    # grok {
    #   match => { "message" => "%{COMBINEDAPACHELOG}" }
    # }
}

output {
    elasticsearch {
    hosts => ["http://ES IP:9200"]
    # 索引命名，方便区分不同来源
    index => "nginx-access-%{+YYYY.MM.dd}"
    }
    # 调试时可开启stdout
    # stdout { codec => rubydebug }
}
````