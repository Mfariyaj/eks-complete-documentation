# ExamOnline Milan (eu-south-1) — EKS Infrastructure Documentation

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
                    │                    AWS eu-south-1                        │
                    │                                                         │
  Users ──────────►│  CloudFront (Static)    ALB (API/ArgoCD/Grafana)        │
                    │       │                      │                          │
                    │       ▼                      ▼                          │
                    │  S3 Buckets          EKS Cluster (Private)              │
                    │                      ┌──────────────────┐              │
                    │                      │ optixapi (2 pods) │              │
                    │                      │ optixapi-cron (1) │              │
                    │                      │ argocd            │              │
                    │                      │ monitoring        │              │
                    │                      │ kube-system       │              │
                    │                      └────────┬─────────┘              │
                    │                               │                         │
                    │                               ▼                         │
                    │                      Aurora MySQL Serverless v2          │
                    └─────────────────────────────────────────────────────────┘
```

### Accounts

| Account | ID | Purpose |
|---------|-----|---------|
| Dev/Build | 779846784436 | CodeBuild, CodePipeline, ECR images |
| Prod | 339712745663 | EKS, RDS, Secrets, KMS, S3, CloudFront |

---

## EKS Cluster

| Property | Value |
|----------|-------|
| Cluster Name | eks-prod-eu-south-1 |
| Version | 1.33 |
| API Endpoint | Private only |
| VPC | vpc-01068e022aeb15982 |
| Public Subnets | subnet-0c22ac697211ef42c, subnet-06a3897f80f2f6382 |
| Private Subnets | subnet-02cd17c02bf25b264, subnet-0f9dfb95f36771389 |
| Cluster SG | sg-0722a4067e225713e |
| OIDC Provider ID | 722F6B90D20771A09396286D74BCBA75 |

### EKS Addons

| Addon | Purpose |
|-------|---------|
| aws-ebs-csi-driver | Persistent volume provisioning (gp3) |
| coredns | Cluster DNS |
| kube-proxy | Network proxy |
| vpc-cni | Pod networking |
| amazon-cloudwatch-observability | Container Insights metrics & logs |

### Node Groups

| Type | Instance | Count | Purpose |
|------|----------|-------|---------|
| Managed Node Group | c5a.2xlarge | 1 | Main workloads |
| Karpenter | t3.small, t3a.medium | Dynamic | Lightweight pods |

---

## Networking & Ingress

### How Traffic Flows

```
Internet → ALB (public subnets) → Target Groups → Pods (private subnets)
```

### ALB Configuration

| Property | Value |
|----------|-------|
| Name | ekscluster-prod-milan-alb |
| DNS | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| Scheme | internet-facing |
| Subnets | Public (subnet-0c22ac697211ef42c, subnet-06a3897f80f2f6382) |
| Certificate | arn:aws:acm:eu-south-1:339712745663:certificate/22b0078f-e945-45c9-ad33-eeb14dabb19c |
| SSL Policy | ELBSecurityPolicy-TLS13-1-2-2021-06 |

### Ingress Rules (Host-Based Routing)

| Host | Backend Service | Port | Namespace |
|------|----------------|------|-----------|
| eu-api.hostexam.net | optixapi | 3001 | optixapi |
| eu-argocd.hostexam.net | argocd-server | 443 | argocd |
| eu-grafana.hostexam.net | kube-prometheus-stack-grafana | 80 | monitoring |

### How Ingress Works

1. AWS Load Balancer Controller watches `Ingress` resources in Kubernetes
2. When an Ingress is created with `ingressClassName: alb`, the controller creates/updates ALB rules
3. The `alb.ingress.kubernetes.io/group.name: prod-milan` annotation groups multiple ingresses into one ALB
4. Host-based routing directs traffic to the correct service based on the `Host` header
5. Target type is `ip` — ALB routes directly to pod IPs (no NodePort needed)

### Ingress YAML Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: optixapi
  namespace: optixapi
  annotations:
    alb.ingress.kubernetes.io/group.name: prod-milan
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:eu-south-1:339712745663:certificate/22b0078f-e945-45c9-ad33-eeb14dabb19c
    alb.ingress.kubernetes.io/subnets: subnet-0c22ac697211ef42c, subnet-06a3897f80f2f6382
spec:
  ingressClassName: alb
  rules:
  - host: eu-api.hostexam.net
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: optixapi
            port:
              number: 3001
```

---

## Application Deployment Flow

### How the App Runs

```
Pod Startup:
1. Container starts
2. Secrets CSI Driver mounts secrets from AWS Secrets Manager → /usr/src/app/dist/apps/api/secrets/env
3. Entrypoint script reads secrets file → creates /usr/src/app/.env
4. TypeORM migration runs (checks/creates DB tables)
5. Node.js application starts on port 3001
6. Readiness probe passes → pod receives traffic
```

