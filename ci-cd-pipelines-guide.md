# CI/CD Pipeline Setup for Kubernetes Microservices Deployment

This guide covers four CI/CD pipeline options with complete, copy-paste ready examples for building, testing, and deploying containerized microservices to Amazon EKS.

---

## 1. Jenkins Pipeline

### Declarative Jenkinsfile

```groovy
// Jenkinsfile
pipeline {
  agent {
    kubernetes {
      yaml '''
        apiVersion: v1
        kind: Pod
        spec:
          containers:
          - name: docker
            image: docker:24-dind
            securityContext:
              privileged: true
          - name: helm
            image: alpine/helm:3.14.0
            command: ['sleep', 'infinity']
          - name: kubectl
            image: bitnami/kubectl:1.29
            command: ['sleep', 'infinity']
      '''
    }
  }

  environment {
    AWS_REGION      = 'us-east-1'
    ECR_REGISTRY    = credentials('ecr-registry-url')
    IMAGE_NAME      = 'my-service'
    EKS_CLUSTER     = 'production-cluster'
    HELM_RELEASE    = 'my-service'
    HELM_CHART_PATH = './helm/my-service'
  }

  stages {
    stage('Build Docker Image') {
      steps {
        container('docker') {
          sh "docker build -t ${ECR_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
        }
      }
    }

    stage('Push to ECR') {
      steps {
        container('docker') {
          withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']]) {
            sh """
              aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
              docker push ${ECR_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
            """
          }
        }
      }
    }

    stage('Deploy to EKS') {
      steps {
        container('helm') {
          withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']]) {
            sh """
              aws eks update-kubeconfig --name ${EKS_CLUSTER} --region ${AWS_REGION}
              helm upgrade --install ${HELM_RELEASE} ${HELM_CHART_PATH} \
                --set image.repository=${ECR_REGISTRY}/${IMAGE_NAME} \
                --set image.tag=${BUILD_NUMBER} \
                --namespace production --create-namespace
            """
          }
        }
      }
    }
  }
}
```

### Shared Library Structure

```
jenkins-shared-library/
├── vars/
│   ├── dockerBuild.groovy      # def call(Map config) { ... }
│   ├── ecrPush.groovy
│   └── helmDeploy.groovy
├── src/org/company/Pipeline.groovy
└── resources/
```

### Multi-branch Pipeline

Configure in Jenkins UI: **New Item → Multibranch Pipeline** with branch sources pointing to your SCM. Each branch with a `Jenkinsfile` gets an automatic pipeline. Use `when { branch 'main' }` to gate production deploys.

### Credentials Management

Store credentials via **Manage Jenkins → Credentials**:
- AWS credentials: `AmazonWebServicesCredentialsBinding`
- Docker registry: `usernamePassword`
- Kubeconfig: `file` or `secret`

---

## 2. GitHub Actions

### Complete Workflow with OIDC & Environment Deployments

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy
on:
  push:
    branches: [main, develop]

permissions:
  id-token: write
  contents: read

env:
  AWS_REGION: us-east-1
  ECR_REGISTRY: 123456789012.dkr.ecr.us-east-1.amazonaws.com
  IMAGE_NAME: my-service

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to ECR
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build & Push
        id: meta
        run: |
          TAG=${ECR_REGISTRY}/${IMAGE_NAME}:${GITHUB_SHA::8}
          docker build -t $TAG .
          docker push $TAG
          echo "tags=$TAG" >> $GITHUB_OUTPUT

  deploy-dev:
    needs: build
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: ${{ env.AWS_REGION }}
      - name: Deploy to EKS
        run: |
          aws eks update-kubeconfig --name dev-cluster --region $AWS_REGION
          helm upgrade --install my-service ./helm/my-service \
            --set image.tag=${GITHUB_SHA::8} --namespace dev

  deploy-prod:
    needs: deploy-dev
    runs-on: ubuntu-latest
    environment: production  # requires manual approval in GitHub settings
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-prod-role
          aws-region: ${{ env.AWS_REGION }}
      - name: Deploy to EKS
        run: |
          aws eks update-kubeconfig --name prod-cluster --region $AWS_REGION
          helm upgrade --install my-service ./helm/my-service \
            --set image.tag=${GITHUB_SHA::8} --namespace production
