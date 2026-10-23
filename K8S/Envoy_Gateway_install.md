# 安装 Envoy Gateway

由于[ingress-nginx](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)已经终止维护，Kubernetes 官方明确推荐将 Gateway API 作为 Ingress 的现代化替代品；与 Ingress API 已冻结不同，Gateway API 是新一代标准，支持更丰富的路由能力、角色分离和多团队协作。

目前集群使用的CNI网络插件是Calico，首选Calico Ingress Gateway的合适，Calico官方提供的 Gateway API 实现，它基于 Envoy Gateway 构建，是 100% 上游 Envoy Gateway 的加固发行版；可是Calico 版本要求是Calico Open Source：3.30 以上，Calico Enterprise：3.21以上，只能放弃这个方案

最总选用Envoy Gateway，被多个平台选为默认或推荐实现；OpenStack Helm 文档明确表示“我们推荐使用 Envoy Gateway 作为 Gateway API 实现”。Gardener 项目在对 Envoy Gateway、Traefik、Istio、Kgateway 等多个实现进行详细评估后，也推荐 Envoy Gateway 作为其 Shoot 集群的默认方案

## 第一步：配置国内镜像加速

国内网络无法直接拉取 Docker Hub 镜像，需要先配置镜像加速器。

### 1. 配置 Docker 镜像加速

在所有节点上修改 /etc/docker/daemon.json：

```base
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ]
}
```

然后重启 Docker：

```base
systemctl daemon-reload
systemctl restart docker
```

### 2. 准备 Helm Chart 下载

由于 oci://docker.io/envoyproxy/gateway-helm 在国内可能无法直接拉取，建议从国内镜像站或通过代理获取 Chart 包：

```base
# 方式一：使用 Helm repo 方式（如果可访问）
helm repo add envoy-gateway https://gateway.envoyproxy.io/helm-charts
helm repo update
helm pull envoy-gateway/gateway-helm --version v1.3.0

# 方式二：如果方式一失败，尝试从国内 Helm 仓库或镜像站下载
# 例如：https://charts.cncfstack.com 等
```

## 第二步：安装 Gateway API CRDs

Envoy Gateway 依赖 Kubernetes Gateway API，需要先安装 CRDs：

```base
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml
```

如果 GitHub 无法访问，可以从国内镜像源获取该 YAML 文件。

## 第三步：使用 Helm 安装 Envoy Gateway（配置国内镜像）

使用华为云 SWR 作为镜像仓库（国内可访问）：

```base
helm upgrade --install eg ./gateway-helm-v1.3.0.tgz \
  -n envoy-gateway-system --create-namespace \
  --set global.imageRegistry=swr.cn-north-4.myhuaweicloud.com/ddn-k8s/docker.io \
  --set deployment.envoyGateway.image.repository=envoyproxy/gateway \
  --set deployment.envoyGateway.image.tag=v1.3.0 \
  --set global.images.envoyProxy.image=envoyproxy/envoy:distroless-v1.29.0
```

**关键参数说明：**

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
