# ShopLite on Kubernetes, Part 2: test evidence

Cluster run on the local laptop (WSL2, minikube profile shoplite) as instructed by the trainer.

Date: 5 Dec 2026. Window for all commands: WSL (kubectl). LoadBalancer IP: 192.168.49.200.

## Test 1: Traefik is a LoadBalancer with an EXTERNAL-IP

Command: `kubectl -n traefik get svc traefik`

~~~
NAME      TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)                      AGE
traefik   LoadBalancer   10.105.32.236   192.168.49.200   80:30081/TCP,443:30443/TCP   3d11h
~~~

Result: PASS.

## Test 2: Host shoplite.test returns 200

Command: `curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: shoplite.test' http://192.168.49.200/`

~~~
200
~~~

Result: PASS.

## Test 3: Access by IP returns 404

Command: `curl -s -o /dev/null -w "%{http_code}\n" http://192.168.49.200/`

~~~
404
~~~

Result: PASS.

## Test 4: Every Service is ClusterIP

Command: `kubectl -n shoplite get svc`

~~~
NAME        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
catalog     ClusterIP   10.107.216.133   <none>        3000/TCP   4d7h
frontend    ClusterIP   10.105.154.47    <none>        80/TCP     4d7h
inventory   ClusterIP   10.104.13.139    <none>        8081/TCP   4d7h
orders      ClusterIP   10.96.144.114    <none>        8082/TCP   4d7h
postgres    ClusterIP   10.106.164.1     <none>        5432/TCP   4d7h
~~~

Result: PASS. No NodePort and no LoadBalancer in namespace shoplite.

## Test 6: kubectl top shows CPU and memory

Commands: `kubectl top nodes` and `kubectl top pods -n shoplite`

~~~
NAME           CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
shoplite       585m         14%      1718Mi          17%
shoplite-m02   256m         6%       1243Mi          12%
shoplite-m03   253m         6%       1206Mi          12%

NAME                         CPU(cores)   MEMORY(bytes)
catalog-5669644d9b-9f8r5     1m           47Mi
catalog-5669644d9b-llb2t     1m           56Mi
frontend-59bc987b9-bd9wg     1m           7Mi
frontend-59bc987b9-fdr7s     1m           7Mi
inventory-797847cddc-5g9xg   1m           5Mi
inventory-797847cddc-dpffc   1m           3Mi
orders-775c98b986-6pq9l      8m           144Mi
orders-775c98b986-z5jqs      8m           124Mi
postgres-0                   11m          41Mi
~~~

Result: PASS. metrics-server gives CPU and memory for nodes and Pods.

## Test 7: 4 HPAs with a percentage in TARGETS

Command: `kubectl get hpa -n shoplite`

~~~
NAME        REFERENCE              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 1%/60%   2         5         2          33m
frontend    Deployment/frontend    cpu: 2%/60%   2         5         2          33m
inventory   Deployment/inventory   cpu: 2%/60%   2         5         2          33m
orders      Deployment/orders      cpu: 3%/60%   2         5         2          33m
~~~

Result: PASS. All 4 HPAs show a real CPU percentage, min 2, max 5, target 60%.

## Test 5: Requests are spread across all frontend Pods

Commands (50 requests through the LoadBalancer, then count the access-log lines per frontend Pod):

~~~
for i in $(seq 1 50); do curl -s -o /dev/null -H 'Host: shoplite.test' "http://192.168.49.200/?t5=$i"; done
for p in $(kubectl -n shoplite get pods -l app=frontend -o name); do echo "$p: $(kubectl -n shoplite logs $p | grep -c 't5=')"; done
~~~

Output:

~~~
pod/frontend-59bc987b9-bd9wg: 25
pod/frontend-59bc987b9-fdr7s: 25
~~~

Result: PASS. Both frontend Pods served requests (25 + 25 = 50). Each request has a unique path /?t5=N, so kubelet probe lines are not counted.

## Test 8: Load test scales catalog and frontend up

Commands:

~~~
kubectl scale deployment loadgen --replicas=1 -n shoplite
kubectl get hpa -n shoplite -w
~~~

Watch output (selected lines):

~~~
frontend    Deployment/frontend    cpu: 74%/60%    2   5   2   38m
catalog     Deployment/catalog     cpu: 111%/60%   2   5   2   38m
frontend    Deployment/frontend    cpu: 74%/60%    2   5   3   38m
catalog     Deployment/catalog     cpu: 111%/60%   2   5   4   38m
orders      Deployment/orders      cpu: 2%/60%     2   5   2   41m
inventory   Deployment/inventory   cpu: 3%/60%     2   5   2   42m
~~~

Final state under load:

~~~
NAME        REFERENCE              TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 59%/60%   2         5         4          53m
frontend    Deployment/frontend    cpu: 53%/60%   2         5         3          53m
inventory   Deployment/inventory   cpu: 2%/60%    2         5         2          53m
orders      Deployment/orders      cpu: 2%/60%    2         5         2          53m
~~~

