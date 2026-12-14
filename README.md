# Chess Puzzle Trainer

Mobile-first PWA for chess puzzle training, showcasing DevOps and cloud-native practices.

**Stack:** React/Vite, Node.js/Express, PostgreSQL, chess.js | EKS, Terraform, Helm, GitHub Actions, Docker

## Quick Start (Local)

```bash
docker-compose up -d   # open http://localhost:5173
```

## Deploy to EKS

Terraform creates VPC + EKS + Spot nodes. Helm deploys the app. Data seeded on each spin-up.

```bash
# 1. Provision infrastructure (~15 min)
cd terraform/environments/dev && terraform init && terraform apply

# 2. Connect kubectl
aws eks update-kubeconfig --region us-east-1 --name chess-puzzle-dev

# 3. Install EBS CSI driver (required for persistent storage)
aws eks create-addon --cluster-name chess-puzzle-dev --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::<ACCOUNT_ID>:role/EBS_CSI_DriverRole

# 4. Build & push images
aws ecr create-repository --repository-name chess-puzzle-backend
aws ecr create-repository --repository-name chess-puzzle-frontend
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
docker build -t <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/chess-puzzle-backend app/backend
docker build -t <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/chess-puzzle-frontend app/frontend
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/chess-puzzle-backend
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/chess-puzzle-frontend

# 5. Create secrets & deploy
kubectl create secret generic db-credentials --from-literal=username=chess --from-literal=password=chess123 -n chess-puzzle
kubectl create secret generic app-secrets --from-literal=jwt-secret=dev-jwt-secret-key -n chess-puzzle
helm install chess-puzzle helm/chess-puzzle -f helm/chess-puzzle/values-dev.yaml -n chess-puzzle --create-namespace

# 6. Seed database (wait ~1 min for postgres pod)
cat app/backend/src/models/schema.sql | kubectl exec -i postgres-0 -n chess-puzzle -- psql -U chess -d chess_puzzles
cat app/backend/src/models/seed.sql | kubectl exec -i postgres-0 -n chess-puzzle -- psql -U chess -d chess_puzzles

# 7. Get public URL
kubectl get svc frontend -n chess-puzzle

# 8. Add HTTPS via CloudFront (optional)
terraform apply -var="elb_domain=<ELB_HOSTNAME>"
```

## Teardown

Clean up K8s resources before destroying, or VPC deletion can hang 30+ min:

```bash
kubectl delete svc --all -n chess-puzzle && kubectl delete ingress --all -n chess-puzzle
# wait ~60s, then:
terraform destroy
```

## Cost

~$5-10/weekend demo, $0 after destroy. Recommended: `terraform apply` when demoing, `terraform destroy` when done.

## Structure

```
app/frontend/    React PWA          terraform/    IaC (VPC, EKS)
app/backend/     Node.js API        helm/         Helm chart
k8s/             ArgoCD, KEDA       .github/      CI/CD workflows
```

## License

MIT
