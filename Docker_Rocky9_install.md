# 在Rocky 9服务器安装Docker步骤

## 第一步：配置 Docker 的 YUM 源为腾讯云镜像

国内下载Docker官方源不稳定，直接使用腾讯云提供的 CentOS Docker 源；腾讯云源的速度对于国内服务器非常友好；通过腾讯云源安装 Docker，版本和官方完全一致，但下载速度更快；使用国内其他云也可以的

**1. 添加 Docker 官方仓库配置**

使用 dnf config-manager 命令添加仓库，并指定腾讯云的镜像地址为基础 URL。

```bash
sudo dnf config-manager --add-repo=https://mirrors.cloud.tencent.com/docker-ce/linux/centos/docker-ce.repo
```

这个命令会下载腾讯云镜像站上的 docker-ce.repo 文件到你的 /etc/yum.repos.d/ 目录下 。

**2. 修改仓库文件，使用腾讯云内网加速下载（可选）--自搭服务器不许这一步**

虽然仓库地址已经换成了腾讯云，但文件里指向的具体下载路径可能还是官方的。执行以下 sed 命令，将下载路径批量替换为腾讯云内网加速地址，这样后续安装软件包时会更快 。

```bash
sudo sed -i "s/download.docker.com/mirrors.tencentyun.com\/docker-ce/g" /etc/yum.repos.d/docker-ce.repo
```

## 第二步：安装 Docker 引擎

源配置完成后，就可以开始安装了。--nobest 参数可以避免在某些情况下因依赖关系选择最优版本而导致的安装失败，通常用于确保安装顺利进行 。
	
**1.查看可用的 Docker 版本（可选）**

```bash
sudo dnf list docker-ce --showduplicates
```

**2.安装 Docker 及相关组件**

```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin --nobest
```

这里安装了 Docker 守护进程、命令行工具、容器运行时以及常用的插件 。
		
```bash
# 安装特定版本 (例如 29.2.1)
sudo dnf install docker-ce-29.2.1 docker-ce-cli-29.2.1 containerd.io
```

## 第三步：启动 Docker 并设置开机自启

```bash
# 启动 Docker 服务
sudo systemctl start docker

# 设置 Docker 开机自动启动
sudo systemctl enable docker
```

## 第四步：配置 Docker 镜像加速器

安装好 Docker 后，拉取镜像（如 nginx, mysql）的速度至关重要。利用 **腾讯云【前提是腾讯云服务器】** 的内网镜像加速器，可以大幅提升拉取速度

**1. 创建或修改配置文件**

编辑（或创建）Docker 的守护进程配置文件 /etc/docker/daemon.json。

```bash
sudo vim /etc/docker/daemon.json
```

**2. 添加以下配置内容**

registry-mirrors 指定了拉取镜像的加速地址，exec-opts 确保 Docker 使用 systemd 作为 cgroup 驱动，这在 Rocky Linux 9 上是推荐的最佳实践，有助于系统稳定

```bash
{
	"exec-opts": ["native.cgroupdriver=systemd"],
	"registry-mirrors": [
		"https://mirror.ccs.tencentyun.com" #前提是腾讯云服务器
	],
	"log-driver": "json-file",
	"log-opts": {
	"max-size": "10m",
	"max-file": "3"
	}
}
```

参数说明：

- registry-mirrors: 使用腾讯云内网专属加速器 https://mirror.ccs.tencentyun.com
- log-opts: 限制了单个日志文件大小为 10M，最多保留 3 个文件，防止日志占满磁盘

不在腾讯云内网的可以考虑以下加速器均支持公网访问，其中 轩辕镜像、毫秒镜像 和 DaoCloud 是社区推荐度较高、稳定性较好的选择

```bash
{
	"exec-opts": ["native.cgroupdriver=systemd"],
	"registry-mirrors": [
		"https://docker.xuanyuan.me",	#轩辕镜像 (免费版)
		"https://docker.1ms.run",	#毫秒镜像
    	"https://docker.m.daocloud.io"	#DaoCloud
	],
	"log-driver": "json-file",
	"log-opts": {
	"max-size": "10m",
	"max-file": "3"
	}
}
```

**3. 	重新加载配置并重启 Docker**

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
# 查看服务状态
sudo systemctl status docker
# 查看日志
sudo journalctl -u docker -f
```
		
## 第五步：验证安装和配置

**1. 检查 Docker 版本**

```bash
sudo docker version
```

**2. 检查镜像加速器是否生效**

查看 Docker 系统信息，在输出中寻找 Registry Mirrors 字段，确认地址是否已更新为 https://mirror.ccs.tencentyun.com/ 。

```bash
sudo docker info | grep Mirrors -A 5
```

**3.运行测试容器**

执行以下命令，Docker 会从加速器拉取 hello-world 镜像并运行一个测试容器，如果看到欢迎信息，说明一切正常

```bash
sudo docker run hello-world
```

## 第六步：（可选）非 root 用户运行 Docker

为了避免每次使用 docker 命令都要加 sudo，可以将当前用户添加到 docker 用户组。请注意：这等同于赋予该用户 root 权限，请谨慎操作 。

```bash
# 将当前用户添加到 docker 组
sudo usermod -aG docker $USER

# 重新登录或执行以下命令使权限生效
newgrp docker
```

## 第六步：安装 Docker Compose

docker-compose 是一个用于定义和运行多容器 Docker 应用程序的工具。它允许通过一个 YAML 文件（通常命名为 docker-compose.yml）来配置应用程序所需的所有服务、网络和卷，然后使用一个简单的命令（docker-compose up）就能启动整个应用。

下载最新版二进制文件并赋予执行权限：

# 从 GitHub 下载（国内可能较慢，可使用代理或国内镜像）

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 如果 GitHub 访问慢，可使用 DaoCloud 镜像：
# sudo curl -L "https://get.daocloud.io/docker/compose/releases/download/v2.24.6/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# 添加执行权限
sudo chmod +x /usr/local/bin/docker-compose

# 验证安装
docker-compose --version
```

注意：如果后续执行 Harbor 安装脚本时报错找不到 docker-compose，请确保 /usr/local/bin 在 PATH 中
