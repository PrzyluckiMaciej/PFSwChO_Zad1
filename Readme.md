# Sprawozdanie - zadanie 1

### A. Utworzenie klastra
Utworzono klaster z czterema węzłami, pluginem CNI Calico oraz sterownikiem Docker przy użyciu polecenia:

```
minikube start --cni=calico --nodes=4 -d docker -p task-cluster
```

Po czym nadano węzłom etykiety:

```
kubectl label node task-cluster-m02 node-role=worker-a
kubectl label node task-cluster-m03 node-role=worker-b
kubectl label node task-cluster-m04 node-role=worker-c
```

Weryfikacja węzłów w klastrze:

```
kubectl get nodes

NAME               STATUS   ROLES           AGE     VERSION
task-cluster       Ready    control-plane   3m51s   v1.34.0
task-cluster-m02   Ready    <none>          3m9s    v1.34.0
task-cluster-m03   Ready    <none>          2m28s   v1.34.0
task-cluster-m04   Ready    <none>          100s    v1.34.0
```

### B. Manifesty przestrzeni nazw, deploymentów, podów i serwisów

Utworzono kolejno manifesty dla wymaganych obiektów:
- Przestrzeni nazw [frontend](/Manifests/Namespaces/frontend-ns.yaml) oraz [backend](/Manifests/Namespaces/backend-ns.yaml)
```
kubectl get ns

NAME              STATUS   AGE
backend           Active   2m53s
default           Active   14m
frontend          Active   2m53s
kube-node-lease   Active   14m
kube-public       Active   14m
kube-system       Active   14m
```

- Deploymentów [frontend](/Manifests/Deployments/frontend-deploy.yaml) oraz [backend](/Manifests/Deployments/backend-deploy.yaml)
```
kubectl get deploy -n frontend

NAME       READY   UP-TO-DATE   AVAILABLE   AGE
frontend   3/3     3            3           3m58s
```
```
kubectl get deploy -n backend

NAME      READY   UP-TO-DATE   AVAILABLE   AGE
backend   1/1     1            1           4m23s
```

- Poda [my-sql](/Manifests/Pods/my-sql-pod.yaml)
```
kubectl get pods -n backend

NAME                       READY   STATUS    RESTARTS   AGE
backend-8476c56f58-c9dp6   1/1     Running   0          6m29s
my-sql                     1/1     Running   0          6m29s
```

- Serwisów [frontend](/Manifests/Services/frontend-svc.yaml), [backend](/Manifests/Services/backend-svc.yaml) oraz [my-sql](/Manifests/Services/my-sql-svc.yaml)
```
kubectl get svc -n frontend

NAME               TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
frontend-service   NodePort   10.111.128.237   <none>        80:30080/TCP   5m17s
```
```
kubectl get svc -n backend

NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
backend-service   ClusterIP   10.109.85.72   <none>        80/TCP     5m36s
my-sql-service    ClusterIP   10.98.56.54    <none>        3306/TCP   5m36s
```

### C. Opracowanie polityki sieciowej

Logika działania polityk:

1. Frontend
- Domyślnie brak ruchu wychodzącego poza dozwolony.
- Dozwolony jest wyłącznie ruch egress TCP/80 do Pod-ów backend w przestrzeni nazw backend. [[manifest](/Manifests/Network-Policies/frontend-egress-backend.yaml)]

2. Backend
- Ruch przychodzący (ingress) do Pod-ów backend dozwolony wyłącznie z Pod-ów frontend na porcie 80. [[manifest](/Manifests/Network-Policies/backend-ingress-frontend.yaml)]
- Ruch wychodzący (egress) [[manifest](/Manifests/Network-Policies/backend-egress.yaml)]:
    - do Pod-a my-sql tylko na porcie 3306,
    - do Pod-ów frontend w namespace frontend (HTTP/80).

3. MySQL
- Ruch przychodzący ograniczony wyłącznie do Pod-ów backend na porcie 3306. [[manifest](/Manifests/Network-Policies/my-sql-ingress-backend.yaml)]

4. DNS
- Wprowadzenie polityk egress skutkowało domyślną blokadą ruchu DNS, co wymusiło jawne dopuszczenie ruchu na porcie 53 (wykorzystywanym przez CoreDNS w przestrzeni nazw kube-system). [[manifest](/Manifests/Network-Policies/allow-dns-egress-frontend.yaml)]

