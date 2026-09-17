# 在Rocky 9服务器安装GitLab步骤

## 1. 更新系统并安装依赖

更新软件包列表并安装 GitLab 运行所需的基础依赖，如 curl、policycoreutils（用于 SELinux 管理）、openssh-server 等

````base
sudo dnf update -y
sudo dnf install -y curl policycoreutils openssh-server openssh-clients
````

添加 GitLab 官方仓库

````base
curl -s https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
````

由于国内网络环境下载非常慢，使用国内云

````base
# 备份原有源（如果有的话）
sudo mv /etc/yum.repos.d/gitlab_gitlab-ce.repo /etc/yum.repos.d/gitlab_gitlab-ce.repo.bak

# 配置腾讯云 GitLab 源
sudo tee /etc/yum.repos.d/gitlab-ce.repo << 'EOF'
[gitlab-ce]
name=Gitlab CE Repository

# 腾讯云
baseurl=https://mirrors.tencent.com/gitlab-ce/yum/el$releasever/
# 阿里云
#baseurl=https://mirrors.aliyun.com/gitlab-ce/yum/el$releasever/
#清华云
#baseurl=https://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/yum/el$releasever/

gpgcheck=0
enabled=1
EOF
````

注意：上面的 baseurl 中 el$releasever 会自动匹配你的系统版本（如 el9）

清理缓存并安装

````base
sudo dnf clean all
sudo dnf makecache
sudo dnf install -y gitlab-ce
````

## 2. 安装 GitLab

仓库配置好后，就可以安装 GitLab 社区版（CE）了。这一步可能会消耗一些时间，取决于服务器带宽和源的速度。

````base
sudo dnf install -y gitlab-ce
````

## 3. 配置域名和 SSL

安装完成后，需要编辑 GitLab 的主配置文件 /etc/gitlab/gitlab.rb，设置你希望访问 GitLab 的域名或 IP 地址。

````base
sudo vi /etc/gitlab/gitlab.rb
````

找到 external_url 这一行，取消注释并修改为你的实际地址。如果你暂时没有域名，可以直接使用公网 IP，例如：

````base
# 使用 IP 地址
external_url 'http://服务器公网IP:Port'
#GitLab默认80端口，想用其他端口的直接写上 IP + Port 即可

# 或者使用域名（强烈推荐）
# external_url 'https://gitlab.example.com'
````

请注意：配置文件中默认使用的是 http 协议。如果想启用 HTTPS，可以先配置好证书，再将 http 改为 https。

## 4. 应用配置并启动

保存配置文件后，执行以下命令重新配置并启动 GitLab。这个过程会初始化数据库、配置服务等，需要耐心等待几分钟。

````base
sudo gitlab-ctl reconfigure
````

安装完成后，检查服务状态：sudo gitlab-ctl status

这个命令会列出所有服务（如 nginx, puma/unicorn, postgresql, redis, gitaly 等）

查看实时日志：sudo gitlab-ctl tail

重启：sudo gitlab-ctl restart

停止：sudo gitlab-ctl stop

## 5. 防火墙设置

````base
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
````

完成安装

一切就绪后，在浏览器中访问你设置的 external_url（例如 http://服务器公网IP:Port）。

将会第一次看到 GitLab 的页面，并会被提示为管理员账户 root 设置一个新密码。设置完成后，就可以用用户名 root 和刚设置的密码登录 GitLab 开始使用了。

## 6. 后期拓展

对于测试环境配置低的服务

**6.1. 配置Swap分区（必须）**

Swap是磁盘空间模拟的内存，能在物理内存用尽时作为缓冲，防止服务被系统强制杀死

````base
# 1. 创建4GB的swap文件（建议大小为物理内存的1-2倍）
sudo dd if=/dev/zero of=/swapfile bs=1M count=4096

# 2. 设置正确的权限
sudo chmod 600 /swapfile

# 3. 格式化为swap格式
sudo mkswap /swapfile

# 4. 启用swap
sudo swapon /swapfile

# 5. 永久生效（写入/etc/fstab）
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 6. 验证swap是否生效
free -h
# 应该能看到 Swap total 为 4.0Gi

优化Swap使用倾向：降低系统使用Swap的阈值，避免过早使用Swap导致性能下降

# 临时生效
sudo sysctl vm.swappiness=10

# 永久生效
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
````

**6.2.优化GitLab配置（关键）**

编辑GitLab主配置文件 /etc/gitlab/gitlab.rb，在文件末尾添加以下优化参数。这些配置来自极狐GitLab官方内存受限环境指南，经过验证可以有效降低内存占用

````base
# 1. 优化Puma Web服务器
# 关闭集群模式，只运行单个Puma进程，可减少100-400MB内存
puma['worker_processes'] = 0
puma['min_threads'] = 1
puma['max_threads'] = 2

# 2. 优化Sidekiq后台任务处理器
# 降低并发数，默认25→10，减少内存峰值
sidekiq['concurrency'] = 10

# 3. 禁用监控服务（非必需，可节省约200MB内存）
prometheus_monitoring['enable'] = false
# 也可以更彻底地禁用所有监控exporter
# node_exporter['enable'] = false
# postgres_exporter['enable'] = false
# redis_exporter['enable'] = false

# 4. 优化内存分配器，让内存更快释放
gitlab_rails['env'] = {
	'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000'
}
gitaly['env'] = {
	'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000'
}

# 5. 优化PostgreSQL数据库内存
postgresql['shared_buffers'] = "256MB"   # 默认通常较大，适当调小
gitlab_rails['db_pool'] = 5               # 数据库连接池减小

# 6. 优化Redis内存
redis['maxmemory'] = "512MB"              # 限制Redis最大内存

保存文件后，重新配置并启动GitLab：
sudo gitlab-ctl reconfigure
sudo gitlab-ctl restart
````

**6.3.验证与监控**

配置完成后，可以通过以下命令监控GitLab的状态和内存使用：

````base
# 查看所有服务是否都变为 run 状态（应该能看到nginx和puma）
sudo gitlab-ctl status

# 实时查看内存使用
free -h

# 查看GitLab各组件的详细内存占用
sudo gitlab-ctl tail

# 如果某个服务异常，查看对应日志
sudo gitlab-ctl tail nginx
sudo gitlab-ctl tail puma
````

如果仍然出现502错误或服务启动失败，可以检查 /var/log/gitlab/ 下的日志，重点关注是否有 OOM killer 相关的记录。