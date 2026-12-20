# Отчёт. Упаковка и деплой: Helm и Kustomize

## Задание 01. Копипаста

Потребовалось изменить два Deployment, для пяти окружений было бы пять мест. Расхождение называется configuration drift. Различия окружений следует хранить в values или overlays; общие image, ports и probes — в шаблонах или base.

**Файлы для проверки:** [`templates/raw/deployment-dev.yaml`](templates/raw/deployment-dev.yaml), [`templates/raw/service-dev.yaml`](templates/raw/service-dev.yaml), [`templates/raw/deployment-prod.yaml`](templates/raw/deployment-prod.yaml), [`templates/raw/service-prod.yaml`](templates/raw/service-prod.yaml).

```text
$ kubectl -n k8s-homework-6-dev exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"dev","hostname":"calc-app-5857666cdc-9jrwz","version":"6.0"}
```

```text
$ kubectl -n k8s-homework-6-prod exec deploy/calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-app-fc6bdf649-lnrjw","version":"6.0"}
```

## Задание 02. Первый чарт

Два релиза имеют разные имена объектов, поскольку helpers используют Release.Name и Chart.Name. Тег может брать appVersion по умолчанию, чтобы версия задавалась централизованно, но в этой лабораторной используется явный локальный тег v6 при версии приложения 6.0. В кластер попадают рендеренные объекты, `_helpers.tpl`, Chart.yaml и values не применяются как отдельные ресурсы.

**Файлы для проверки:** [`templates/calc-chart/Chart.yaml`](templates/calc-chart/Chart.yaml), [`templates/calc-chart/values.yaml`](templates/calc-chart/values.yaml), [`templates/calc-chart/templates/_helpers.tpl`](templates/calc-chart/templates/_helpers.tpl), [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml), [`templates/calc-chart/templates/configmap.yaml`](templates/calc-chart/templates/configmap.yaml), [`templates/calc-chart/templates/service.yaml`](templates/calc-chart/templates/service.yaml), [`templates/calc-chart/templates/pvc.yaml`](templates/calc-chart/templates/pvc.yaml).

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

## Задание 03. Values

`-f` — воспроизводимый файл настроек, `--set` — точечное переопределение. При uninstall Helm удаляет созданный чартом PVC, далее по reclaim policy может удалиться хранилище. Постоянные defaults лежат в values.yaml, окружения имеют отдельные файлы переопределений.

**Файлы для проверки:** [`templates/calc-chart/values.yaml`](templates/calc-chart/values.yaml), [`templates/calc-chart/values-dev.yaml`](templates/calc-chart/values-dev.yaml), [`templates/calc-chart/values-prod.yaml`](templates/calc-chart/values-prod.yaml).

```text
$ helm -n k8s-homework-6 list
NAME     	NAMESPACE     	REVISION	UPDATED                             	STATUS  	CHART     	APP VERSION
calc-dev 	k8s-homework-6	1       	2026-12-20 23:12:15.83282 +0300 MSK 	deployed	calc-0.1.0	6.0        
calc-prod	k8s-homework-6	1       	2026-12-20 23:12:16.020272 +0300 MSK	deployed	calc-0.1.0	6.0
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-659c6fd687-vcnf4","version":"6.0"}
```

## Задание 04. Шаблонизация

Один helper selectorLabels гарантирует совпадение selector и labels Pod. `nindent 4` добавляет новую строку и четыре пробела; `{{-` удаляет предшествующие пробельные символы, может склеить строки YAML. Ниже фрагменты рендера для двух наборов values.

**Файлы для проверки:** [`templates/calc-chart/Chart.yaml`](templates/calc-chart/Chart.yaml), [`templates/calc-chart/values.yaml`](templates/calc-chart/values.yaml), [`templates/calc-chart/templates/_helpers.tpl`](templates/calc-chart/templates/_helpers.tpl), [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml), [`templates/calc-chart/templates/configmap.yaml`](templates/calc-chart/templates/configmap.yaml), [`templates/calc-chart/templates/service.yaml`](templates/calc-chart/templates/service.yaml), [`templates/calc-chart/templates/pvc.yaml`](templates/calc-chart/templates/pvc.yaml), [`templates/calc-chart/values-dev.yaml`](templates/calc-chart/values-dev.yaml), [`templates/calc-chart/values-prod.yaml`](templates/calc-chart/values-prod.yaml).

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-dev.yaml
    app.kubernetes.io/instance: calc   # .Release.Name
  APP_ENV: "dev"        # .Values.env
  APP_VERSION: "6.0"     # .Chart.AppVersion
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/instance: calc   # .Release.Name
  replicas: 1     # .Values.replicaCount
      app.kubernetes.io/instance: calc   # .Release.Name
        app.kubernetes.io/instance: calc   # .Release.Name
          image: "calc-app:v6"
