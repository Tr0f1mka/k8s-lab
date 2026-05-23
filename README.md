# Лабораторная работа по Kubernetes

Конфигурация kubernetes для микросервисного мессенджера.
Использование `kustomize`-конфигураций для `dev` и `prod` и GitOps-деплой через Argo CD.

## Структура репозитория
```
k8s/
    base/                         - базовые манифесты
        bff.yaml
        configmap.yaml
        frontend.yaml
        kustomization.yaml
        message-service.yaml
        migrate-messages-job.yaml
        migrate-users-job.yaml
        minio.yaml
        namespace.yaml
        postgres-pvc.yaml
        postgres.yaml
        secret.yaml
        storage.yaml
        user-service.yaml
    overlays/
        dev/                      - конфигурации для разработки
            csi-s3-secret.yaml
            kustomization.yaml
            patches/
                resources.yaml
            secrets.yaml
        prod/                     - конфигурации для прода
            csi-s3-secret.yaml
            kustomization.yaml
            patches/
                affinity.yaml
                replicas.yaml
                resources.yaml
            secrets.yaml
argocd/                           - Application для messager
    application.yaml
docs/
    doc.md                        - Отчёт: различия конфигураций, проверки
```

Подробности [`здесь`](docs/doc.md)