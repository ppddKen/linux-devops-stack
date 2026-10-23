# CNI 网络插件安装与配置

## 第一步：安装 calicoctl

最直接的方式是下载二进制文件

### **1. 确定你的 Calico 版本：** 这是最关键的一步，calicoctl 版本必须与集群中运行的 Calico 版本一致，否则会出现静默失败或 API 错误

执行以下命令获取

```base
kubectl get deployment calico-kube-controllers -n kube-system -o jsonpath='{.spec.template.spec.containers[0].image}' | grep -oP 'v[0-9.]+'
```

记下输出的版本号（例如 v3.25.0）

### **2.下载并安装：** 将下面的 ${CALICO_VERSION} 替换为你上一步获取的版本号

```base
# 下载 calicoctl 二进制文件到 /usr/local/bin
sudo curl -L -o /usr/local/bin/calicoctl \
  https://github.com/projectcalico/calico/releases/download/${CALICO_VERSION}/calicoctl-linux-amd64

# 赋予可执行权限
sudo chmod +x /usr/local/bin/calicoctl
```

如果你的节点是 ARM 架构，请将 calicoctl-linux-amd64 替换为 calicoctl-linux-arm64

### **3.验证安装：*** 运行以下命令，应能正常输出版本信息

```base
calicoctl version

# 查看节点状态
calicoctl get nodes -o wide

# 查看 IP 池
calicoctl get ippools -o wide

# 查看 IPAM 使用率
calicoctl ipam show
```

检查 IP 池 CIDR 是否与集群初始化一致

```base
calicoctl get ippool -o yaml
```

spec.cidr 应与你 kubeadm init --pod-network-cidr 指定的范围一致。查看 kubeadm 配置：

```base
kubectl get pod -n kube-system kube-controller-manager-k8s-master01 -o yaml | grep -i cluster-cidr
```

连通性测试

```base
# 创建两个测试 Pod
kubectl run test-a --image=busybox --restart=Never -- sleep 3600
kubectl run test-b --image=busybox --restart=Never -- sleep 3600

# 获取 test-b 的 IP
kubectl get pod test-b -o wide

# 从 test-a ping test-b
kubectl exec test-a -- ping -c 3 <test-b-IP>

# 测试跨节点 DNS
kubectl exec test-a -- nslookup kubernetes.default

# 清理
kubectl delete pod test-a test-b
```

## 第二步：配置 calicoctl 连接集群

calicoctl 需要知道如何连接到你的 Kubernetes API。因为你的 Calico 使用的是 Kubernetes API 作为数据存储，所以可以通过配置文件来指定

### **1.创建配置文件目录：**

```base
sudo mkdir -p /etc/calico
```

### **2.写入配置文件：** 创建 /etc/calico/calicoctl.cfg 文件，内容如下。请根据你的实际 kubeconfig 路径调整 kubeconfig 字段的值（通常是 ~/.kube/config 或 /root/.kube/config）

```base
apiVersion: projectcalico.org/v3
kind: CalicoAPIConfig
metadata:
spec:
  datastoreType: "kubernetes"
  kubeconfig: "/root/.kube/config" 
```

### 3.验证配置

配置完成后，运行以下命令验证连接是否成功：

```base
calicoctl get nodes -o wide
```

> 如果能看到你的三个节点（k8s-master01, k8s-node01, k8s-node02）的信息，说明配置正确，可以开始使用 calicoctl 管理 Calico 了

## 第三步：配置核心网络参数

**1.检查 Calico Pod 是否全部 Running**

```base
# 查看所有命名空间里的 Calico 相关 Pod
kubectl get pods -A | grep -i calico

# 或直接看 kube-system
kubectl get pods -n kube-system -o wide | grep calico

# 检查 calico-node 是否在每个节点 Running
kubectl get pods -n kube-system -l k8s-app=calico-node -o wide

# 检查 calico-kube-controllers
kubectl get pods -n kube-system -l k8s-app=calico-kube-controllers -o wide

# 查看详情（DESIRED 和 READY 应一致）
kubectl get daemonset -n kube-system calico-node
```

应该看到 3 个节点对应 3 个 calico-node（正好对应 master01、node01、node02），且全部 Running。这是正常的

**2.CNI 配置文件检查结果分析**

```base
ls /etc/cni/net.d/

# 看有没有出现这俩个文件
# 10-calico.conflist
# calico-kubeconfig
```

这两个文件是正确且完整的：

> 10-calico.conflist：Calico 的 CNI 配置主文件。文件名前缀 10- 决定了它的优先级，且是目录中唯一的 .conflist，不会被其他 CNI 抢占。
>
> calico-kubeconfig：Calico CNI 插件访问 API Server 所需的 kubeconfig，用于获取 IPAM 和网络策略信息。

结论：没有残留的其他 CNI 配置，无需清理

**3.额外验证 CNI 是否正常工作**

```base
# 查看 conflist 内容
cat /etc/cni/net.d/10-calico.conflist

# 在任意节点上查看是否已创建 Calico 网络接口
ip link show | grep cali

# 查看所有 Pod 的 IP 是否都在 Pod CIDR 范围内
kubectl get pods -A -o wide
```

如果能看到大量 cali* 虚拟网卡，且 Pod 都有 IP 且能互相通信，说明 CNI 工作正常

