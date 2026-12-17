# Brain Tasks App: CI/CD Deployment on AWS EKS

A React app (prebuilt `dist/`) served by Nginx on port 3000, containerised with Docker and deployed to Amazon EKS through AWS CodePipeline.

## Architecture

```mermaid
flowchart LR
    A[GitHub main] --> B[CodePipeline]
    B --> C[CodeBuild]
    C --> D[Amazon ECR]
    C --> E[Amazon EKS]
    B --> E
    D --> E
    E --> F[Load Balancer :80]
    F --> G[Pods :3000]
    C --> H[CloudWatch Logs]
    E --> H
```

## Project structure

| Path | Purpose |
|---|---|
| `dist/` | Built application |
| `Dockerfile`, `nginx.conf` | Container image, port 3000 |
| `k8s/deployment.yaml` | 2 replicas with readiness probe |
| `k8s/service.yaml` | LoadBalancer, port 80 to 3000 |
| `buildspec.yml` | Build, push and deploy commands |

## Run locally

```bash
docker build -t brain-task-app .
docker run -d -p 3000:3000 brain-task-app
```

Open http://localhost:3000

## AWS setup (region ap-south-1)

1. **ECR:** repository `brain-task-app`.
2. **EKS:** cluster `brain-task-cluster`, 2 x t3.small managed nodes.
   ```bash
   eksctl create cluster --name brain-task-cluster --region ap-south-1 --nodegroup-name brain-nodes --node-type t3.small --nodes 2 --managed
   kubectl apply -f k8s/
   ```
3. **CodeBuild:** project `brain-task-build`, privileged mode, `buildspec.yml`. Its role has ECR and EKS permissions and an EKS access entry.
4. **CodePipeline:** `brain-task-pipeline`. The pipeline role also has an EKS access entry.
5. **CloudWatch:** `amazon-cloudwatch-observability` add-on for application logs.

## Pipeline

| Stage | What happens |
|---|---|
| Source | Pulls `main` from GitHub on every push |
| Build | Builds the image, pushes to ECR, updates the deployment |
| Deploy | Applies the Kubernetes manifests to EKS |

## Monitoring

| Log group | Content |
|---|---|
| `/aws/codebuild/brain-task-build` | Build and deploy logs |
| `/aws/codepipeline/brain-task-pipeline` | Pipeline logs |
| `/aws/containerinsights/brain-task-cluster/application` | Application (pod) logs |

## Load Balancer

ARN:

```
arn:aws:elasticloadbalancing:ap-south-1:361468265514:loadbalancer/a571800afc2904593adae86409e63961
```

URL: http://a571800afc2904593adae86409e63961-359700727.ap-south-1.elb.amazonaws.com

The cluster is deleted after submission to avoid charges, so the URL may be offline.

## Screenshots

### Docker build
![Docker build](screenshots/docker-build.png)

### App in Docker (port 3000)
![App in Docker (port 3000)](screenshots/docker-app.png)

### Git push
![Git push](screenshots/git-push.png)

### ECR repository
![ECR repository](screenshots/ecr-create.png)

### Image pushed to ECR
![Image pushed to ECR](screenshots/ecr-push.png)

### Deployment manifest
![Deployment manifest](screenshots/deployment-yaml.png)

### Service manifest
![Service manifest](screenshots/service-yaml.png)

### EKS cluster creation
![EKS cluster creation](screenshots/eks-create.png)

### EKS cluster ready
![EKS cluster ready](screenshots/eks-ready.png)

### EKS console
![EKS console](screenshots/eks-console.png)

### kubectl output
![kubectl output](screenshots/kubectl.png)

### Load balancer response
![Load balancer response](screenshots/loadbalancer.png)

### CodeBuild project
![CodeBuild project](screenshots/codebuild-project.png)

### CodeBuild EKS access
![CodeBuild EKS access](screenshots/codebuild-access.png)

### CodeBuild EKS access policy
![CodeBuild EKS access policy](screenshots/codebuild-eks-policy.png)

### CodeBuild IAM policy
![CodeBuild IAM policy](screenshots/codebuild-iam-policy.png)

### buildspec.yml
![buildspec.yml](screenshots/buildspec.png)

### App on Load Balancer
![App on Load Balancer](screenshots/app.png)

### CodeBuild success
![CodeBuild success](screenshots/codebuild.png)

### ECR image tags
![ECR image tags](screenshots/ecr.png)

### CodePipeline EKS access
![CodePipeline EKS access](screenshots/pipeline-eks-access.png)

### CodePipeline: all stages succeeded
![CodePipeline: all stages succeeded](screenshots/pipeline.png)

### Pipeline execution history
![Pipeline execution history](screenshots/pipeline-history.png)

### CloudWatch build log streams
![CloudWatch build log streams](screenshots/build-logs.png)

### CloudWatch observability add-on
![CloudWatch observability add-on](screenshots/cloudwatch-addon.png)

### CloudWatch build log group
![CloudWatch build log group](screenshots/log-group.png)

### CloudWatch log groups
![CloudWatch log groups](screenshots/log-groups.png)

### Build log: source and install
![Build log: source and install](screenshots/build-log-install.png)

### Build log: image tagged
![Build log: image tagged](screenshots/build-log-docker.png)

### Build log: successfully rolled out
![Build log: successfully rolled out](screenshots/build-log-deploy.png)

### CloudWatch pipeline log streams
![CloudWatch pipeline log streams](screenshots/pipeline-logs.png)

### CloudWatch application log streams
![CloudWatch application log streams](screenshots/app-logs.png)

