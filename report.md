# Отчёт. Упаковка и деплой: Helm и Kustomize

## 01. Копипаста

Потребовалось изменить два Deployment, для пяти окружений было бы пять мест. Расхождение называется configuration drift. Различия окружений следует хранить в values или overlays; общие image, ports и probes — в шаблонах или base.

## 02–03. Чарты и values

Два релиза имеют разные имена объектов, поскольку helpers используют Release.Name и Chart.Name. Тег может брать appVersion по умолчанию, чтобы версия задавалась централизованно, но в этой лабораторной используется явный локальный тег v6 при версии приложения 6.0. В кластер попадают рендеренные объекты, `_helpers.tpl`, Chart.yaml и values не применяются как отдельные ресурсы. `-f` — воспроизводимый файл настроек, `--set` — точечное переопределение. При uninstall Helm удаляет созданный чартом PVC, далее по reclaim policy может удалиться хранилище. Постоянные defaults лежат в values.yaml, окружения имеют отдельные файлы переопределений.

## 04–05. Шаблоны и rollback

Один helper selectorLabels гарантирует совпадение selector и labels Pod. `nindent 4` добавляет новую строку и четыре пробела; `{{-` удаляет предшествующие пробельные символы, может склеить строки YAML. ConfigMap env фиксируется на старте Pod. Для обновления можно вызвать rollout restart либо включить checksum конфигурации в шаблоне Pod. Deployment по умолчанию RollingUpdate: старые поды сохраняются до готовности новых в пределах maxUnavailable. Helm rollback восстанавливает манифесты, данные на PVC не откатываются.

## 06. Игры

Для простого чарта имя Release.Name уникально в namespace; для калькулятора helper комбинирует имя релиза и чарта. NodePort выделяет разные порты для каждого Service. Два релиза из game-chart используют различные image.repository.

## 07–09. Lint, template, Kustomize

Lint и template выполняются до деплоя: lint проверяет чарт, template рендерит YAML. Валидный YAML не гарантирует доступность образа или существование StorageClass. Diff двух рендеров показывает реальные отличия объектов. Helm подставляет values через Go templates, Kustomize изменяет обычные ресурсы патчами. Base без namespace и конфигурации среды применять напрямую опасно. Общие labels добавляются ко всем ресурсам без ручной правки. Хэш имени ConfigMap меняется при изменении содержимого, обновляется ссылка PodTemplate, что запускает rollout. Patch описывает структурное изменение конкретного объекта, `--set` переопределяет значения шаблона. Различия prod/dev хранятся в overlay, общая конфигурация — в base.

## 10. Выбор инструмента

| Критерий | Helm | Kustomize |
|---|---|---|
| Подход | шаблоны Go templates | обычные YAML и патчи |
| Параметры | values.yaml, -f, --set | overlays, patches |
| Релизы и откат | helm history/rollback | предыдущий коммит и apply |
| Состояние в кластере | метаданные релизов в Secret | нет собственного состояния |
| Бинарник | helm | встроен в kubectl или kustomize |
| Условия и циклы | есть | нет шаблонизации |
| Чужие пакеты | готовые чарты из registry/repository | импорт ресурсов как base |

1. PostgreSQL: Helm, готовый чарт содержит стандартные настройки, сервисы и хранилище; параметры задаются через values.
2. Своё приложение и четыре окружения: Kustomize, команда может работать с привычным YAML и патчами. Общие ресурсы находятся в base, изменения — в overlays.
3. При требовании history и rollback выбираю Helm. Его история содержит ревизии и состояние релизов; автора изменений следует дополнительно фиксировать в CI/Git.
4. Разовое повышение replicas: если релиз под Helm, `helm upgrade --reuse-values --set replicaCount=5`, затем вернуть прежнее значение. Для Kustomize — временный патч и `kubectl apply -k`.

В гибридной схеме нужны оба инструмента и контроль промежуточного рендера; при внешнем apply история Helm автоматически не ведётся.

## 11. Инцидент

1. Helm template: в image пропущена закрывающая фигурная скобка, исправлено `}}`.
2. Helm values: `v6.1-dev` отсутствует, исправлено на v6. Проверить рендер и наличие образа. `helm upgrade --wait --timeout 2m` ждёт готовности и сообщает об ошибке.
3. Kustomize: относительный путь `../base` не ведёт к базе, исправлен на `../../kustomize/base`.

## 12. Финальный чарт

`templates/floppy-chart` содержит собственные Chart.yaml, values, Deployment и NodePort Service; test — одна реплика, prod — две через values-prod.yaml. Версия 1.1 отражается в маркировке pod template. Образ собирается с помощью app/game/Dockerfile-floppy.

