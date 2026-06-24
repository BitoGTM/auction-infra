# auction-infra

Kubernetes manifests and Skaffold orchestration for the full auction-website platform.

## Repository Layout
```
auction-infra/
  k8s/
    auth-depl.yaml
    bid-depl.yaml
    email-depl.yaml
    expiration-depl.yaml
    expiration-redis-depl.yaml
    frontend-depl.yaml
    ingress-srv.yaml
    listings-depl.yaml
    nats-depl.yaml
    payments-depl.yaml
    profile-depl.yaml
    *-mysql-depl.yaml
  skaffold.yaml
```

## Expected Sibling Directory Layout
All repos must be cloned at the same level:
```
aa_demo_repos/
  auction-infra/              <- you are here (run skaffold from here)
  auction-common/
  auction-service-auth/
  auction-service-listings/
  auction-service-bid/
  auction-service-payments/
  auction-service-profile/
  auction-service-email/
  auction-service-expiration/
  auction-service-frontend/
```

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Kubernetes enabled
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Skaffold](https://skaffold.dev/docs/install/)

## One-Time Setup

### 1. Edit your hosts file
Add to `C:\Windows\System32\drivers\etc\hosts`:
```
127.0.0.1   auctionweb.site
```

### 2. Install Ingress NGINX
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml
```

### 3. Create Kubernetes Secrets
```bash
kubectl create secret generic jwt-secret --from-literal=JWT_KEY=<any_random_string>
kubectl create secret generic mysql-root-password-secret --from-literal=MYSQL_ROOT_PASSWORD=<your_password>
kubectl create secret generic email-secret --from-literal=EMAIL=<email@gmail.com>
kubectl create secret generic email-password-secret --from-literal=EMAIL_PASSWORD=<app_password>
kubectl create secret generic stripe-secret --from-literal=STRIPE_KEY=<stripe_key>
kubectl create secret generic cloudinary-api-key-secret --from-literal=CLOUDINARY_API_KEY=<key>
kubectl create secret generic cloudinary-cloud-name-secret --from-literal=CLOUDINARY_CLOUD_NAME=<name>
kubectl create secret generic cloudinary-api-secret-secret --from-literal=CLOUDINARY_API_SECRET=<secret>
```

## Running the Full Stack Locally
From inside `auction-infra/`:
```bash
skaffold dev
```

Skaffold builds Docker images for all services from their sibling directories,
deploys all K8s manifests, and hot-reloads on `.ts` file changes.

Open http://auctionweb.site — if Chrome shows a security warning, type `thisisunsafe`.

## API Routing (via Ingress NGINX)
| Path | Service |
|---|---|
| `/api/auth/**` | auth-srv |
| `/api/bids/**` | bid-srv |
| `/api/listings/**` | listings-srv |
| `/api/payments/**` | payments-srv |
| `/api/profile/**` | profile-srv |
| `/socket.io/**` | listings-srv (Socket.IO) |
| `/**` | frontend-srv |
