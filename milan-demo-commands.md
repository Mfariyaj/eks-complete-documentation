# Milan EKS Demo Commands — Client Review

## 1. Cluster Overview
```bash
# Cluster info
kubectl cluster-info

# Nodes
kubectl get nodes -o wide

# All namespaces
kubectl get ns

# All pods across cluster
kubectl get pods -A
```

## 2. Application Status
```bash
# Application pods
kubectl get pods -n optixapi

# Pod details (CPU/Memory usage)
kubectl top pods -n optixapi

# Node resource usage
kubectl top nodes

# Rollout status
kubectl get rollouts -n optixapi
```

## 3. ArgoCD Status
```bash
# ArgoCD applications
kubectl get applications -n argocd

# Sync and health status
kubectl get applications -n argocd -o custom-columns="NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status"
```

## 4. Monitoring Stack
```bash
# Prometheus & Grafana pods
kubectl get pods -n monitoring

# CloudWatch Container Insights
kubectl get pods -n amazon-cloudwatch

# Prometheus targets count
kubectl port-forward svc/kube-prometheus-stack-prometheus -n monitoring 9090:9090 &
sleep 2
curl -s localhost:9090/api/v1/targets | python3 -c "import json,sys;d=json.load(sys.stdin);t=d['data']['activeTargets'];print('Active targets:',len(t),'| Up:',sum(1 for x in t if x['health']=='up'))"
kill %1 2>/dev/null
```

## 5. Ingress & ALB
```bash
# All ingress rules
kubectl get ingress -A

# ALB target health
aws elbv2 describe-target-health --target-group-arn $(aws elbv2 describe-target-groups --load-balancer-arn $(aws elbv2 describe-load-balancers --region eu-south-1 --query 'LoadBalancers[?contains(DNSName,`ekscluster-prod-milan`)].LoadBalancerArn' --output text) --region eu-south-1 --query 'TargetGroups[0].TargetGroupArn' --output text) --region eu-south-1
```

## 6. API Health Check
```bash
# API endpoint
curl -sk https://ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com/api/hello -H "Host: eu-api.hostexam.net"

# Grafana health
curl -sk https://ekscluster-prod-milan-alb-113174753.eu-south-1.elb.amazonaws.com/api/health -H "Host: eu-grafana.hostexam.net"
```

## 7. Database Connectivity
```bash
# Verify DB connection from app pod
kubectl exec optixapi-85bc54d46-ctgr5 -n optixapi -- sh -c 'node -e "require(\"dotenv\").config();const m=require(\"mysql2/promise\");(async()=>{const c=await m.createConnection({host:process.env.DATABASE_HOST,user:process.env.DATABASE_USERNAME,password:process.env.DATABASE_PASSWORD,database:process.env.DATABASE_DATABASE,port:3306});const [r]=await c.query(\"SELECT COUNT(*) as tables FROM information_schema.tables WHERE table_schema=\\\"baseprodexamonline\\\"\");console.log(\"DB Connected - Tables:\",r[0].tables);await c.end();})()"'
```

## 8. Secrets & Config
```bash
# SecretProviderClass
kubectl get secretproviderclass -n optixapi

# Secrets mounted
kubectl exec optixapi-85bc54d46-ctgr5 -n optixapi -- ls /usr/src/app/dist/apps/api/secrets/
```

## 9. Storage
```bash
# PVCs
kubectl get pvc -A

# Storage classes
kubectl get sc
```

## 10. Autoscaling (Karpenter)
```bash
# Karpenter status
kubectl get pods -n kube-system -l app.kubernetes.io/name=karpenter

# NodePool & EC2NodeClass
kubectl get nodepools
kubectl get ec2nodeclasses

# Karpenter provisioned nodes
kubectl get nodes -l karpenter.sh/nodepool=default
```

## 11. EKS Addons
```bash
aws eks list-addons --cluster-name eks-prod-eu-south-1 --region eu-south-1
```

## 12. CloudWatch Alarms
```bash
aws cloudwatch describe-alarms --region eu-south-1 --query 'MetricAlarms[].{Name:AlarmName,State:StateValue}' --output table
```

## 13. Logs (Recent errors)
```bash
# Last hour errors
kubectl logs -n optixapi -l app=optixapi --since=1h | grep -i "error" | tail -10

# Cron job logs
kubectl logs -n optixapi -l app=optixapi-cron --since=1h | tail -20
```

## 14. Network Policies & Services
```bash
# Services
kubectl get svc -n optixapi

# Endpoints
kubectl get endpoints -n optixapi
```

## 15. Quick Health Summary
```bash
echo "=== MILAN CLUSTER HEALTH ==="
echo "Nodes:"; kubectl get nodes --no-headers | wc -l
echo "Pods Running:"; kubectl get pods -A --field-selector=status.phase=Running --no-headers | wc -l
echo "Pods Not Running:"; kubectl get pods -A --field-selector=status.phase!=Running --no-headers 2>/dev/null | wc -l
echo "PVCs:"; kubectl get pvc -A --no-headers | wc -l
echo "=== APP STATUS ==="
kubectl get pods -n optixapi
echo "=== ARGOCD ==="
kubectl get applications -n argocd -o custom-columns="NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status"
```