```

### Matrix Build for Multiple Services

```yaml
jobs:
  build:
    strategy:
      matrix:
        service: [api-gateway, user-service, order-service]
    steps:
      - run: docker build -t $ECR_REGISTRY/${{ matrix.service }}:$TAG ./${{ matrix.service }}
```

### ArgoCD Sync Trigger

```yaml
      - name: Trigger ArgoCD Sync
        run: |
          argocd app sync my-service --server argocd.example.com \
            --auth-token ${{ secrets.ARGOCD_TOKEN }}
```

### Reusable Workflow

```yaml
# .github/workflows/reusable-deploy.yml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      cluster_name:
        required: true
        type: string
```

---

## 3. GitLab CI/CD

### .gitlab-ci.yml

```yaml
stages:
  - build
  - test
  - scan
  - deploy-dev
  - deploy-staging
  - deploy-prod

variables:
  ECR_REGISTRY: 123456789012.dkr.ecr.us-east-1.amazonaws.com
  IMAGE_NAME: my-service
  AWS_REGION: us-east-1

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
    - docker build -t $ECR_REGISTRY/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA .
    - docker push $ECR_REGISTRY/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA

test:
  stage: test
  image: $ECR_REGISTRY/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA
  script:
    - npm test

container_scan:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL $ECR_REGISTRY/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA

deploy-dev:
  stage: deploy-dev
  image: alpine/helm:3.14.0
  environment:
    name: dev
    url: https://dev.example.com
  script:
    - aws eks update-kubeconfig --name dev-cluster --region $AWS_REGION
    - helm upgrade --install $IMAGE_NAME ./helm/$IMAGE_NAME --set image.tag=$CI_COMMIT_SHORT_SHA --namespace dev
  only:
    - develop

deploy-staging:
  stage: deploy-staging
  image: alpine/helm:3.14.0
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - aws eks update-kubeconfig --name staging-cluster --region $AWS_REGION
    - helm upgrade --install $IMAGE_NAME ./helm/$IMAGE_NAME --set image.tag=$CI_COMMIT_SHORT_SHA --namespace staging
  only:
    - main

deploy-prod:
  stage: deploy-prod
  image: alpine/helm:3.14.0
  environment:
    name: production
    url: https://example.com
  script:
    - aws eks update-kubeconfig --name prod-cluster --region $AWS_REGION
    - helm upgrade --install $IMAGE_NAME ./helm/$IMAGE_NAME --set image.tag=$CI_COMMIT_SHORT_SHA --namespace production
  when: manual  # Manual approval gate
  only:
    - main
```

### GitLab Runner on Kubernetes

```yaml
# values.yaml for GitLab Runner Helm chart
gitlabUrl: https://gitlab.example.com
runnerRegistrationToken: "YOUR_TOKEN"
runners:
  executor: kubernetes
  kubernetes:
    namespace: gitlab-runners
    privileged: true
```

Install: `helm install gitlab-runner gitlab/gitlab-runner -f values.yaml`

---

## 4. AWS CodePipeline

### buildspec.yml — Docker Build + ECR Push

```yaml
# buildspec.yml
version: 0.2
env:
  variables:
    ECR_REGISTRY: 123456789012.dkr.ecr.us-east-1.amazonaws.com
    IMAGE_NAME: my-service
  secrets-manager:
    DOCKER_HUB_TOKEN: dockerhub:token
phases:
  pre_build:
    commands:
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
      - IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c1-8)
  build:
    commands:
      - docker build -t $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG .
  post_build:
    commands:
      - docker push $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
      - printf '{"ImageURI":"%s"}' $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG > imageDetail.json
artifacts:
  files:
    - imageDetail.json
```

### buildspec.yml — Helm Deploy to EKS

```yaml
version: 0.2
env:
  variables:
    EKS_CLUSTER: prod-cluster
    HELM_RELEASE: my-service
phases:
  install:
    commands:
      - curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
  pre_build:
    commands:
      - aws eks update-kubeconfig --name $EKS_CLUSTER --region $AWS_DEFAULT_REGION
  build:
    commands:
      - |
        helm upgrade --install $HELM_RELEASE ./helm/my-service \
          --set image.tag=$IMAGE_TAG \
          --namespace production --wait --timeout 300s
