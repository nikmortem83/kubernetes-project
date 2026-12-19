# Проектная работа "Развёртывание и управление Managed кластерами Kubernetes с использованием Terraform и GitLab-CI"
# Морозов Н.Н. Kubernetes-2026-05

### 📌 kubernetes-project-prod/
#### ├── .gitlab-ci.yml                Единый пайплайн (с флагами minikube/cloud)
#### ├── README.md                     Документация: шаги, переменные, как повторить
#### ├── terraform/                    IaC для Managed K8s (Yandex Cloud)
#### ├── helm/                         Helm проекта
#### │   ├── kiali/                    Kiali
#### │   ├── logging/                  Loki + Promtail
#### │   ├── monitoring/               Kube-prometheus-stack
#### │   ├── tracing/                  Jaeger
#### │   └── online-boutique/          Helm-чарт приложения (на базе microservices-demo)
#### ├── argocd/                       GitOps-манифесты (Application CRD)
#### ├── manifests/                    Дополнительные манифесты
#### └── scripts/                      Скрипты запуска

## 📌 MVP платформа: Managed K8s (minikube → YC), мониторинг, логирование, CI/CD, приложение Online Boutique
[![Screenshot Struct-app](/manifests/img/Struct-app.png)](/manifests/img/Struct-app.png)

## ✨ Разработка в minikube - kubernetes-project-dev
### 1. Поднимаем minikube и необходимые аддоны
minikube start --driver=docker --nodes=3 --memory=3072 --cpus=2
minikube addons enable metrics-server
kubectl config use-context minikube

### 🔥 Увеличение лимитов inotify instances/watches на нодах
minikube ssh
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches
ulimit -n
sudo sysctl -w fs.inotify.max_user_instances=1024
sudo sysctl -w fs.inotify.max_user_watches=1048576
sudo sysctl -w fs.file-max=262144
echo -e "fs.inotify.max_user_instances=1024\nfs.inotify.max_user_watches=1048576" | sudo tee /etc/sysctl.d/99-promtail.conf
sudo sysctl --system
exit

#### 🌟 ./scripts/minikube.sh (chmod +x kubernetes-project/scripts/minikube.sh)

### 2. Создаем namespace:
kubectl create ns monitoring
kubectl create ns logging
kubectl create ns tracing
kubectl create ns boutique
kubectl create ns asm-ingress
kubectl create ns istio-system

### 3. Установливаем платформенные компоненты Helm
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo add kiali https://kiali.org/helm-charts
helm repo update

### ⛵️ 4. Установка Istiod
#### Вручную
export ISTIO_VERSION=1.24.1
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.24.1
export PATH=$PWD/bin:$PATH
istioctl install --set profile=demo -y

#### Удаляем Istio
istioctl uninstall --purge -y

#### Через helm
helm install istio-base istio/base -n istio-system --create-namespace
helm install istiod istio/istiod -n istio-system --wait
helm install asm-ingressgateway istio/gateway -n asm-ingress --create-namespace

### 🚀 5. Устанавливаем Jaeger

kubectl label namespace tracing istio-injection=enabled

helm upgrade --install jaeger jaegertracing/jaeger \
  --namespace tracing \
  -f helm/tracing/values-jaeger.yaml

#### удаление helm uninstall jaeger jaegertracing/jaeger -n tracing

### Jaeger: kubectl port-forward -n tracing service/jaeger 16686:16686 переход на http://localhost:16686

[![Screenshot Jaeger](/manifests/img/Jaeger.png)](/manifests/img/Jaeger.png)

### 🚀 6. Устанавливаем мониторинг (Prometheus + Grafana + Alertmanager)
#### 💡 Включаем ServiceMonitor, чтобы потом подхватывать метрики приложения

kubectl label namespace monitoring istio-injection=enabled

##### dev
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f helm/monitoring/values-prometheus.yaml

##### prod
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f helm/monitoring/values-prometheus-prod.yaml

#### удаление helm uninstall kube-prometheus-stack -n monitoring

[![Screenshot Prometheus](/manifests/img/Prometheus.png)](/manifests/img/Prometheus.png)

