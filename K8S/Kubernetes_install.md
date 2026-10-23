# 安装 Kubernetes + Docker

## 一、集群规划与系统准备（三台节点均执行）

## 1.1 规划示例

| 主机名   | IP 示例| 角色 |
| --------------- | ---------- | --- |
| k8s-master01  | 192.168.0.100 | 主节点 |
| k8s-node01    | 192.168.0.101 | 从节点 |
| k8s-node02    | 192.168.0.102 | 从节点 |
|  |  |  |

## 1.2 设置主机名与 hosts

````base
# 在各节点分别执行
hostnamectl set-hostname k8s-master01   # 从节点改为 k8s-node01/k8s-node02

# 三台节点统一写入 hosts
cat >> /etc/hosts << "EOF"
192.168.0.100 k8s-master01
192.168.0.101 k8s-node01
192.168.0.102 k8s-node02
EOF
````

## 1.3 关闭防火墙、SELinux 与 Swap（测试环境）

**注意：这是测试环境为了方便的做法，生产环境绝对不能这样做**

````base
systemctl stop firewalld && systemctl disable firewalld
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
swapoff -a
sed -i '/swap/s/^/#/' /etc/fstab
````

---

**生产环境的做法**

需要保持防火墙开启，并仅放行 Kubernetes 所需的必要端口

核心端口列表：

- 控制面节点 (Master)：6443 (API Server)、2379-2380 (etcd)、10250 (Kubelet)、10251 (Scheduler)、10252 (Controller Manager) 等。

- 工作节点 (Node)：10250 (Kubelet)、30000-32767 (NodePort 服务端口，若使用)。

一种推荐实践是将 Kubernetes 的 Pod 网段 (如 10.244.0.0/16) 和 Service 网段 (如 10.96.0.0/12) 添加到防火墙的 trusted 区域，并显式开放上述端口

````base
# 将集群内部网段加入信任区域
firewall-cmd --permanent --zone=trusted --add-source=10.96.0.0/12
firewall-cmd --permanent --zone=trusted --add-source=10.244.0.0/16

# 开放控制面端口（在 Master 节点执行）
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=2379-2380/tcp

# 重新加载规则
firewall-cmd --reload
````

**关键点：务必遵循最小权限原则，仅开放业务确实需要的端口，而不是简单地关闭或全开**


SELinux：使用“Enforcing 模式下的策略配置”

正确配置方法：

- 保持 Enforcing：确保 getenforce 命令返回 Enforcing

- 配置策略：如果遇到兼容性问题（如 Pod 无法挂载卷），应通过 audit2allow 等工具生成并应用针对性的 SELinux 策略模块，而不是粗暴地禁用整个机制

- Pod 级配置：在 Pod 的 securityContext 中设置 seLinuxOptions，为容器指定合适的 SELinux 标签（如 container_t），实现更精细的控制

临时排障：如果确实需要临时排障，可以将 SELinux 设置为 Permissive 模式（setenforce 0），但排障结束后必须立即切回 Enforcing，切勿长期以宽容模式运行生产节点

Swap：通常需要“禁用”以保障稳定性

在生产环境的 Kubernetes 节点上，通常建议禁用 Swap

主要原因：

- Kubelet 要求：默认情况下，如果检测到 Swap 启用，Kubelet 将无法启动。这是为了保障 Pod 的服务质量 (QoS) 和调度稳定性，避免内存交换导致性能剧烈波动

- 性能考量：Swap 使用磁盘作为内存的扩展，其读写速度远低于物理内存，可能导致应用性能严重下降

````base
# 临时禁用
swapoff -a

# 永久禁用（重启后生效）
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
````

总而言之，安装 Kubernetes 和 Docker 时，“关闭防火墙、SELinux 与 Swap”绝非生产环境的推荐做法

| 项目   |  测试/简化环境    |   生产环境推荐做法 |
| --------------- | ---------- | --- |
| 防火墙  | 可直接关闭以简化网络配置 | 保持开启，精细化放行必要端口，使用 trusted 区域信任集群内网段 |
| SELinux    | 可禁用或设为 Permissive | 保持 Enforcing，通过策略和 Pod 级配置解决兼容性问题 |
| Swap    | 通常禁用 | 通常禁用以保障稳定性；若有需求，可配置 Kubelet 有限支持，但需显式为 Pod 指定 |
|  |  |  |