```

### buildspec.yml — Static Frontend (S3 + CloudFront)

```yaml
version: 0.2
env:
  variables:
    S3_BUCKET: my-frontend-bucket
    CF_DISTRIBUTION_ID: E1234567890
phases:
  build:
    commands:
      - npm ci && npm run build
  post_build:
    commands:
      - aws s3 sync dist/ s3://$S3_BUCKET --delete
      - aws cloudfront create-invalidation --distribution-id $CF_DISTRIBUTION_ID --paths "/*"
```

### Cross-Account Deployment

Use an assume-role step in CodeBuild:

```yaml
pre_build:
  commands:
    - CREDS=$(aws sts assume-role --role-arn arn:aws:iam::TARGET_ACCOUNT:role/deploy-role --role-session-name codebuild)
    - export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r '.Credentials.AccessKeyId')
    - export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r '.Credentials.SecretAccessKey')
    - export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r '.Credentials.SessionToken')
```

### Pipeline Definition (CloudFormation snippet)

```yaml
Resources:
  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Stages:
        - Name: Source
          Actions:
            - Name: GitHub
              ActionTypeId: {Category: Source, Provider: CodeStarSourceConnection, Owner: AWS, Version: '1'}
              Configuration:
                ConnectionArn: arn:aws:codestar-connections:us-east-1:123456789012:connection/abc-123
                FullRepositoryId: org/repo
                BranchName: main
        - Name: Build
          Actions:
            - Name: DockerBuild
              ActionTypeId: {Category: Build, Provider: CodeBuild, Owner: AWS, Version: '1'}
              Configuration:
                ProjectName: !Ref BuildProject
        - Name: Approval
          Actions:
            - Name: ManualApproval
              ActionTypeId: {Category: Approval, Provider: Manual, Owner: AWS, Version: '1'}
        - Name: Deploy
          Actions:
            - Name: HelmDeploy
              ActionTypeId: {Category: Build, Provider: CodeBuild, Owner: AWS, Version: '1'}
              Configuration:
                ProjectName: !Ref DeployProject
```

---

## Comparison Table

| Feature | Jenkins | GitHub Actions | GitLab CI/CD | AWS CodePipeline |
|---------|---------|---------------|--------------|-----------------|
| **Hosting** | Self-managed | SaaS | SaaS or self-managed | AWS-managed |
| **Config format** | Groovy (Jenkinsfile) | YAML | YAML | JSON/YAML + Console |
| **K8s-native agents** | ✅ (K8s plugin) | ❌ (hosted runners) | ✅ (K8s executor) | ❌ (CodeBuild) |
| **OIDC/IAM integration** | Plugin-based | ✅ Native | ✅ Native | ✅ Native (IAM roles) |
| **Manual approvals** | Input step | Environments | `when: manual` | Approval stage |
| **Container scanning** | Plugin (Trivy) | Action (Trivy) | Built-in | Third-party in CodeBuild |
| **Secrets management** | Credentials plugin | Encrypted secrets | CI/CD variables | Secrets Manager / SSM |
| **Parallel builds** | Parallel stages | Matrix strategy | `parallel` keyword | Parallel actions |
| **Cost** | Infra cost only | Free tier + per-minute | Free tier + per-minute | $1/pipeline/month + CodeBuild |
| **Ecosystem lock-in** | None | GitHub | GitLab | AWS |

### When to Use Which

- **Jenkins**: Complex enterprise pipelines, existing Jenkins investment, need full customization and plugin ecosystem.
- **GitHub Actions**: GitHub-hosted repos, fast setup, OIDC with AWS, open-source projects.
- **GitLab CI/CD**: GitLab-hosted repos, built-in container registry/scanning, all-in-one DevOps platform.
- **AWS CodePipeline**: AWS-native shops, tight IAM integration, cross-account deployments, no external CI/CD tooling desired.

### Cost Considerations

- **Jenkins**: Free software; pay for compute (EC2/EKS nodes for controller + agents).
- **GitHub Actions**: 2,000 free minutes/month (public repos unlimited); $0.008/min Linux after.
- **GitLab CI/CD**: 400 free minutes/month; $0.005/min on shared runners after.
- **AWS CodePipeline**: $1/active pipeline/month; CodeBuild at $0.005/build-minute (general1.small).

---

*Generated: 2026-05-22. Keep pipeline definitions in version control alongside application code.*
