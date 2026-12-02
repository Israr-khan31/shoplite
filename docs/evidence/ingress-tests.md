# Ingress tests (Traefik)

Cluster run on the local laptop (WSL2, minikube profile shoplite) as instructed by the trainer.
Date: 2 Dec 2026. Traefik chart 42.4.3 (app v3.7.20), installed with Helm in namespace traefik.

## Install

~~~
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --version 42.4.3 --namespace traefik --create-namespace -f k8s/helm/traefik-values.yaml --wait --timeout 3m
~~~

Result: Pod traefik Running 1/1. Service traefik is NodePort 80:30081 and 443:30443.
The frontend keeps its own NodePort 30080. IngressClass traefik is the default.

## Test 1: Traefik before any rules

~~~
curl -i http://$(minikube ip -p shoplite):30081
~~~

Result: HTTP/1.1 404 Not Found, body "404 page not found". Expected: Traefik runs, no rules yet.

## Test 2: Ingress created

~~~
kubectl apply -f k8s/40-ingress.yaml
kubectl -n shoplite get ingress
~~~

Result: ingress shoplite, class traefik, host *, port 80.

## Test 3: Routes through Traefik (port 30081)

| Request | Result |
|---------|--------|
| GET / | 200 |
| GET /api/catalog/health | {"status":"ok"} |
| GET /api/inventory/health | {"status":"ok"}, 200 |
| GET /api/orders/health | {"status":"ok"} |
| GET /api/catalog/products | Keyboard, Mouse, Monitor |

One rule sends / to Service frontend:80. The frontend nginx forwards /api/... to the backends.

## Test 4: Browser

Port-forward svc/traefik 8081:80, then http://localhost:8081 opens ShopLite.
catalog, inventory and orders show green. Data is the same as before (3 products, 2 orders).

## Test 5: Graded rules still hold

- kubectl -n shoplite get svc shows exactly one NodePort: frontend 80:30080.
- The 7 NetworkPolicies are unchanged. allow-frontend-from-anywhere already allows Traefik.
- Traefik image comes from a public registry, so it does not use ecr-pull.
