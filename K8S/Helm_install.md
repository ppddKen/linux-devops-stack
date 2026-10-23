# 安装 Helm

由于国内网络直接访问 GitHub 或官方源较慢，推荐使用国内镜像源。以下提供三种可行方法，按推荐程度排序。

## 方法一：使用国内镜像脚本（最简便）

国内开发者已将 Helm 安装脚本同步至 Gitee，可直接一键安装：

```base
# 确保已安装 curl
sudo dnf install -y curl

# 执行国内镜像安装脚本
curl -fsSL https://gitee.com/offends/Kubernetes/raw/main/File/Shell/helm-install.sh | bash
```

该脚本会自动检测系统架构并下载对应版本的 Helm 二进制文件，安装到 /usr/local/bin 目录

## 方法二：手动下载二进制包（可控性最强）

若希望指定版本或手动控制安装过程，可从华为云镜像站下载 Helm 二进制包：

```base
# 查看最新版本（可选）
# curl -s https://mirrors.huaweicloud.com/helm/ | grep -oP 'v[0-9]+\.[0-9]+\.[0-9]+' | tail -1

# 1. 访问华为云 Helm 镜像列表，选择所需版本
#    地址：https://mirrors.huaweicloud.com/helm/

# 2. 以 v4.3.0 为例，下载并解压
wget https://mirrors.huaweicloud.com/helm/v3.14.0/helm-v4.3.0-linux-amd64.tar.gz

tar -zxvf helm-v3.14.0-linux-amd64.tar.gz

# 3. 将二进制文件移动到系统路径
sudo mv linux-amd64/helm /usr/local/bin/

# 4. 赋予执行权限
sudo chmod +x /usr/local/bin/helm
```

华为云镜像站不仅提供各版本二进制包，还同步了官方的校验文件（sha256sums），可确保下载内容的完整性。安装完成后可用 helm version 验证。

## 方法三：使用官方脚本 + 国内镜像加速

官方安装脚本默认从 GitHub 拉取，国内网络下可能超时。可以通过设置环境变量将下载地址指向国内镜像：

```base
# 设置 Helm 下载镜像（Azure 国内镜像）
export HELM_INSTALL_URL="https://mirror.azure.cn/helm/helm.sh"

# 执行官方安装脚本
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

HELM_INSTALL_URL 环境变量会让脚本从 Azure 中国镜像站获取 Helm 二进制文件，避免直连 GitHub

## 配置 Helm Chart 仓库（国内镜像）

Helm 安装完成后，添加 Chart 仓库时也应使用国内镜像，否则拉取 Chart 同样会很慢。常用国内仓库地址如下：

```base
# 移除默认的国外 stable 仓库（如已添加）
helm repo remove stable

# 添加阿里云仓库
helm repo add aliyun https://kubernetes.oss-cn-hangzhou.aliyuncs.com/charts

# 或使用华为云镜像（包含 stable 仓库）
# helm repo add huawei https://mirrors.huaweicloud.com/helm/
# 或使用Azure 中国
# helm repo add huawei http://mirror.azure.cn/kubernetes/charts

# 更新仓库索引
helm repo update

# 验证
helm search repo nginx
```

阿里云仓库是国内常用的 Chart 镜像源，覆盖了大量常用应用

验证安装

```base
helm version
# 预期输出类似：version.BuildInfo{Version:"v3.x.x", ...}

# 查看已添加的仓库
helm repo list
```