```

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml
    app.kubernetes.io/instance: calc   # .Release.Name
  APP_ENV: "prod"        # .Values.env
  APP_VERSION: "6.0"     # .Chart.AppVersion
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/instance: calc   # .Release.Name
    app.kubernetes.io/instance: calc   # .Release.Name
  replicas: 3     # .Values.replicaCount
      app.kubernetes.io/instance: calc   # .Release.Name
        app.kubernetes.io/instance: calc   # .Release.Name
          image: "calc-app:v6"
```

## Задание 05. Upgrade и rollback

ConfigMap env фиксируется на старте Pod. Для обновления можно вызвать rollout restart либо включить checksum конфигурации в шаблоне Pod. Deployment по умолчанию RollingUpdate: старые поды сохраняются до готовности новых в пределах maxUnavailable. Helm rollback восстанавливает манифесты, данные на PVC не откатываются.

**Файлы для проверки:** [`templates/calc-chart/Chart.yaml`](templates/calc-chart/Chart.yaml), [`templates/calc-chart/values.yaml`](templates/calc-chart/values.yaml), [`templates/calc-chart/templates/_helpers.tpl`](templates/calc-chart/templates/_helpers.tpl), [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml), [`templates/calc-chart/templates/configmap.yaml`](templates/calc-chart/templates/configmap.yaml), [`templates/calc-chart/templates/service.yaml`](templates/calc-chart/templates/service.yaml), [`templates/calc-chart/templates/pvc.yaml`](templates/calc-chart/templates/pvc.yaml), [`templates/calc-chart/values-dev.yaml`](templates/calc-chart/values-dev.yaml), [`templates/calc-chart/values-prod.yaml`](templates/calc-chart/values-prod.yaml).

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-659c6fd687-vcnf4","version":"6.0"}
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

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-74cff5c9d4-dpdg5","version":"6.1"}
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/history', timeout=6).read().decode())
{"count":1,"last":["2026-12-20T20:12:17 calc-prod-calc-659c6fd687-vcnf4 mul 6.0 7.0 = 42.0"]}
```

## Задание 06. Игры

Для простого чарта имя Release.Name уникально в namespace; для калькулятора helper комбинирует имя релиза и чарта. NodePort выделяет разные порты для каждого Service. Два релиза из game-chart используют различные image.repository.

**Файлы для проверки:** [`templates/game-chart/Chart.yaml`](templates/game-chart/Chart.yaml), [`templates/game-chart/values.yaml`](templates/game-chart/values.yaml), [`templates/game-chart/values-hextris.yaml`](templates/game-chart/values-hextris.yaml), [`templates/game-chart/templates/deployment.yaml`](templates/game-chart/templates/deployment.yaml), [`templates/game-chart/templates/service.yaml`](templates/game-chart/templates/service.yaml).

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

**Скриншот:** [`2048.jpg`](2048.jpg) — Развёрнутая игра 2048.

![Развёрнутая игра 2048](2048.jpg)

**Скриншот:** [`hextris.jpg`](hextris.jpg) — Развёрнутая игра Hextris.

![Развёрнутая игра Hextris](hextris.jpg)

## Задание 07. Lint, template и diff

Lint и template выполняются до деплоя: lint проверяет чарт, template рендерит YAML. Валидный YAML не гарантирует доступность образа или существование StorageClass. Diff двух рендеров показывает реальные отличия объектов.

**Файлы для проверки:** [`templates/calc-chart/Chart.yaml`](templates/calc-chart/Chart.yaml), [`templates/calc-chart/values.yaml`](templates/calc-chart/values.yaml), [`templates/calc-chart/templates/_helpers.tpl`](templates/calc-chart/templates/_helpers.tpl), [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml), [`templates/calc-chart/templates/configmap.yaml`](templates/calc-chart/templates/configmap.yaml), [`templates/calc-chart/templates/service.yaml`](templates/calc-chart/templates/service.yaml), [`templates/calc-chart/templates/pvc.yaml`](templates/calc-chart/templates/pvc.yaml), [`templates/calc-chart/values-dev.yaml`](templates/calc-chart/values-dev.yaml), [`templates/calc-chart/values-prod.yaml`](templates/calc-chart/values-prod.yaml).

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-dev.yaml
  APP_ENV: "dev"        # .Values.env
  replicas: 1     # .Values.replicaCount
          image: "calc-app:v6"
```

```text
$ helm template calc /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart -f /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/calc-chart/values-prod.yaml
  APP_ENV: "prod"        # .Values.env
  replicas: 3     # .Values.replicaCount
          image: "calc-app:v6"
```

Фрагмент сравнения сохранённых рендеров dev и prod.

