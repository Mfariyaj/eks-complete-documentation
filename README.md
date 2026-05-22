# EKS Complete Documentation

A comprehensive collection of guides for deploying, managing, and monitoring microservices on AWS EKS. Covers infrastructure provisioning, CI/CD pipelines, service mesh, GitOps, and observability.

## 📁 Documentation Index

| # | File | Description |
|---|------|-------------|
| 1 | [eks-microservices-complete-guide.md](eks-microservices-complete-guide.md) | **Main Guide** — Deploy 20+ microservices on EKS from scratch. Covers Terraform, Ansible, Docker, EKS, Helm, Ingress, IRSA, Secrets, Autoscaling, Storage, Security, DR |
| 2 | [ci-cd-pipelines-guide.md](ci-cd-pipelines-guide.md) | **CI/CD Pipelines** — Complete setup for Jenkins, GitHub Actions, GitLab CI/CD, and AWS CodePipeline with comparison table |
| 3 | [istio-network-policies-guide.md](istio-network-policies-guide.md) | **Service Mesh & Network Security** — Istio (mTLS, traffic management, AuthorizationPolicy), Kubernetes Network Policies, Calico vs Cilium |
| 4 | [argocd-splunk-observability-guide.md](argocd-splunk-observability-guide.md) | **GitOps & Observability** — ArgoCD (App of Apps, ApplicationSets, multi-env), Splunk, Grafana Loki, alerting |
| 5 | [milan-eks-documentation-public.md](milan-eks-documentation-public.md) | **Production Reference** — Real-world multi-region EKS deployment documentation (sanitized) |
| 6 | [blog-replicating-aws-infra-across-regions.md](blog-replicating-aws-infra-across-regions.md) | **Blog Post** — Multi-region infrastructure replication guide (~980 words) |
| 7 | [milan-demo-commands.md](milan-demo-commands.md) | **Runbook** — kubectl/AWS CLI commands for daily operations and demos |
| 8 | [milan-access-details.md](milan-access-details.md) | **Access Details** — URLs, credentials, DNS records (internal use) |
| 9 | [milan-eks-documentation.md](milan-eks-documentation.md) | **Internal Doc** — Full infrastructure details with actual resource names (private) |

## 🚀 Quick Start — Step-by-Step Order

Follow these guides in order for a fresh deployment:

### Phase 1: Infrastructure
1. **Terraform** → Provision VPC, EKS, RDS, S3, KMS (`eks-microservices-complete-guide.md` §4)
2. **Ansible** → Configure bastion, install tools (`eks-microservices-complete-guide.md` §5)
3. **EKS Addons** → Install EBS CSI, VPC CNI, CoreDNS (`eks-microservices-complete-guide.md` §7)

### Phase 2: Platform Setup
4. **Storage** → Create gp3 StorageClass (`eks-microservices-complete-guide.md` §13)
5. **IRSA** → Create IAM roles for service accounts (`eks-microservices-complete-guide.md` §10)
6. **Secrets** → Install CSI Driver + AWS Provider (`eks-microservices-complete-guide.md` §11)
7. **Ingress** → Install ALB Controller, configure routing (`eks-microservices-complete-guide.md` §9)
8. **Autoscaling** → Set up Karpenter or Cluster Autoscaler (`eks-microservices-complete-guide.md` §12)

### Phase 3: Deployment
9. **Docker** → Build container images (`eks-microservices-complete-guide.md` §6)
10. **Helm Charts** → Create charts for each service (`eks-microservices-complete-guide.md` §8)
11. **ArgoCD** → Install and configure GitOps (`argocd-splunk-observability-guide.md` §1)
12. **CI/CD** → Set up pipeline (choose one from `ci-cd-pipelines-guide.md`)

### Phase 4: Security & Networking
13. **Network Policies** → Isolate namespaces (`istio-network-policies-guide.md` §2)
14. **Istio** (optional) → Service mesh for mTLS, traffic management (`istio-network-policies-guide.md` §1)