### 💡 «Для сбора метрик с микросервисов Online Boutique применён гибридный подход:
#### Frontend (HTTP) — метрики собираются напрямую через ServiceMonitor в Prometheus.
#### gRPC‑сервисы (cart, payment, shipping и др.) — не экспортируют HTTP‑метрики напрямую. Вместо этого они отправляют трейсы и логи в OpenTelemetry Collector, который агрегирует данные и предоставляет метрики для Prometheus. Это позволяет избежать установки экспортеров в каждый gRPC‑под и обеспечивает единообразие сбора телеметрии.»

### Prometheus: kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090 переход на http://localhost:9090/query
### Grafana: kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 переход на http://localhost:3000 (admin)
### Alertmanager: kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9093:9093 переход на http://localhost:9093

[![Screenshot Grafana](/manifests/img/Grafana.png)](/manifests/img/Grafana.png)

### 🚀 7. Устанавливаем логирование (Loki + Promtail)

kubectl label namespace logging istio-injection=enabled

#### Loki
helm upgrade --install loki helm/logging/loki-chart \
  --namespace logging \
  --create-namespace \
  -f helm/logging/loki-chart/values.yaml

#### удаление helm uninstall loki -n logging

helm upgrade --install promtail grafana/promtail \
  --namespace logging \
  --set loki.serviceName=loki \
  -f helm/logging/values-promtail.yaml

#### удаление helm uninstall promtail -n logging

[![Screenshot Loki_Promtail](/manifests/img/Loki_Promtail.png)](/manifests/img/Loki_Promtail.png)

### Loki+Promtail: kubectl --namespace logging port-forward daemonset/promtail 3101 переход на http://localhost:3101/metrics

### 🔥 6. Устанавливаем приложение Online Boutique by Google
[![Screenshot Screen-app](/manifests/img/Screen-app.png)](/manifests/img/Screen-app.png)

kubectl label namespace boutique istio-injection=enabled

### dev
helm install boutique ./helm/online-boutique \
  --namespace boutique --create-namespace \
  --set networkPolicies.create=true \
  --set sidecars.create=true \
  --set serviceAccounts.create=true \
  --set authorizationPolicies.create=true \
  --set frontend.externalService=true \
  --set frontend.virtualService.create=true \
  --set frontend.virtualService.gateway.name=asm-ingressgateway \
  --set frontend.virtualService.gateway.namespace=asm-ingress \
  --set frontend.virtualService.gateway.labelKey=asm \
  --values ./helm/online-boutique/values.yaml

#### prod
helm upgrade --install boutique helm/online-boutique \
  -n boutique \
  -f helm/online-boutique/values-prod.yaml

#### удаление helm uninstall boutique -n boutique

#### Get the external IP address of the frontend:
    export SERVICE_IP=$(kubectl get svc --namespace boutique frontend-external --template "{{ range (index .status.loadBalancer.ingress 0) }}{{.}}{{ end }}")
    echo http://$SERVICE_IP
#### Get the external IP address of the ingress gateway:
    export SERVICE_IP=$(kubectl get svc --namespace asm-ingress asm-ingressgateway --template "{{ range (index .status.loadBalancer.ingress 0) }}{{.}}{{ end }}")
    echo http://$SERVICE_IP

[![Screenshot Screen-dev](/manifests/img/Screen-dev.png)](/manifests/img/Screen-dev.png)

### 🔎 7. Добавление правил и политик
kubectl apply -f manifests/frontend-asm-ingress.yaml
kubectl apply -f manifests/istio-metrics.yaml
kubectl apply -f manifests/mon-prometheusrule.yaml 
kubectl apply -f manifests/mon-networkpolicy.yaml.gitlab-ci.yml

### удаление правил и политик
kubectl delete -f manifests/frontend-asm-ingress.yaml
kubectl delete -f manifests/istio-metrics.yaml
kubectl delete -f manifests/mon-prometheusrule.yaml 
kubectl delete -f manifests/mon-networkpolicy.yaml

### 📊 8. Устанавливаем Kiali

helm upgrade --install kiali-server kiali/kiali-server \
  -n istio-system \
  -f helm/kiali/values-kiali.yaml

#### удаление helm uninstall kiali-server -n istio-system

### Kiali: kubectl port-forward svc/kiali -n istio-system 20001:20001 переход на http://localhost:20001

[![Screenshot Screen-dev](/manifests/img/Kiali-over.png)](/manifests/img/Kiali-over.png)

[![Screenshot Screen-dev](/manifests/img/Kiali.png)](/manifests/img/Kiali.png)

