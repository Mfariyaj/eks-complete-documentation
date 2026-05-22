# GitOps Deployment & Centralized Logging/Observability Guide

## 1. ArgoCD — Complete Setup

### Installation (HA with Helm)

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace \
  --set redis-ha.enabled=true \
  --set controller.replicas=2 \
  --set server.replicas=2 \
  --set repoServer.replicas=2 \
  --set server.service.type=ClusterIP
```

### Ingress Configuration (ALB)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/backend-protocol: HTTPS
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789:certificate/abc-123
spec:
  ingressClassName: alb
  rules:
    - host: argocd.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 443
```

### SSO Integration (OIDC)

```yaml
# argocd-cm ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.example.com
  oidc.config: |
    name: Okta
    issuer: https://example.okta.com/oauth2/default
    clientID: argo-cd-client
    clientSecret: $oidc.okta.clientSecret
    requestedScopes: ["openid", "profile", "email", "groups"]
```

### RBAC (Project-Based Access)

```yaml
# argocd-rbac-cm ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    p, role:dev-team, applications, get, dev-project/*, allow
    p, role:dev-team, applications, sync, dev-project/*, allow
    p, role:platform-admin, applications, *, */*, allow
    g, dev-group, role:dev-team
    g, platform-group, role:platform-admin
  policy.default: role:readonly
```

---

### App of Apps Pattern

