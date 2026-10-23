# Linux 开发与生产环境常用工具安装清单

整理并记录在 **Rocky 9 服务器**上日常开发、部署及生产环境中常用的基础软件与中间件安装步骤，方便后续搭建开发环境、测试环境及生产环境时快速部署。

## 工具与中间件

### 代码管理
- **[GitLab](https://github.com/ppddKen/linux-devops-stack/blob/master/GitLab_Rocky9_install.md)** —— 代码仓库、版本管理及项目协作

### Web / 反向代理
- **[Nginx](https://github.com/ppddKen/linux-devops-stack/blob/master/Nginx_Rocky9_install.md)** —— Web 服务器、反向代理及负载均衡

### 配置与服务治理
- **[Apollo](https://github.com/ppddKen/linux-devops-stack/blob/master/Apollo_Rocky9_install.md)** —— 分布式配置中心
- **[Consul](https://github.com/ppddKen/linux-devops-stack/blob/master/Consul_Rocky9_install.md)** —— 服务注册发现、配置管理及服务治理

### CI/CD 与容器化
- **[Jenkins](https://github.com/ppddKen/linux-devops-stack/blob/master/Jenkins_Rocky9_install.md)** —— 持续集成与持续交付（CI/CD）
- **[Docker](https://github.com/ppddKen/linux-devops-stack/blob/master/Docker_Rocky9_install.md)** —— 容器化运行环境
- **[Harbor](https://github.com/ppddKen/linux-devops-stack/blob/master/Harbor_Rocky9_install.md)** —— Docker 镜像仓库及镜像管理
- **[K8S](https://github.com/ppddKen/linux-devops-stack/blob/master/K8S/Kubernetes_install.md)** —— Kubernetes集群部署
- **[K8S Dashboard](https://github.com/ppddKen/linux-devops-stack/blob/master/K8S/Kubernetes%20Dashboard_install.md)** —— Kubernetes Dashboard安装
- **[Nginx Ingress](https://github.com/ppddKen/linux-devops-stack/blob/master/K8S/Nginx_Ingress_install.md)** —— Nginx Ingress安装
- **[Helm](https://github.com/ppddKen/linux-devops-stack/blob/master/K8S/Helm_install.md)** —— Helm安装


### 日志与搜索
- **[Elasticsearch](https://github.com/ppddKen/linux-devops-stack/blob/master/Elasticsearch_Rocky9_install.md)** —— 分布式搜索与数据分析
- **[Kibana](https://github.com/ppddKen/linux-devops-stack/blob/master/Kibana_Rocky9_install.md)** —— Elasticsearch 数据可视化与管理
- **[Logstash](https://github.com/ppddKen/linux-devops-stack/blob/master/Logstash_Rocky9_install.md)** —— 日志采集、处理及数据传输

### 消息队列
- **[RabbitMQ](https://github.com/ppddKen/linux-devops-stack/blob/master/RabbitMQ_Rocky9_install.md)** —— 高可靠消息队列及异步消息处理

### 数据库
- **[MySQL](https://github.com/ppddKen/linux-devops-stack/blob/master/MySQL_Rocky9_install.md)** —— 关系型数据库
- **[PostgreSQL](https://github.com/ppddKen/linux-devops-stack/blob/master/PostgreSQL_Rocky9_install.md)** —— 关系型数据库
- **[MongoDB](https://github.com/ppddKen/linux-devops-stack/blob/master/MongoDB_Rocky9_install.md)** —— NoSQL 文档型数据库
- **[Redis](https://github.com/ppddKen/linux-devops-stack/blob/master/Redis_Rocky9_install.md)** —— 高性能缓存、键值存储及分布式数据处理

---

## 说明

本文档主要用于记录上述软件在 Linux 环境中的安装、配置、启动、停止、开机自启及基本使用方法。

后续逐步补充其他需要使用的工具
