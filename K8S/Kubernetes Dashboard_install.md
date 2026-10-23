# 安装 Kubernetes Dashboard

Kubernetes 默认不安装 Dashboard，需要你单独部署。下面按（Rocky 9、一主两从、国内网络、Docker + cri-dockerd）如何安装和访问 Dashboard

## 一、安装 Kubernetes Dashboard（国内镜像）

以下命令在 主节点 k8s-master01 执行

### 1. 下载 Dashboard YAML

```base
wget https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml -O dashboard.yaml
```

如果 raw.githubusercontent.com 访问不了，可用代理：

```base
wget https://ghproxy.net/https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml -O dashboard.yaml
```

### 2. 替换为国内可拉取的镜像

```base
sed -i 's|kubernetesui/dashboard:v2.7.0|docker.m.daocloud.io/kubernetesui/dashboard:v2.7.0|' dashboard.yaml

sed -i 's|kubernetesui/metrics-scraper:v1.0.8|docker.m.daocloud.io/kubernetesui/metrics-scraper:v1.0.8|' dashboard.yaml
```

也可以先 docker pull 再 docker tag 成原镜像名，因为 K8s 通过 cri-dockerd 使用 Docker 镜像

### 3. 部署

```base
kubectl apply -f dashboard.yaml

kubectl get pods -n kubernetes-dashboard -o wide
```

等待两个 Pod 变为 Running

```base
kubectl get pods -n kubernetes-dashboard -w
```

如果发现 Pods 跑不起来，看到 Pod 被反复驱逐（Evicted）又重建，这通常意味着节点资源持续处于高压状态，kubelet 触发了节点压力驱逐（Node-pressure Eviction）；这通常意味着节点资源持续处于高压状态，kubelet 触发了节点压力驱逐（Node-pressure Eviction）。

排查根因

你需要先确认是哪种资源触发了驱逐。请按以下顺序排查：

### 1. 查看具体驱逐原因

```base
kubectl describe pod <evicted-pod-name> -n kubernetes-dashboard
```

重点关注 Message 字段，它会明确告诉你驱逐信号，例如

The node was low on resource: ephemeral-storage 或 The node had condition: DiskPressure 或 The node had condition: [MemoryPressure].

### 2. 检查节点资源压力

```base
kubectl describe node <node-name>
```

查看 Conditions 部分是否有 MemoryPressure、DiskPressure 或 PIDPressure 为 True

### 3. 查看节点磁盘与 inode 使用率（最常见原因）

```base
# 在问题节点上执行
df -h   # 查看磁盘空间
df -i   # 查看 inode 使用率
```

如果磁盘使用率超过 80% 或 inode 使用率超过 80%，就很可能触发驱逐。inode 耗尽尤其隐蔽——磁盘可能看起来还有空间，但 inode 已用完，同样会导致 DiskPressure。

### 4. 查看 kubelet 日志确认驱逐决策

```base
journalctl -u kubelet -xe | grep -i "evict\|pressure"
```

如果看到 Eviction manager: must evict pod(s) to reclaim 及 resourceName="ephemeral-storage" 等日志，即可确认是节点资源压力触发的驱逐。

**分步解决方案**

**第一步：** 清理已 Evicted 的历史 Pod

这些 Pod 只是记录，其容器早已销毁，但会干扰观察。清理它们以便更清晰地监控现状：

```base
kubectl get pods -n kubernetes-dashboard | grep Evicted | awk '{print $1}' | xargs kubectl delete pod -n kubernetes-dashboard

kubectl get pods -n kubernetes-dashboard | grep Error | awk '{print $1}' | xargs kubectl delete pod -n kubernetes-dashboard
```

**第二步：** 释放节点资源（根本解决）

根据排查结果，从以下方向入手：

- 磁盘空间/inode 不足：清理节点上未使用的容器镜像和日志。可执行 crictl rmi --prune（containerd）或 docker image prune -a（Docker）清理无用镜像。同时检查 /var/log、/var/lib/kubelet 等目录的大文件。
- 内存不足：检查节点上是否有其他 Pod 占用过高，考虑将部分工作负载迁移到其他节点。
- 长期方案：为节点扩容磁盘，或增加集群节点数量，避免资源持续紧张

**第三步：** 为 Dashboard 设置合理的资源请求与限制

如果 Dashboard 本身没有声明 ephemeral-storage 的 requests/limits，它在磁盘压力下会缺乏“保护”，容易被优先驱逐。建议在 Dashboard 的 Deployment 中补充：

```base
resources:
  requests:
    ephemeral-storage: "100Mi"
  limits:
    ephemeral-storage: "200Mi"
```