**4.检查节点是否就绪**

```base
kubectl get nodes
```

如果 calico-node 没有在每个节点上运行，或存在多个 CNI 配置文件，后续配置可能会失效

**5.配置核心网络参数**

Calico 的核心网络参数（如 Pod IP 池、封装模式）通常通过 IPPool 资源管理

**5.1.检查现有 IPPool**

```base
# 查看当前 IP 池
kubectl get ippools

# 查看详细配置
kubectl get ippool default-ipv4-ippool -o yaml
```

默认情况下，Calico 会创建一个 IPv4 池，其 CIDR 必须与 kubeadm init --pod-network-cidr 时指定的范围一致

**5.2. 修改或创建 IPPool**

如需修改 IP 池或创建新池，可编辑 ippool.yaml：

```base
apiVersion: projectcalico.org/v3
kind: IPPool
metadata:
  name: default-ipv4-ippool
spec:
  cidr: 192.168.0.0/16          # 替换为你的 Pod CIDR
  blockSize: 26                 # 每个节点分配的块大小
  encapsulation: VXLAN          # 或 IPIP, None (BGP模式)
  natOutgoing: true
  nodeSelector: all()
```

应用配置：

```base
calicoctl apply -f ippool.yaml
```

> 封装模式选择：VXLAN 是跨子网环境的通用选择；如果节点在同一二层网络且支持 BGP，可设为 None 启用纯 BGP 路由

**5.3. 验证 IP 分配**

```base
# 查看 IPAM 使用情况
calicoctl ipam show

# 如果使用接近 100%，需要扩容 IP 池或添加新池
```

IP 池耗尽会导致新 Pod 卡在 ContainerCreating 状态

## 第四步：配置网络策略（NetworkPolicy）

Calico 完整支持 Kubernetes 原生 NetworkPolicy，并提供了更丰富的 Calico NetworkPolicy（支持服务账户、DNS 规则等）

**1. 创建配置文件**

在任意目录（如 /root/calico-policies/）创建 YAML 文件

```base
mkdir -p ~/calico-policies
cd ~/calico-policies
```

**示例：默认拒绝所有流量（推荐起点）**

创建文件 default-deny-all.yaml：

```base
cat > default-deny-all.yaml <<EOF
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: default-deny-all
spec:
  selector: all()
  types:
    - Ingress
    - Egress
EOF
```

这会拒绝所有 Pod 的入站和出站流量，然后按需逐条放行

> 注意：GlobalNetworkPolicy 是 Calico 的集群级资源，apiVersion 为 projectcalico.org/v3，不需要 namespace 字段

**示例：放行 DNS 和 Kubernetes API（必须先于默认拒绝应用）**

创建文件 allow-dns-and-kubernetes.yaml：

```base
cat > allow-dns-and-kubernetes.yaml <<EOF
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: allow-dns-and-kubernetes
spec:
  selector: all()
  types:
    - Egress
  egress:
    - action: Allow
      protocol: UDP
      destination:
        namespaceSelector: 'kubernetes.io/metadata.name == "kube-system"'
        selector: 'k8s-app == "kube-dns"'
        ports:
          - 53
    - action: Allow
      protocol: TCP
      destination:
        nets:
          - 10.96.0.1/32   # 替换为你的 Kubernetes API Service IP
        ports:
          - 443
EOF
```

> 获取 API Service IP：kubectl get svc kubernetes -n default，通常为 10.96.0.1，但取决于你的 Service CIDR

**注意：** 如果使用默认拒绝策略，务必确保 kube-system 等系统命名空间有例外规则，否则可能导致 DNS、metrics 等核心服务中断

**2.执行配置文件使其生效**

**方式 A：使用 calicoctl（推荐）**

```base
calicoctl apply -f allow-dns-and-kubernetes.yaml

calicoctl apply -f default-deny-all.yaml
```

**方式 B：使用 kubectl**

如果 Calico CRD 已安装，kubectl 也能识别这些资源：

```base
kubectl apply -f allow-dns-and-kubernetes.yaml

kubectl apply -f default-deny-all.yaml
```

> 对于 Kubernetes 原生 NetworkPolicy（apiVersion: networking.k8s.io/v1），只能使用 kubectl apply，不能用 calicoctl

**3.验证策略是否生效**

```base
# 查看所有 Calico 全局策略
calicoctl get globalnetworkpolicies

# 或使用 kubectl
kubectl get globalnetworkpolicies

# 查看具体策略详情
calicoctl get globalnetworkpolicy default-deny-all -o yaml
```

**4.回滚/删除策略**

如果应用后发现网络异常，可快速删除：

```base
calicoctl delete -f default-deny-all.yaml
# 或
kubectl delete -f default-deny-all.yaml
```

## 总结

Calico 的配置核心围绕三点：IPPool（地址分配）→ 封装模式（网络连通）→ NetworkPolicy（安全隔离）。

建议按以下顺序操作：

- 验证现状：确认 calico-node 在所有节点 Running
- 核对 IPPool：确保 CIDR 与集群初始化一致，容量充足
- 选择封装模式：跨子网用 VXLAN，同网段且支持 BGP 可用 None
- 逐步实施策略：先放行 DNS 和 API 访问，再按业务需要逐条添加规则
