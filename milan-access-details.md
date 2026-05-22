# Milan (eu-south-1) — Access Details

## Applications

| Service | URL | Credentials |
|---------|-----|-------------|
| API | https://eu-api.hostexam.net | - |
| Admin (Optix) | https://eu-admin.hostexam.net | - |
| Exam | https://eu-exam.hostexam.net | - |
| PAAS | https://eu-paas.hostexam.net | - |
| Proctor | https://eu-proctor.hostexam.net | - |
| Registration | https://eu-reg.hostexam.net | - |

## Management Tools

| Service | URL | Username | Password |
|---------|-----|----------|----------|
| ArgoCD | https://eu-argocd.hostexam.net | admin | Admin@Milan123 |
| Grafana | https://eu-grafana.hostexam.net | admin | Admin@Milan123 |

## Infrastructure

| Resource | Details |
|----------|---------|
| EKS Cluster | eks-prod-eu-south-1 (v1.33, private endpoint) |
| RDS Writer | examonline-db-prod-cluster-milan.cluster-cr0ic44q06to.eu-south-1.rds.amazonaws.com |
| RDS Reader | examonline-db-prod-cluster-milan.cluster-ro-cr0ic44q06to.eu-south-1.rds.amazonaws.com |
| ALB | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| Milan Bastion | ip-10-5-1-11 (SSM, eu-south-1, prod account) |

## DNS Records (Pending — Client to create in GoDaddy)

| DNS Name | CNAME Target |
|----------|-------------|
| eu-api.hostexam.net | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| eu-admin.hostexam.net | d1govjxb8ovbx3.cloudfront.net |
| eu-exam.hostexam.net | d35y3my5fhifqt.cloudfront.net |
| eu-paas.hostexam.net | dzrp75l8g47oa.cloudfront.net |
| eu-proctor.hostexam.net | d29b9nbjnh678k.cloudfront.net |
| eu-reg.hostexam.net | d3vdqtexyficwh.cloudfront.net |
| eu-argocd.hostexam.net | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |
| eu-grafana.hostexam.net | ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com |

## Monitoring

| Component | Status |
|-----------|--------|
| Prometheus | 2 replicas running |
| Grafana | Running, ALB ingress |
| Alertmanager | 1 replica running |
| CloudWatch Container Insights | Active |
| CloudWatch Alarms | 4 alarms (Pod Restart, Pod Running, Aurora ACU, Node Ready) |
| SNS Topic | milan-prod-alerts (fariyajn@cloudthat.com confirmed) |