#### Parent Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app-of-apps
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    targetRevision: main
    path: apps/
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### ApplicationSet (Git Generator)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cluster-apps
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/org/gitops-repo.git
        revision: main
        directories:
          - path: apps/*
  template:
    metadata:
      name: '{{path.basename}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/org/gitops-repo.git
        targetRevision: main
        path: '{{path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{path.basename}}'
```

#### ApplicationSet (Cluster Generator — Multi-Cluster)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: multi-cluster-app
  namespace: argocd
spec:
  generators:
    - clusters:
        selector:
          matchLabels:
            env: production
  template:
    metadata:
      name: 'app-{{name}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/org/gitops-repo.git
        path: deploy/production
        targetRevision: main
      destination:
        server: '{{server}}'
        namespace: app
```

---

### Application Templates

#### Helm-Based Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-helm-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://charts.example.com
    chart: my-app
    targetRevision: 2.1.0
    helm:
      valueFiles:
        - values-prod.yaml
      parameters:
        - name: image.tag
          value: "v1.5.0"
  destination:
    server: https://kubernetes.default.svc
    namespace: production
```

#### Kustomize-Based Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-kustomize-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    path: overlays/production
    targetRevision: main
    kustomize:
      images:
        - my-app=registry.example.com/my-app:v1.5.0
  destination:
    server: https://kubernetes.default.svc
    namespace: production
```

#### Plain Manifests Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-manifests-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo.git
    path: manifests/app/
    targetRevision: main
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: production
```

---

### Sync Policies

#### Auto-Sync with Self-Heal

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  retry:
    limit: 3
    backoff:
      duration: 5s
      maxDuration: 3m
      factor: 2
```

#### Sync Waves and Hooks

```yaml
# Pre-sync job (wave -1 runs first)
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/sync-wave: "-1"
spec:
  template:
    spec:
      containers:
        - name: migrate
          image: registry.example.com/migrate:latest
          command: ["./migrate", "up"]
      restartPolicy: Never
---
# Post-sync notification (wave 10)
apiVersion: batch/v1
kind: Job
metadata:
  name: notify-deploy
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
    argocd.argoproj.io/sync-wave: "10"
spec:
  template:
    spec:
      containers:
        - name: notify
          image: curlimages/curl
          command: ["curl", "-X", "POST", "https://hooks.slack.com/services/xxx"]
      restartPolicy: Never
```

#### Sync Windows (Maintenance Windows)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  syncWindows:
    - kind: allow
      schedule: "0 6 * * 1-5"
      duration: 2h
      applications: ["*"]
    - kind: deny
      schedule: "0 0 * * 0"
      duration: 24h
      applications: ["*"]
```

---

### Multi-Environment Promotion

```
gitops-repo/
├── base/
│   ├── deployment.yaml
│   └── kustomization.yaml
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── values-dev.yaml
│   ├── staging/
│   │   ├── kustomization.yaml
│   │   └── values-staging.yaml
│   └── prod/
│       ├── kustomization.yaml
│       └── values-prod.yaml
```

#### ArgoCD Image Updater

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  annotations:
    argocd-image-updater.argoproj.io/image-list: app=registry.example.com/my-app
    argocd-image-updater.argoproj.io/app.update-strategy: semver
    argocd-image-updater.argoproj.io/app.allow-tags: regexp:^v[0-9]+\.[0-9]+\.[0-9]+$
    argocd-image-updater.argoproj.io/write-back-method: git
```

---

### Notifications

#### Slack Notifications

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  service.slack: |
    token: $slack-token
  trigger.on-sync-succeeded: |
    - when: app.status.sync.status == 'Synced'
      send: [app-sync-succeeded]
  trigger.on-health-degraded: |
    - when: app.status.health.status == 'Degraded'
      send: [app-health-degraded]
  template.app-sync-succeeded: |
    slack:
      attachments: |
        [{
          "color": "#18be52",
          "title": "{{.app.metadata.name}} synced",
          "text": "Revision: {{.app.status.sync.revision}}"
        }]
  template.app-health-degraded: |
    slack:
      attachments: |
        [{
          "color": "#E96D76",
          "title": "{{.app.metadata.name}} health degraded",
          "text": "Health: {{.app.status.health.status}}"
        }]
  subscriptions: |
    - recipients: [slack:deployments-channel]
      triggers: [on-sync-succeeded, on-health-degraded]
```

---

## 2. Splunk — Centralized Logging & Observability

### Architecture

```
┌─────────┐     ┌──────────────────┐     ┌───────────┐     ┌─────────────────────┐
│  Pods   │ ──▶ │ Fluent Bit       │ ──▶ │ Splunk    │ ──▶ │ Splunk Cloud/       │
│ (stdout)│     │ (DaemonSet)      │     │ HEC       │     │ Enterprise          │
└─────────┘     └──────────────────┘     └───────────┘     └─────────────────────┘
```

### Fluent Bit DaemonSet

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      serviceAccountName: fluent-bit
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:2.2
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: config
              mountPath: /fluent-bit/etc/
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: config
          configMap:
            name: fluent-bit-config
```

### Fluent Bit Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [SERVICE]
        Parsers_File parsers.conf

    [INPUT]
        Name              tail
        Path              /var/log/containers/*.log
        Parser            cri
        Tag               kube.*
        Mem_Buf_Limit     5MB
        Skip_Long_Lines   On

    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Kube_Tag_Prefix     kube.var.log.containers.
        Merge_Log           On
        K8S-Logging.Parser  On

    [OUTPUT]
        Name            splunk
        Match           *
        Host            splunk-hec.example.com
        Port            8088
        TLS             On
        Splunk_Token    ${SPLUNK_HEC_TOKEN}
        Splunk_Send_Raw On

  parsers.conf: |
    [PARSER]
        Name        cri
        Format      regex
        Regex       ^(?<time>[^ ]+) (?<stream>stdout|stderr) (?<logtag>[^ ]*) (?<log>.*)$
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z

    [PARSER]
        Name        json
        Format      json
        Time_Key    timestamp
        Time_Format %Y-%m-%dT%H:%M:%S.%L
```

### Splunk HEC & Index Configuration

```bash
# Create HEC token via Splunk CLI
splunk http-event-collector create k8s-logs-token \
  -uri https://splunk:8089 -index k8s_logs -sourcetype kubernetes

# Create indexes
splunk add index k8s_logs -maxDataSize auto_high_volume
splunk add index k8s_metrics -datatype metric
```

---

### Splunk Dashboards (SPL Queries)

**Application Logs by Namespace:**
```spl
index=k8s_logs sourcetype=kubernetes
| spath "kubernetes.namespace_name" as namespace
| spath "kubernetes.pod_name" as pod
| stats count by namespace, pod
| sort -count
```

**Error Rate Tracking:**
```spl
index=k8s_logs level=ERROR
| timechart span=5m count as errors by kubernetes.namespace_name
```

**Request Latency Percentiles:**
```spl
index=k8s_logs sourcetype=kubernetes response_time=*
| stats perc50(response_time) as p50, perc95(response_time) as p95, perc99(response_time) as p99 by kubernetes.container_name
```

**Pod Lifecycle Events:**
```spl
index=k8s_logs sourcetype=kubernetes reason IN ("Killing","Started","Pulled","Created","BackOff")
| timechart count by reason
```

---

### Splunk Alerts

**Error Spike Detection:**
```spl
index=k8s_logs level=ERROR
| timechart span=5m count as error_count
| where error_count > 100
```
Trigger: When results > 0 within 5 minutes.

**Pod CrashLoopBackOff Alert:**
```spl
index=k8s_logs reason="BackOff" OR reason="CrashLoopBackOff"
| stats count by kubernetes.pod_name, kubernetes.namespace_name
| where count > 3
```

**Response Time Degradation:**
```spl
index=k8s_logs response_time=*
| stats avg(response_time) as avg_latency by kubernetes.container_name
| where avg_latency > 2000
```

---

### Alternative: Grafana Loki

#### Loki + Promtail Setup

```yaml
# Helm install
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack -n logging --create-namespace \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi
```

#### LogQL Queries

```logql
# Errors in production namespace
{namespace="production"} |= "ERROR" | json | line_format "{{.message}}"

# Rate of errors per app
sum(rate({namespace="production"} |= "ERROR" [5m])) by (app)

# Latency from structured logs
{namespace="production"} | json | response_time > 2000
```

#### Comparison: Splunk vs Loki

| Feature | Splunk | Grafana Loki |
|---------|--------|--------------|
| Cost | License-based (expensive) | Open-source / free |
| Query Language | SPL | LogQL |
| Indexing | Full-text index | Labels only (cheaper storage) |
| Scalability | Enterprise-grade | Horizontally scalable |
| Integration | Broad ecosystem | Native Grafana integration |
| Best For | Enterprise compliance | Cloud-native teams |

---

## 3. Combined GitOps + Observability Workflow

### End-to-End Deployment Flow

```
Developer pushes code
       │
       ▼
CI builds image → pushes to registry
       │
       ▼
ArgoCD Image Updater detects new tag
       │
       ▼
ArgoCD syncs application (PreSync: DB migration)
       │
       ▼
Pods start → stdout/stderr → Fluent Bit → Splunk HEC
       │
       ▼
Splunk indexes logs → Dashboard updates → Alert evaluates
       │
       ▼
If alert fires → Slack notification → Team investigates
```

### Rollback Flow

```
Alert fires (error spike / latency degradation)
       │
       ▼
Engineer checks Splunk: index=k8s_logs app="my-app" level=ERROR | head 50
       │
       ▼
Identifies bad deployment revision
       │
       ▼
ArgoCD rollback:
  argocd app rollback my-app --revision <previous-revision>
       │
       ▼
ArgoCD syncs previous state → Pods restart → Logs normalize
       │
       ▼
Alert resolves → Slack notifies "Recovered"
```

### ArgoCD + Splunk Integration (Post-Sync Log Verification)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: verify-deploy
  annotations:
    argocd.argoproj.io/hook: PostSync
spec:
  template:
    spec:
      containers:
        - name: verify
          image: curlimages/curl
          command:
            - sh
            - -c
            - |
              sleep 60
              ERROR_COUNT=$(curl -s -H "Authorization: Bearer ${SPLUNK_TOKEN}" \
                "https://splunk.example.com:8089/services/search/jobs/export" \
                -d 'search=search index=k8s_logs app="my-app" level=ERROR earliest=-2m | stats count' \
                -d 'output_mode=json' | jq '.result.count')
              if [ "$ERROR_COUNT" -gt "10" ]; then
                echo "High error rate post-deploy, failing hook"
                exit 1
              fi
      restartPolicy: Never
  backoffLimit: 0
```

This triggers an automatic rollback if the post-sync verification detects elevated error rates in Splunk within 2 minutes of deployment.
