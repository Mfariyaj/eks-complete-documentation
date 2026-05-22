# Deploying 20+ Microservices on AWS EKS — Complete Guide

## 1. Introduction

This guide covers migrating a monolithic application to a microservices architecture deployed on AWS EKS. The approach follows the Strangler Fig pattern — incrementally extracting bounded contexts from the monolith into independent services while maintaining backward compatibility through an API gateway.

**Migration Phases:**
1. Identify domain boundaries → extract services (auth, users, orders, payments)
2. Containerize each service with Docker
3. Provision infrastructure with Terraform (VPC, EKS, RDS, caches)
4. Deploy services via Helm charts with progressive rollout
5. Shift traffic from monolith to microservices through the API gateway

---

## 2. Architecture Overview

```
                         ┌─────────────────────────────────────────┐
                         │            CloudFront / WAF              │
                         └────────────────┬────────────────────────┘
                                          │
                         ┌────────────────▼────────────────────────┐
                         │         AWS ALB (Ingress Controller)     │
                         └────────────────┬────────────────────────┘
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          │                               │                               │
   ┌──────▼──────┐               ┌───────▼───────┐              ┌───────▼────────┐
   │ frontend-app│               │  api-gateway   │              │   mobile-bff   │
   └─────────────┘               └───────┬────────┘              └────────────────┘
                                         │
     ┌──────────┬──────────┬─────────────┼──────────┬──────────┬──────────┐
     │          │          │             │          │          │          │
┌────▼───┐┌────▼───┐┌─────▼────┐┌───────▼──┐┌─────▼───┐┌─────▼───┐┌────▼────────┐
│  user  ││  auth  ││  order   ││  payment ││inventory││ notif.  ││  admin      │
│service ││service ││ service  ││  service ││ service ││ service ││  service    │
└────────┘└────────┘└──────────┘└──────────┘└─────────┘└────┬────┘└─────────────┘
                                                            │
                                              ┌─────────────┼─────────────┐
                                              │             │             │
                                         ┌────▼───┐   ┌────▼───┐   ┌────▼───┐
                                         │ email  │   │  sms   │   │  file  │
                                         │service │   │service │   │service │
                                         └────────┘   └────────┘   └────────┘

Supporting: report-service, scheduler-service, analytics-service, search-service,
            cache-service, logging-service, config-service
```

---

## 3. Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| terraform | >= 1.5 | Infrastructure provisioning |
| kubectl | >= 1.28 | Cluster management |
| helm | >= 3.12 | Package management |
| docker | >= 24.0 | Container builds |
| aws-cli | >= 2.13 | AWS API access |
| ansible | >= 2.15 | Configuration management |

---

## 4. Infrastructure Setup with Terraform

### VPC Module

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"

  name = "microservices-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway   = true
  single_nat_gateway   = false
  enable_dns_hostnames = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = 1
  }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
  }
}
```

### EKS Module

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "19.21.0"

  cluster_name    = "microservices-cluster"
  cluster_version = "1.28"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnets

  cluster_addons = {
    coredns    = { most_recent = true }
    vpc-cni    = { most_recent = true }
    kube-proxy = { most_recent = true }
    aws-ebs-csi-driver = { most_recent = true, service_account_role_arn = module.ebs_csi_irsa.iam_role_arn }
  }

  eks_managed_node_groups = {
    general = {
      instance_types = ["m5.xlarge"]
      min_size       = 3
      max_size       = 10
      desired_size   = 5
    }
  }
}
```

### RDS, S3, KMS, Secrets Manager

```hcl
module "rds" {
  source  = "terraform-aws-modules/rds/aws"
  version = "6.1.0"

  identifier     = "microservices-db"
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.r6g.large"
  allocated_storage = 100
  db_subnet_group_name   = module.vpc.database_subnet_group_name
  vpc_security_group_ids = [aws_security_group.rds.id]
  multi_az = true
}

resource "aws_kms_key" "app" {
  description = "KMS key for microservices encryption"
  enable_key_rotation = true
}

resource "aws_secretsmanager_secret" "db_credentials" {
  name       = "microservices/db-credentials"
  kms_key_id = aws_kms_key.app.arn
}

module "s3_assets" {
  source  = "terraform-aws-modules/s3-bucket/aws"
  bucket  = "microservices-assets-bucket"
  versioning = { enabled = true }
}

module "cloudfront" {
  source  = "terraform-aws-modules/cloudfront/aws"
  origin = {
    s3_assets = { domain_name = module.s3_assets.s3_bucket_bucket_regional_domain_name }
  }
}
```