Weryfikacja uruchomionych polityk sieciowych:
```
kubectl get netpol -n frontend

NAME                      POD-SELECTOR   AGE
allow-dns-egress          app=frontend   20m
frontend-egress-backend   app=frontend   26m
```
```
kubectl get netpol -n backend

NAME                       POD-SELECTOR   AGE
allow-dns-egress           app=backend    6s
backend-egress             app=backend    25m
backend-ingress-frontend   app=backend    25m
mysql-ingress-backend      app=my-sql     25m
```

Testy poprawności działania polityk sieciowych:
1. Połączenia dozwolone
- Frontend -> Backend:80
```
kubectl exec -n frontend frontend-59b5cd5bd9-8j6pz -- curl http://backend-service.backend.svc.cluster.local

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

- Backend -> my-sql:3306
    - Utworzono pod testowy [test-backend](/Manifests/Pods/test-backend.yaml) i wykonano w nim polecenie:
```
kubectl exec -n backend test-backend -- sh -c "export MYSQL_PWD=example; mysqladmin --connect-timeout=5 -h my-sql-service -P 3306 -uroot ping"

mysqld is alive
```

- Backend -> Frontend
```
kubectl exec -n backend backend-8476c56f58-c9dp6  -- curl -m 3 http://frontend-service.frontend.svc.cluster.local

<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

2. Połączenia zablokowane
- Frontend -> my-sql
    - Analogicznie jak w przypadku test-backend
```
kubectl exec -n frontend test-frontend -- sh -c "export MYSQL_PWD=example; mysqladmin --connect-timeout=5 -h my-sql-service -P 3306 -uroot ping"

mysqladmin: connect to server at 'my-sql-service' failed
error: 'Unknown MySQL server host 'my-sql-service' (11)'
Check that mysqld is running on my-sql-service and that the port is 3306.
You can check this by doing 'telnet my-sql-service 3306'
command terminated with exit code 1
```

- Frontend -> inna przestrzeń nazw
```
kubectl exec -n frontend frontend-59b5cd5bd9-8j6pz -- curl -m 3 https://kubernetes.default.svc

curl: (28) Connection timed out after 3002 milliseconds
command terminated with exit code 28
```

- Backend -> Internet
```
kubectl exec -n backend backend-8476c56f58-c9dp6  -- curl -m 3 https://google.com

curl: (28) Connection timed out after 3001 milliseconds
command terminated with exit code 28
```

- Inny pod -> Backend
```
kubectl run test --rm -it --image=busybox --restart=Never -- sh

# wget -T 3 http://backend-service.backend.svc.cluster.local
Connecting to backend-service.backend.svc.cluster.local (10.109.85.72:80)
wget: download timed out
```

### D. Ograniczenie zasobów
Zdefiniowano quoty dla przestrzeni nazw [frontend](/Manifests/Quotas/frontend-quota.yaml) oraz [backend](/Manifests/Quotas/backend-quota.yaml).

```
kubectl get quota -n frontend

NAME             REQUEST                                                    LIMIT                                      AGE
frontend-quota   pods: 3/10, requests.cpu: 0/1, requests.memory: 0/1536Mi   limits.cpu: 0/1, limits.memory: 0/1536Mi   109s
```

```
kubectl get quota -n backend

NAME            REQUEST                                                LIMIT                                   AGE
backend-quota   pods: 2/3, requests.cpu: 0/1, requests.memory: 0/1Gi   limits.cpu: 0/1, limits.memory: 0/1Gi   22s
```

### E. Autoskaler dla Frontendu
Utworzono [manifest](/Manifests/HPA/frontend-hpa.yaml) dla autoskalera dla deploymentu Frontend, który w zależności od zużycia zasobów obsługuje ilość replik w zakresie od 1 do 10 (maksymalna liczba replik zdefiniowana przez quotę). W momencie gdy średnie zużycie CPU przekroczy 40% autoskaler zwiększy liczbę Pod-ów. 

## G. Testy obciążenia Deployment-u frontend

Na jednym z podów Frontend uruchomiono pętlę nieskończoną, w celu wygenerowania obicążenia:
```
kubectl exec -n frontend frontend-58b564669c-b4rl6  -- /bin/sh -c "while true; do :; done"
```

W wyniku czego można było zaobserwować działanie autoskalera:
```
kubectl get hpa frontend-hpa -n frontend -w

frontend-hpa   Deployment/frontend   cpu: 0%/40%          1         10        3          60s
frontend-hpa   Deployment/frontend   cpu: 56%/40%         1         10        3          2m
frontend-hpa   Deployment/frontend   cpu: 56%/40%         1         10        5          2m15s
frontend-hpa   Deployment/frontend   cpu: 66%/40%         1         10        5          3m
frontend-hpa   Deployment/frontend   cpu: 40%/40%         1         10        5          4m1s
```