# K8s Demo with ArgoCD (Local)

This repo is a minimal Kubernetes setup to test **Deployments**, **Services**, and **CronJobs** locally using Docker Desktop Kubernetes + ArgoCD.

## Prerequisites
- Docker Desktop with Kubernetes enabled
- kubectl
- ArgoCD installed locally

## Quickstart
1. Install ArgoCD into your cluster:
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd      -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```

2. Forward ArgoCD UI:
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8080:443
   ```
   Visit: [https://localhost:8080](https://localhost:8080)  
   Username: `admin`  
   Password:  
   ```bash
   kubectl -n argocd get secret argocd-initial-admin-secret      -o jsonpath="{.data.password}" | base64 -d
   ```

3. Create an **Application** in ArgoCD:
   - Repo URL: your GitHub repo URL
   - Path: `/`
   - Destination: `https://kubernetes.default.svc`
   - Namespace: `default`

4. Sync → your app will deploy.
