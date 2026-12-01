# Kubernetes tests

Cluster run on the local laptop (WSL2, minikube profile shoplite) as instructed by the trainer.

## Test 1

```
$ kubectl get pods,svc,pvc,networkpolicy -n shoplite
NAME                             READY   STATUS    RESTARTS   AGE
pod/catalog-5669644d9b-2fv9l     1/1     Running   0          56m
pod/catalog-5669644d9b-mfblh     1/1     Running   0          56m
pod/frontend-7c5b688fc8-brfdv    1/1     Running   0          56m
pod/frontend-7c5b688fc8-f7v2g    1/1     Running   0          56m
pod/inventory-69dd755678-g5dwh   1/1     Running   0          56m
pod/inventory-69dd755678-z9stw   1/1     Running   0          56m
pod/orders-7b64c754b4-9vpwf      1/1     Running   0          56m
pod/orders-7b64c754b4-j8lzq      1/1     Running   0          56m
pod/postgres-0                   1/1     Running   0          56m

NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/catalog     ClusterIP   10.103.135.19   <none>        3000/TCP       56m
service/frontend    NodePort    10.100.61.251   <none>        80:30080/TCP   56m
service/inventory   ClusterIP   10.110.69.129   <none>        8081/TCP       56m
service/orders      ClusterIP   10.111.90.131   <none>        8082/TCP       56m
service/postgres    ClusterIP   10.107.87.67    <none>        5432/TCP       56m

NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-aeab622d-a7e3-4a38-9764-eae425ccc9f7   1Gi        RWO            standard       <unset>                 56m

NAME                                                           POD-SELECTOR    AGE
networkpolicy.networking.k8s.io/allow-catalog-ingress          app=catalog     56m
networkpolicy.networking.k8s.io/allow-frontend-from-anywhere   app=frontend    56m
networkpolicy.networking.k8s.io/allow-inventory-ingress        app=inventory   56m
networkpolicy.networking.k8s.io/allow-orders-ingress           app=orders      56m
networkpolicy.networking.k8s.io/allow-postgres-ingress         app=postgres    56m
networkpolicy.networking.k8s.io/default-deny-ingress           <none>          56m
networkpolicy.networking.k8s.io/postgres-deny-egress           app=postgres    56m
```

## Test 2

```
$ curl -sI http://$FRONTEND | head -5
HTTP/1.1 200 OK
Server: nginx/1.31.10
Date: Tue, 01 Dec 2026 08:23:36 GMT
Content-Type: text/html
Content-Length: 393
```

## Test 3

```
$ curl -s http://$FRONTEND/api/catalog/products
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 4 (stock before)

```
$ curl -s http://$FRONTEND/api/inventory/stock/1
{"productId":1,"quantity":20}
```

## Test 4 (post order)

```
$ curl -s -i -X POST http://$FRONTEND/api/orders/orders -H "Content-Type: application/json" -d "{\"productId\":1,\"quantity\":2}"
HTTP/1.1 201 
Server: nginx/1.31.10
Date: Tue, 01 Dec 2026 08:24:15 GMT
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive

