# Project 5 — CI/CD Pipeline to AWS ECR

Automated CI/CD pipeline that builds a Docker image and pushes it to AWS ECR on every `git push` to main — zero manual steps.

---

## Pipeline Flow
git push → GitHub Actions triggers → Docker build → Push to AWS ECR

text

## Stack

| Tool | Role |
|---|---|
| GitHub Actions | CI/CD orchestration |
| Docker | Application containerization |
| AWS ECR | Private Docker image registry |
| AWS IAM | Least-privilege credentials |
| Flask | Sample application |

## How It Works

1. Developer pushes code to `main`
2. GitHub Actions workflow triggers automatically
3. Docker image built from `Dockerfile`
4. Image tagged with both `latest` and the git commit SHA
5. Image pushed to AWS ECR repository

## Setup

### Prerequisites
- AWS account with ECR access
- GitHub repository secrets configured:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`

### IAM Permissions Required
```bash
aws iam attach-user-policy \
  --user-name <your-user> \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryFullAccess
```

### ECR Repository
```bash
aws ecr create-repository \
  --repository-name project5-cicd \
  --region us-east-1
```

## Verify Images in ECR
```bash
aws ecr list-images \
  --repository-name project5-cicd \
  --region us-east-1
```

## Key Concepts Demonstrated

- **GitHub Actions** — event-driven CI/CD triggered on push
- **Docker image tagging** — `latest` + git SHA for full traceability
- **AWS ECR** — private container registry with IAM-controlled access
- **Least-privilege IAM** — dedicated CI user with only ECR permissions
- **Secrets management** — AWS credentials stored as GitHub encrypted secrets, never in code
