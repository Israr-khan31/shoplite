# ShopLite (Team Robin)

## Team workflow
- Nobody pushes directly to `main`.
- One branch per Jira ticket, named like `SHOP-12-inventory-service`.
- Every change goes through a pull request approved by a teammate before merging.
- No secrets in Git, images, workflow files or Slack.
- Review rotation: Abdul Waris reviews Israr, Israr reviews Abdul Waris.

## Architecture

```
browser -> frontend (nginx, port 80, the only published port)
            +-> catalog   (Node.js, 3000)
            +-> inventory (Go, 8081)
            +-> orders    (Spring Boot, 8082)
                   +-> postgres (17-alpine, 5432, volume pgdata)
backend services and postgres are on backend-net (--internal) only
```

## Run locally

Needs Docker, a .env file (copy .env.example) and the hosts entry `127.0.0.1 shoplite.test`. Build the images as `shop-<service>:1.0.0`, then:

```
./scripts/up.sh            # start everything (TAG=1.0.0 by default)
./scripts/down.sh          # stop, keep the pgdata volume
./scripts/down.sh --purge  # stop and delete the data
```

Test results: docs/evidence/phase1-tests.md

## Deploy

Every merge to main runs deploy.yml: OIDC login to AWS (no stored keys), build of the 4 images, push to ECR tagged with the short commit SHA, deploy over SSH with /opt/shoplite/deploy.sh, then a smoke test. Pull requests run ci.yml (hadolint, build, size budget). Live site: http://shoplite-robin.duckdns.org

## Roll back

On the VM, run an older commit SHA (latest is refused):

```
IMAGE_TAG=<older-sha> /opt/shoplite/deploy.sh
```

## ECR setup

```
aws ecr create-repository --region ap-southeast-2 --repository-name shoplite/<service> --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true
aws ecr put-lifecycle-policy --region ap-southeast-2 --repository-name shoplite/<service> --lifecycle-policy-text file://lifecycle.json
```

lifecycle.json keeps the last 10 images (rule: tagStatus any, countType imageCountMoreThan, countNumber 10, action expire). Services: frontend, catalog, inventory, orders.

## Notes and differences from the brief

- Region is ap-southeast-2 (Sydney), not ap-south-1: an organization policy denied ECR creation in Mumbai.
- The VM runs Ubuntu 26.04 instead of 24.04.
- Production uses the volume shoplite-pgdata; up.sh and down.sh use pgdata as in the brief.
- Hadolint ignore DL3018 (inventory Dockerfile): apk add ca-certificates is not version-pinned, because Alpine package versions change with the base image.

## Kubernetes

Cluster run on the local laptop (WSL2, minikube profile `shoplite`, 3 nodes, Calico) as instructed by the trainer. All manifests are in `k8s/`. Secrets are never in Git (`docs/secrets.example.yaml` has dummy values only).

### Prepare the cluster

First time only. To restart an existing cluster use `minikube start -p shoplite`.

~~~
minikube start -p shoplite --driver=docker --container-runtime=containerd --cni=calico --nodes=3
kubectl apply -f k8s/00-namespace.yaml
~~~

### Create the Secrets

Database Secret (random password, never printed or committed):

~~~
PW=$(openssl rand -hex 16)
kubectl -n shoplite create secret generic shoplite-db \
  --from-literal=POSTGRES_USER=shop --from-literal=POSTGRES_PASSWORD="$PW" \
  --from-literal=POSTGRES_DB=shopdb --from-literal=DB_USER=shop \
  --from-literal=DB_PASSWORD="$PW"
unset PW
~~~

ECR pull Secret. The token expires after 12 hours, so recreate it before any new image pull (deploy, redeploy, new node). In CloudShell run:

~~~
export AWS_PAGER=""
aws ecr get-login-password --region ap-southeast-2
~~~

Then in WSL, paste the token at the hidden prompt:

~~~
read -rs TOKEN
kubectl -n shoplite delete secret ecr-pull --ignore-not-found
kubectl -n shoplite create secret docker-registry ecr-pull \
  --docker-server=882334274623.dkr.ecr.ap-southeast-2.amazonaws.com \
  --docker-username=AWS --docker-password="$TOKEN"
unset TOKEN
~~~

### Deploy

~~~
kubectl apply -f k8s/
kubectl -n shoplite get pods -w
~~~

All 9 Pods should reach Running 1/1. Postgres is pinned to node `shoplite-m03` with a nodeSelector, because minikube's default storage keeps volume data on one node's disk and the data would be lost if the Pod moved to another node.

### Open the shop

~~~
kubectl -n shoplite port-forward svc/frontend 8080:80
~~~

Then open http://localhost:8080 in the browser on the laptop. Screenshot: `docs/evidence/shop-localhost-8080.png`. The NodePort also works inside WSL at `http://$(minikube ip -p shoplite):30080`.

### Tear down

~~~
kubectl delete namespace shoplite
~~~

This deletes the Pods and the database volume (the data is lost). To redeploy, create the namespace, both Secrets and apply `k8s/` again as above. To stop the cluster but keep it, use `minikube stop -p shoplite`.

### Tests

All 12 tests are in `docs/evidence/k8s-tests.md`. Test 11 was first run without the nodeSelector and failed (data lost); it passed after the fix.
