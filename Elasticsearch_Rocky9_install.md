# 在Rocky 9服务器安装Elasticsearch步骤

## 第一步：配置 Elasticsearch YUM 仓库

导入 GPG 密钥。这用于确保接下来安装的软件包是官方发布且未被篡改的。

```base
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```

创建 Elasticsearch 的仓库文件。下面的命令会直接在 /etc/yum.repos.d/ 目录下创建一个名为 elasticsearch.repo 的文件，并写入仓库配置信息。

```base
sudo cat > /etc/yum.repos.d/elasticsearch.repo <<EOF
[elasticsearch-9.x]
name=Elasticsearch repository for 9.x packages
baseurl=https://artifacts.elastic.co/packages/9.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
EOF
```

上面是 Elasticsearch 官方 YUM 仓库，国内访问会网络不稳定，可以更新国内云，目前国内云提供的最新版本是8.x，最新版本需要到Elasticsearch官方下载

```base
# 阿里云镜像（推荐）
baseurl=https://mirrors.aliyun.com/elasticstack/8.x/yum

# 清华云镜像
baseurl=https://mirrors.tuna.tsinghua.edu.cn/elasticstack/8.x/yum

# 腾讯云镜像目前尚未提供 Elasticsearch 仓库
```

GPG 密钥：虽然保留了官方的 gpgkey 地址，但也可以使用国内镜像提供的密钥文件（例如 https://mirrors.aliyun.com/elasticstack/GPG-KEY-elasticsearch），不过官方地址通常不影响速度，因为密钥文件极小。

注意：如果需要安装 8.x 版本，将 9.x 改为 8.x 即可。请务必保持版本号与所需版本一致

## 第二步：安装 Elasticsearch

清除缓存

```base
sudo dnf clean all
sudo dnf makecache
```

执行以下命令即可开始安装：

Elasticsearch 从 8.x 版本开始，发行包中已经集成了 Java 运行环境，所以你无需在系统中预先单独安装 Java

```base
sudo dnf install -y elasticsearch
```

安全提醒：lasticsearch 8.x 及以上版本默认开启安全功能，安装后会自动生成密码和证书。若安装的是 8.x 或 9.x，请务必保存好安装结束时终端输出的 elastic 用户密码，或使用 elasticsearch-reset-password 工具重置。

## 第三步：启动并启用 Elasticsearch 服务

安装完成后，需要配置 Elasticsearch 开机自启并立即启动它。

**1. 重新加载 systemd 管理器配置，使系统识别新安装的 Elasticsearch 服务。**

```base
sudo systemctl daemon-reload
```

**2. 设置 Elasticsearch 开机自启动。**

```base
sudo systemctl enable elasticsearch
```

**3. 立即启动 Elasticsearch 服务。**

```base
sudo systemctl start elasticsearch
```

你也可以将 enable 和 start 命令合并为一句执行：

```base
sudo systemctl enable --now elasticsearch
```

```base
# 查看运行状态
sudo systemctl status elasticsearch

# 查看日志
sudo journalctl -u elasticsearch -f
```

## 第四步：验证安装

为了确认 Elasticsearch 是否正常运行，可以使用 curl 命令向本地服务发送请求。
	
重要安全提示：从 Elasticsearch 8.0 版本开始，安全功能是默认开启的。安装过程中会自动生成一个 elastic 超级用户的密码，并创建用于 HTTPS 连接的证书文件。请务必在安装完成后的终端输出中，找到并保存好自动生成的 elastic 用户密码。如果当时没留意，可以通过以下命令重置密码：

```base
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
```

执行以下验证命令（需要输入密码）：

```base
curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://localhost:9200
```

- --cacert 参数指定了用于验证服务器证书的 CA 证书文件路径。
- -u elastic 表示使用 elastic 用户进行认证。

如果命令返回了类似下面这样包含集群名称、版本号等信息的 JSON 响应，就说明 Elasticsearch 已经成功安装并运行了

```base
{
	"name" : "主机名",
	"cluster_name" : "elasticsearch",
	"cluster_uuid" : "...",
	"version" : { ... },
	"tagline" : "You Know, for Search"
}
```

配置直接访问

**修改 Elasticsearch 核心配置**

```base
sudo vi /etc/elasticsearch/elasticsearch.yml
```

**# 允许所有网络接口访问。生产环境请务必指定具体内网IP！**

```base
network.host: 0.0.0.0
```

**# HTTP 端口，默认是 9200**

```base
http.port: 9200
```

**# --- 跨域配置 (CORS) ---**

**# 允许跨域访问，浏览器直接访问时必须要开启**

```base
http.cors.enabled: true 
```

**# 允许所有域名跨域。生产环境可替换为你的前端域名，如：http.cors.allow-origin: "http://yourdomain.com"**

```base
http.cors.allow-origin: "*"
```

**# 允许跨域请求携带的 Headers**

```base
http.cors.allow-headers: X-Requested-With, Content-Type, Content-Length, Authorization
```

**特别注意**：修改 network.host 为非本地地址后，Elasticsearch 会认为你切换到了生产模式，并强制执行一系列安全检查（如引导检查）。

如果启动失败，请检查系统参数（如 vm.max_map_count）

```base
# 重启 Elasticsearch 服务
sudo systemctl restart elasticsearch
```

配置服务器防火墙

```base
# 放行 9200 端口
sudo firewall-cmd --zone=public --add-port=9200/tcp --permanent
# 重新加载防火墙规则
sudo firewall-cmd --reload
# 验证端口是否开放
sudo firewall-cmd --list-ports
```

在浏览器中验证

http://<服务器公网IP>:9200

如果一切正常，浏览器会显示一个 JSON 响应，包含集群名称、版本号等信息 。你也可以直接查询数据，例如：https://<服务器公网IP>:9200/_cat/
