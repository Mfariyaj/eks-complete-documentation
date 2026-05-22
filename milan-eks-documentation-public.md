# Multi-Region EKS Production Infrastructure — Complete Documentation

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [EKS Cluster](#eks-cluster)
3. [Networking & Ingress](#networking--ingress)
4. [Application Deployment Flow](#application-deployment-flow)
5. [Secrets Management](#secrets-management)
6. [Autoscaling (Karpenter)](#autoscaling-karpenter)
7. [Monitoring & Alerting](#monitoring--alerting)
8. [CI/CD Pipeline](#cicd-pipeline)
9. [ArgoCD GitOps](#argocd-gitops)
10. [Database](#database)
11. [S3 & CloudFront](#s3--cloudfront)
12. [IAM Roles & IRSA](#iam-roles--irsa)
13. [Troubleshooting](#troubleshooting)
14. [Runbook Commands](#runbook-commands)

---

## Architecture Overview

```
                    ┌─────────────────────────────────────────────────────────┐
                    │                 AWS Target Region                        │
                    │                                                         │
  Users ──────────►│  CloudFront (Static)    ALB (API/ArgoCD/Grafana)        │
                    │       │                      │                          │
                    │       ▼                      ▼                          │
                    │  S3 Buckets          EKS Cluster (Private)              │
                    │                      ┌──────────────────┐              │
                    │                      │ api-service (2)   │              │
                    │                      │ cron-service (1)  │              │
                    │                      │ argocd            │              │
                    │                      │ monitoring        │              │
                    │                      │ kube-system       │              │
                    │                      └────────┬─────────┘              │
                    │                               │                         │
                    │                               ▼                         │
                    │                      Aurora MySQL Serverless v2          │
                    └─────────────────────────────────────────────────────────┘
```

### Account Structure

| Account | Purpose |
|---------|---------|
| Dev/Build Account | CodeBuild, CodePipeline, ECR container images |
| Prod Account | EKS, RDS, Secrets Manager, KMS, S3, CloudFront |

---

## EKS Cluster

| Property | Value |
|----------|-------|
| Version | 1.33 |
| API Endpoint | Private only (public disabled) |
| Node Group | Managed (c5a.2xlarge) + Karpenter (dynamic) |
| Networking | Private subnets for nodes, public subnets for ALB |

### EKS Addons

| Addon | Purpose |
|-------|---------|
| aws-ebs-csi-driver | Persistent volume provisioning (gp3 StorageClass) |
| coredns | Cluster DNS resolution |
| kube-proxy | Network proxy on each node |
| vpc-cni | Pod networking (ENI-based) |
| amazon-cloudwatch-observability | Container Insights metrics & log forwarding |

### Installed via Helm

| Component | Namespace | Purpose |
|-----------|-----------|---------|
| AWS Load Balancer Controller | kube-system | ALB ingress management |
| Secrets Store CSI Driver + AWS Provider | kube-system | Mount secrets from Secrets Manager |
| Metrics Server | kube-system | Resource metrics for HPA |
| ArgoCD | argocd | GitOps continuous deployment |
| Argo Rollouts | argo-rollouts | Advanced deployment strategies |
| Karpenter | kube-system | Dynamic node autoscaling |
| kube-prometheus-stack | monitoring | Prometheus, Grafana, Alertmanager |

---

## Networking & Ingress

### Traffic Flow

```
Internet → ALB (public subnets) → Target Groups (IP mode) → Pods (private subnets)
```

### ALB Configuration

- **Scheme:** internet-facing
- **Target Type:** IP (routes directly to pod IPs)
- **SSL:** ACM certificate with TLS 1.3
- **Default Action:** 404 fixed response (only matched hosts get traffic)
- **HTTP → HTTPS:** Automatic 301 redirect

### Ingress Rules (Host-Based Routing)

| Host | Backend Service | Port |
|------|----------------|------|
| api.example.com | api-service | 3001 |
| argocd.example.com | argocd-server | 443 |
| grafana.example.com | grafana | 80 |

### How Ingress Works

1. AWS Load Balancer Controller watches `Ingress` resources in Kubernetes
2. Ingresses with `ingressClassName: alb` are processed by the controller
3. The `group.name` annotation groups multiple ingresses into a single ALB
4. Host-based routing directs traffic to the correct service based on the `Host` header
5. Target type `ip` means ALB routes directly to pod IPs (no NodePort needed)

### Ingress YAML Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
  namespace: app
  annotations:
    alb.ingress.kubernetes.io/group.name: prod-cluster
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:REGION:ACCOUNT:certificate/CERT-ID
    alb.ingress.kubernetes.io/subnets: subnet-xxx, subnet-yyy
    alb.ingress.kubernetes.io/ssl-redirect: "443"
spec:
  ingressClassName: alb
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 3001
```

---

## Application Deployment Flow

### Pod Startup Sequence

```
1. Container starts
2. Secrets CSI Driver mounts secrets from AWS Secrets Manager
3. Entrypoint script reads secrets → creates .env file
4. Database migration runs (TypeORM migration:run)
5. Application starts on configured port
6. Readiness probe passes → pod receives traffic
```

### Pod Architecture

```
┌─────────────────────────────────────────────┐
│ Pod                                          │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ Container                              │  │
│  │ Image: ECR cross-account pull          │  │
│  │ Port: 3001                             │  │
│  │ Probes: HTTP GET /api/hello            │  │
│  │   - liveness (initialDelay: 300s)      │  │
│  │   - readiness (initialDelay: 300s)     │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  Volumes:                                    │
│  - secrets-store-inline (CSI, read-only)     │
│                                              │
│  Service Account: app-sa (IRSA-enabled)      │
└─────────────────────────────────────────────┘
```

### Argo Rollouts

Applications use **Argo Rollouts** instead of standard Deployments:

- Supports canary and blue-green strategies
- Integrated with ALB for traffic shifting
- Automatic rollback on failed health checks

```bash
kubectl get rollouts -n app
```

---

## Secrets Management

### Flow

```
AWS Secrets Manager → Secrets Store CSI Driver → Volume Mount → Pod → .env file
```

### How It Works

1. **SecretProviderClass** defines which secret to fetch and from which region
2. **CSI Driver** authenticates via IRSA and fetches the secret
3. Secret is mounted as a file inside the pod at a specified path
4. Application entrypoint reads the file and sets environment variables

### SecretProviderClass Example

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: app-secrets
  namespace: app
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "app-region-secrets"
        objectType: "secretsmanager"
        region: "eu-south-1"
        objectAlias: "env"
```

### Security

- Secrets are never stored in Git or ConfigMaps
- IRSA ensures only authorized pods can access specific secrets
- Secrets are mounted read-only
- KMS encryption at rest in Secrets Manager

---

## Autoscaling (Karpenter)

### Overview

Karpenter v0.37 dynamically provisions right-sized EC2 nodes based on pending pod requirements.

### NodePool Configuration

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
      nodeClassRef:
        name: default
```

### EC2NodeClass Configuration

```yaml
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: AL2023
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: cluster-name
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: cluster-name
  role: KarpenterNodeRole-cluster-name
```

### Enable/Disable

```bash
# Enable Karpenter
kubectl scale deployment karpenter -n kube-system --replicas=1

# Disable Karpenter
kubectl scale deployment karpenter -n kube-system --replicas=0
```

### Important Notes

- Karpenter node role must be added to ECR repository policies for cross-account image pulls
- EKS access entry must exist for the Karpenter node role
- Nodes are automatically terminated when empty

---

## Monitoring & Alerting

### Stack Components

| Component | Replicas | Purpose |
|-----------|----------|---------|
| Prometheus | 2 | Metrics collection & storage (15d retention, gp3 PVC) |
| Grafana | 1 | Dashboards & visualization |
| Alertmanager | 1 | Alert routing & deduplication |
| Node Exporter | DaemonSet | Node-level metrics (CPU, memory, disk, network) |
| kube-state-metrics | 1 | Kubernetes object metrics (pods, deployments, nodes) |
| CloudWatch Agent | DaemonSet | Container Insights metrics |
| Fluent Bit | DaemonSet | Log forwarding to CloudWatch Logs |

### Dashboards

Custom "Cluster Overview" dashboard includes:
- Global CPU/RAM usage (real vs requests vs limits)
- Cluster CPU/Memory utilization gauges
- Node count, namespace count, running pod count
- Network traffic (RX/TX)
- Disk I/O
- CPU/Memory by namespace
- CoreDNS metrics
- Pod status alerts (Not Running, Failed, CrashLoop)

### CloudWatch Alarms

| Alarm | Condition | Evaluation |
|-------|-----------|------------|
| Pod-Restart-High | Pod restarts > 3 in 5 min | 1 period |
| Pod-Running-Low | Running pods < expected count | 2 periods |
| Aurora-ACU-Spike | DB ACU > 20 for 10 min | 2 periods |
| Node-Not-Ready | Node not ready for 10 min | 2 periods |

### Grafana Alert Rules

| Rule | Fires When |
|------|-----------|
| Pod Not Running | Pod phase != Running |
| Pod Failed/Unknown | Pod in Failed/Pending/Unknown state |
| CrashLoop/ImagePull | CrashLoopBackOff or ImagePullBackOff detected |
| OOMKilled | Container terminated with OOMKilled reason |

### Alert Flow

```
Prometheus → Grafana Alert Rules → Alertmanager → SNS Topic → Email
CloudWatch Metrics → CloudWatch Alarm → SNS Topic → Email
```

---

## CI/CD Pipeline

### Pipeline Architecture

```
Source (Git) → Build (CodeBuild) → Approval → Deploy (UAT) → Approval → Deploy (Prod) → Approval → Deploy (New Region)
```

### Static Frontend Pipeline

1. CodeBuild fetches secrets from Secrets Manager (region-specific)
2. Builds the frontend with environment-specific URLs
3. Deploys to S3 bucket
4. Invalidates CloudFront cache

### API Pipeline

1. CodeBuild builds Docker image → pushes to ECR
2. Updates Helm values file with new image tag
3. ArgoCD detects change → syncs to cluster

### Cross-Account Image Pull

ECR repository policy in the build account must include:
- Prod account managed node group role
- Prod account Karpenter node role (for each region)

```json
{
  "Principal": {
    "AWS": [
      "arn:aws:iam::PROD_ACCOUNT:role/ManagedNodeRole",
      "arn:aws:iam::PROD_ACCOUNT:role/KarpenterNodeRole-primary",
      "arn:aws:iam::PROD_ACCOUNT:role/KarpenterNodeRole-secondary"
    ]
  }
}
```

---

## ArgoCD GitOps

### How It Works

```
Developer pushes to Git → ArgoCD detects drift → Syncs manifests → Kubernetes applies changes
```

### Application Structure

| App | Pattern | Purpose |
|-----|---------|---------|
| app-of-apps | Parent | Manages all child applications |
| api-service | Child | Main API deployment |
| cron-service | Child | Scheduled job runner |

### Repository Structure

```
gitops-repo/
├── argocd-manifests/
│   └── argo-app-of-apps/
│       ├── api-service.yaml
│       └── cron-service.yaml
├── api-chart/
│   ├── Chart.yaml
│   ├── templates/
│   └── region-values.yaml
└── cron-chart/
    ├── Chart.yaml
    ├── templates/
    └── region-values.yaml
```

### Deployment Flow

1. Pipeline updates image tag in `region-values.yaml`
2. ArgoCD detects OutOfSync state
3. Manual or auto sync triggers Helm template rendering
4. Argo Rollouts performs rolling update
5. New pods start, pass health checks, old pods terminate

---

## Database

| Property | Value |
|----------|-------|
| Engine | Aurora MySQL Serverless v2 |
| Scaling | 0.5 — 200 ACU (auto) |
| Endpoints | Writer + Reader (separate DNS) |
| Port | 3306 |
| Encryption | KMS at rest, TLS in transit |

### Connection Flow

```
Pod → .env (DATABASE_HOST) → Aurora Writer Endpoint → MySQL 3306
```

### Migration

- TypeORM handles schema migrations automatically on pod startup
- First deployment creates all tables
- Subsequent deployments run pending migrations only

---

## S3 & CloudFront

### Static Frontend Hosting

```
User → CloudFront (edge cache) → S3 Bucket (origin)
```

Each frontend application has:
- Dedicated S3 bucket (static assets)
- CloudFront distribution (CDN, HTTPS, custom domain)
- Previous deployment bucket (rollback capability)

### Media Storage

- **Private media bucket** — accessed via signed CloudFront URLs
- **Public media bucket** — direct S3 access for public assets

### CORS Configuration

Media buckets must include all frontend domains in CORS AllowedOrigins to prevent browser blocking.

---

## IAM Roles & IRSA

### How IRSA Works

```
1. Service Account annotated with IAM role ARN
2. EKS OIDC provider validates the SA token
3. Pod assumes the IAM role via STS
4. AWS SDK uses temporary credentials (auto-rotated)
```

### Key Roles

| Service Account | Role Purpose |
|----------------|-------------|
| app-sa | S3 read/write, SES email, IVS streaming |
| grafana-sa | SNS publish for alert notifications |
| ebs-csi-controller-sa | EBS volume create/attach/delete |
| aws-load-balancer-controller | EC2, ELB, ACM operations |
| karpenter | EC2 instance launch/terminate |
| cloudwatch-agent | CloudWatch metrics/logs publish |

### Security Best Practices

- Each workload has its own IAM role (least privilege)
- No long-lived credentials in pods
- Credentials auto-rotate via STS
- OIDC condition restricts role to specific service account + namespace

---

## Troubleshooting

### Pod Not Starting

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

**Common causes:**
- ImagePullBackOff → ECR policy missing node role
- CrashLoopBackOff → App error or probe killing pod too early
- Pending → Insufficient resources or PVC not binding

### Image Pull Errors (403 Forbidden)

1. Check ECR repository policy includes the node's IAM role
2. For Karpenter nodes, ensure the Karpenter node role is in the policy
3. Verify image tag exists: `aws ecr describe-images --repository-name <repo> --image-ids imageTag=<tag>`

### Secrets Not Mounting

```bash
kubectl describe pod <pod> | grep -A5 "Events"
# Look for "FailedMount" or "CSI driver not found"
```

**Fix:** Ensure CSI driver DaemonSet is running on the node (check new Karpenter nodes)

### ALB Not Routing (404)

1. Check ingress group name matches existing ingresses
2. Verify ALB controller has required permissions
3. Check `kubectl describe ingress` for "FailedBuildModel" events
4. Add explicit subnet annotations if auto-discovery fails

### Liveness Probe Killing Pod

**Symptom:** Exit code 137, pod restarts during startup

**Fix:** Increase `initialDelaySeconds` to allow startup tasks (migrations) to complete

---

## Runbook Commands

### Daily Health Check

```bash
kubectl get nodes
kubectl top nodes
kubectl get pods -A | grep -v Running | grep -v Completed
kubectl top pods -n app
```

### View Application Logs

```bash
# Real-time logs
kubectl logs -n app -l app=api-service -f --tail=50

# Last hour errors
kubectl logs -n app -l app=api-service --since=1h | grep -i error
```

### Restart Application

```bash
kubectl rollout restart rollout api-service -n app
```

### Scale Application

```bash
kubectl patch rollout api-service -n app --type merge -p '{"spec":{"replicas":3}}'
```

### Check ArgoCD Sync

```bash
kubectl get applications -n argocd -o custom-columns="NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status"
```

### Test Alerts

```bash
# Trigger CloudWatch alarm manually
aws cloudwatch set-alarm-state --alarm-name "Pod-Restart-High" --state-value ALARM --state-reason "Test"

# Create a crashing pod to test Grafana alerts
kubectl run test-alert --image=busybox --restart=Always -n app -- sh -c "exit 1"
# Clean up after
kubectl delete pod test-alert -n app
```

### Bastion Access

Access the cluster via AWS Systems Manager Session Manager:
1. AWS Console → Systems Manager → Session Manager
2. Select the bastion instance
3. kubectl and helm are pre-installed