### Pod Architecture

```
┌─────────────────────────────────────────────┐
│ Pod: optixapi                                │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ Container: optixapi                    │  │
│  │ Image: 779846784436.dkr.ecr.ap-south-1 │  │
│  │         .amazonaws.com/optixapi:tag    │  │
│  │ Port: 3001                             │  │
│  │ Probes: /api/hello (liveness/readiness)│  │
│  └────────────────────────────────────────┘  │
│                                              │
│  Volumes:                                    │
│  - secrets-store-inline (CSI, read-only)     │
│                                              │
│  Service Account: optixapi-prod-sa           │
│  (IRSA → optix_api_prod_service_account_     │
│   role_eu)                                   │
└─────────────────────────────────────────────┘
```

### Argo Rollouts

Applications use **Argo Rollouts** instead of standard Deployments for advanced deployment strategies:

```bash
kubectl get rollouts -n optixapi
# NAME            DESIRED   CURRENT   UP-TO-DATE   AVAILABLE
# optixapi        2         2         2            2
# optixapi-cron   1         1         1            1
```

---

## Secrets Management

### How Secrets Are Delivered to Pods

```
AWS Secrets Manager → Secrets Store CSI Driver → Volume Mount → Pod
```

1. **SecretProviderClass** defines which secret to fetch and from which region
2. **CSI Driver** mounts the secret as a file inside the pod
3. **Entrypoint script** reads the file and creates `.env`

### SecretProviderClass Example

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: optixapi
  namespace: optixapi
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "optixapi-eu-south-1-secrets"
        objectType: "secretsmanager"
        region: "eu-south-1"
        objectAlias: "env"
```

### Active Secrets (eu-south-1)

| Secret Name | Application |
|-------------|-------------|
| optixapi-eu-south-1-secrets | optixapi, optixapi-cron |
| examapp-eu-south-1-secrets | examapp frontend |
| optix-eu-south-1-secrets | optix (admin) frontend |
| paas-eu-south-1-secrets | paas frontend |
| proctor-eu-south-1-secrets | proctor frontend |
| registration-eu-south-1-secrets | registration frontend |

---

## Autoscaling (Karpenter)

### Overview

Karpenter v0.37 dynamically provisions EC2 nodes based on pending pod requirements.

| Component | Value |
|-----------|-------|
| Controller Role | KarpenterControllerRole-eks-prod-eu-south-1 |
| Node Role | KarpenterNodeRole-eks-prod-eu-south-1 |
| Status | Active (1 replica) |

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
        karpenter.sh/discovery: eks-prod-eu-south-1
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: eks-prod-eu-south-1
  role: KarpenterNodeRole-eks-prod-eu-south-1
```

### Enable/Disable Karpenter

```bash
# Enable
kubectl scale deployment karpenter -n kube-system --replicas=1

# Disable
kubectl scale deployment karpenter -n kube-system --replicas=0
```

---

## Monitoring & Alerting

### Stack Components

| Component | Replicas | Purpose |
|-----------|----------|---------|
| Prometheus | 2 | Metrics collection & storage (15d retention) |
| Grafana | 1 | Dashboards & visualization |
| Alertmanager | 1 | Alert routing |
| Node Exporter | 3 (DaemonSet) | Node-level metrics |
| kube-state-metrics | 1 | Kubernetes object metrics |
| CloudWatch Agent | 3 (DaemonSet) | Container Insights |
| Fluent Bit | 3 (DaemonSet) | Log forwarding |

### Access

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | https://eu-grafana.hostexam.net | admin / Admin@Milan123 |
| Prometheus | Internal (port 9090) | - |
| Alertmanager | Internal (port 9093) | - |

### CloudWatch Alarms

| Alarm | Condition | Action |
|-------|-----------|--------|
| Milan-Pod-Restart-High | Pod restarts > 3 in 5 min | SNS email |
| Milan-Pod-Running-Low | Running pods in optixapi < 3 | SNS email |
| Milan-Aurora-ACU-Spike-Above-20 | DB ACU > 20 for 10 min | SNS email |
| Milan-Node-Not-Ready | Node not ready for 10 min | SNS email |

### Grafana Alert Rules

| Rule | Condition |
|------|-----------|
| Pod Not Running Status Alert | Pod phase != Running |
| Pod Status Alerts (Failed, Unknown) | Pod in Failed/Pending/Unknown |
| Pod Status Alerts (Crash Image Pull Error) | CrashLoopBackOff or ImagePullBackOff |
| Pod Status Alerts (OOMKilled) | Container OOMKilled |

### Alert Flow