{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-12-01T08:24:15.470988"}
```

## Test 4 (stock after)

```
$ curl -s http://$FRONTEND/api/inventory/stock/1
{"productId":1,"quantity":18}
```

## Test 5

```
$ kubectl get svc -A | grep NodePort
shoplite      frontend     NodePort    10.100.61.251   <none>        80:30080/TCP             57m
```

## Test 6

```
$ kubectl run tmp -n shoplite --rm -i --image=busybox:1.37 --restart=Never </dev/null -- wget -T 3 -qO- http://catalog:3000/health
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
wget: download timed out
pod "tmp" deleted from shoplite namespace
pod shoplite/tmp terminated (Error)

```

## Test 7

```
$ kubectl exec -n shoplite deploy/frontend -- wget -qO- http://catalog:3000/health
{"status":"ok"}
```

## Test 8

```
$ kubectl exec -n shoplite deploy/frontend -- wget -T 3 -qO- http://postgres:5432
wget: download timed out
command terminated with exit code 1

```

## Test 9

```
$ kubectl exec -n shoplite postgres-0 -- wget -T 5 -qO- https://example.com
wget: bad address 'example.com'
command terminated with exit code 1

```

## Test 10 (delete catalog pods)

```
$ kubectl delete pod -n shoplite -l app=catalog; sleep 5; kubectl wait --for=condition=ready pod -l app=catalog -n shoplite --timeout=150s; kubectl get pods -n shoplite -l app=catalog
pod "catalog-5669644d9b-2fv9l" deleted from shoplite namespace
pod "catalog-5669644d9b-mfblh" deleted from shoplite namespace
pod/catalog-5669644d9b-67l4l condition met
pod/catalog-5669644d9b-hgdjw condition met
NAME                       READY   STATUS    RESTARTS   AGE
catalog-5669644d9b-67l4l   1/1     Running   0          10s
catalog-5669644d9b-hgdjw   1/1     Running   0          10s

```

## Test 10 (test 3 again)

```
$ curl -s http://$FRONTEND/api/catalog/products
[{"id":1,"name":"Keyboard","price":4500},{"id":2,"name":"Mouse","price":1800},{"id":3,"name":"Monitor","price":32000}]
```

## Test 11 (orders before)

```
$ curl -s http://$FRONTEND/api/orders/orders
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-12-01T08:24:15.470988"}]
```

## Test 11 (delete postgres-0)

```
$ kubectl delete pod -n shoplite postgres-0; sleep 5; kubectl wait --for=condition=ready pod/postgres-0 -n shoplite --timeout=180s; sleep 15
pod "postgres-0" deleted from shoplite namespace
pod/postgres-0 condition met

```

## Test 11 (orders after)

```
$ curl -s http://$FRONTEND/api/orders/orders
[]
```

## Test 11 (note)

The first attempt above returned an empty list. minikube standard storage keeps the volume on one node, and postgres-0 was rescheduled to a different node (m03 to m02) and found an empty folder. Fix: nodeSelector kubernetes.io/hostname: shoplite-m03 in k8s/10-postgres.yaml. The data on m03 was intact. Test 11 is repeated below.

## Test 11 (orders before, repeated)

```
$ curl -s http://$FRONTEND/api/orders/orders
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-12-01T08:24:15.470988"}]
```

## Test 11 (delete postgres-0, repeated)

```
$ kubectl delete pod -n shoplite postgres-0; sleep 5; kubectl wait --for=condition=ready pod/postgres-0 -n shoplite --timeout=180s; sleep 15; kubectl get pod postgres-0 -n shoplite -o wide
pod "postgres-0" deleted from shoplite namespace
pod/postgres-0 condition met
NAME         READY   STATUS    RESTARTS   AGE   IP              NODE           NOMINATED NODE   READINESS GATES
postgres-0   1/1     Running   0          23s   10.244.162.72   shoplite-m03   <none>           <none>

```

## Test 11 (orders after, repeated)

```
$ curl -s http://$FRONTEND/api/orders/orders
[{"id":1,"productId":1,"quantity":2,"total":9000.00,"createdAt":"2026-12-01T08:24:15.470988"}]
```

## Test 12 (roll forward to 95d1e7b)

```
$ kubectl apply -f k8s/30-frontend.yaml; kubectl rollout status deploy/frontend -n shoplite --timeout=180s; kubectl get deploy frontend -n shoplite -o jsonpath="{.spec.template.spec.containers[0].image}"; echo; curl -s http://$FRONTEND/ | grep -o "<title>.*</title>"
deployment.apps/frontend configured
service/frontend unchanged
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
882334274623.dkr.ecr.ap-southeast-2.amazonaws.com/shoplite/frontend:95d1e7b
<title>ShopLite Demo v2</title>

```

## Test 12 (rollback)

```
$ kubectl rollout undo deploy/frontend -n shoplite; kubectl rollout status deploy/frontend -n shoplite --timeout=180s; kubectl get deploy frontend -n shoplite -o jsonpath="{.spec.template.spec.containers[0].image}"; echo; curl -s http://$FRONTEND/ | grep -o "<title>.*</title>"
Warning: resource deployments/frontend was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/frontend rolled back
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
882334274623.dkr.ecr.ap-southeast-2.amazonaws.com/shoplite/frontend:b26b49b
<title>ShopLite</title>

```

## Notes

- Test 6 was run with -i and </dev/null instead of -it, because the helper script has no terminal.
