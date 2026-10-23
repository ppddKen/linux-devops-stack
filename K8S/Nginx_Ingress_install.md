# 安装 Nginx Ingress Controller

在 K8S 中安装配置 Ingress Controller，推荐使用 Nginx Ingress Controller，它是目前最成熟、使用最广泛的选择。

## 步骤一：安装 Nginx Ingress Controller

使用 Helm 安装是最简便的方式。

ingress-nginx 的 Helm Chart 仓库位于 GitHub，且依赖的镜像托管在 registry.k8s.io，国内网络直接拉取会失败。解决方案是替换镜像地址为国内可访问的镜像源。

### 1.准备 values.yaml 覆盖文件

创建 values.yaml，将控制器、Webhook 等关键组件的镜像替换为 Docker Hub 上的镜像搬运仓库（如 k8smirror）或阿里云镜像源：

```base
controller:
  image:
    registry: docker.io
    image: k8smirror/ingress-nginx-controller
admissionWebhooks:
  patch:
    image:
      registry: docker.io
      image: k8smirror/ingress-nginx-kube-webhook-certgen
defaultBackend:
  image:
    registry: docker.io
    image: k8smirror/defaultbackend-amd64
```

如果 k8smirror 不可用，可替换为阿里云镜像仓库地址：

registry.aliyuncs.com/google_containers/ingress-nginx-controller。你需要根据实际 K8S 版本和 Chart 版本，确认镜像 tag 是否匹配。

```base
# 阿里云镜像

controller:
  image:
    registry: registry.cn-hangzhou.aliyuncs.com
    image: google_containers/nginx-ingress-controller
    tag: "v1.15.1"
    digest: "" # 显式清空 digest，强制使用 tag 拉取

  admissionWebhooks:
    patch:
      image:
        registry: registry.cn-hangzhou.aliyuncs.com
        image: google_containers/kube-webhook-certgen
        tag: "v1.6.9"
        digest: ""
    # 确保证书生成器 Job 也使用阿里云镜像
    create:
      image:
        registry: registry.cn-hangzhou.aliyuncs.com
        image: google_containers/kube-webhook-certgen
        tag: "v1.6.9" # 与 patch 保持一致
        digest: ""

defaultBackend:
  image:
    registry: registry.cn-hangzhou.aliyuncs.com
    image: google_containers/defaultbackend-amd64 # 
    tag: "1.5"
    digest: ""
```

### 2.通过 Helm 安装

```base
# helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx  # 国外可能会有网络问题
# 使用国内Helm Chart 镜像
helm repo add ingress-nginx https://helm-charts.itboon.top/ingress-nginx

helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  -f values.yaml
```

如果 helm repo add 因网络问题失败，可以预先下载 Chart 包，在本地执行 helm install，或使用国内 Helm Chart 镜像站（如 https://helm-charts.itboon.top/ingress-nginx）。

### 3.验证安装

```base
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

确保 ingress-nginx-controller 的 Pod 处于 Running 状态，且 Service 的 EXTERNAL-IP 已分配（测试环境若无 LoadBalancer，可使用 NodePort 或 hostNetwork 方式暴露）。

## HTTPS (TLS) 证书配置：两种方案

### 方案一：自签名证书（测试环境最简单）

**步骤 1：生成自签名证书**

使用 OpenSSL 生成证书和私钥，注意 CN (Common Name) 需要设置为你的测试域名：

```base
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=test.example.local"
```

**步骤 2：创建 Kubernetes TLS Secret**

```base
kubectl create secret tls test-tls-secret \
  --cert=tls.crt --key=tls.key \
  -n default
```

Secret 类型必须为 kubernetes.io/tls，且包含 tls.crt 和 tls.key 两个字段。

**步骤 3：在 Ingress 资源中引用 Secret**

```base
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test-ingress
  namespace: default
spec:
  tls:
  - hosts:
    - test.example.local
    secretName: test-tls-secret
  rules:
  - host: test.example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: your-service
            port:
              number: 80
```

应用后，通过 https://test.example.local 访问，浏览器会提示证书不受信任，这是自签名证书的正常表现，在测试环境中可以手动信任或忽略。

### 方案二：cert-manager + 免费证书（推荐用于需要浏览器信任的场景）

**步骤 1：安装 cert-manager**

使用 Helm 安装，同样需要注意镜像问题。cert-manager 的镜像托管在 quay.io，国内拉取可能受限，可以配置镜像加速或使用国内同步源：

```base
kubectl create namespace cert-manager
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --version v1.14 \
  --set installCRDs=true \
  --set image.repository=registry.aliyuncs.com/your-mirror/cert-manager-controller \
  --set webhook.image.repository=registry.aliyuncs.com/your-mirror/cert-manager-webhook \
  --set cainjector.image.repository=registry.aliyuncs.com/your-mirror/cert-manager-cainjector
```

具体镜像地址需要根据你实际可用的国内镜像源进行替换。

**步骤 2：配置 DNSPod Webhook（如果域名在 DNSPod 管理）**

安装 cert-manager-webhook-dnspod，并在配置中填入 DNSPod 的 API ID 和 Token：

```base
groupName: example.your.domain
secrets:
  apiID: "<你的DNSPod API ID>"
  apiToken: "<你的DNSPod API Token>"
clusterIssuer:
  enabled: true
  email: your@email.com
```

安装命令：

```base
helm upgrade --install -n cert-manager \
  -f dnspod-webhook-values.yaml \
  cert-manager-webhook-dnspod \
  ./cert-manager-webhook-dnspod/deploy/cert-manager-webhook-dnspod
```

**步骤 3：创建 Certificate 资源**

```base
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-com-crt
  namespace: default
spec:
  secretName: example-com-crt-secret
  issuerRef:
    name: cert-manager-webhook-dnspod-cluster-issuer
    kind: ClusterIssuer
  dnsNames:
  - test.yourdomain.com
```

cert-manager 会自动完成 DNS 验证并将证书存入指定的 Secret，随后在 Ingress 中引用该 Secret 即可。
