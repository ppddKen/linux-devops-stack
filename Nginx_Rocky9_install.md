# 在Rocky 9服务器安装Nginx步骤

## 1. 更新系统包缓存（可选但推荐）

````base
sudo dnf makecache
````

## 2. 安装 Nginx

````base
sudo dnf install nginx -y
````

## 3. 启动 Nginx 服务

````base
sudo systemctl start nginx
````

## 4. 设置 Nginx 开机自启

````base
sudo systemctl enable nginx
````

## 5. 检查服务运行状态

````base
sudo systemctl status nginx
````

如果输出包含 active (running)，则说明服务已正常启动

## 6. 其他命令

````base
# 停止
sudo systemctl stop nginx
# 重启
sudo systemctl restart nginx
# 查看日志
sudo journalctl -u nginx -f
````

## 6. 配置防火墙（如果启用了 firewalld）

查看防火墙状态：

````base
sudo systemctl status firewalld
````

若防火墙已启用，开放 HTTP（80）和 HTTPS（443）端口：

````base
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
````

验证端口是否开放：

````base
sudo firewall-cmd --list-all
````

## 7. 测试 Nginx 是否可访问

在本地使用 curl 测试：

````base
curl http://localhost
````

应看到 Nginx 的默认欢迎页 HTML 内容

从浏览器访问：http://服务器公网IP

**注意：如果无法访问，请检查已放行 80 端口（或 443 端口）**

## 8. 附加说明

Nginx 默认根目录：/usr/share/nginx/html

主配置文件：/etc/nginx/nginx.conf

站点配置文件：/etc/nginx/conf.d/ 或 /etc/nginx/sites-enabled/（需手动创建）

查看 Nginx 版本：

````base
nginx -v
````

如果需要安装特定版本的 Nginx 或添加更多模块，可以考虑添加 EPEL 或 Nginx 官方仓库