```
Prometheus scrapes metrics → Grafana evaluates alert rules → Alertmanager routes →
SNS (ExamOnline-Milan_Alert) → Email (fariyajn@cloudthat.com, shakti@cloudthat.com)
```

---

## CI/CD Pipeline

### Pipeline Architecture

```
CodeCommit/Bitbucket → CodePipeline → CodeBuild → ECR (image) → ArgoCD (deploy)
```

### Pipeline Stages

```
Source → Build → Approval-UAT → Deploy-UAT → Approval-Prod → Deploy-Prod → Approval-Milan → Deploy-Milan
```

### Static Frontend Pipelines

| Pipeline | S3 Bucket | CloudFront |
|----------|-----------|------------|
| examapp-application-static | examapp-static-prod-milan | E351OVFFBTDYDJ |
| optix-application-static | optix-static-prod-milan | E271VEGHBCX1HL |
| paas-application-static | paas-static-prod-milan | E3SR00UQFKBBMB |
| proctor-application-static | proctor-static-prod-milan | EJHN587I3O89N |
| registration-application-static | registration-static-prod-milan | EX67L2BD2B59A |

### API Pipeline

| Pipeline | Helm Chart | Values File |
|----------|-----------|-------------|
| optixapi | optix-api, optix-api-cron | milan-values.yaml |

### Cross-Account Image Pull

ECR images are in the Dev account (779846784436, ap-south-1). Prod account nodes pull via ECR repository policy:

```json
{
  "Principal": {
    "AWS": [
      "arn:aws:iam::779846784436:root",
      "arn:aws:iam::339712745663:role/AmazonEKSSelfManagedNodeRole",
      "arn:aws:iam::339712745663:role/KarpenterNodeRole-eks-prod-ap-south-1",
      "arn:aws:iam::339712745663:role/KarpenterNodeRole-eks-prod-eu-south-1"
    ]
  }
}
```

---

## ArgoCD GitOps

### Access

| Property | Value |
|----------|-------|
| URL | https://eu-argocd.hostexam.net |
| Username | admin |
| Password | Admin@Milan123 |

### Applications

| App | Repo Path | Values File | Namespace |
|-----|-----------|-------------|-----------|
| milan-app-of-apps | argocd-manifests/argo-app-of-apps | - | argocd |
| optixapi | optix-api | milan-values.yaml | optixapi |
| optixapi-cron | optix-api-cron | milan-values.yaml | optixapi |

### GitOps Repository

```
git@bitbucket.org:dbsexam/examonline-gitops-repo.git (branch: main)

├── argocd-manifests/
│   └── argo-app-of-apps/
│       ├── optixapi.yaml
│       └── optixapi-cron.yaml
├── optix-api/
│   ├── Chart.yaml
│   ├── templates/
│   └── milan-values.yaml
└── optix-api-cron/
    ├── Chart.yaml
    ├── templates/
    └── milan-values.yaml
```

### How Deployment Works

1. Pipeline updates image tag in `milan-values.yaml`
2. ArgoCD detects change (OutOfSync)
3. ArgoCD syncs → Helm template rendered → Rollout updated
4. Argo Rollouts performs rolling update
5. New pods start, pass health checks, old pods terminate

---

## Database

| Property | Value |
|----------|-------|
| Engine | Aurora MySQL Serverless v2 |
| Cluster | examonline-db-prod-cluster-milan |
| Writer | examonline-db-prod-cluster-milan.cluster-cr0ic44q06to.eu-south-1.rds.amazonaws.com |
| Reader | examonline-db-prod-cluster-milan.cluster-ro-cr0ic44q06to.eu-south-1.rds.amazonaws.com |
| Database | baseprodexamonline |
| App User | db_appuser_GDn63ck |
| Port | 3306 |
| ACU Range | 0.5 — 200 |
| Tables | 142 |

### Connection Flow

```
Pod → .env (DATABASE_HOST) → Aurora Writer Endpoint → MySQL 3306
```

---

## S3 & CloudFront

### Buckets

| App | S3 Bucket | CloudFront | Domain |
|-----|-----------|------------|--------|
| examapp | examapp-static-prod-milan | E351OVFFBTDYDJ | eu-exam.hostexam.net |
| optix | optix-static-prod-milan | E271VEGHBCX1HL | eu-admin.hostexam.net |
| paas | paas-static-prod-milan | E3SR00UQFKBBMB | eu-paas.hostexam.net |
| proctor | proctor-static-prod-milan | EJHN587I3O89N | eu-proctor.hostexam.net |
| registration | registration-static-prod-milan | EX67L2BD2B59A | eu-reg.hostexam.net |
| media | optixmedia-milan | E1XNURGM4HTN3V | d1a4h8xyx80h54.cloudfront.net |
| open media | optixopenmedia-milan | - | Direct S3 access |
| prev deploy | static-website-prod-previous-deployment-milan | - | Rollback storage |