---

## 5. Ansible Configuration

```yaml
# playbooks/bastion-setup.yml
- hosts: bastion
  become: true
  tasks:
    - name: Install kubectl
      get_url:
        url: "https://dl.k8s.io/release/v1.28.0/bin/linux/amd64/kubectl"
        dest: /usr/local/bin/kubectl
        mode: '0755'

    - name: Install Helm
      shell: curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

    - name: Configure kubeconfig
      shell: aws eks update-kubeconfig --name microservices-cluster --region us-east-1
      become_user: deploy
```

---

## 6. Docker — Multi-stage Dockerfiles

### Node.js (user-service, notification-service)

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER app
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### Java (order-service, payment-service)

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY . .
RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder /app/build/libs/*.jar /app/app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### Python (analytics-service)

```dockerfile
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt
COPY . .

FROM python:3.11-slim
COPY --from=builder /root/.local /root/.local
COPY --from=builder /app /app
WORKDIR /app
ENV PATH=/root/.local/bin:$PATH
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Go (api-gateway)

```dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /gateway .

FROM scratch
COPY --from=builder /gateway /gateway
EXPOSE 8080
ENTRYPOINT ["/gateway"]
```

---

## 7. EKS Cluster Setup

### Fargate Profile (for batch workloads)

```hcl
resource "aws_eks_fargate_profile" "batch" {
  cluster_name           = module.eks.cluster_name
  fargate_profile_name   = "batch-workloads"
  pod_execution_role_arn = aws_iam_role.fargate.arn
  subnet_ids             = module.vpc.private_subnets

  selector {
    namespace = "batch"
    labels    = { workload-type = "batch" }
  }
}
```

---

## 8. Helm Charts — Generic Microservice

```
charts/microservice/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── pdb.yaml
    └── configmap.yaml
```

### deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      serviceAccountName: {{ .Release.Name }}
      containers:
        - name: {{ .Release.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            requests:
              cpu: {{ .Values.resources.requests.cpu }}
              memory: {{ .Values.resources.requests.memory }}
            limits:
              memory: {{ .Values.resources.limits.memory }}
          livenessProbe:
            httpGet:
              path: /health
              port: {{ .Values.service.port }}
          readinessProbe:
            httpGet:
              path: /ready
              port: {{ .Values.service.port }}
          envFrom:
            - configMapRef:
                name: {{ .Release.Name }}-config
```

### hpa.yaml

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ .Release.Name }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ .Release.Name }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### pdb.yaml

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: {{ .Release.Name }}
```

---

## 9. Ingress Configuration

### AWS ALB Controller Install

```bash
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=microservices-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

### Ingress with Host & Path Routing + TLS

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/group.name: main-alb
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/example
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06
spec:
  ingressClassName: alb
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 3000
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8080
          - path: /payments
            pathType: Prefix
            backend:
              service:
                name: payment-service
                port:
                  number: 8080
          - path: /notifications
            pathType: Prefix
            backend:
              service:
                name: notification-service
                port:
                  number: 3000
```

---

## 10. IRSA (IAM Roles for Service Accounts)

```hcl
# Trust policy
data "aws_iam_policy_document" "order_service_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [module.eks.oidc_provider_arn]
    }
    condition {
      test     = "StringEquals"
      variable = "${module.eks.oidc_provider}:sub"
      values   = ["system:serviceaccount:default:order-service"]
    }
  }
}

resource "aws_iam_role" "order_service" {
  name               = "order-service-role"
  assume_role_policy = data.aws_iam_policy_document.order_service_trust.json
}

resource "aws_iam_role_policy_attachment" "order_s3" {
  role       = aws_iam_role.order_service.name
  policy_arn = aws_iam_policy.order_service_policy.arn
}
```

```yaml
# Kubernetes ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-service
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/order-service-role
```

---

## 11. Secrets Management

### Secrets Store CSI Driver + AWS Provider

```bash
helm install csi-secrets-store secrets-store-csi-driver/secrets-store-csi-driver -n kube-system
helm install secrets-provider-aws aws/secrets-store-csi-driver-provider-aws -n kube-system
```

### SecretProviderClass

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: payment-service-secrets
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "microservices/payment-db"
        objectType: "secretsmanager"
        jmesPath:
          - path: username
            objectAlias: db-username
          - path: password
            objectAlias: db-password
  secretObjects:
    - secretName: payment-db-creds
      type: Opaque
      data:
        - objectName: db-username
          key: DB_USER
        - objectName: db-password
          key: DB_PASS
```

---

## 12. Autoscaling

### Karpenter NodePool

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef:
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand", "spot"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["m5.large", "m5.xlarge", "m5.2xlarge"]
  limits:
    cpu: "1000"
  disruption:
    consolidationPolicy: WhenUnderutilized
---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: AL2
  subnetSelectorTerms:
    - tags:
        kubernetes.io/role/internal-elb: "1"
  securityGroupSelectorTerms:
    - tags:
        kubernetes.io/cluster/microservices-cluster: owned
```

| Feature | HPA | VPA | Karpenter | Cluster Autoscaler |
|---------|-----|-----|-----------|-------------------|
| Scales | Pods | Pod resources | Nodes | Nodes |
| Speed | Seconds | Minutes | Seconds | Minutes |
| Granularity | Per-deployment | Per-pod | Per-workload | Per-ASG |

---

## 13. Storage

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: order-service-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: gp3
  resources:
    requests:
      storage: 20Gi
---
# EFS for shared storage
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef
  directoryPerms: "700"
```

---

## 14. Observability

### Prometheus + Grafana Install

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=changeme
```

### Custom Alert Rule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: microservice-alerts
  namespace: monitoring
spec:
  groups:
    - name: microservice.rules
      rules:
        - alert: HighErrorRate
          expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "High 5xx error rate on {{ $labels.service }}"
        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
          for: 5m
          labels:
            severity: warning
```

---

## 15. Security

### Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-service-policy
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-gateway
      ports:
        - port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: notification-service
      ports:
        - port: 3000
```

### RBAC

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: default
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list"]
```

---

## 16. Deployment Strategies

### Argo Rollouts — Canary

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: user-service
spec:
  replicas: 5
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/user-service:v2
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 30
        - pause: { duration: 5m }
        - setWeight: 60
        - pause: { duration: 5m }
      canaryService: user-service-canary
      stableService: user-service-stable
```

---

## 17. DNS & Certificates

### External-DNS Controller

```bash
helm install external-dns bitnami/external-dns \
  --set provider=aws \
  --set domainFilters[0]=example.com \
  --set policy=sync \
  --set registry=txt \
  --set txtOwnerId=microservices-cluster
```

### ACM Certificate (Terraform)

```hcl
resource "aws_acm_certificate" "api" {
  domain_name               = "api.example.com"
  subject_alternative_names = ["*.example.com"]
  validation_method         = "DNS"
  lifecycle { create_before_destroy = true }
}

resource "aws_route53_record" "api" {
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "A"
  alias {
    name                   = data.aws_lb.ingress.dns_name
    zone_id                = data.aws_lb.ingress.zone_id
    evaluate_target_health = true
  }
}
```

---

## 18. Disaster Recovery

### Velero Backup

```bash
helm install velero vmware-tanzu/velero \
  --namespace velero --create-namespace \
  --set configuration.provider=aws \
  --set configuration.backupStorageLocation.bucket=microservices-velero-backups \
  --set configuration.backupStorageLocation.config.region=us-east-1 \
  --set initContainers[0].name=velero-plugin-for-aws \
  --set initContainers[0].image=velero/velero-plugin-for-aws:v1.8.0
```

### Scheduled Backup

```yaml
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: daily-backup
  namespace: velero
spec:
  schedule: "0 2 * * *"
  template:
    includedNamespaces: ["default", "production"]
    storageLocation: default
    ttl: 720h0m0s
```

### Multi-Region Strategy

- **Active-Passive**: Primary in us-east-1, standby EKS cluster in us-west-2
- **Data replication**: RDS cross-region read replicas, S3 cross-region replication
- **DNS failover**: Route53 health checks with failover routing policy
- **RPO**: < 5 minutes | **RTO**: < 30 minutes

---

## Summary

This guide provides a production-ready blueprint for deploying 20+ microservices on EKS. Key principles:

1. **Infrastructure as Code** — All resources managed via Terraform
2. **Least Privilege** — IRSA for per-service AWS access
3. **Defense in Depth** — Network policies, RBAC, pod security standards
4. **Observability** — Prometheus metrics, Grafana dashboards, alerting
5. **Resilience** — HPA, PDB, multi-AZ, Velero backups, DR strategy