### 📈 «Observability-стек дополнен Kiali — консолью управления service mesh. Kiali интегрирован с Prometheus (метрики Envoy через PodMonitor на порту 15020), Grafana (переходы на дашборды Istio) и Jaeger (распределённая трассировка через Telemetry API с extensionProvider opentelemetry). Граф трафика в Kiali отображает топологию взаимодействия микросервисов Online Boutique, health-статусы и распределение ответов по кодам.»

[![Screenshot Screen-dev](/manifests/img/Kiali-app.png)](/manifests/img/Kiali-app.png)

[![Screenshot Screen-dev](/manifests/img/Kiali-control.png)](/manifests/img/Kiali-control.png)

[![Screenshot Screen-dev](/manifests/img/Kiali-data.png)](/manifests/img/Kiali-data.png)

[![Screenshot Screen-dev](/manifests/img/Kiali-ser.png)](/manifests/img/Kiali-ser.png)

#### 🌟 ./scripts/deploy-all.sh (chmod +x kubernetes-project/scripts/deploy-all.sh)

### Удаление кластера:
#### 🌟 ./scripts/destroy-all.sh (chmod +x kubernetes-project/scripts/destroy-all.sh)


### Ставим gitlab-runner на Debian
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install -y gitlab-runner
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash

### Регистрируем раннер Settings → CI/CD → Runners
sudo gitlab-runner register \
  --url https://gitlab.com \
  --token glrt-...

### Права и окружение для пользователя gitlab-runner
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner

sudo -u gitlab-runner tee /home/gitlab-runner/.terraformrc <<'EOF'
provider_installation {
  network_mirror {
    url = "https://terraform-mirror.yandexcloud.net"
  }
}
EOF

#### kubeuser@DebianKube:~/Kubernetes-2026-05/kubernetes-project$ gitlab-runner --version
#### Version:      19.7.0
#### Git revision: 9436a8e2
#### Git branch:   19-7-stable
#### GO version:   go1.26.11
#### Built:        2026-12-16T06:32:40Z
#### OS/Arch:      linux/amd64
#### kubeuser@DebianKube:~/Kubernetes-2026-05/kubernetes-project$ sudo -u gitlab-runner bash -c 'id -nG'
#### gitlab-runner docker
#### kubeuser@DebianKube:~/Kubernetes-2026-05/kubernetes-project$ sudo -u gitlab-runner yc version 
#### Yandex Cloud CLI 1.41.0 linux/amd64
#### kubeuser@DebianKube:~/Kubernetes-2026-05/kubernetes-project$ sudo -u gitlab-runner bash -c 'which minikube kubectl helm terraform yc istioctl && docker ps'
#### /usr/local/bin/minikube
#### /usr/local/bin/kubectl
#### /usr/local/bin/helm
#### /usr/local/bin/terraform
#### /usr/local/bin/yc
#### /usr/local/bin/istioctl
#### CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
#### kubeuser@DebianKube:~/Kubernetes-2026-05/kubernetes-project$ sudo gitlab-runner verify
#### Runtime platform                                    arch=amd64 os=linux pid=11530 revision=9436a8e2 version=19.7.0
#### Running in system-mode.                            
#### Verifying runner... is valid                        correlation_id=a6afd4b7ba3b2d6f-ARN runner=LewgZBme8 runner_name=shell

[![Screenshot Runners](/manifests/img/Runners.png)](/manifests/img/Runners.png)

## 🎉 Развертывание в Yandex Cloud - kubernetes-project-prod

### 🚀 1. Terraform
#### 🌟 Установка:
cd /tmp
wget https://hashicorp-releases.yandexcloud.net/terraform/1.16.5/terraform_1.16.5_linux_amd64.zip
sudo apt install -y unzip   # если unzip ещё не стоит
unzip terraform_1.16.5_linux_amd64.zip
sudo mv terraform /usr/local/bin/
terraform -v

#### 🌟 Порядок использования:

cd terraform
terraform init         # иницилизация
terraform validate     # валидация
terraform plan         # планирование
terraform apply        # создание кластера

CLUSTER_ID=$(terraform output -raw cluster_id)
yc managed-kubernetes cluster get-credentials --id $CLUSTER_ID --external
kubectl get nodes

terraform destroy      # удаление всей инфраструктуры

### 🚀 2. ArgoCD
#### 🌟 Установка:
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

kubectl create ns argocd

helm install argocd argo/argo-cd \
  -n argocd --create-namespace

