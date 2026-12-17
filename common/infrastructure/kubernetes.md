# Kubernetes

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

**Kubernetes** — система управления контейнерными workload. Controllers согласуют фактическое состояние с описанным желаемым: число [replicas](../GLOSSARY.md#term-replica), обновление, сеть и другие ресурсы. Наличие Kubernetes не обеспечивает корректность приложения и БД автоматически.

## Pod, Deployment, Service и Ingress

[Pod](../GLOSSARY.md#term-pod) — единица запуска контейнеров с общей сетью и частью ресурсов. Deployment управляет репликами и обновлением stateless workload. Service даёт стабильную точку доступа к выбранным Pods. Ingress описывает [HTTP](../GLOSSARY.md#term-http)-маршрутизацию и требует controller; сам объект не создаёт рабочий [proxy](../GLOSSARY.md#term-proxy) автоматически.

## Readiness, liveness и startup probes

Readiness управляет готовностью принимать трафик через Service. Liveness при повторном провале инициирует restart [контейнера](../GLOSSARY.md#term-container). Startup даёт приложению запуститься до включения остальных probes. Не связывай liveness с временной недоступностью общей БД: можно получить массовые рестарты. [Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/).

## Requests, limits и HPA

Requests участвуют в планировании и распределении ресурсов. CPU limit может приводить к [throttling](../GLOSSARY.md#term-throttling), memory limit — к OOM kill при исчерпании. Правила зависят от [runtime](../GLOSSARY.md#term-runtime)/cgroups. HPA по CPU utilization требует подходящих requests и не решает автоматически ограничение БД.

## Завершение Pod

Начинается termination, [endpoint](../GLOSSARY.md#term-endpoint) перестаёт считаться готовым для обычного трафика, выполняется preStop при наличии и отправляется сигнал завершения. Изменения сети распространяются не мгновенно. Приложение должно drain текущие операции в общий grace period; preStop тратит этот же бюджет. [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/).

## Secrets и доступ к конфигурации

Base64-представление Secret не является шифрованием. Нужны RBAC, контроль доступа к etcd, encryption at rest по конфигурации и правила выдачи workload. Изменение Secret не гарантирует, что процесс автоматически перечитает его.

## Код: Deployment и Service

Учебный manifest. Образ-заглушку замени доступным образом приложения с endpoint `/livez` и `/readyz` на 8080. Livez проверяет процесс, readyz — способность обслужить полезный запрос. Контейнер работает без записи в корневую ФС.

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: registry.example.com/backend/api:COMMIT_SHA
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: "1"
              memory: 256Mi
          securityContext:
            runAsNonRoot: true
            runAsUser: 65532
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          startupProbe:
            httpGet:
              path: /livez
              port: http
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /livez
              port: http
            periodSeconds: 10
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: backend-api
spec:
  selector:
    app: backend-api
  ports:
    - port: 80
      targetPort: http
~~~

Это основа для учебного [namespace](../GLOSSARY.md#term-namespace). Параметры ресурсов выбираются по замерам. В production отдельно нужны размещение по зонам/узлам, сетевые политики и другие требования проекта.

## Диагностика

~~~bash
kubectl get pods -l app=backend-api -o wide
kubectl describe deployment backend-api
kubectl logs deployment/backend-api --tail=100
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl rollout status deployment/backend-api
~~~

Для рестартующего контейнера нужны `kubectl logs POD_NAME --previous` и describe конкретного Pod. Команды выполняй в правильном context/namespace.

## Состояния отказа

Pending часто связан с планированием и ресурсами; ImagePullBackOff — с получением образа; CrashLoopBackOff — с повторным завершением процесса. OOMKilled требует проверки memory limit и поведения приложения. Running/NotReady означает, что контейнер запущен, но готовность к трафику не подтверждена. [Rollback](../GLOSSARY.md#term-rollback) образа не отменяет миграцию БД.

**Типичная ошибка:** говорить, что Running означает готовность приложения обслуживать запросы.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](docker.md)**<br>Docker | [Инфраструктура и выпуск](../../TOPICS.md#инфраструктура-и-выпуск) | **[Далее →](git.md)**<br>Git |

<!-- section-nav:end -->
