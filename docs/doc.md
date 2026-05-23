# Лабораторная работа по Kubernetes: мессенджер

## Архитектура приложения

| Компонент | Образ | Порт | Роль |
|---|---|---|---|
| frontend | mablinov2704/frontend | 80 | SPA, точка входа |
| bff | mablinov2704/bff | 8080 | Backend For Frontend |
| user-service | mablinov2704/user-service | 8081 | Управление пользователями |
| message-service | mablinov2704/message-service | 8082 | Сообщения и файлы |
| postgres | postgres:16-alpine | 5432 | Единая БД (2 БД внутри) |
| minio | minio/minio | 9000/9001 | S3-совместимое хранилище |
| migrate-* | ghcr.io/kukymbr/goose-docker | — | Миграции БД |

---

## Различия между окружениями dev и prod

| Параметр | dev | prod |
|---|---|---|
| **Реплики** | | |
| frontend | 1 | 2 |
| bff | 1 | 2 |
| user-service | 1 | 2 |
| message-service | 1 | 2 |
| **Resources (requests/limits)** | | |
| frontend | 100m/128Mi → 200m/256Mi | 200m/256Mi → 500m/512Mi |
| bff | 150m/192Mi → 300m/384Mi | 300m/384Mi → 600m/768Mi |
| user-service | 150m/192Mi → 300m/384Mi | 300m/384Mi → 600m/768Mi |
| message-service | 150m/192Mi → 300m/384Mi | 300m/384Mi → 600m/768Mi |
| postgres | 250m/512Mi → 500m/1Gi | 500m/1Gi → 1000m/2Gi |
| **Теги образов** | latest | v1.0.0 (фиксированный semver) |

---

## nodeAffinity (только для prod)

| Сервис | Правило (required) |
|---|---|
| postgres | `workload=system` |
| minio | `workload=system` |
| frontend | `workload=app` |
| bff | `workload=app` |
| user-service | `workload=app` |
| message-service | `workload=app` |

## Запуск
```bash
# Применить окружение
kubectl apply -k k8s/overlays/dev/
# Проверить готовность
kubectl get pods -n messenger
# Открыть frontend
minikube service frontend -n messenger
```
## Установка ArgoCD
```bash
# Создать namespace
kubectl create namespace argocd
# Установить Argo CD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# Применить Application
kubectl apply -f argocd/application.yaml
# Проверить
kubectl get applications -n argocd
```

## Результаты проверок
### 1. Kustomize сборка без ошибок
```bash
$ kustomize build k8s/overlays/dev/ > /dev/null && echo "OK"
OK

$ kustomize build k8s/overlays/prod/ > /dev/null && echo "OK"
OK
```
### 2. Все поды в состоянии Running/Completed
```bash
$ kubectl get pods -n messager-dev
NAME                               READY   STATUS      RESTARTS   AGE
bff-74cc6bc7c7-d478l               1/1     Running     0          13m
frontend-844bd4c45d-76rkr          1/1     Running     0          13m
message-service-7549fb5fd5-cr2ts   1/1     Running     0          13m
migrate-messages-gzn68             0/1     Completed   0          13m
migrate-users-ms6v9                0/1     Completed   0          13m
minio-75f6c95c7b-b4pj4             1/1     Running     0          13m
postgres-66f696f4ff-mm6r7          1/1     Running     0          13m
user-service-9c7896794-vmhhh       1/1     Running     0          13m
```
### 3. Frontend доступен снаружи кластера
```
$ kubectl get svc frontend -n messager-dev
NAME       TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
frontend   NodePort   10.104.86.82   <none>        80:30080/TCP   14m
127.0.0.1:8080
```
### 4. Миграции выполнены
```bash
$ kubectl get jobs -n messenger
NAME               STATUS     COMPLETIONS   DURATION   AGE
migrate-messages   Complete   1/1           25s        13m
migrate-users      Complete   1/1           23s        13m
```
### 5. Загрузка файлов через S3 CSI работает
```bash
$ kubectl exec -n messenger deployment/message-service -- touch /app/uploads/test.txt
$ kubectl exec -n messenger deployment/message-service -- ls -la /app/uploads/
-rw-r--r--  1 root  root     0 May 23 13:49 test.txt
```
### 6. Argo CD
```bash
# Установка
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --server-side --force-conflicts
# Применение Application
kubectl apply -f argocd/application.yaml
$ kubectl get applications -n argocd
NAME           SYNC STATUS   HEALTH STATUS
messager-dev   Synced        Healthy
```
ArgoCD синхронизировался с GitHub. Автоматический sync с `prune: true` и `selfHeal: true` работает.