#### Доступ UI
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo
#### Логин: admin. После первого входа сменим пароль и удалим секрет:
kubectl delete secret argocd-initial-admin-secret -n argocd

#### Добавляем CLI:
curl -sSL -o /tmp/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x /tmp/argocd
sudo mv /tmp/argocd /usr/local/bin/
argocd version --client

#### 🌟 Установка приложения:
##### dev
kubectl apply -f argocd/boutique-app.yaml

##### prod
kubectl apply -f argocd/boutique-app-prod.yaml

#### Проверка:
argocd app list
argocd app get boutique      # состояние, health, последние синки
argocd app sync boutique     # ручной sync, если нужен немедленный прогон

### 🚀 3. GitLab-CI

### =============================================================
### Единый пайплайн: minikube / cloud
### DEPLOY_TARGET=minikube  -> деплой в локальный minikube через scripts/
### DEPLOY_TARGET=cloud     -> Terraform (YC) + деплой платформы + ArgoCD sync
### =============================================================

#### Переменная CI/CD      	                
#### YC_TOKEN	              masked, protected	      токен Yandex Cloud
#### YC_CLOUD_ID	          masked	                ID облака
#### YC_FOLDER_ID           masked	                ID каталога
#### CLUSTER_NAME           online-boutique-project имя кластера
#### NODE_COUNT	            3                       количество узлов
#### ARGOCD_ADMIN_PASSWORD	masked, protected	      пароль admin ArgoCD облачного кластера

[![Screenshot Variables](/manifests/img/Variables.png)](/manifests/img/Variables.png)

#### 🌟 Запуск и проверка
##### 1. Коммит пайплайна
git add .gitlab-ci.yml
git commit -m "ci: unified pipeline with minikube/cloud targets"
git push

##### 2. Прогон в minikube: Run pipeline, DEPLOY_TARGET=minikube
##### 3. Прогон в облако: Run pipeline, DEPLOY_TARGET=cloud

##### после зелёного пайплайна в cloud:
kubectl config get-contexts        # контекст облачного кластера активен
argocd app get boutique            # Healthy + Synced


### 🔥 Схема гибрида GitHub - GitLab
##### GitHub (nikmortem83/kubernetes-project)  ← коммит
#####         │  pull-мирроринг (GitLab тянет изменения)
#####         ▼
##### GitLab (kubernetes-project)              ← здесь работает CI/CD
#####         │  пайплайн: validate → plan → deploy → argocd-sync
#####         ▼
##### minikube (shell-раннер) / Yandex Cloud (Terraform + ArgoCD)

##### 1. Создаём проект в GitLab с зеркалом
gitlab.com → New project → Import project → Repository by URL

https://gitlab.com/kubernetes-2026-05/nikmortem83_repo.git

##### 2. Включаем и настраиваем зеркалирование
glab api projects/<project_id> -X PUT \
  -f mirror=true \
  -f mirror_trigger_builds=true \
  -f pull_mirror="https://<user>:<PAT>@github.com/nikmortem83/kubernetes-project.git"

[![Screenshot Gibrid](/manifests/img/Gibrid.png)](/manifests/img/Gibrid.png)

##### 3. Запускаем первый синк вручную
glab api projects/<project_id> -X POST /mirror/pull

##### 4. Регистрируем shell-раннер

##### 5. Запуск пайплайна:
glab auth login # один раз - токен GitLab
glab ci run -R nikmortem83/kubernetes-project -f DEPLOY_TARGET=cloud

##### Рабочий цикл в гибриде:
cd ~/Kubernetes-2026-05/kubernetes-project
git remote -v
git add .
git commit -m "add  gateway manifest"
git push origin main

###### GitLab подтягивает
glab api project/<project_id> -X /mirror/pull

###### Пайплан самостоятельно стартует (mirror_trigger_builds)
glab ci list -R nikmortem83/kubernetes-project
glab ci status -R nikmortem83/kubernetes-project

#### Скрин пайплайна

[![Pipeline overview](/manifests/img/Pipeline-prod.png)](/manifests/img/Pipeline-prod.png)

[![Deploy minikube job](/manifests/img/Pipeline-dev-minikube.png)](/manifests/img/Pipeline-dev-minikube.png)

[![Deploy cloud job](/manifests/img/Pipeline-prod-cloud.png)](/manifests/img/Pipeline-prod-cloud.png)