### Phase 5: Observability
15. **Prometheus + Grafana** → Metrics and dashboards (`eks-microservices-complete-guide.md` §14)
16. **Splunk/Loki** → Centralized logging (`argocd-splunk-observability-guide.md` §2)
17. **Alerts** → Configure CloudWatch + Grafana alerts (`argocd-splunk-observability-guide.md` §2)

### Phase 6: Production Readiness
18. **DNS + Certificates** → Route53, ACM (`eks-microservices-complete-guide.md` §17)
19. **DR** → Velero backups, multi-region (`eks-microservices-complete-guide.md` §18)
20. **Security Hardening** → Pod Security, RBAC, OPA (`eks-microservices-complete-guide.md` §15)

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Production Architecture                       │
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────────────┐  │
│  │ Route53  │───►│CloudFront│───►│ S3 (Static Frontends)        │  │
│  └──────────┘    └──────────┘    └──────────────────────────────┘  │
│       │                                                             │
│       ▼                                                             │
│  ┌──────────┐    ┌──────────────────────────────────────────────┐  │
│  │   ALB    │───►│           EKS Cluster                         │  │
│  └──────────┘    │                                               │  │
│                  │  ┌─────────┐ ┌─────────┐ ┌─────────────────┐ │  │
│                  │  │API GW   │ │User Svc │ │Order Svc        │ │  │
│                  │  └─────────┘ └─────────┘ └─────────────────┘ │  │
│                  │  ┌─────────┐ ┌─────────┐ ┌─────────────────┐ │  │
│                  │  │Payment  │ │Notif Svc│ │Cron/Scheduler   │ │  │
│                  │  └─────────┘ └─────────┘ └─────────────────┘ │  │
│                  │  ┌─────────┐ ┌─────────┐ ┌─────────────────┐ │  │
│                  │  │ArgoCD   │ │Grafana  │ │Prometheus       │ │  │
│                  │  └─────────┘ └─────────┘ └─────────────────┘ │  │
│                  └──────────────────────┬────────────────────────┘  │
│                                         │                           │
│                                         ▼                           │
│                  ┌──────────────────────────────────────────────┐   │
│                  │  Aurora MySQL / RDS (Private Subnets)         │   │
│                  └──────────────────────────────────────────────┘   │
│                                                                     │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Supporting Services                                             │ │
│  │ • Secrets Manager  • KMS  • ECR  • CloudWatch  • SNS          │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

## 🛠️ Tools Required

| Tool | Version | Purpose |
|------|---------|---------|
| terraform | >= 1.5 | Infrastructure provisioning |
| ansible | >= 2.14 | Configuration management |
| kubectl | >= 1.28 | Kubernetes CLI |
| helm | >= 3.12 | Package manager for K8s |
| docker | >= 24.0 | Container builds |
| aws-cli | >= 2.13 | AWS operations |
| argocd-cli | >= 2.8 | ArgoCD operations |
| istioctl | >= 1.20 | Istio management (optional) |

## 📋 Checklist — Fresh Deployment

- [ ] AWS accounts created (Dev + Prod)
- [ ] Terraform state bucket created
- [ ] VPC + subnets provisioned
- [ ] EKS cluster created
- [ ] Node group / Karpenter configured
- [ ] EKS addons installed (EBS CSI, VPC CNI, CoreDNS)
- [ ] ALB Controller installed
- [ ] Secrets Store CSI Driver installed
- [ ] IRSA roles created for each service
- [ ] Secrets created in Secrets Manager
- [ ] ECR repositories created
- [ ] Docker images built and pushed
- [ ] Helm charts created
- [ ] ArgoCD installed and configured
- [ ] CI/CD pipeline set up
- [ ] Ingress rules configured
- [ ] DNS records created
- [ ] ACM certificates provisioned
- [ ] Prometheus + Grafana installed
- [ ] Alert rules configured
- [ ] Network Policies applied
- [ ] Karpenter NodePool configured
- [ ] Velero backup configured
- [ ] Load testing completed
- [ ] Security audit passed

## 📝 License

This documentation is for internal and educational use.