Result: PASS. Catalog and frontend grew above 2 replicas (catalog 4, frontend 3). Inventory and orders stayed at 2. Loadgen was started with kubectl scale only.

Note: one new catalog Pod was slow to start because image pulls on this laptop are slow (a short Docker Hub network error for the busybox init image, then a slow ECR pull). It was not caused by the files.

## Test 9: After loadgen stops, replicas return to 2

Commands:

~~~
kubectl scale deployment loadgen --replicas=0 -n shoplite
kubectl get hpa -n shoplite -w
~~~

Watch output (selected lines):

~~~
catalog     Deployment/catalog     cpu: 17%/60%   2   5   5   57m
frontend    Deployment/frontend    cpu: 2%/60%    2   5   2   57m
catalog     Deployment/catalog     cpu: 1%/60%    2   5   2   57m
~~~

Final state:

~~~
NAME        REFERENCE              TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
catalog     Deployment/catalog     cpu: 1%/60%   2         5         2          62m
frontend    Deployment/frontend    cpu: 2%/60%   2         5         2          62m
inventory   Deployment/inventory   cpu: 2%/60%   2         5         2          62m
orders      Deployment/orders      cpu: 2%/60%   2         5         2          62m
~~~

Result: PASS. About 5 minutes after loadgen was stopped, all 4 Deployments were back at 2 replicas. There are 9 Pods in total (2 each plus postgres-0).

## Test 10: Manual backup Job

Command: `kubectl -n shoplite create job --from=cronjob/db-backup dbbackup-now`

First run failed with "Permission denied" for /backups (the volume belongs to root, the backup runs as user 70). Fix in k8s/80-backup.yaml: init container fix-permissions (busybox:1.37) runs chown 70:70 /backups. Second run:

~~~
NAME           STATUS     COMPLETIONS   DURATION   AGE
dbbackup-now   Complete   1/1           8s         8s

total 4
-rw-r--r--    1 postgres postgres      1200 Dec  6 01:31 shopdb-2026-12-06-013139.sql.gz
~~~

Result: PASS. The Job completed and a new file appeared in db-backups.

## Test 11: Restore the newest backup into restore_check

A temporary Pod (label app: db-backup, node shoplite-m03, user 70, requests and limits set) mounted db-backups read-only. It ran createdb restore_check, then gunzip and psql with the newest file. The Pod was deleted after the test.

Orders in shopdb before the restore: 2.

Pod log:

~~~
restoring /backups/shopdb-2026-12-06-013139.sql.gz
 orders_in_restore_check
-------------------------
                       2
(1 row)
~~~

Check from the Postgres Pod after the restore:

~~~
    datname
---------------
 restore_check
 shopdb
(2 rows)

 orders_in_restore_check
-------------------------
                       2
(1 row)

 orders_in_shopdb
------------------
                2
(1 row)
~~~

Result: PASS. restore_check has the same orders count (2) as shopdb.

## Test 12: Only the newest 7 backups are kept

Command (8 Jobs, one after the other, from the CronJob):

~~~
for i in 1 2 3 4 5 6 7 8; do kubectl -n shoplite create job --from=cronjob/db-backup dbbackup-t12-$i && kubectl -n shoplite wait --for=condition=complete job/dbbackup-t12-$i --timeout=120s || break; sleep 2; done
kubectl -n shoplite logs job/dbbackup-t12-8
~~~

All 8 Jobs completed. Log of the last Job (the ls -l of /backups):

~~~
total 28
-rw-r--r--    1 postgres postgres      1200 Dec  6 01:37 shopdb-2026-12-06-013724.sql.gz
-rw-r--r--    1 postgres postgres      1201 Dec  6 01:37 shopdb-2026-12-06-013733.sql.gz
-rw-r--r--    1 postgres postgres      1201 Dec  6 01:37 shopdb-2026-12-06-013740.sql.gz
-rw-r--r--    1 postgres postgres      1200 Dec  6 01:37 shopdb-2026-12-06-013748.sql.gz
-rw-r--r--    1 postgres postgres      1199 Dec  6 01:37 shopdb-2026-12-06-013758.sql.gz
-rw-r--r--    1 postgres postgres      1199 Dec  6 01:38 shopdb-2026-12-06-013806.sql.gz
-rw-r--r--    1 postgres postgres      1199 Dec  6 01:38 shopdb-2026-12-06-013815.sql.gz
~~~

Result: PASS. There were 9 backup files in total (1 from Test 10 and 8 from this test). Only the newest 7 remain. The two oldest were deleted, including the Test 10 file.

Note: kubectl get jobs shows only 3 Jobs (dbbackup-t12-6 to 8) because the CronJob has successfulJobsHistoryLimit: 3.
