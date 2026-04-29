Lab 010 quick next steps

1. Wait until eksctl finishes creating the cicd-lab cluster.
2. cd into this folder.
3. Create the ECR repositories:
   aws ecr create-repository --repository-name k8s-frontend --region us-east-1
   aws ecr create-repository --repository-name k8s-backend --region us-east-1
4. Create namespaces:
   kubectl create namespace dev
   kubectl create namespace prod
5. Create GitHub repo, push main and dev branches, then add GitHub Secrets:
   AWS_ACCESS_KEY_ID
   AWS_SECRET_ACCESS_KEY
   AWS_REGION
   AWS_ACCOUNT_ID
   EKS_CLUSTER_NAME
6. Create GitHub Environments:
   dev = no reviewers
   prod = required reviewer = yourself
7. Build/push initial v1 images manually, apply manifests to dev/prod, then let GitHub Actions handle future deploys.

Important:
- The manifests intentionally do NOT contain namespace: lines.
- Frontend title is set to: CI/CD Lab — Yann Rezk — DEV
- package-lock.json is included so npm ci works in GitHub Actions and Docker builds.