## Разминки

1. `helm create` создаёт Chart.yaml, values.yaml, templates и charts; даёт примеры helpers и структуры. Минимальный чарт содержит только необходимые ресурсы.
2. Без nindent у вложенного include метки могут оказаться на неверном уровне, Helm рендерит текст и не знает структуру YAML, поэтому проверяется рендер.
3. `kubectl rollout undo` меняет Deployment и не меняет историю Helm. Следующий Helm upgrade может восстановить состояние последнего релиза. Helm rollback создаёт новую ревизию со старой конфигурацией.
4. `kubectl diff -k` сравнивает живые объекты с рендером overlay и показывает будущие изменения. Код 1 — отличия, больше 1 — ошибка; шаг перед apply в CI.

## Практические результаты

Испытательный namespace: `k8s-homework-6-prod`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl create namespace k8s-homework-6-dev
namespace/k8s-homework-6-dev created
```

```text
$ kubectl -n k8s-homework-6-dev apply -f -
deployment.apps/calc-app created
```

```text
$ kubectl -n k8s-homework-6-dev apply -f -
service/calc-app created
```

```text
$ kubectl -n k8s-homework-6-dev rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 of 1 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6-dev exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"dev","hostname":"calc-app-5857666cdc-9jrwz","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6-dev apply -f -
configmap/dev-calc-config-6m894k5c89 created
service/dev-calc-app created
deployment.apps/dev-calc-app created
```

```text
$ kubectl -n k8s-homework-6-dev rollout status deployment/dev-calc-app --timeout=150s
Waiting for deployment "dev-calc-app" rollout to finish: 0 of 1 updated replicas are available...
deployment "dev-calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6-dev exec deploy/dev-calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"dev","hostname":"calc-app-5857666cdc-9jrwz","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6-dev diff -f - (exit 1)
diff -u -N /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-1925868375/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-3675912089/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app
--- /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-1925868375/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app	2026-12-20 23:11:01
+++ /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-3675912089/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app	2026-12-20 23:11:01
@@ -6,7 +6,7 @@
     kubectl.kubernetes.io/last-applied-configuration: |
       {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app.kubernetes.io/managed-by":"kustomize"},"name":"dev-calc-app","namespace":"k8s-homework-6-dev"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"calc"}},"template":{"metadata":{"labels":{"app":"calc"}},"spec":{"containers":[{"env":[{"name":"APP_VERSION","value":"6.0"}],"envFrom":[{"configMapRef":{"name":"dev-calc-config-6m894k5c89"}}],"image":"calc-app:v6","imagePullPolicy":"Never","name":"calc-app","ports":[{"containerPort":5000}]}]}}}}
   creationTimestamp: "2026-12-20T20:11:00Z"
-  generation: 1
+  generation: 2
   labels:
     app.kubernetes.io/managed-by: kustomize
   name: dev-calc-app
@@ -15,7 +15,7 @@
   uid: 7265060b-7312-4c87-98e9-b642fa650ce6
 spec:
   progressDeadlineSeconds: 600
-  replicas: 1
+  replicas: 2
   revisionHistoryLimit: 10
   selector:
     matchLabels:
```

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-dev.yaml
---
# Source: calc/templates/configmap.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/configmap.yaml
# ------------------------------------------------------------
# Конфигурация приложения — тоже из values. APP_VERSION берём
# из Chart.yaml: версия приложения живёт в одном месте.
# ============================================================

apiVersion: v1
kind: ConfigMap

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

data:
  APP_ENV: "dev"        # .Values.env
  APP_VERSION: "6.0"     # .Chart.AppVersion
  DATA_DIR: "/data"

---
# Source: calc/templates/service.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/service.yaml
# ============================================================

apiVersion: v1
kind: Service

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

spec:
  type: ClusterIP      # .Values.service.type
  selector:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
  ports:
    - port: 80
      targetPort: 5000   # .Values.service.targetPort

---
# Source: calc/templates/deployment.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/deployment.yaml
# ------------------------------------------------------------
# Манифест с «дырками», которые Helm заполняет из values.
# Обратите внимание на тег образа: если в values он пуст —
# берётся appVersion из Chart.yaml (пайп через default).
# ============================================================

apiVersion: apps/v1
kind: Deployment

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

spec:
  replicas: 1     # .Values.replicaCount
  selector:
    matchLabels:
      app.kubernetes.io/name: calc
      app.kubernetes.io/instance: calc   # .Release.Name
  template:
    metadata:
      annotations:
        checksum/config: fe6ece6bd5be1ba311e2cc87eff112db2d73712aa246a77fcbe6d803655511fb
      labels:
        app.kubernetes.io/name: calc
        app.kubernetes.io/instance: calc   # .Release.Name
    spec:
      containers:
        - name: calc-app
          image: "calc-app:v6"
          imagePullPolicy: Never
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: calc-calc
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          emptyDir: {}

---
# Source: calc/templates/pvc.yaml
# ============================================================
# Шаблон к заданию 3. Скелет чарта: templates/pvc.yaml
# ------------------------------------------------------------
# PVC создаётся, только если persistence.enabled: true.
# Директива if — первое знакомство с логикой в шаблонах.
# ============================================================
```

```text
$ kubectl create namespace k8s-homework-6-prod
namespace/k8s-homework-6-prod created
```

```text
$ kubectl -n k8s-homework-6-prod apply -f -
deployment.apps/calc-app created
```

```text
$ kubectl -n k8s-homework-6-prod apply -f -
service/calc-app created
```

```text
$ kubectl -n k8s-homework-6-prod rollout status deployment/calc-app --timeout=150s
Waiting for deployment "calc-app" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "calc-app" rollout to finish: 2 of 3 updated replicas are available...
deployment "calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6-prod exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-app-fc6bdf649-lnrjw","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6-prod apply -f -
configmap/prod-calc-config-t28bd96kb5 created
service/prod-calc-app created
deployment.apps/prod-calc-app created
```

```text
$ kubectl -n k8s-homework-6-prod rollout status deployment/prod-calc-app --timeout=150s
Waiting for deployment "prod-calc-app" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "prod-calc-app" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "prod-calc-app" rollout to finish: 2 of 3 updated replicas are available...
deployment "prod-calc-app" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6-prod exec deploy/prod-calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-app-fc6bdf649-lnrjw","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6-prod diff -f - (exit 1)
diff -u -N /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-2144090067/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-2747428629/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app
--- /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-2144090067/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app	2026-12-20 23:11:05
+++ /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-2747428629/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app	2026-12-20 23:11:05
@@ -6,7 +6,7 @@
     kubectl.kubernetes.io/last-applied-configuration: |
       {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app.kubernetes.io/managed-by":"kustomize"},"name":"prod-calc-app","namespace":"k8s-homework-6-prod"},"spec":{"replicas":3,"selector":{"matchLabels":{"app":"calc"}},"template":{"metadata":{"labels":{"app":"calc"}},"spec":{"containers":[{"env":[{"name":"APP_VERSION","value":"6.0"}],"envFrom":[{"configMapRef":{"name":"prod-calc-config-t28bd96kb5"}}],"image":"calc-app:v6","imagePullPolicy":"Never","name":"calc-app","ports":[{"containerPort":5000}]}]}}}}
   creationTimestamp: "2026-12-20T20:11:03Z"
-  generation: 1
+  generation: 2
   labels:
     app.kubernetes.io/managed-by: kustomize
   name: prod-calc-app
@@ -15,7 +15,7 @@
   uid: c68f0135-38ca-4d2a-adf1-a3bf6a844015
 spec:
   progressDeadlineSeconds: 600
-  replicas: 3
+  replicas: 2
   revisionHistoryLimit: 10
   selector:
     matchLabels:
```

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml
---
# Source: calc/templates/configmap.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/configmap.yaml
# ------------------------------------------------------------
# Конфигурация приложения — тоже из values. APP_VERSION берём
# из Chart.yaml: версия приложения живёт в одном месте.
# ============================================================

apiVersion: v1
kind: ConfigMap

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

data:
  APP_ENV: "prod"        # .Values.env
  APP_VERSION: "6.0"     # .Chart.AppVersion
  DATA_DIR: "/data"

---
# Source: calc/templates/pvc.yaml
# ============================================================
# Шаблон к заданию 3. Скелет чарта: templates/pvc.yaml
# ------------------------------------------------------------
# PVC создаётся, только если persistence.enabled: true.
# Директива if — первое знакомство с логикой в шаблонах.
# ============================================================
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

spec:
  accessModes:
    - ReadWriteOnce             # ReadWriteOnce
  resources:
    requests:
      storage: 100Mi   # .Values.persistence.size

---
# Source: calc/templates/service.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/service.yaml
# ============================================================

apiVersion: v1
kind: Service

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

spec:
  type: ClusterIP      # .Values.service.type
  selector:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
  ports:
    - port: 80
      targetPort: 5000   # .Values.service.targetPort

---
# Source: calc/templates/deployment.yaml
# ============================================================
# Шаблон к заданию 2. Скелет чарта: templates/deployment.yaml
# ------------------------------------------------------------
# Манифест с «дырками», которые Helm заполняет из values.
# Обратите внимание на тег образа: если в values он пуст —
# берётся appVersion из Chart.yaml (пайп через default).
# ============================================================

apiVersion: apps/v1
kind: Deployment

metadata:
  name: calc-calc
  labels:
    app.kubernetes.io/name: calc
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/version: "6.0"
    app.kubernetes.io/managed-by: Helm

spec:
  replicas: 3     # .Values.replicaCount
  selector:
    matchLabels:
      app.kubernetes.io/name: calc
      app.kubernetes.io/instance: calc   # .Release.Name
  template:
    metadata:
      annotations:
        checksum/config: 7ed600b9d656ea30e046891f14d98a02bce93fd4b32846a3f3891d1112b96125
      labels:
        app.kubernetes.io/name: calc
        app.kubernetes.io/instance: calc   # .Release.Name
    spec:
      containers:
        - name: calc-app
          image: "calc-app:v6"
          imagePullPolicy: Never
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: calc-calc
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: calc-calc
```

Испытательный namespace: `k8s-homework-6`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl create namespace k8s-homework-6
namespace/k8s-homework-6 created
```

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/game-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/game-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/broken/calc-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/broken/calc-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```text
$ kubectl kustomize /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/kustomize/base
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: calc-app
spec:
  ports:
  - port: 80
    targetPort: 5000
  selector:
    app: calc
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: calc-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
      - env:
        - name: APP_VERSION
          value: "6.0"
        envFrom:
        - configMapRef:
            name: calc-config
        image: calc-app:v6
        imagePullPolicy: Never
        name: calc-app
        ports:
        - containerPort: 5000
```

```text
$ kubectl kustomize /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/kustomize/overlays/dev
apiVersion: v1
data:
  APP_ENV: dev
kind: ConfigMap
metadata:
  name: dev-calc-config-6m894k5c89
  namespace: demo-dev
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: dev-calc-app
  namespace: demo-dev
spec:
  ports:
  - port: 80
    targetPort: 5000
  selector:
    app: calc
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: dev-calc-app
  namespace: demo-dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
      - env:
        - name: APP_VERSION
          value: "6.0"
        envFrom:
        - configMapRef:
            name: dev-calc-config-6m894k5c89
        image: calc-app:v6
        imagePullPolicy: Never
        name: calc-app
        ports:
        - containerPort: 5000
```

```text
$ kubectl kustomize /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/kustomize/overlays/prod
apiVersion: v1
data:
  APP_ENV: prod
kind: ConfigMap
metadata:
  name: prod-calc-config-t28bd96kb5
  namespace: demo-prod
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: prod-calc-app
  namespace: demo-prod
spec:
  ports:
  - port: 80
    targetPort: 5000
  selector:
    app: calc
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: prod-calc-app
  namespace: demo-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
      - env:
        - name: APP_VERSION
          value: "6.0"
        envFrom:
        - configMapRef:
            name: prod-calc-config-t28bd96kb5
        image: calc-app:v6
        imagePullPolicy: Never
        name: calc-app
        ports:
        - containerPort: 5000
```

```text
$ kubectl kustomize /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/broken/kustomize-prod
apiVersion: v1
data:
  APP_ENV: prod
kind: ConfigMap
metadata:
  name: prod-calc-config-t28bd96kb5
  namespace: demo-prod
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: prod-calc-app
  namespace: demo-prod
spec:
  ports:
  - port: 80
    targetPort: 5000
  selector:
    app: calc
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
  name: prod-calc-app
  namespace: demo-prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
      - env:
        - name: APP_VERSION
          value: "6.0"
        envFrom:
        - configMapRef:
            name: prod-calc-config-t28bd96kb5
        image: calc-app:v6
        imagePullPolicy: Never
        name: calc-app
        ports:
        - containerPort: 5000
```

```text
$ helm -n k8s-homework-6 upgrade --install calc-dev /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-dev.yaml
Release "calc-dev" does not exist. Installing it now.
NAME: calc-dev
LAST DEPLOYED: Sun Dec 20 23:12:15 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ helm -n k8s-homework-6 upgrade --install calc-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml
Release "calc-prod" does not exist. Installing it now.
NAME: calc-prod
LAST DEPLOYED: Sun Dec 20 23:12:16 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-dev-calc --timeout=150s
Waiting for deployment "calc-dev-calc" rollout to finish: 0 of 1 updated replicas are available...
deployment "calc-dev-calc" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
deployment "calc-prod-calc" successfully rolled out
```

```text
$ helm -n k8s-homework-6 list
NAME     	NAMESPACE     	REVISION	UPDATED                             	STATUS  	CHART     	APP VERSION
calc-dev 	k8s-homework-6	1       	2026-12-20 23:12:15.83282 +0300 MSK 	deployed	calc-0.1.0	6.0        
calc-prod	k8s-homework-6	1       	2026-12-20 23:12:16.020272 +0300 MSK	deployed	calc-0.1.0	6.0
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-dev-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"dev","hostname":"calc-dev-calc-65c9c4fdb9-8sx4b","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-659c6fd687-vcnf4","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/calc?op=mul&a=6&b=7', timeout=6).read().decode())
{"hostname":"calc-prod-calc-659c6fd687-vcnf4","result":42.0}
```

```text
$ helm -n k8s-homework-6 upgrade calc-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml --set env=release-test
Release "calc-prod" has been upgraded. Happy Helming!
NAME: calc-prod
LAST DEPLOYED: Sun Dec 20 23:12:17 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
deployment "calc-prod-calc" successfully rolled out
```

```text
$ helm -n k8s-homework-6 history calc-prod
REVISION	UPDATED                 	STATUS    	CHART     	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:12:16 2026	superseded	calc-0.1.0	6.0        	Install complete
2       	Sun Dec 20 23:12:17 2026	deployed  	calc-0.1.0	6.0        	Upgrade complete
```

```text
$ helm -n k8s-homework-6 upgrade calc-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml --set image.tag=v9.9
Release "calc-prod" has been upgraded. Happy Helming!
NAME: calc-prod
LAST DEPLOYED: Sun Dec 20 23:12:17 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 3
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 get pods
NAME                              READY   STATUS              RESTARTS   AGE
calc-dev-calc-65c9c4fdb9-8sx4b    1/1     Running             0          8s
calc-prod-calc-57cbf4d7dc-cblkn   0/1     ErrImageNeverPull   0          6s
calc-prod-calc-659c6fd687-vcnf4   1/1     Running             0          7s
calc-prod-calc-659c6fd687-xmwlb   1/1     Running             0          7s
calc-prod-calc-659c6fd687-xqpf9   1/1     Running             0          7s
```

```text
$ helm -n k8s-homework-6 rollback calc-prod 1
Rollback was a success! Happy Helming!
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
deployment "calc-prod-calc" successfully rolled out
```

```text
$ helm -n k8s-homework-6 history calc-prod
REVISION	UPDATED                 	STATUS    	CHART     	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:12:16 2026	superseded	calc-0.1.0	6.0        	Install complete
2       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
3       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
4       	Sun Dec 20 23:12:23 2026	deployed  	calc-0.1.0	6.0        	Rollback to 1
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-659c6fd687-vcnf4","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/history', timeout=6).read().decode())
{"count":1,"last":["2026-12-20T20:12:17 calc-prod-calc-659c6fd687-vcnf4 mul 6.0 7.0 = 42.0"]}
```

```text
$ helm -n k8s-homework-6 upgrade --install game-2048 /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/game-chart
Release "game-2048" does not exist. Installing it now.
NAME: game-2048
LAST DEPLOYED: Sun Dec 20 23:12:23 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/game-2048 --timeout=90s
Waiting for deployment "game-2048" rollout to finish: 0 of 1 updated replicas are available...
deployment "game-2048" successfully rolled out
```

```text
$ helm -n k8s-homework-6 upgrade --install game-hextris /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/game-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/game-chart/values-hextris.yaml
Release "game-hextris" does not exist. Installing it now.
NAME: game-hextris
LAST DEPLOYED: Sun Dec 20 23:12:25 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/game-hextris --timeout=90s
Waiting for deployment "game-hextris" rollout to finish: 0 of 1 updated replicas are available...
deployment "game-hextris" successfully rolled out
```

```text
$ helm -n k8s-homework-6 upgrade --install floppy-test /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart
Release "floppy-test" does not exist. Installing it now.
NAME: floppy-test
LAST DEPLOYED: Sun Dec 20 23:12:26 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/floppy-test --timeout=90s
Waiting for deployment "floppy-test" rollout to finish: 0 of 1 updated replicas are available...
deployment "floppy-test" successfully rolled out
```

```text
$ helm -n k8s-homework-6 upgrade --install floppy-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart/values-prod.yaml
Release "floppy-prod" does not exist. Installing it now.
NAME: floppy-prod
LAST DEPLOYED: Sun Dec 20 23:12:27 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/floppy-prod --timeout=90s
Waiting for deployment "floppy-prod" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "floppy-prod" rollout to finish: 1 of 2 updated replicas are available...
deployment "floppy-prod" successfully rolled out
```

```text
$ helm -n k8s-homework-6 list
NAME        	NAMESPACE     	REVISION	UPDATED                             	STATUS  	CHART             	APP VERSION
calc-dev    	k8s-homework-6	1       	2026-12-20 23:12:15.83282 +0300 MSK 	deployed	calc-0.1.0        	6.0        
calc-prod   	k8s-homework-6	4       	2026-12-20 23:12:23.090925 +0300 MSK	deployed	calc-0.1.0        	6.0        
floppy-prod 	k8s-homework-6	1       	2026-12-20 23:12:27.11134 +0300 MSK 	deployed	floppy-0.1.0      	1.1        
floppy-test 	k8s-homework-6	1       	2026-12-20 23:12:26.109478 +0300 MSK	deployed	floppy-0.1.0      	1.1        
game-2048   	k8s-homework-6	1       	2026-12-20 23:12:23.597808 +0300 MSK	deployed	browser-game-0.1.0	1.0        
game-hextris	k8s-homework-6	1       	2026-12-20 23:12:25.213612 +0300 MSK	deployed	browser-game-0.1.0	1.0
```

```text
$ helm -n k8s-homework-6 upgrade floppy-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart/values-prod.yaml
Release "floppy-prod" has been upgraded. Happy Helming!
NAME: floppy-prod
LAST DEPLOYED: Sun Dec 20 23:12:28 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ helm -n k8s-homework-6 rollback floppy-prod 1
Rollback was a success! Happy Helming!
```

```text
$ helm -n k8s-homework-6 history floppy-prod
REVISION	UPDATED                 	STATUS    	CHART       	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:12:27 2026	superseded	floppy-0.1.0	1.1        	Install complete
2       	Sun Dec 20 23:12:28 2026	superseded	floppy-0.1.0	1.1        	Upgrade complete
3       	Sun Dec 20 23:12:28 2026	deployed  	floppy-0.1.0	1.1        	Rollback to 1
```

```text
$ kubectl -n k8s-homework-6 get svc,pods
NAME                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/calc-dev-calc    ClusterIP   10.111.51.17     <none>        80/TCP         13s
service/calc-prod-calc   ClusterIP   10.106.177.207   <none>        80/TCP         12s
service/floppy-prod      NodePort    10.100.233.94    <none>        80:30819/TCP   1s
service/floppy-test      NodePort    10.102.46.127    <none>        80:31720/TCP   2s
service/game-2048        NodePort    10.108.231.132   <none>        80:30388/TCP   5s
service/game-hextris     NodePort    10.96.138.24     <none>        80:30414/TCP   3s

NAME                                  READY   STATUS    RESTARTS   AGE
pod/calc-dev-calc-65c9c4fdb9-8sx4b    1/1     Running   0          13s
pod/calc-prod-calc-659c6fd687-vcnf4   1/1     Running   0          12s
pod/calc-prod-calc-659c6fd687-xmwlb   1/1     Running   0          12s
pod/calc-prod-calc-659c6fd687-xqpf9   1/1     Running   0          12s
pod/floppy-prod-69f85b4cd8-chbld      1/1     Running   0          1s
pod/floppy-prod-69f85b4cd8-mcsp7      1/1     Running   0          1s
pod/floppy-test-78d54b4fd9-5bl8b      1/1     Running   0          2s
pod/game-2048-7f88c4b6f9-q55tm        1/1     Running   0          5s
pod/game-hextris-5c845bb477-lcjhp     1/1     Running   0          3s
```

```text
$ helm -n k8s-homework-6 uninstall game-hextris
release "game-hextris" uninstalled
```

```text
$ helm -n k8s-homework-6 list
NAME       	NAMESPACE     	REVISION	UPDATED                             	STATUS  	CHART             	APP VERSION
calc-dev   	k8s-homework-6	1       	2026-12-20 23:12:15.83282 +0300 MSK 	deployed	calc-0.1.0        	6.0        
calc-prod  	k8s-homework-6	4       	2026-12-20 23:12:23.090925 +0300 MSK	deployed	calc-0.1.0        	6.0        
floppy-prod	k8s-homework-6	3       	2026-12-20 23:12:28.302133 +0300 MSK	deployed	floppy-0.1.0      	1.1        
floppy-test	k8s-homework-6	1       	2026-12-20 23:12:26.109478 +0300 MSK	deployed	floppy-0.1.0      	1.1        
game-2048  	k8s-homework-6	1       	2026-12-20 23:12:23.597808 +0300 MSK	deployed	browser-game-0.1.0	1.0
```

Испытательный namespace: `k8s-homework-6`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ helm -n k8s-homework-6 upgrade calc-prod /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/k8s-helm-ads041_t/calc-chart -f /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/k8s-helm-ads041_t/calc-chart/values-prod.yaml
Release "calc-prod" has been upgraded. Happy Helming!
NAME: calc-prod
LAST DEPLOYED: Sun Dec 20 23:14:56 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 5
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-659c6fd687-vcnf4","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6 rollout restart deploy/calc-prod-calc
deployment.apps/calc-prod-calc restarted
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
Waiting for deployment "calc-prod-calc" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "calc-prod-calc" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "calc-prod-calc" rollout to finish: 1 old replicas are pending termination...
deployment "calc-prod-calc" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-74cff5c9d4-dpdg5","version":"6.1"}
```

```text
$ helm -n k8s-homework-6 history calc-prod
REVISION	UPDATED                 	STATUS    	CHART     	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:12:16 2026	superseded	calc-0.1.0	6.0        	Install complete
2       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
3       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
4       	Sun Dec 20 23:12:23 2026	superseded	calc-0.1.0	6.0        	Rollback to 1   
5       	Sun Dec 20 23:14:56 2026	deployed  	calc-0.1.0	6.1        	Upgrade complete
```

```text
$ helm -n k8s-homework-6 upgrade calc-prod /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/k8s-helm-ads041_t/calc-chart -f /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/k8s-helm-ads041_t/calc-chart/values-prod.yaml --set image.tag=v9.9
Release "calc-prod" has been upgraded. Happy Helming!
NAME: calc-prod
LAST DEPLOYED: Sun Dec 20 23:15:00 2026
NAMESPACE: k8s-homework-6
STATUS: deployed
REVISION: 6
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6 get pods
NAME                              READY   STATUS              RESTARTS   AGE
calc-dev-calc-65c9c4fdb9-8sx4b    1/1     Running             0          2m49s
calc-prod-calc-659c6fd687-vcnf4   1/1     Terminating         0          2m48s
calc-prod-calc-659c6fd687-xmwlb   1/1     Terminating         0          2m48s
calc-prod-calc-659c6fd687-xqpf9   1/1     Terminating         0          2m48s
calc-prod-calc-699f447644-qxgvm   0/1     ErrImageNeverPull   0          4s
calc-prod-calc-74cff5c9d4-dpdg5   1/1     Running             0          8s
calc-prod-calc-74cff5c9d4-qfhbq   1/1     Running             0          6s
calc-prod-calc-74cff5c9d4-wbgc6   1/1     Running             0          6s
floppy-prod-69f85b4cd8-chbld      1/1     Running             0          2m37s
floppy-prod-69f85b4cd8-mcsp7      1/1     Running             0          2m37s
floppy-test-78d54b4fd9-5bl8b      1/1     Running             0          2m38s
game-2048-7f88c4b6f9-q55tm        1/1     Running             0          2m41s
game-hextris-5c845bb477-m59vj     1/1     Running             0          2m6s
```

```text
$ helm -n k8s-homework-6 rollback calc-prod
Rollback was a success! Happy Helming!
```

```text
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
deployment "calc-prod-calc" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-74cff5c9d4-dpdg5","version":"6.1"}
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/history', timeout=6).read().decode())
{"count":1,"last":["2026-12-20T20:12:17 calc-prod-calc-659c6fd687-vcnf4 mul 6.0 7.0 = 42.0"]}
```

```text
$ helm -n k8s-homework-6 history calc-prod
REVISION	UPDATED                 	STATUS    	CHART     	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:12:16 2026	superseded	calc-0.1.0	6.0        	Install complete
2       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
3       	Sun Dec 20 23:12:17 2026	superseded	calc-0.1.0	6.0        	Upgrade complete
4       	Sun Dec 20 23:12:23 2026	superseded	calc-0.1.0	6.0        	Rollback to 1   
5       	Sun Dec 20 23:14:56 2026	superseded	calc-0.1.0	6.1        	Upgrade complete
6       	Sun Dec 20 23:15:00 2026	superseded	calc-0.1.0	6.1        	Upgrade complete
7       	Sun Dec 20 23:15:04 2026	deployed  	calc-0.1.0	6.1        	Rollback to 5
```

## Скриншоты развёрнутых игр

![2048](2048.jpg)

![Hextris](hextris.jpg)

![Floppy Bird](floppy.jpg)

Испытательный namespace: `k8s-homework-6-floppy`. Ниже — фактические команды и их выводы; ненулевой exit означает ошибку или ожидаемый отказ при эксперименте.

```text
$ kubectl create namespace k8s-homework-6-floppy
namespace/k8s-homework-6-floppy created
```

```text
$ helm -n k8s-homework-6-floppy install floppy-test /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/floppy-old-54c53yhr/floppy-chart
NAME: floppy-test
LAST DEPLOYED: Sun Dec 20 23:17:56 2026
NAMESPACE: k8s-homework-6-floppy
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ helm -n k8s-homework-6-floppy install floppy-prod /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/floppy-old-54c53yhr/floppy-chart -f /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/floppy-old-54c53yhr/floppy-chart/values-prod.yaml
NAME: floppy-prod
LAST DEPLOYED: Sun Dec 20 23:17:56 2026
NAMESPACE: k8s-homework-6-floppy
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6-floppy rollout status deployment/floppy-prod --timeout=150s
Waiting for deployment "floppy-prod" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "floppy-prod" rollout to finish: 1 of 2 updated replicas are available...
deployment "floppy-prod" successfully rolled out
```

```text
$ helm -n k8s-homework-6-floppy list
NAME       	NAMESPACE            	REVISION	UPDATED                             	STATUS  	CHART       	APP VERSION
floppy-prod	k8s-homework-6-floppy	1       	2026-12-20 23:17:56.715263 +0300 MSK	deployed	floppy-0.1.0	1.0        
floppy-test	k8s-homework-6-floppy	1       	2026-12-20 23:17:56.56798 +0300 MSK 	deployed	floppy-0.1.0	1.0
```

```text
$ helm -n k8s-homework-6-floppy upgrade floppy-prod /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/floppy-chart/values-prod.yaml
Release "floppy-prod" has been upgraded. Happy Helming!
NAME: floppy-prod
LAST DEPLOYED: Sun Dec 20 23:17:57 2026
NAMESPACE: k8s-homework-6-floppy
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
```

```text
$ kubectl -n k8s-homework-6-floppy rollout status deployment/floppy-prod --timeout=150s
Waiting for deployment "floppy-prod" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "floppy-prod" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "floppy-prod" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "floppy-prod" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "floppy-prod" rollout to finish: 1 old replicas are pending termination...
deployment "floppy-prod" successfully rolled out
```

```text
$ helm -n k8s-homework-6-floppy history floppy-prod
REVISION	UPDATED                 	STATUS    	CHART       	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:17:56 2026	superseded	floppy-0.1.0	1.0        	Install complete
2       	Sun Dec 20 23:17:57 2026	deployed  	floppy-0.1.0	1.1        	Upgrade complete
```

```text
$ helm -n k8s-homework-6-floppy rollback floppy-prod 1
Rollback was a success! Happy Helming!
```

```text
$ kubectl -n k8s-homework-6-floppy rollout status deployment/floppy-prod --timeout=150s
Waiting for deployment "floppy-prod" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "floppy-prod" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "floppy-prod" rollout to finish: 2 old replicas are pending termination...
Waiting for deployment "floppy-prod" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "floppy-prod" rollout to finish: 1 old replicas are pending termination...
deployment "floppy-prod" successfully rolled out
```

```text
$ helm -n k8s-homework-6-floppy history floppy-prod
REVISION	UPDATED                 	STATUS    	CHART       	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:17:56 2026	superseded	floppy-0.1.0	1.0        	Install complete
2       	Sun Dec 20 23:17:57 2026	superseded	floppy-0.1.0	1.1        	Upgrade complete
3       	Sun Dec 20 23:18:00 2026	deployed  	floppy-0.1.0	1.0        	Rollback to 1
```

```text
$ helm -n k8s-homework-6-floppy list
NAME       	NAMESPACE            	REVISION	UPDATED                             	STATUS  	CHART       	APP VERSION
floppy-prod	k8s-homework-6-floppy	3       	2026-12-20 23:18:00.241959 +0300 MSK	deployed	floppy-0.1.0	1.0        
floppy-test	k8s-homework-6-floppy	1       	2026-12-20 23:17:56.56798 +0300 MSK 	deployed	floppy-0.1.0	1.0
```

## Разминка 1. helm create

```text
Creating /tmp/k8s-helm-create.Dv1YIf/demo-chart
demo-chart/.helmignore
demo-chart/Chart.yaml
demo-chart/templates/NOTES.txt
demo-chart/templates/_helpers.tpl
demo-chart/templates/deployment.yaml
demo-chart/templates/hpa.yaml
demo-chart/templates/httproute.yaml
demo-chart/templates/ingress.yaml
demo-chart/templates/service.yaml
demo-chart/templates/serviceaccount.yaml
demo-chart/templates/tests/test-connection.yaml
demo-chart/values.yaml
```