### CORS Configuration (optixmedia-milan)

Allowed origins include all Milan frontend domains (eu-admin, eu-exam, eu-proctor, eu-reg, eu-paas, eu-api).

---

## IAM Roles & IRSA

### IRSA (IAM Roles for Service Accounts)

| Service Account | IAM Role | Purpose |
|----------------|----------|---------|
| optixapi-prod-sa | optix_api_prod_service_account_role_eu | App S3/SES/IVS access |
| kube-prometheus-stack-grafana | GrafanaAlertRole-Milan | SNS publish for alerts |
| ebs-csi-controller-sa | EBS-CSI-Driver-Role_eu | EBS volume management |
| aws-load-balancer-controller | AWSLoadBalancerControllerRole-Milan | ALB management |
| karpenter | KarpenterControllerRole-eks-prod-eu-south-1 | Node provisioning |
| cloudwatch-agent | CloudWatchAgentRole-eks-prod-eu-south-1 | Metrics/logs to CloudWatch |

### How IRSA Works

```
1. Service Account annotated with IAM role ARN
2. EKS OIDC provider validates the SA token
3. Pod assumes the IAM role via STS
4. AWS SDK in the pod uses temporary credentials
```

---

## Troubleshooting

### Pod Not Starting

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --previous
```

### Image Pull Errors

- Check ECR repository policy includes the node role
- Verify cross-account pull permissions
- Check if image tag exists: `aws ecr describe-images --repository-name <repo> --image-ids imageTag=<tag> --region ap-south-1 --registry-id 779846784436`

### Secrets Not Mounting

```bash
kubectl describe pod <pod-name> -n <namespace> | grep -A5 "Events"
# Look for "FailedMount" errors
# Verify SecretProviderClass exists and IRSA role has secretsmanager:GetSecretValue
```

### ALB Not Routing

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
# Check for "FailedBuildModel" events
# Verify ALB controller has required IAM permissions
```

### Database Connection Issues

```bash
# Test from inside a pod
kubectl exec <pod> -n optixapi -- sh -c 'node -e "require(\"dotenv\").config();const m=require(\"mysql2/promise\");(async()=>{const c=await m.createConnection({host:process.env.DATABASE_HOST,user:process.env.DATABASE_USERNAME,password:process.env.DATABASE_PASSWORD,database:process.env.DATABASE_DATABASE,port:3306});const [r]=await c.query(\"SELECT 1\");console.log(\"OK\");await c.end();})()"'
```

### Karpenter Node Issues

```bash
kubectl get nodeclaims
kubectl describe nodeclaim <name>
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter --tail=50
```

---

## Runbook Commands

### Daily Health Check

```bash
kubectl get nodes
kubectl get pods -A | grep -v Running | grep -v Completed
kubectl top nodes
kubectl top pods -n optixapi
aws cloudwatch describe-alarms --region eu-south-1 --query 'MetricAlarms[?StateValue==`ALARM`].AlarmName'
```

### Restart Application

```bash
kubectl rollout restart rollout optixapi -n optixapi
kubectl rollout restart rollout optixapi-cron -n optixapi
```

### Scale Application

```bash
# Scale optixapi to 3 replicas
kubectl patch rollout optixapi -n optixapi --type merge -p '{"spec":{"replicas":3}}'
```

### View Logs

```bash
kubectl logs -n optixapi -l app=optixapi --tail=100 -f
kubectl logs -n optixapi -l app=optixapi-cron --tail=100 -f
```

### Force ArgoCD Sync

```bash
kubectl patch application optixapi -n argocd --type merge -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{"revision":"HEAD"}}}'
```

### Bastion Access

```
Host: ip-10-5-1-11
Region: eu-south-1
Account: 339712745663
Role: SSM-Admin-Role
Access: AWS Console → Systems Manager → Session Manager
```

---

## DNS Records

| DNS Name | Type | Target |
|----------|------|--------|
| eu-api.hostexam.net | CNAME | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| eu-admin.hostexam.net | CNAME | d1govjxb8ovbx3.cloudfront.net |
| eu-exam.hostexam.net | CNAME | d35y3my5fhifqt.cloudfront.net |
| eu-paas.hostexam.net | CNAME | dzrp75l8g47oa.cloudfront.net |
| eu-proctor.hostexam.net | CNAME | d29b9nbjnh678k.cloudfront.net |
| eu-reg.hostexam.net | CNAME | d3vdqtexyficwh.cloudfront.net |
| eu-argocd.hostexam.net | CNAME | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| eu-grafana.hostexam.net | CNAME | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
