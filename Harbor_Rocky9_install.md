# 在Rocky 9服务器安装Harbor步骤

**准备环境：** Harbor 依赖 Docker 和 Docker Compose 来运行容器；需要先安装 Docker 和 Docker Compose。

## 1. 下载 Harbor 离线安装包

Harbor 提供在线和离线两种安装包，推荐使用离线包（包含所有预编译的镜像）。从 GitHub Releases 下载，国内用户可使用镜像加速。

访问 Harbor Releases(https://github.com/goharbor/harbor/releases) 查看最新版本（如 v2.14.3），选择离线包（文件名包含 offline）。

使用 wget 下载

````base
# 示例：下载 v2.14.3 离线包
wget https://github.com/goharbor/harbor/releases/download/v2.14.3/harbor-offline-installer-v2.14.3.tgz
````

解压

````base
tar xzvf harbor-offline-installer-v2.14.3.tgz
cd harbor
````

配置 Harbor

Harbor 的主配置文件为 harbor.yml.tmpl，我们复制一份并修改：

````base
cp harbor.yml.tmpl harbor.yml
vim harbor.yml
````

基础配置项

hostname：填写当前服务器的 IP 或域名（例如 harbor.example.com 或公网 IP）。

如果是本地测试，可以写 IP 或 localhost。

http：如果暂时不使用 HTTPS，可以将 https 相关段落注释掉，并将 http 的端口改为需要的端口（默认 80）。

harbor_admin_password：管理员密码，默认是 Harbor12345，建议修改。

**# 示例配置（HTTP 模式）**

hostname: 你的服务器公网IP  # 例如 123.123.123.123

````base
http:
	port: 80   # 如果需要用其他端口（如 8080），修改此处

# 注释掉 https 相关配置（如果暂不使用）
# https:
#   port: 443
#   certificate: /your/certificate/path
#   private_key: /your/private/key/path

harbor_admin_password: 强密码
````

**注意：** 如果使用 80/443 以外的端口，请确保防火墙开放相应端口。

其他可选配置

data_volume：镜像存储路径，默认为 /data，可根据需求修改。

log：日志相关配置。

保存并退出。

## 2. 安装 Harbor

执行安装脚本，该脚本会加载镜像、生成 Docker Compose 文件并启动服务。

````base
sudo ./install.sh
````

如果希望启用 Harbor 的附加组件（如 Chart Museum、Notary、Trivy 等），可以在安装时指定：

````base
sudo ./install.sh --with-chartmuseum --with-trivy
````

安装过程会输出日志，最后看到 ? ----Harbor has been installed and started successfully.---- 即表示成功。

配置 Docker 客户端（如使用 HTTP）

**注意：** 如果 Harbor 使用 HTTP 协议（非 HTTPS），Docker 客户端默认会拒绝推送/拉取。需要在每台客户端机器上配置 **insecure-registries**：

编辑或创建

````base
sudo vim /etc/docker/daemon.json

/etc/docker/daemon.json
{
	"insecure-registries": ["服务器IP:端口"]
}
````

重启 Docker：

````base
sudo systemctl restart docker
````

之后即可使用 docker login 服务器IP:端口 登录 Harbor。

如果出现这个 connection refused 错误提示，意味着你的 Docker 客户端试图连接 Harbor 服务器时，被对方主动拒绝了。

检查 Harbor 容器状态

````base
docker-compose ps
````

检查输出中所有容器的状态，确认它们是不是都是 Up（运行中）状态。

**harbor-proxy、harbor-core、harbor-registry、harbor-db、harbor-jobservice、harbor-redis、harbor-log**

如果其中有些容器状态是 Exit 或 Restarting，说明 Harbor 的核心服务未能启动。

查看失败容器的日志

假设某个容器没有正常运行（例如 harbor-core），可以用以下命令查看它的日志：

````base
docker-compose logs core   # 查看 core 容器的日志
docker-compose logs --tail=50 # 或者查看所有容器的最近日志
````

将关键的错误信息贴出来，这能直接揭示启动失败的原因（例如数据库连接失败、配置错误、端口冲突等）。

*检查 Harbor 配置文件 harbor.yml

````base
cat harbor.yml | grep -E "hostname|port"
````

**hostname：必须设置为服务器的IP 或域名，不能是 127.0.0.1 或 localhost。**

**http.port：确认端口，并且该端口未被其他进程占用（可以用 sudo lsof -i:端口 检查）。**

**https 部分：如果暂时不用 HTTPS，请确保 https 相关配置被注释掉，否则 Harbor 可能会尝试启动 HTTPS 而忽略 HTTP。**

如果修改了 harbor.yml，必须重新运行 prepare 脚本并重启服务：

````base
sudo ./prepare   # 重新生成 docker-compose.yml 及相关配置
docker-compose down -v
docker-compose up -d
````

注意：down -v 会移除容器和匿名卷，但不会删除镜像数据（默认存储在 /data 或你指定的 data_volume），所以是安全的。

检查 Docker 服务状态

确保 Docker 本身运行正常，并且有足够资源：

````base
sudo systemctl status docker
docker info   # 查看存储驱动、剩余空间等
````

如果 Docker 的存储驱动有问题或磁盘空间不足，容器也可能无法启动。

在重启 Harbor 后，再次运行：

````base
sudo ss -tlnp | grep 8080
# 或者
sudo netstat -tlnp | grep 8080
````

如果此时出现监听记录，说明服务已启动；如果仍然没有，重复步骤查看失败容器的日志。

## 3. 开放防火墙端口

如果系统防火墙（firewalld）开启，需要放行 Harbor 使用的端口（例如 80）：

````base
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --reload
````

如果使用的是其他端口，替换 80 即可

## 4. 访问 Harbor

在浏览器中输入 http://服务器IP:端口，即可看到 Harbor 登录页面。

默认管理员账号为 admin，密码为 harbor.yml 中设置的密码。

## 5. 后续管理（在 /harbor 目录下执行）

查看状态：docker-compose ps

停止容器但不删除：docker-compose stop

停止并删除容器（推荐）: docker-compose down

完全清理（包括匿名卷）：docker-compose down -v  这会删除所有关联的匿名卷，包括 Harbor 的数据库和镜像存储，通常用于彻底重置环境。

启动: docker-compose up -d

查看日志：docker-compose logs -f

修改配置：修改 harbor.yml 后，需执行 sudo ./prepare 重新生成配置，再重启服务。

**常见问题**

docker-compose: command not found

检查 /usr/local/bin/docker-compose 是否存在，并确认 PATH 包含 /usr/local/bin。

**端口冲突**

如果 80 端口已被占用，修改 harbor.yml 中的 http.port 为其他端口（如 8080），然后重新运行 sudo ./install.sh（或先 docker-compose down 再 install）。

**使用 HTTPS**

生产环境建议配置 HTTPS，可参考 Harbor HTTPS(https://goharbor.io/docs/2.10.0/install-config/configure-https/) 配置文档。