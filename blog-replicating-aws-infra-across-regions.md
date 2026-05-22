# Replicating AWS Production Infrastructure Across Regions: A Complete Guide

**Author:** Fariyaj N  
**Date:** May 2026  
**Reading Time:** 5 min

---

## Introduction

When your application serves a global user base, running infrastructure in a single AWS region introduces latency and creates a single point of failure. Multi-region replication ensures low-latency access, disaster recovery, and compliance with data residency requirements.

In this blog, I'll walk through how we replicated a production Kubernetes-based application stack from **Mumbai (ap-south-1)** to **Milan (eu-south-1)** — covering networking, compute, database, CI/CD, and observability.

---

## Architecture Overview

Our production stack consists of:

- **Amazon EKS** — Kubernetes cluster running microservices
- **Amazon Aurora MySQL** — Serverless v2 database
- **Amazon S3 + CloudFront** — Static frontend hosting and media delivery
- **ArgoCD** — GitOps-based continuous deployment
- **Karpenter** — Autoscaling for Kubernetes nodes
- **Prometheus + Grafana** — Monitoring and alerting

---

## Step 1: Networking — VPC and Subnets

We created a mirrored VPC in the target region with the same CIDR structure:

- 2 public subnets (for ALB) across 2 Availability Zones
- 2 private subnets (for EKS nodes and RDS)
- NAT Gateway for outbound internet access from private subnets
- VPC endpoints for ECR, S3, and STS to reduce data transfer costs

---

## Step 2: EKS Cluster Setup

We deployed EKS v1.33 with a private-only API endpoint and a managed node group. Key addons installed:

- **EBS CSI Driver** — persistent volume provisioning via gp3 StorageClass
- **AWS Load Balancer Controller** — ALB-based ingress routing with host-based rules
- **Secrets Store CSI Driver** — mounts secrets from AWS Secrets Manager directly into pods
- **CoreDNS, kube-proxy, VPC CNI** — core cluster networking
- **Metrics Server** — resource metrics for HPA

Access to the cluster is managed via IAM roles and IRSA (IAM Roles for Service Accounts), ensuring each workload has least-privilege access.

---

## Step 3: Database Replication

We deployed **Aurora MySQL Serverless v2** in the target region with:

- Writer + Reader endpoints for read/write splitting
- Auto-scaling capacity from 0.5 to 200 ACU
- A dedicated application user with restricted DML permissions
- Schema migration triggered automatically on first application deployment via TypeORM

---

## Step 4: CI/CD Pipeline Extension

Rather than building separate pipelines, we extended existing AWS CodePipeline with additional stages:

**Source → Build → UAT Deploy → Prod Deploy → New Region Approval → New Region Deploy**

Key design decisions:
- Manual approval gate before deploying to the new region
- Shared build artifacts — same container image deployed to both regions
- Region-specific environment variables (S3 bucket, CloudFront ID, Secrets Manager ID) injected at deploy time
- Static frontends built with region-specific API URLs and deployed to separate S3 buckets

---

## Step 5: GitOps with ArgoCD

ArgoCD manages application deployments via a Git repository. We configured:

- A parent **app-of-apps** pattern managing all workloads in the new region
- Separate Helm values files (`milan-values.yaml`) for region-specific configuration
- Auto-sync disabled for controlled, manual rollouts during initial stabilization
- Argo Rollouts for canary/blue-green deployment strategies

---

## Step 6: Observability Stack

We deployed a complete monitoring stack mirroring the primary region:

**Prometheus + Grafana:**
- Prometheus (2 replicas) with 15-day retention on gp3 persistent volumes
- Grafana with custom dashboards — cluster CPU/memory, pod status, network I/O, disk I/O
- Alertmanager with email notifications for critical alerts
- Node Exporter and kube-state-metrics for infrastructure and workload metrics

**CloudWatch Container Insights:**
- Amazon CloudWatch Observability addon for pod-level metrics
- CloudWatch alarms for pod restart spikes, pod count drops, node failures, and Aurora ACU spikes
- SNS topic with email subscriptions for operations team notifications

**Alert Rules Configured:**
- Pod Not Running
- Pod CrashLoopBackOff / ImagePullBackOff
- Pod OOMKilled
- Pod Failed/Unknown status

---

## Step 7: Autoscaling with Karpenter

Karpenter v0.37 was deployed for dynamic, just-in-time node provisioning:

- **NodePool** — on-demand AMD64 instances, no specific instance type restriction
- **EC2NodeClass** — AL2023 AMI, private subnets, cluster security group
- Initially scaled to zero replicas, enabled once applications stabilize
- EKS access entry created for the Karpenter node role

---

## Challenges & Lessons Learned

| Challenge | Solution |
|-----------|----------|
| IRSA Terraform module hardcodes region in OIDC URL | Manual sed fix in Terraform cache before apply |
| ECR cross-account image pull fails on Karpenter nodes | Added new region's Karpenter node role to ECR repository policy |
| Liveness probe kills pod during first-time DB migration | Temporarily increased initialDelaySeconds to allow migration to complete |
| ALB controller fails to auto-discover subnets | Added DescribeRouteTables permission and explicit subnet annotations |
| S3 CORS blocking requests from new region's domains | Updated bucket CORS configuration with new region origins |
| IAM policy version limit (max 5) | Deleted oldest non-default version before creating new one |

---

## Results

| Metric | Before | After |
|--------|--------|-------|
| Active Regions | 1 | 2 |
| Latency for EU users | ~200ms | ~30ms |
| Recovery capability | Single region | Multi-region failover ready |
| Deployment pipeline stages | 5 | 7 (with regional approval + deploy) |
| Monitoring coverage | Primary only | Both regions with identical alerting |

---

## Conclusion

Replicating production infrastructure across AWS regions requires careful planning around networking, IAM, secrets management, and CI/CD. By leveraging EKS, ArgoCD, and infrastructure-as-code (Terraform/Terragrunt), we achieved a consistent, repeatable deployment across regions with full observability.

**Key takeaways:**

1. **Validate IAM permissions early** — cross-account and cross-region IAM issues are the most common deployment blockers.
2. **Use GitOps** — ArgoCD with region-specific values files makes multi-region deployments manageable.
3. **Plan for first-time migrations** — initial deployments may behave differently than subsequent ones.
4. **Mirror observability** — every production region needs identical monitoring and alerting from day one.

---

*Tags: AWS, EKS, Multi-Region, Kubernetes, ArgoCD, Prometheus, Grafana, Karpenter, Infrastructure-as-Code, DevOps*
