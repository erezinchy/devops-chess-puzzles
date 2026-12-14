# Chess Puzzle Trainer

Mobile-first PWA for chess puzzle training, showcasing DevOps and cloud-native practices.

**Stack:** React/Vite, Node.js/Express, PostgreSQL, chess.js | EKS, Terraform, Helm, ArgoCD, GitHub Actions, Docker

## Quick Start (Local)

```bash
docker-compose up -d   # open http://localhost:5173
```

## Deploy to EKS

Terraform creates VPC + EKS + Spot nodes. ArgoCD syncs the Helm chart from git. Data seeded on each spin-up.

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

# 5. Create K8s secrets
kubectl create namespace chess-puzzle
kubectl create secret generic db-credentials --from-literal=username=chess --from-literal=password=chess123 -n chess-puzzle
kubectl create secret generic app-secrets --from-literal=jwt-secret=dev-jwt-secret-key -n chess-puzzle

# 6. Install ArgoCD & deploy app (auto-syncs Helm chart from git)
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.13.3/manifests/install.yaml
kubectl apply -f k8s/argocd/appproject.yaml
kubectl apply -f k8s/argocd/application.yaml

# 7. Seed database (wait ~2 min for pods to start)
cat app/backend/src/models/schema.sql | kubectl exec -i postgres-0 -n chess-puzzle -- psql -U chess -d chess_puzzles
cat app/backend/src/models/seed.sql | kubectl exec -i postgres-0 -n chess-puzzle -- psql -U chess -d chess_puzzles

# 8. Get public URL
kubectl get svc frontend -n chess-puzzle

# 9. Access ArgoCD UI (optional)
kubectl port-forward svc/argocd-server -n argocd 8080:443
# open https://localhost:8080 — user: admin, password:
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# 10. Add HTTPS via CloudFront (optional)
terraform apply -var="elb_domain=<ELB_HOSTNAME>"
```

## GitOps with ArgoCD

ArgoCD watches `helm/chess-puzzle/` on the `main` branch. Push a change to git and ArgoCD auto-syncs it to the cluster — no manual `helm upgrade` needed.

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
k8s/argocd/      GitOps (ArgoCD)    .github/      CI/CD workflows
```

## License

MIT