```diff
--- dev
+++ prod
@@ -22 +22 @@
-  APP_ENV: "dev"        # .Values.env
+  APP_ENV: "prod"        # .Values.env
@@ -24,0 +25,26 @@
+  name: calc-calc
+    app.kubernetes.io/name: calc
+      storage: 100Mi   # .Values.persistence.size
@@ -74 +100 @@
-  replicas: 1     # .Values.replicaCount
+  replicas: 3     # .Values.replicaCount
@@ -82 +108 @@
@@ -101,10 +127,2 @@
----
```

## Задание 08. Kustomize base

Helm подставляет values через Go templates, Kustomize изменяет обычные ресурсы патчами. Base без namespace и конфигурации среды применять напрямую опасно. Общие labels добавляются ко всем ресурсам без ручной правки.

**Файлы для проверки:** [`templates/kustomize/base/kustomization.yaml`](templates/kustomize/base/kustomization.yaml), [`templates/kustomize/base/deployment.yaml`](templates/kustomize/base/deployment.yaml), [`templates/kustomize/base/service.yaml`](templates/kustomize/base/service.yaml).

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

## Задание 09. Kustomize overlays

Хэш имени ConfigMap меняется при изменении содержимого, обновляется ссылка PodTemplate, что запускает rollout. Patch описывает структурное изменение конкретного объекта, `--set` переопределяет значения шаблона. Различия prod/dev хранятся в overlay, общая конфигурация — в base.

**Файлы для проверки:** [`templates/kustomize/base/kustomization.yaml`](templates/kustomize/base/kustomization.yaml), [`templates/kustomize/base/deployment.yaml`](templates/kustomize/base/deployment.yaml), [`templates/kustomize/base/service.yaml`](templates/kustomize/base/service.yaml), [`templates/kustomize/overlays/dev/kustomization.yaml`](templates/kustomize/overlays/dev/kustomization.yaml), [`templates/kustomize/overlays/dev/patch-replicas.yaml`](templates/kustomize/overlays/dev/patch-replicas.yaml), [`templates/kustomize/overlays/prod/kustomization.yaml`](templates/kustomize/overlays/prod/kustomization.yaml), [`templates/kustomize/overlays/prod/patch-replicas.yaml`](templates/kustomize/overlays/prod/patch-replicas.yaml).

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
$ kubectl -n k8s-homework-6-prod exec deploy/prod-calc-app -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-app-fc6bdf649-lnrjw","version":"6.0"}
```

Фрагмент сравнения сохранённых рендеров dev и prod.

```diff
--- dev
+++ prod
@@ -3 +3 @@
-  APP_ENV: dev
+  APP_ENV: prod
@@ -6,2 +6,2 @@
-  name: dev-calc-config-6m894k5c89
-  namespace: demo-dev
+  name: prod-calc-config-t28bd96kb5
+  namespace: demo-prod
@@ -14,2 +14,2 @@
-  name: dev-calc-app
-  namespace: demo-dev
+  name: prod-calc-app
+  namespace: demo-prod
@@ -29,2 +29,2 @@
-  name: dev-calc-app
-  namespace: demo-dev
+  name: prod-calc-app
+  namespace: demo-prod
@@ -32 +32 @@
-  replicas: 1
+  replicas: 3
@@ -47 +47 @@
-            name: dev-calc-config-6m894k5c89
+            name: prod-calc-config-t28bd96kb5
```

## Задание 10. Выбор инструмента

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

**Файлы для проверки:** [`report.md`](report.md).

## Задание 11. Инцидент

1. Helm template: в image пропущена закрывающая фигурная скобка, исправлено `}}`.
2. Helm values: `v6.1-dev` отсутствует, исправлено на v6. Проверить рендер и наличие образа. `helm upgrade --wait --timeout 2m` ждёт готовности и сообщает об ошибке.
3. Kustomize: относительный путь `../base` не ведёт к базе, исправлен на `../../kustomize/base`.

**Файлы для проверки:** [`templates/broken/calc-chart/templates/deployment.yaml`](templates/broken/calc-chart/templates/deployment.yaml), [`templates/broken/calc-chart/values-prod.yaml`](templates/broken/calc-chart/values-prod.yaml), [`templates/broken/kustomize-prod/kustomization.yaml`](templates/broken/kustomize-prod/kustomization.yaml).

```text
$ helm lint /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/broken/calc-chart
==> Linting /Users/marina/development/ucheba/mentor_seminar_module_2.2/k8s-block6-students/templates/broken/calc-chart
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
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
$ kubectl -n k8s-homework-6 rollout status deployment/calc-prod-calc --timeout=150s
deployment "calc-prod-calc" successfully rolled out
```

```text
$ kubectl -n k8s-homework-6 exec deploy/calc-prod-calc -- python -c import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/version', timeout=6).read().decode())
{"env":"prod","hostname":"calc-prod-calc-74cff5c9d4-dpdg5","version":"6.1"}
```

## Задание 12. Финальный чарт

`templates/floppy-chart` содержит собственные Chart.yaml, values, Deployment и NodePort Service; test — одна реплика, prod — две через values-prod.yaml. Версия 1.1 отражается в маркировке pod template. Образ собирается с помощью app/game/Dockerfile-floppy.

**Файлы для проверки:** [`templates/floppy-chart/Chart.yaml`](templates/floppy-chart/Chart.yaml), [`templates/floppy-chart/values.yaml`](templates/floppy-chart/values.yaml), [`templates/floppy-chart/values-prod.yaml`](templates/floppy-chart/values-prod.yaml), [`templates/floppy-chart/templates/deployment.yaml`](templates/floppy-chart/templates/deployment.yaml), [`templates/floppy-chart/templates/service.yaml`](templates/floppy-chart/templates/service.yaml), [`app/game/Dockerfile-floppy`](app/game/Dockerfile-floppy).

```text
$ helm -n k8s-homework-6-floppy list
NAME       	NAMESPACE            	REVISION	UPDATED                             	STATUS  	CHART       	APP VERSION
floppy-prod	k8s-homework-6-floppy	1       	2026-12-20 23:17:56.715263 +0300 MSK	deployed	floppy-0.1.0	1.0        
floppy-test	k8s-homework-6-floppy	1       	2026-12-20 23:17:56.56798 +0300 MSK 	deployed	floppy-0.1.0	1.0
```

```text
$ helm -n k8s-homework-6-floppy history floppy-prod
REVISION	UPDATED                 	STATUS    	CHART       	APP VERSION	DESCRIPTION     
1       	Sun Dec 20 23:17:56 2026	superseded	floppy-0.1.0	1.0        	Install complete
2       	Sun Dec 20 23:17:57 2026	deployed  	floppy-0.1.0	1.1        	Upgrade complete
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