## 1.4 加载内核模块与 sysctl 配置

```base
cat > /etc/modules-load.d/k8s.conf << EOF
overlay
br_netfilter
EOF

modprobe overlay && modprobe br_netfilter

cat > /etc/sysctl.d/k8s.conf << EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sysctl --system
```

## 二、安装 Docker（三台节点均需要安装）

请参考 **[Docker](https://github.com/Panda69Ken/linux-devops-stack/blob/master/Docker_Rocky9_install.md)** 的安装步骤

## 三、安装 Kubernetes 组件（三台节点均执行）

### 3.1 配置 Kubernetes 阿里云源（1.28+ 新版格式）

Kubernetes 从 1.28 版本开始变更了软件仓库的路径和格式，目前，腾讯云的公开镜像站尚未提供与阿里云 kubernetes-new 完全对应的新版仓库路径，因此这里使用阿里云源

Kubernetes 1.28 及以上版本需使用新版仓库格式

```base
# 阿里云
cat > /etc/yum.repos.d/kubernetes.repo << EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.28/rpm/
enabled=1
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes-new/core/stable/v1.28/rpm/repodata/repomd.xml.key
EOF

dnf makecache

# 腾讯云
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.cloud.tencent.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.cloud.tencent.com/kubernetes/yum/doc/yum-key.gpg
       https://mirrors.cloud.tencent.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```

### 3.2 安装 kubeadm / kubelet / kubectl

```base
dnf install -y kubelet kubeadm kubectl

systemctl enable kubelet   # 此时启动会报错，属于正常现象，初始化后自动恢复

# 腾讯云 指定旧版
sudo yum install -y kubelet-1.28.2 kubeadm-1.28.2 kubectl-1.28.2
```

### 3.3 配置 kubelet 使用 Docker（CRI 兼容层）

自 K8s 1.24 起移除了对 Docker 的内置支持，需额外安装 cri-dockerd 作为适配层：

```base
# 安装 cri-dockerd（以 0.3.15 版本为例，需确认最新版本）
wget https://github.com/Mirantis/cri-dockerd/releases/download/v0.3.15/cri-dockerd-0.3.15.amd64.tgz

tar -xzf cri-dockerd-0.3.15.amd64.tgz -C /usr/local/bin/

# 注意：解压压缩包时，它创建了一个名为 cri-dockerd 的目录，实际的二进制文件位于 /usr/local/bin/cri-dockerd/cri-dockerd

# 所以我们需要把二进制文件移动或复制到正确的位置

# 检查里面有什么
ls -la /usr/local/bin/cri-dockerd/

# 将二进制文件移动到正确的位置
sudo mv /usr/local/bin/cri-dockerd/cri-dockerd /usr/local/bin/cri-dockerd-bin
sudo rm -rf /usr/local/bin/cri-dockerd
sudo mv /usr/local/bin/cri-dockerd-bin /usr/local/bin/cri-dockerd
sudo chmod +x /usr/local/bin/cri-dockerd
```

手动创建 systemd 单元文件，下载官方的 systemd 服务文件

```base
sudo wget -P /etc/systemd/system/ https://raw.githubusercontent.com/Mirantis/cri-dockerd/master/packaging/systemd/cri-docker.service

sudo wget -P /etc/systemd/system/ https://raw.githubusercontent.com/Mirantis/cri-dockerd/master/packaging/systemd/cri-docker.socket
```

修正服务文件中的二进制路径，官方服务文件默认指向 /usr/bin/cri-dockerd，但二进制文件解压到了 /usr/local/bin/；因此，需要修改 cri-docker.service 文件中的 ExecStart 路径：

```base
sudo sed -i -e 's,/usr/bin/cri-dockerd,/usr/local/bin/cri-dockerd,' /etc/systemd/system/cri-docker.service
```

重新加载 systemd 配置并启用服务

```base
sudo systemctl daemon-reload
sudo systemctl enable --now cri-docker.service
sudo systemctl enable --now cri-docker.socket
```

执行以下命令，检查服务是否正常运行：

```base
sudo systemctl status cri-docker.service
sudo systemctl status cri-docker.socket
```

如果服务启动失败，可以通过 journalctl -u cri-docker.service -n 50 查看日志

**配置 kubelet 使用 systemd cgroup 驱动**

```base
cat > /etc/sysconfig/kubelet << EOF
KUBELET_EXTRA_ARGS="--cgroup-driver=systemd --container-runtime-endpoint=unix:///var/run/cri-dockerd.sock"
EOF
```

## 四、初始化主节点（仅 k8s-master01 执行）

### 4.1 预拉取镜像（可选，加速初始化）

```base
kubeadm config images pull \
  --image-repository registry.aliyuncs.com/google_containers \
  --cri-socket unix:///var/run/cri-dockerd.sock
```

### 4.2 执行 kubeadm init

使用阿里云镜像仓库，并指定 cri-dockerd 的 socket 路径

```base
kubeadm init \
  --apiserver-advertise-address=192.168.0.100 \
  --image-repository registry.aliyuncs.com/google_containers \
  --kubernetes-version v1.28.2 \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket unix:///var/run/cri-dockerd.sock \
  --ignore-preflight-errors=Mem # 忽略内存检查（测试环境使用即可）
```

---

**初始化常见错误**

初始化时如果出现 bridge-nf-call-iptables does not exist 这个错误，是因为系统没有加载 br_netfilter 内核模块；Kubernetes 的网络功能依赖它来为网桥流量应用 iptables 规则。请执行以下命令加载模块并配置内核参数

```base
# 1. 加载 br_netfilter 模块
sudo modprobe br_netfilter

# 2. 配置内核参数，确保流量转发和网桥过滤生效
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# 3. 应用配置
sudo sysctl --system
```

为了让模块在重启后依然自动加载，建议将其写入持久化配置文件：

```base
# 将模块加入开机加载列表
echo "br_netfilter" | sudo tee /etc/modules-load.d/k8s.conf
```

当出现 **[kubelet-check] Initial timeout of 40s passed**

检查 Kubelet 服务状态与日志

```base
systemctl status kubelet
```

确保其状态为 active (running)

查看详细日志

```base
journalctl -xeu kubelet --since "5 minutes ago"
```

仔细查看日志中的 level=error 或 level=fatal 信息，它们通常会直接指出问题所在，例如 Cgroup 驱动不匹配、无法连接到 cri-dockerd 、指定了阿里云仓库，却仍去 registry.k8s.io 拉取pause:3.9 镜像拉取失败等

**清理当前失败的初始化**

```base
kubeadm reset --cri-socket unix:///var/run/cri-dockerd.sock

rm -rf /etc/kubernetes/ /var/lib/kubelet/ /var/lib/etcd/

systemctl restart kubelet
```

**验证 CRI 连接与 Cgroup 驱动一致性问题**

验证 cri-dockerd 是否可被访问

使用 crictl 工具直接测试与 cri-dockerd 的通信，这能绕过 kubelet 直接验证运行时是否正常。

```base
crictl --runtime-endpoint unix:///var/run/cri-dockerd.sock ps -a
```

- 如果命令正常返回（即使列表为空）：说明 cri-dockerd 服务本身是正常的
- 如果命令报错：例如 connection refused，则问题在 cri-dockerd 服务，需要检查其状态 (systemctl status cri-dockerd) 和日志

检查 Cgroup 驱动是否统一

这是导致 kubelet 运行但控制平面启动失败的高频原因。kubelet 和 cri-dockerd (基于 Docker) 必须使用相同的 Cgroup 驱动，通常推荐统一为 systemd

检查 Docker 的驱动

```base
docker info | grep -i cgroup
```

查看输出是 systemd 还是 cgroupfs

检查 Kubelet 的驱动

```base
grep cgroupDriver /var/lib/kubelet/config.yaml
```

查看 cgroupDriver 的值

**如果不一致**

若 Docker 使用的是 cgroupfs，你需要修改 Docker 配置。编辑 /etc/docker/daemon.json，添加 "exec-opts": ["native.cgroupdriver=systemd"]，然后重启 Docker (systemctl restart docker)

修改后，务必重置 kubelet 并重新启动

```base
kubeadm reset --cri-socket unix:///var/run/cri-dockerd.sock

systemctl restart kubelet
```

**指向 registry.k8s.io 拉取pause:3.9 镜像拉取失败的问题；手动拉取 pause 镜像并打上官方标签**

**特别注意，除了Master操作外，node节点也需要手动拉取**

```base
# 从阿里云拉取 pause 镜像
docker pull registry.aliyuncs.com/google_containers/pause:3.9

# 打上官方标签，欺骗 kubelet 使用本地镜像
docker tag registry.aliyuncs.com/google_containers/pause:3.9 registry.k8s.io/pause:3.9
```

创建 kubeadm 配置文件，显式指定 pause 镜像

```base
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///var/run/cri-dockerd.sock
  kubeletExtraArgs:
    pod-infra-container-image: registry.aliyuncs.com/google_containers/pause:3.9
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.28.2
imageRepository: registry.aliyuncs.com/google_containers
networking:
  podSubnet: 10.244.0.0/16
apiServer:
  certSANs:
  - 192.168.0.100
  - k8s-master01
controlPlaneEndpoint: 192.168.0.100:6443
```
然后使用配置文件初始化：

```base
kubeadm init --config kubeadm-config.yaml
```

验证初始化成功后

### 1. 查看运行中的容器

```base
crictl --runtime-endpoint unix:///var/run/cri-dockerd.sock ps
```

应该能看到 kube-proxy、kube-apiserver、etcd、kube-controller-manager、kube-scheduler 都处于 Running 状态。

### 2. 使用 kubectl 检查集群状态

```base
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
kubectl cluster-info
```

**判断标准：**

- kubectl get nodes 能看到 k8s-master01，状态为 Ready 或 NotReady（NotReady 通常是因为还没装 CNI 网络插件，不影响控制平面初始化成功的判断）
- kubectl get pods -n kube-system 中，kube-apiserver、etcd、kube-controller-manager、kube-scheduler 都是 Running
- kubectl cluster-info 能正常返回 API Server 地址

如果以上都满足，说明 kubeadm 初始化已经成功，控制平面正常运行。

### 3. 检查 API Server 端口

```base
ss -tlnp | grep 6443
curl -k https://192.168.0.100:6443/healthz
```

如果返回 ok，说明 API Server 健康。

---

### 4.3 配置 kubectl

```base
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

> **初始化成功后，终端会输出 **kubeadm join 命令**，务必保存，后续从节点加入时使用**

## 五、部署 Calico 网络插件（仅主节点执行）(CNI 网络插件安装与配置)

### 5.1 下载并修改 Calico 清单

```base
wget https://docs.projectcalico.org/v3.25/manifests/calico.yaml
```

将清单中的国外镜像地址替换为国内可访问的地址

```base
sed -i 's?docker.io?docker.m.daocloud.io?g' calico.yaml

# 或者使用阿里云镜像源
# sed -i 's?docker.io/calico?registry.aliyuncs.com/calico?g' calico.yaml
```

### 5.2 应用 Calico

```base
kubectl apply -f calico.yaml

# 查看 calico 相关 Pod 是否Running
kubectl get pods -n kube-system -w   # 需要等待4-5分钟左右，可以重复执行查看状态
```

## 六、从节点加入集群（k8s-node01/02 分别执行）

在从节点上执行主节点初始化时输出的 kubeadm join 命令，并追加 **cri-dockerd** 的 socket 参数：

```base
kubeadm join 192.168.0.100:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket unix:///var/run/cri-dockerd.sock
```

**常见问题**

错误日志 [ERROR FileContent--proc-sys-net-bridge-bridge-nf-call-iptables]: /proc/sys/net/bridge/bridge-nf-call-iptables does not exist

上面错误是从节点缺少 br_netfilter 内核模块，导致 Kubernetes 所需的桥接网络过滤功能未启用。按以下步骤在从节点上操作即可解决

### 6.1. 加载 br_netfilter 内核模块

```base
sudo modprobe br_netfilter
```

执行后，/proc/sys/net/bridge/bridge-nf-call-iptables 文件就会被创建出来

### 6.2. 设置 sysctl 参数

```base
sudo sysctl -w net.bridge.bridge-nf-call-iptables=1
sudo sysctl -w net.bridge.bridge-nf-call-ip6tables=1
```

### 6.3. 配置持久化（重启后仍生效）

创建模块加载配置，确保重启后自动加载：

```base
echo "br_netfilter" | sudo tee /etc/modules-load.d/k8s.conf
```

创建 sysctl 配置文件：

```base
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
```

应用所有 sysctl 配置：

```base
sudo sysctl --system
```

### 6.4. 验证配置是否生效

```base
sysctl net.bridge.bridge-nf-call-iptables
```

应返回 net.bridge.bridge-nf-call-iptables = 1

重新执行 kubeadm join 应该就可以加入集群了

## 七、验证集群状态（主节点执行）

```base
kubectl get nodes          #一般要等待4-5分钟，期望三节点均为 Ready

kubectl get pods -n kube-system   # 核心组件应全部 Running
```

**当出现从节点没跑起来**

诊断 calico-node Init 失败原因

在 Master 节点 上执行以下命令，获取最直接的错误信息：

```base
# 查看 calico-node Pod 的详细事件，重点关注 Events 和 Init Containers 部分
kubectl describe pod calico-node-[xxxx] -n kube-system
```

kubectl describe pod 输出的 Events 区域通常会直接指出失败原因，例如镜像拉取失败、挂载卷失败等；大概率是从节点拉取镜像失败了，
从节点上的 kubelet 仍在尝试从 registry.k8s.io 拉取 pause:3.9 镜像并超时（该地址解析到 Google 容器仓库 pkg.dev，国内网络无法访问）。这就是导致 calico-node 卡在 Init:0/3、节点 NotReady 的根本原因。

```base
# 从阿里云拉取 pause 镜像
docker pull registry.aliyuncs.com/google_containers/pause:3.9

# 打上官方标签，欺骗 kubelet 使用本地镜像
docker tag registry.aliyuncs.com/google_containers/pause:3.9 registry.k8s.io/pause:3.9

# 验证镜像存在
docker images | grep pause
```

执行完后再看 Pod 是否开始拉取 CNI 镜像。若 calico-node 的其他镜像（calico/cni、calico/node）也拉取失败，同样需要手动 docker pull 拉取，或配置 Docker 镜像加速器

**处理完 pause 镜像后，继续排查 Calico 镜像**

calico-node 的 Init 容器会依次拉取 calico/cni 和 calico/node。在从节点观察是否有拉取失败：

```base
# 在从节点上查看 kubelet 日志
journalctl -u kubelet -f

# 或查看是否已有镜像
docker images | grep calico
```

如果拉取失败，手动拉取（先确认版本）：

在 Master 节点执行：

```base
kubectl get daemonset calico-node -n kube-system -o jsonpath='{range .spec.template.spec.containers[*]}{.image}{"\n"}{end}'

kubectl get daemonset calico-node -n kube-system -o jsonpath='{range .spec.template.spec.initContainers[*]}{.image}{"\n"}{end}'
```

然后在从节点上用加速后的 Docker 拉取对应的 Calico 镜像。

处理完后，观察：

```base
# 在 Master 节点持续观察
kubectl get pods -n kube-system -l k8s-app=calico-node -w

kubectl get nodes -w

# 持续观察所有 Pod 变化
kubectl get pods -A -o wide
```

预期结果(一般需要等待4-5分钟)：

- 两个 calico-node-* Pod 变为 Running 1/1
- k8s-node01 和 k8s-node02 状态变为 Ready

## 八、关键注意事项

| 要点   | 说明|
| --------------- | ---------- |
| cgroup 驱动一致性  | Docker、kubelet、containerd 必须统一使用 systemd，否则 kubelet 无法启动 Pod |
| CRI 适配层    | K8s 1.24+ 必须安装 cri-dockerd，并在 kubeadm init 和 join 时均指定 --cri-socket |
| 镜像加速分层配置   | Docker 用 daemon.json；K8s 组件用 --image-repository；Calico 用 sed 替换 YAML 中的镜像地址，三者互不替代 |
|版本一致性  |三台节点的 kubelet/kubeadm/kubectl 版本应完全一致，建议锁定 v1.28.2 以避免兼容问题  |
|从节点 swap  |从节点同样需要关闭 swap，否则 kubelet 无法正常注册  |
|||

按以上步骤依次执行，即可在完成 Rocky 9 + Docker + Kubernetes 一主两从集群的部署
