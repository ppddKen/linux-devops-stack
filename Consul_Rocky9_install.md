# 在 Rocky 9 服务器安装 Consul 步骤

## 方法一：通过 HashiCorp 官方 YUM 仓库安装（自动处理依赖）

### 1. 添加 HashiCorp 官方仓库

执行以下命令导入 GPG 密钥并添加仓库：

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```

### 2. 安装 Consul

```bash
sudo dnf install -y consul
```

### 3. 验证安装

```bash
consul --version
```

---

## 方法二：直接下载二进制文件（推荐，避免网络问题）

Consul 是单个二进制文件，下载后直接运行，不依赖系统库，非常轻量。

### 1. 下载 Consul

前往 Consul Releases 查看最新稳定版本。

也可以直接使用 `wget` 下载，例如：

```bash
export CONSUL_VERSION="1.18.1"

wget https://releases.hashicorp.com/consul/${CONSUL_VERSION}/consul_${CONSUL_VERSION}_linux_amd64.zip
```

> `1.18.1` 仅作为示例，实际使用时请替换为需要安装的版本。

### 2. 解压并安装

首先安装 `unzip`：

```bash
sudo yum install -y unzip
```

解压：

```bash
unzip consul_${CONSUL_VERSION}_linux_amd64.zip
```

移动到系统 PATH：

```bash
sudo mv consul /usr/local/bin/
```

### 3. 验证安装

```bash
consul --version
```

---

# 三、配置 Consul 为系统服务

安装完成后，可以将 Consul 配置为 `systemd` 服务，使其能够后台运行并随系统启动。

## 1. 创建专用用户和数据目录

创建 `consul` 系统用户：

```bash
sudo useradd --system --home /etc/consul.d --shell /bin/false consul
```

创建 Consul 数据目录：

```bash
sudo mkdir -p /opt/consul/data
```

设置目录权限：

```bash
sudo chown -R consul:consul /opt/consul/data
```

---

## 2. 创建 Consul 配置文件

创建配置目录：

```bash
sudo mkdir -p /etc/consul.d
```

创建配置文件：

```bash
sudo tee /etc/consul.d/consul.hcl <<EOF
data_dir = "/opt/consul/data"
client_addr = "0.0.0.0"

ui_config {
    enabled = true
}

server = true
bootstrap_expect = 1
EOF
```

设置配置目录权限：

```bash
sudo chown -R consul:consul /etc/consul.d
```

---

## 3. 创建 systemd 服务

创建：

```text
/etc/systemd/system/consul.service
```

执行：

```bash
sudo tee /etc/systemd/system/consul.service <<EOF
[Unit]
Description=Consul Service Discovery Agent
Documentation=https://www.consul.io/
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=consul
Group=consul
ExecStart=/usr/local/bin/consul agent -config-dir=/etc/consul.d/
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF
```

---

## 4. 启动 Consul

重新加载 systemd：

```bash
sudo systemctl daemon-reload
```

启动 Consul：

```bash
sudo systemctl start consul
```

设置开机自动启动：

```bash
sudo systemctl enable consul
```

查看服务状态：

```bash
sudo systemctl status consul
```

---

## 5. 常用 Consul 服务管理命令

停止 Consul

```bash
sudo systemctl stop consul
```

重启 Consul

```bash
sudo systemctl restart consul
```

查看 Consul 日志

```bash
sudo journalctl -u consul -f
```

---

# 四、防火墙配置

如果需要从其他机器访问 Consul Web UI 或 API，需要开放 `8500` 端口。

```bash
sudo firewall-cmd --add-port=8500/tcp --permanent
sudo firewall-cmd --reload
```

查看防火墙规则：

```bash
sudo firewall-cmd --list-ports
```

---

# 五、访问 Consul Web UI

Consul Web UI 默认使用：

```text
8500
```

由于配置文件中设置：

```hcl
client_addr = "0.0.0.0"
```

因此可以允许其他机器访问。

浏览器访问：

```text
http://服务器公网IP:8500
```

即可打开 Consul Web UI。

> **注意：**
>
> `client_addr = "0.0.0.0"` 会监听所有网卡。
>
> 学习环境可以这样配置；生产环境建议根据实际网络拓扑限制访问地址，并通过防火墙、安全组等方式限制 `8500` 端口的访问来源。

---

# 六、安装完成后的验证

可以依次执行：

### 查看 Consul 版本

```bash
consul --version
```

### 查看 Consul 服务状态

```bash
sudo systemctl status consul
```

### 查看 Consul 成员

```bash
consul members
```

### 查看 Consul HTTP API

```bash
curl http://127.0.0.1:8500/v1/status/leader
```

如果正常启动，应该能够看到 Consul Leader 信息。

---

# 七、推荐安装方式

对于 Rocky 9 学习环境，如果服务器存在网络访问 HashiCorp YUM 仓库不稳定的问题，推荐使用：

**方法二：直接下载 Consul 二进制文件**

原因：

- Consul 本身就是单个二进制程序
- 安装过程简单
- 不依赖复杂的软件包仓库
- 更容易控制具体版本
- 更适合实验服务器环境
- 后续升级时替换二进制文件即可

安装完成后，再配合 `systemd` 管理 Consul 服务。