同时确认 CPU/Memory 的 requests/limits 也已合理设置，避免因未设限而被 kubelet 视为“可牺牲”的对象。

**第四步：** 验证驱逐是否停止

资源释放后，持续观察：

```base
watch kubectl get pods -n kubernetes-dashboard
```

如果新的 Pod 进入 Running 状态且不再被驱逐，问题即已解决

## 二、访问 Dashboard 的三种方式

Dashboard 的 Service 默认是 ClusterIP，端口 443，服务名 kubernetes-dashboard

### 方式 1：kubectl proxy（最简单，临时用）

在主节点执行：

```base
kubectl proxy --address='0.0.0.0' --accept-hosts='.*' --port=8001
```

保持这个终端不要关闭，然后浏览器访问：

```base
http://192.168.0.100:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

把 192.168.0.100 换成你的主节点 IP

**注意：kubectl proxy 默认只允许本机访问，加了 --address='0.0.0.0' 和 --accept-hosts='.*' 才能远程访问。生产环境不建议长期这样开放**

### 方式 2：改成 NodePort（内网访问方便）

```base
kubectl -n kubernetes-dashboard patch svc kubernetes-dashboard -p '{"spec":{"type":"NodePort"}}'

kubectl -n kubernetes-dashboard get svc kubernetes-dashboard
```

输出类似：

```base
NAME                   TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
kubernetes-dashboard   NodePort   10.96.xxx.xxx   <none>        443:31234/TCP   1m
```

然后浏览器访问：https://192.168.0.100:31234

或任意从节点 IP + 该 NodePort。注意是 HTTPS，证书是自签的，浏览器会提示不安全，选择继续访问即可

**常见问题：** socat not found

是 Kubernetes 节点上缺少 kubectl port-forward 依赖的工具 socat 导致的。

在节点上安装 socat

kubectl port-forward 需要在 Pod 所在的节点上使用 socat 来建立数据转发通道。你可以通过 SSH 登录到运行 Dashboard Pod 的节点，根据操作系统执行以下命令安装

```base
sudo dnf install -y socat
```

安装完成后，可以通过 which socat 命令验证是否安装成功。之后重新执行 kubectl port-forward 命令即可

备选方案：使用 NodePort 或 Ingress

如果你不想在节点上安装额外软件，或者希望获得更稳定的访问方式，可以考虑以下替代方案：

使用 NodePort：将 Dashboard 的 Service 类型修改为 NodePort，这样可以通过任意节点的 IP 和分配的端口直接访问 Dashboard

```base
kubectl edit svc kubernetes-dashboard -n kubernetes-dashboard
# 将 spec.type 从 ClusterIP 修改为 NodePort
```

修改后，使用 kubectl get svc -n kubernetes-dashboard 查看分配的端口（30000-32767 之间），然后通过 https://<节点IP>:<端口> 访问。

使用 Ingress：如果你已经部署了 Ingress Controller（如 Nginx），可以创建 Ingress 规则，通过域名来访问 Dashboard，这是生产环境更推荐的方式

首选方案是在节点上安装 socat，这是最直接、改动最小的解决方法。如果节点环境不允许安装软件，再考虑改用 NodePort 或 Ingress 的方式暴露 Dashboard 服务。

### 方式 3：port-forward（临时转发）

```base
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443 --address 0.0.0.0
```

浏览器访问：https://192.168.0.100:8443

## 三、创建登录 Token

Dashboard 登录页面需要 Token 或 Kubeconfig。推荐创建一个管理员 ServiceAccount 并获取 Token

```base
kubectl create serviceaccount dashboard-admin -n kubernetes-dashboard

kubectl create clusterrolebinding dashboard-admin --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:dashboard-admin

# 创建的Token默认有效期仅为 1 小时
kubectl -n kubernetes-dashboard create token dashboard-admin

# 创建一个有效期为 720 小时（30 天）的 Token
# kubectl -n kubernetes-dashboard create token dashboard-admin --duration=720h
```

复制输出的长字符串；回到 Dashboard 登录页，选择 Token，粘贴后登录

如果 K8s 版本较老，create token 不支持，可用：

```base
kubectl -n kubernetes-dashboard get secret $(kubectl -n kubernetes-dashboard get sa dashboard-admin -o jsonpath='{.secrets[0].name}') -o jsonpath='{.data.token}' | base64 -d
```

## 四、安全建议

不要长期用 cluster-admin Token，生产环境建议创建只读或受限用户。

不要直接把 NodePort 暴露到公网，只在内网或通过 VPN 访问。

生产环境建议用 Ingress + HTTPS + 认证。

临时访问优先用 kubectl proxy 或 kubectl port-forward
