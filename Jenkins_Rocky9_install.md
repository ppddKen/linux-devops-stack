# 在Rocky 9服务器安装Jenkins步骤

## 第一步：环境检查

在开始之前，确认服务器已经准备好：

Java环境：java -version，Jenkins 需要 Java 11 或 Java 17 运行环境

## 第二步：下载 RPM 包安装

国内访问国外网络不稳定，使用国内云镜像安装如果同时安装GPG密钥会提示repomd.xml仓库没有元数据，只好手动下载 RPM 包安装

国内镜像站通常会同步官方仓库的 Packages 和 repodata 目录，但有时repodata 可能未同步完整。使用镜像加速下载 RPM 包本身是可行的，但仓库元数据（repodata）必须完整，否则 dnf 无法工作。手动下载 RPM 包则绕过了这一步，直接安装软件包，同样能达到加速目的。

**1.下载 Jenkins RPM 包**

从你信任的镜像站手动下载最新的 Jenkins LTS 稳定版 RPM 包

````base
# 进入一个临时目录
cd /tmp

# 使用 wget 下载（以清华镜像为例，请先确认该路径下是否有 .rpm 文件）
wget https://mirrors.tencent.com/jenkins/redhat-stable/jenkins-2.528.3-1.1.noarch.rpm

#wget https://mirrors.aliyun.com/jenkins/redhat-stable/jenkins-2.528.3-1.1.noarch.rpm
````

注意：请先访问 https://mirrors.tencent.con/jenkins/redhat-stable/ 查看最新的 RPM 包文件名（通常以 jenkins-2.x.x-1.1.noarch.rpm 命名），将上述命令中的文件名替换为实际文件名。

**2.导入官方 GPG 密钥（用于验证 RPM 包）**

即使手动安装，也建议导入官方密钥以保证软件完整性：

````base
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
````

**3.安装 RPM 包**

使用 dnf 本地安装，它会自动解决依赖（如 Java 等）：

````base
sudo dnf install -y ./jenkins-2.528.3-1.1.noarch.rpm
````

**4.后续步骤**

安装完成后，同样执行：

````base
sudo systemctl enable jenkins --now #设置开机自启
sudo systemctl status jenkins #检查服务状态：
````

**5.获取初始管理员密码**

````base
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
````

复制显示的密码（例如 1234567890）

**6.防火墙配置（如果系统防火墙开启）**

````base
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
````

**7.修改默认端口**

7.1.创建并编辑 systemd 覆盖文件

运行以下命令，这会打开一个编辑器，为 jenkins 服务添加额外的配置。

````base
sudo systemctl edit jenkins
````

这将在 /etc/systemd/system/jenkins.service.d/ 目录下创建一个覆盖文件。

在打开的编辑器中添加以下内容
将 8080 替换为你想要的新端口号（例如 9090、8081 等）：

````base
[Service]
ExecStart=
ExecStart=/usr/bin/jenkins --httpPort=9090
````

说明：

第一行 ExecStart= 用于清空原来继承的启动命令。

第二行定义了新的启动命令，附加了 --httpPort 参数。

保存并退出编辑器

根据你的编辑器（通常是 nano 或 vim），按提示保存。

重新加载 systemd 配置并重启 Jenkins

````base
sudo systemctl daemon-reload
sudo systemctl restart jenkins
````

验证端口是否修改成功

````base
sudo ss -tulnp | grep 9090   # 替换成你的新端口
````

应该能看到 Jenkins (java 进程) 正在监听新端口。

7.2.备选方案：直接修改原始 systemd 服务文件（不推荐）

如果上述方法不起作用，你可以直接编辑完整的服务文件：

````base
sudo systemctl edit --full jenkins
````

然后在 [Service] 部分找到 ExecStart=/usr/bin/jenkins 这一行，直接修改为：

````base
ExecStart=/usr/bin/jenkins --httpPort=9090
````

保存后执行 sudo systemctl daemon-reload 和 sudo systemctl restart jenkins

## 第三步：验证

访问 http://<服务器IP>:9090

用 sudo cat /var/lib/jenkins/secrets/initialAdminPassword 查看初始密码完成解锁，后续根据向导选择“安装推荐插件”或自定义插件，创建第一个管理员用户，配置 Jenkins URL（通常保持默认）

如果后续安装插件慢，可以按照你之前查到的教程，在 Jenkins 的“插件管理”配置中，将升级站点的 URL 替换为清华的 https://mirrors.tuna.tsinghua.edu.cn/jenkins/updates/update-center.json