**Скриншот:** [`floppy.jpg`](floppy.jpg) — Развёрнутая игра Floppy Bird.

![Развёрнутая игра Floppy Bird](floppy.jpg)

## Разминка 1. helm create

`helm create` создаёт Chart.yaml, values.yaml, templates и charts; даёт примеры helpers и структуры. Минимальный чарт содержит только необходимые ресурсы.

**Файлы для проверки:** [`report.md`](report.md).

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

## Разминка 2. nindent

Без nindent у вложенного include метки могут оказаться на неверном уровне, Helm рендерит текст и не знает структуру YAML, поэтому проверяется рендер.

**Файлы для проверки:** [`templates/calc-chart/templates/_helpers.tpl`](templates/calc-chart/templates/_helpers.tpl), [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml).

## Разминка 3. Конфликт стратегий отката

`kubectl rollout undo` меняет Deployment и не меняет историю Helm. Следующий Helm upgrade может восстановить состояние последнего релиза. Helm rollback создаёт новую ревизию со старой конфигурацией.

**Файлы для проверки:** [`templates/calc-chart/templates/deployment.yaml`](templates/calc-chart/templates/deployment.yaml).

## Разминка 4. kubectl diff

`kubectl diff -k` сравнивает живые объекты с рендером overlay и показывает будущие изменения. Код 1 — отличия, больше 1 — ошибка; шаг перед apply в CI.

**Файлы для проверки:** [`templates/kustomize/overlays/dev/kustomization.yaml`](templates/kustomize/overlays/dev/kustomization.yaml), [`templates/kustomize/overlays/dev/patch-replicas.yaml`](templates/kustomize/overlays/dev/patch-replicas.yaml), [`templates/kustomize/overlays/prod/kustomization.yaml`](templates/kustomize/overlays/prod/kustomization.yaml), [`templates/kustomize/overlays/prod/patch-replicas.yaml`](templates/kustomize/overlays/prod/patch-replicas.yaml).

```text
$ kubectl -n k8s-homework-6-dev diff -f - (exit 1)
diff -u -N /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-1925868375/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-3675912089/apps.v1.Deployment.k8s-homework-6-dev.dev-calc-app
@@ -6,7 +6,7 @@
@@ -15,7 +15,7 @@
-  replicas: 1
+  replicas: 2
```

```text
$ kubectl -n k8s-homework-6-prod diff -f - (exit 1)
diff -u -N /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/LIVE-2144090067/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app /var/folders/_3/j6gzvjds3cv49658jt151yhh0000gn/T/MERGED-2747428629/apps.v1.Deployment.k8s-homework-6-prod.prod-calc-app
@@ -6,7 +6,7 @@
@@ -15,7 +15,7 @@
-  replicas: 3
+  replicas: 2
```
