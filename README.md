# GitOps-Driven Kubernetes Microservices with Helm, ArgoCD & Observability (Prometheus, Grafana, Fluent Bit & Elasticsearch)

An end-to-end Kubernetes delivery and observability project that packages a fullstack microservices application into a custom **Helm Chart**, separates **CI (Azure DevOps)** from **GitOps CD (ArgoCD)** for automated syncing and self-healing, and monitors both cluster/pod **Metrics** and centralized container **Logs** inside **Grafana** using **Prometheus**, **Fluent Bit**, and **Elasticsearch**.

---

## 📖 Overview & Project Evolution

This repository builds on top of two foundational repositories:

* **Phase 1 — Foundational DevOps & Raw Kubernetes**: [k8s-microservices-azure-devops](https://github.com/MohammadTR10/k8s-microservices-azure-devops)  
  In Phase 1, an open-source fullstack microservices application (React frontend, Go Gin backend, PostgreSQL, Redis) was hardened with non-root container users (`appuser`), wired locally with Docker Compose + Nginx, and deployed using raw `k8s/*.yaml` manifests.
* **Cluster Infrastructure as Code (Vagrant & Ansible)**: [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible)  
  A local 2-node Ubuntu 22.04 Kubernetes (`v1.34.2`) cluster using `containerd`, Calico CNI, and Ingress-NGINX.

*(Note: The original `k8s/` folder is kept in this repository purely as historical reference to show the progression from raw manifests → Helm → GitOps with ArgoCD. Active deployment is 100% managed by ArgoCD from `helm/task-app/`).*

### What was engineered in this repository:
1. **Custom Helm Chart (`helm/task-app/`) + Startup Ordering**: Replaced static Kubernetes YAML files with parameterized Helm templates driven by a single `values.yaml`, and added a `wait-for-postgres` `initContainer` (`busybox:1.36`) to `backend.yaml` so the Go API waits for PostgreSQL (`5432`) and Redis (`6379`) before starting.
2. **Pull-Based GitOps Delivery with ArgoCD (`argocd/`)**: Installed ArgoCD via Helm on `NodePort 30400` and configured an `Application` resource watching `helm/task-app/` on GitHub `main` with automated syncing, pruning (`prune: true`), and drift remediation (`selfHeal: true`).
3. **Separated CI vs. CD Pipeline (`azure-pipelines.yml`)**: Refactored the Azure DevOps pipeline from push-based deployment into pure CI — triggering **only** on `backend/*` or `frontend/*` changes, building & pushing immutable Build-ID images to GHCR with Docker Buildx, and updating `helm/task-app/values.yaml` in Git (`[skip ci]`) so ArgoCD handles the rollout without giving CI direct cluster credentials.
4. **Unified Metrics & Logging Stack (`monitoring/`)**: Deployed **Prometheus** (`kube-prometheus-stack`) for cluster/pod metrics alongside **Fluent Bit + single-node Elasticsearch** for container logs — feeding directly into **Grafana** (`NodePort 30300`) as a single UI without needing Kibana.
5. **Cluster Resource Tuning**: Scaled the Vagrant VMs (`master`: 4 vCPUs / 4 GB RAM, `worker-1`: 4 vCPUs / 6 GB RAM) so the application, ArgoCD, Prometheus, Grafana, and Elasticsearch run stably together.

---

## 📁 Repository Structure

```text
├── argocd/                         # GitOps (ArgoCD) installation & Application manifests
│   ├── argocd-values.yaml          # Lightweight ArgoCD Helm overrides (NodePort 30400, Recreate, Ingress health rule)
│   └── task-app-application.yaml   # ArgoCD Application CR watching helm/task-app on GitHub main
├── helm/task-app/                  # Custom Helm chart for the microservices stack
│   ├── Chart.yaml                  # Chart metadata (task-app v1.0.0)
│   ├── values.yaml                 # Centralized configuration (images, replicas, probes, storage)
│   └── templates/                  # Parameterized Kubernetes templates
│       ├── _helpers.tpl            # Shared Helm labels helper (task-app.labels)
│       ├── configmap.yaml          # Non-sensitive database & cache env vars
│       ├── secret.yaml             # Database password Secret
│       ├── postgres-pv.yaml        # PersistentVolume pinned to worker-1
│       ├── postgres-pvc.yaml       # PersistentVolumeClaim (1Gi)
│       ├── postgres.yaml           # PostgreSQL Deployment + ClusterIP Service
│       ├── redis.yaml              # Redis Deployment + ClusterIP Service
│       ├── backend.yaml            # Go Gin API Deployment (2 replicas + wait-for-postgres initContainer) + Service
│       ├── frontend.yaml           # React SPA Deployment (2 replicas) + Service
│       └── ingress.yaml            # Ingress-NGINX routing (/ and /api/*)
├── monitoring/                     # Observability configuration files
│   ├── elasticsearch.yaml          # Single-node Elasticsearch 8.15.3 Deployment + Service
│   ├── prometheus-values.yaml      # Helm overrides for kube-prometheus-stack + Grafana
│   └── fluentbit-values.yaml       # Helm overrides for Fluent Bit DaemonSet (containerd -> ES)
├── azure-pipelines.yml             # Pure CI Buildx + GitOps tag-bump pipeline (triggers on backend/* & frontend/*)
├── app-screeshots/                 # Screenshots of ArgoCD, GitOps tests, Azure DevOps, Grafana & app verification
├── backend/                        # Go (Gin) REST API source code & multi-stage Dockerfile
├── frontend/                       # React SPA source code & multi-stage Dockerfile
├── k8s/                            # Phase 1 raw Kubernetes manifests (kept for reference only)
├── docker-compose.yml              # Phase 1 local Docker Compose setup
├── nginx.conf                      # Phase 1 Nginx reverse proxy config
└── README.md                       # Documentation & step-by-step setup guide
```

---

## 📦 Part 1: Custom Helm Chart (`helm/task-app/`)

Migrating from raw `k8s/` manifests to a Helm chart solves several day-to-day operational headaches:
* **Single source of truth (`values.yaml`)**: Replicas, image tags, CPU/memory limits, probe timings, database settings, and persistence paths live in one file instead of being scattered across 9 manifests.
* **Deterministic startup ordering (`initContainer`)**: When the full stack boots together, the Go backend starts in ~1 second while PostgreSQL needs several seconds to open port `5432`. Adding a lightweight `wait-for-postgres` `initContainer` (`busybox:1.36`) blocks the `backend` container until both `postgres-service:5432` and `redis-service:6379` accept TCP connections, eliminating the startup race condition where the `messages` table failed to initialize.
* **Environment reusability**: `namespace.yaml` was removed from the templates; every template uses `namespace: {{ .Release.Namespace }}`, allowing the same chart to be deployed into any namespace (`task-app`, `staging`, etc.).
* **GitOps-friendly image tagging**: Updating two `tag:` lines in `values.yaml` is all ArgoCD needs to detect a new release and trigger a clean rolling update.

### Chart Walkthrough

| File | Purpose |
|---|---|
| `Chart.yaml` | Defines chart `name: task-app`, `type: application`, `version: 1.0.0`, and `appVersion: "1.0.0"`. |
| `values.yaml` | Holds all configurable defaults: `imagePullSecrets` (`acr-secret`), `config` (hosts/user/db), `secrets` (`postgresPassword`), `backend` & `frontend` (2 replicas, image repo/tag, ports `8080`/`5000`, CPU/memory requests & limits, probe settings), `redis` (`redis:7-alpine`), `postgres` (`postgres:13.2-alpine`, `pgdata`, `1Gi` `local-storage` PV on `/mnt/data/postgres` pinned to `worker-1`), and `ingress` (`nginx`). |
| `templates/_helpers.tpl` | Defines `task-app.labels` (`helm.sh/chart`, `app.kubernetes.io/instance`, `app.kubernetes.io/managed-by`) injected into every resource. |
| `templates/configmap.yaml` & `secret.yaml` | Generate `app-config` and `app-secrets` inside `{{ .Release.Namespace }}` using `\| quote` filters. |
| `templates/postgres-pv.yaml` & `postgres-pvc.yaml` | Conditionally create `postgres-pv` (with `nodeAffinity` to `worker-1`) and `postgres-pvc` when `postgres.persistence.enabled` and `createPV` are `true`. |
| `templates/postgres.yaml` & `redis.yaml` | Separated cleanly from Phase 1's combined file. PostgreSQL uses `strategy: Recreate` (to avoid `ReadWriteOnce` volume lock conflicts), sets `PGDATA`, and probes via `pg_isready -U postgres`. Redis probes via `redis-cli ping`. |
| `templates/backend.yaml` & `frontend.yaml` | Deploy 2 replicas each with `imagePullSecrets`, resource bounds, and HTTP `livenessProbe` / `readinessProbe` (`/ping` on `8080` and `/` on `5000`). `backend.yaml` also defines the `wait-for-postgres` `initContainer` (`busybox:1.36`) checking `postgres-service:5432` and `redis-service:6379`. |
| `templates/ingress.yaml` | Conditionally creates `app-ingress` with `nginx` regex rewrites routing `/api/?(.*)` → `backend-service:8080` and `/(.*)` → `frontend-service:5000`. |

---

## 🔄 Part 2: GitOps Delivery Architecture — Azure DevOps (CI) + ArgoCD (CD)

Initially, deployment ran as a push-based `helm upgrade` job inside Azure DevOps (giving the CI pipeline cluster access). In this updated architecture, **CI and CD are strictly separated**:

```text
  [ Developer edits backend/* or frontend/* & pushes to Git ]
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  CI — Azure DevOps Pipeline (Pool: 'cluster agent')          │
│  • Triggered ONLY on backend/* or frontend/* paths           │
│  • Login to GHCR via Service Connection (myACRConnection)    │
│  • Build & push frontend + backend via Docker Buildx cache   │
│  • Tag images with immutable $(Build.BuildId) + :latest      │
│  • Bump backend & frontend tags in helm/task-app/values.yaml │
│  • Commit with [skip ci] & push to Azure Repos + GitHub      │
└─────────────────────────────┬────────────────────────────────┘
                              │  Git (Source of Truth)
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  CD — ArgoCD (Inside Kubernetes, namespace: argocd)          │
│  • Watches helm/task-app/ on GitHub main branch              │
│  • Renders Helm templates via argocd-repo-server             │
│  • Auto-syncs changes to namespace: task-app                 │
│  • Prunes removed resources & Self-Heals manual kubectl drift│
└──────────────────────────────────────────────────────────────┘
```

### ArgoCD Configuration Files (`argocd/`)

1. **`argocd/argocd-values.yaml`** *(Helm values for `argo/argo-cd`)*
   * **Lightweight Local Footprint**: Disables optional `dex` (SSO) and `notifications` controllers to save RAM on `worker-1`, and sets `deploymentStrategy: Recreate` on `server` and `repoServer` so upgrades don't temporarily double pod count on a single-worker node.
   * **No Tight CPU Limits**: Sets sensible CPU/memory `requests` and `memory` limits without tight `limits.cpu`, preventing CFS CPU throttling from timing out `argocd-server` liveness probes (`/healthz`) during startup.
   * **Direct HTTP NodePort**: Enables `configs.params."server.insecure": true` and exposes `argocd-server` on **`NodePort: 30400`** (`http://10.10.1.140:30400`).
   * **Bare-Metal Ingress Health Check**: On local Vagrant clusters without a cloud LoadBalancer, `Ingress.status.loadBalancer` stays empty (`<pending>`), causing ArgoCD to show `Progressing` forever. Added a standard custom Lua health check under `configs.cm` (`resource.customizations.health.networking.k8s.io_Ingress`) so local Ingress objects report `Healthy`.

2. **`argocd/task-app-application.yaml`** *(ArgoCD `Application` CRD)*
   * Points `spec.source` at `https://github.com/MohammadTR10/k8s-helm-observability-azure-devops.git`, branch `main`, path `helm/task-app`, value file `values.yaml`.
   * Targets `https://kubernetes.default.svc` (the local cluster) in namespace `task-app`.
   * Enables `syncPolicy.automated` with **`prune: true`** (deletes cluster resources removed from Git) and **`selfHeal: true`** (immediately reverts manual `kubectl` edits or deletions), plus `CreateNamespace=true` and `resources-finalizer.argocd.argoproj.io`.

### Azure DevOps GitOps Prerequisites (`azure-pipelines.yml`)
To allow the CI pipeline to push bumped `values.yaml` image tags back to both Azure Repos and GitHub (watched by ArgoCD):
1. **GitHub Push Token (`GITHUB_PAT`)**: A Fine-grained GitHub PAT with `Contents: Read and write` scoped only to this repository, stored as a secret pipeline variable named `GITHUB_PAT`.
2. **Azure Repos Push Permission (`Contribute: Allow`)**: Granted to the `TestProject Build Service` identity under **Project Settings → Repositories → `TestProject` → Security**.

![Azure DevOps GITHUB_PAT Secret Variable](app-screeshots/GITHUB_PAT.png)

![Azure DevOps Build Service Contribute Permission](app-screeshots/Contribute.png)

### Live GitOps Verification Screenshots

#### 1. Initial Synced & Healthy State (All 13 Managed Resources)
ArgoCD synced `helm/task-app` from GitHub `main`, created all Deployments, Services, ConfigMap, Secret, PV/PVC, and Ingress in `task-app`, and confirmed all 6 pods (`2` backend, `2` frontend, `1` postgres, `1` redis) reached `Synced` and `Healthy`:

![ArgoCD Synced and Healthy Tree](app-screeshots/argocd-synced-healthy.png)

#### 2. Self-Healing Test (Manual Drift Remediation)
Deleting `backend-service` manually via `kubectl delete svc backend-service -n task-app` immediately caused ArgoCD to detect `OutOfSync: 1` and trigger an automatic `Syncing` reconciliation:

![ArgoCD Self-Heal Detecting OutOfSync and Syncing](app-screeshots/argocd-self-heal-syncing.png)

Within seconds, `backend-service` was automatically recreated from Git (new `ClusterIP` `10.111.183.33`, fresh `AGE: 102s`) without any manual intervention:

![Terminal Verification of Self-Heal](app-screeshots/argocd-self-heal-terminal.png)

#### 3. Auto-Sync Configuration Scaling (Without Triggering CI)
Updating `frontend.replicas` from `2` to `3` in `helm/task-app/values.yaml` and pushing to Git bypassed the Azure DevOps CI pipeline (because `paths.include` only matches `backend/*` and `frontend/*`), while ArgoCD automatically synced commit `68b1e0d` and scaled `frontend-deployment` to 3 pods *(later scaled back to 2 for local RAM headroom)*:

![ArgoCD Auto-Sync Scaling Frontend to 3 Pods](app-screeshots/argocd-autosync-scale-3.png)

---

## 📊 Part 3: Observability Architecture — Metrics & Logs (`monitoring/`)

**Prometheus collects metrics only — it does not collect logs.**  
Instead of deploying a heavy full ELK stack (Elasticsearch + Logstash + Kibana), I combined **Prometheus** for metrics with lightweight **Fluent Bit + single-node Elasticsearch** for logs, and connected **both** into **Grafana**. Skipping Kibana saved ~1 GB of RAM while giving one unified interface for metrics and logs.

```text
┌─────────────────────────────────────┐       ┌──────────────────────────────────────────────┐
│        MASTER NODE (4vCPU, 4GB)     │       │         WORKER-1 NODE (4vCPU, 6GB)           │
│   Taint: control-plane:NoSchedule   │       │  Application + GitOps + Central Observability│
│                                     │       │                                              │
│  [DaemonSets via Tolerations]       │       │  [DaemonSets]                                │
│  • node-exporter  (VM metrics) ─────┼──Scrape──► Prometheus (`kube-prometheus-stack`)      │
│  • Fluent Bit     (CRI logs) ───────┼──Ship────► Elasticsearch 8.15.3 (`k8s-logs-*`)       │
│                                     │       │       ▲                       ▲              │
│  Control Plane:                     │       │       │ PromQL                │ Lucene       │
│  • kube-apiserver, etcd, scheduler  │       │  ┌────┴───────────────────────┴─────┐        │
│                                     │       │  │      Grafana (:30300 NodePort)    │        │
│                                     │       │  └──────────────────────────────────┘        │
│                                     │       │  • ArgoCD (:30400 NodePort) — GitOps CD      │
│                                     │       │  • kube-state-metrics (K8s object states)    │
│                                     │       │  • node-exporter & Fluent Bit                │
│                                     │       │  • task-app (Backend x2, Frontend x2, DBs)   │
└─────────────────────────────────────┘       └──────────────────────────────────────────────┘
```

### How Metrics & Logs Work Together
* **3 Metric Sources Scraped by Prometheus**:
  1. **`node-exporter`** (`DaemonSet` on both `master` and `worker-1`): Linux OS metrics — CPU load, RAM used/available, disk space, and network I/O.
  2. **`kube-state-metrics`**: Kubernetes API object states — Deployment desired vs ready replicas, pod restarts, crash loops, and PVC binding status.
  3. **`kubelet / cAdvisor`**: Per-container CPU, memory working set, and bandwidth usage inside every pod.
* **Logs Pipeline (`Fluent Bit` → `Elasticsearch`)**:
  * **Fluent Bit** runs as a `DaemonSet` on both `master` and `worker-1`, reads `/var/log/containers/*.log` (using the `cri` parser required for `containerd`), enriches each log line with Kubernetes metadata (`namespace_name`, `pod_name`, `container_name`, `host`, `container_image`), and ships them to `elasticsearch.monitoring.svc.cluster.local:9200` under daily indices (`k8s-logs-YYYY.MM.DD`).

### Configuration Files (`monitoring/`)

1. **`monitoring/elasticsearch.yaml`**
   * Deploys `docker.elastic.co/elasticsearch/elasticsearch:8.15.3` (`replicas: 1`, `strategy: Recreate`) pinned to `worker-1` via `nodeSelector` and backed by `hostPath: /mnt/data/elasticsearch`.
   * Includes a privileged `initContainer` (`busybox:1.36`) to set directory ownership (`chown -R 1000:1000`) and raise `sysctl -w vm.max_map_count=262144` automatically on startup.
   * Caps JVM heap at `ES_JAVA_OPTS="-Xms512m -Xmx512m"` (container limit `1536Mi`) and sets `discovery.type=single-node`, `xpack.security.enabled=false`, and `xpack.ml.enabled=false` for lightweight local operation.
   * Exposes `ClusterIP` service `elasticsearch` on port `9200`.

2. **`monitoring/prometheus-values.yaml`** *(Helm values for `prometheus-community/kube-prometheus-stack`)*
   * **Noise & Memory Reduction**: Disables `alertmanager` and disables scraping of `kubeEtcd`, `kubeControllerManager`, `kubeScheduler`, and `kubeProxy` (which `kubeadm` binds to `127.0.0.1` and would otherwise show as false `DOWN` targets).
   * **Retention & Tolerations**: Keeps 2 days / 2 GB of Prometheus metrics, enables cross-namespace `ServiceMonitor` discovery (`serviceMonitorSelectorNilUsesHelmValues: false`), and adds `NoSchedule` tolerations to `prometheus-node-exporter` so `master` is monitored too.
   * **Grafana Tuning & NodePort**: Raises Grafana's memory limit to `768Mi` (during initial testing, a `256Mi` limit caused `OOMKilled` / exit code `137` under dashboard + browser load because Grafana actively uses ~`430Mi` with 24 preloaded dashboards). Exposes Grafana directly on **`NodePort: 30300`**.
   * **Auto-Provisioned Elasticsearch Datasource**: Uses `additionalDataSources` to register **`Elasticsearch-Logs`** automatically at `http://elasticsearch.monitoring.svc.cluster.local:9200` (`index: "k8s-logs-*"`, `timeField: "@timestamp"`, `logMessageField: log`).

3. **`monitoring/fluentbit-values.yaml`** *(Helm values for `fluent/fluent-bit`)*
   * Adds the `control-plane:NoSchedule` toleration so `master` system logs are collected alongside `worker-1` logs.
   * Configures `[INPUT] tail` on `/var/log/containers/*.log` with `multiline.parser docker, cri` (essential for `containerd` CRI logs).
   * Configures `[FILTER] kubernetes` (`K8S-Logging.Parser On`, `Merge_Log Off`, `Keep_Log On`).
   * Configures `[OUTPUT] es` pointing to `elasticsearch.monitoring.svc.cluster.local:9200` with `Logstash_Format On`, `Logstash_Prefix k8s-logs`, `Suppress_Type_Name On`, and `Replace_Dots On`.

![Grafana Kubernetes Pod Metrics](app-screeshots/Metrics.png)

![Grafana Explore Elasticsearch Logs](app-screeshots/elastic-logs.png)

---

## 🛠️ Step-by-Step Setup & Reproduction Guide

Follow these steps from a fresh setup to run the cluster, install ArgoCD for GitOps delivery, and bring up the monitoring & logging stack.

### Step 1: Provision & Size the Kubernetes Cluster

1. Follow the [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible) repository to spin up the 2-node cluster with Vagrant + Ansible.
2. Adjust VM resources in your `Vagrantfile` so the control plane, application, ArgoCD, and observability stack have enough headroom:
   * **`master`**: `4096` MB RAM, **`4` vCPUs**
   * **`worker-1`**: **`6144` MB (6 GB) RAM**, **`4` vCPUs** *(2 vCPUs was insufficient once ArgoCD + Prometheus + Elasticsearch + task-app ran concurrently and caused liveness probe timeouts)*
3. Ensure the PostgreSQL host directory exists on `worker-1`:
   ```bash
   vagrant ssh worker-1
   sudo mkdir -p /mnt/data/postgres
   sudo chmod 777 /mnt/data/postgres
   exit
   ```

---

### Step 2: Install Helm 3 on the Master Node

Log into `master` (`vagrant ssh master`) and install Helm:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

---

### Step 3: Deploy the Application (`task-app`)

#### Option A: GitOps Deployment with ArgoCD + Azure DevOps CI (Recommended)

1. **Create the `task-app` namespace and GHCR pull secret (`acr-secret`) once**:
   ```bash
   kubectl create namespace task-app --dry-run=client -o yaml | kubectl apply -f -
   kubectl create secret docker-registry acr-secret \
     --docker-server=ghcr.io \
     --docker-username=<YOUR_GITHUB_USERNAME> \
     --docker-password=<YOUR_GITHUB_PAT> \
     --namespace=task-app
   ```

2. **Install ArgoCD via Helm**:
   ```bash
   kubectl create namespace argocd
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update

   helm upgrade --install argocd argo/argo-cd \
     --namespace argocd \
     -f argocd/argocd-values.yaml \
     --wait \
     --timeout 10m
   ```

3. **Register `task-app` in ArgoCD**:
   ```bash
   kubectl apply -f argocd/task-app-application.yaml

   # Verify ArgoCD sync & pod health
   kubectl get application task-app -n argocd
   kubectl get pods,svc,ingress,pvc -n task-app
   ```

4. **Log into the ArgoCD Web UI**:
   * **URL**: `http://10.10.1.140:30400` *(or `http://10.10.1.139:30400`)*
   * **Username**: `admin`
   * **Initial Password**:
     ```bash
     kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
     ```

5. **Connect Azure DevOps CI for Automated Tag Bumps** *(optional — needed when you modify `backend/` or `frontend/` code)*:
   * Configure a self-hosted Docker + Buildx agent pool named `cluster agent` and a Docker Registry Service Connection named `myACRConnection` pointing to `https://ghcr.io`.
   * Under **Pipelines → Edit → Variables**, add secret variable **`GITHUB_PAT`** (GitHub Fine-grained PAT with `Contents: Read and write` on this repo).
   * Under **Project Settings → Repositories → `<YourRepo>` → Security**, grant **`<Project> Build Service`** **`Contribute: Allow`**.
   * Push a code change under `backend/` or `frontend/` — Azure DevOps builds & pushes the new `$(Build.BuildId)` images to GHCR, commits the updated tags in `helm/task-app/values.yaml` with `[skip ci]`, and ArgoCD automatically rolls out the new version to Kubernetes.

#### Option B: Direct Manual Helm Deployment (Without ArgoCD or Azure DevOps)
If you want to install the Helm chart directly from `master`:

```bash
# 1. Create namespace & GHCR imagePullSecret
kubectl create namespace task-app
kubectl create secret docker-registry acr-secret \
  --docker-server=ghcr.io \
  --docker-username=<YOUR_GITHUB_USERNAME> \
  --docker-password=<YOUR_GITHUB_PAT> \
  --namespace=task-app

# 2. Validate & install the Helm chart
helm lint ./helm/task-app
helm upgrade --install task-app ./helm/task-app \
  --namespace task-app \
  --create-namespace \
  --wait \
  --timeout 300s

# 3. Useful Helm lifecycle commands
helm list -n task-app
helm history task-app -n task-app
helm rollback task-app 1 -n task-app
helm uninstall task-app -n task-app
```

#### Accessing & Verifying the Application
Check the Ingress-NGINX NodePort on `master` (or use `kubectl port-forward`):
```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
# Or expose on port 8080:
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80 --address 0.0.0.0
```
Open `http://10.10.1.140:<INGRESS_HTTP_NODEPORT>` (or `http://10.10.1.139:8080` with port-forward) and click all test buttons (Exercises 1.12, 1.14, 2.4, 2.6, 2.8) + send a test message to verify Frontend, Backend, Redis, PostgreSQL, and Ingress routing end-to-end.

![Application Verification](app-screeshots/complete-project.png)

---

### Step 4: Deploy the Monitoring & Logging Stack (`monitoring/`)

Run these commands from `master` inside the cloned repository directory:

```bash
# 1. Create an isolated namespace for observability tools
kubectl create namespace monitoring

# 2. Deploy single-node Elasticsearch first so Fluent Bit has a destination
kubectl apply -f monitoring/elasticsearch.yaml
kubectl rollout status deployment/elasticsearch -n monitoring --timeout=600s

# Verify Elasticsearch is responding on port 9200
kubectl exec -n monitoring deploy/elasticsearch -- curl -s http://localhost:9200

# 3. Add Helm repos and install Prometheus + Grafana + node-exporter + kube-state-metrics
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f monitoring/prometheus-values.yaml \
  --wait \
  --timeout 15m

# 4. Install Fluent Bit DaemonSet to ship containerd logs to Elasticsearch
helm upgrade --install fluent-bit fluent/fluent-bit \
  --namespace monitoring \
  -f monitoring/fluentbit-values.yaml \
  --wait \
  --timeout 10m

# 5. Verify all monitoring pods (node-exporter & fluent-bit should run on both master and worker-1)
kubectl get pods -n monitoring -o wide

# 6. Verify Fluent Bit has created today's log index in Elasticsearch
kubectl exec -n monitoring deploy/elasticsearch -- curl -s 'http://localhost:9200/_cat/indices?v'
```

---

### Step 5: Accessing Grafana & Reading Metrics + Logs

Because Grafana is exposed as a **`NodePort`** on port **`30300`**, you do **not** need `kubectl port-forward` — open your host browser directly to `worker-1` or `master`:
* **URL**: `http://10.10.1.140:30300` *(or `http://10.10.1.139:30300`)*
* **Username**: `admin`
* **Password**: `admin123` *(configured in `monitoring/prometheus-values.yaml`)*

#### 1. How to Read Metrics (Dashboards)
Navigate to **Dashboards** in the left sidebar and focus on these 3 core dashboards:
* **`Kubernetes / Compute Resources / Namespace (Pods)`** *(select `namespace: task-app` at the top)*:
  * **CPU / Memory Utilisation (from limits)**: Shows how close pods are to hitting their `limits` (`95%–100%` memory indicates risk of `OOMKilled`, `100%` CPU indicates throttling).
  * **CPU Usage & Memory Usage**: Real-time per-pod resource breakdown for `backend`, `frontend`, `postgres`, and `redis`.
* **`Node Exporter / Nodes`**: Switch between `master` (`10.10.1.139:9100`) and `worker-1` (`10.10.1.140:9100`) to inspect host VM CPU load, available RAM, and root disk usage.
* **`Kubernetes / Compute Resources / Cluster`**: Compares resource consumption across namespaces (`task-app`, `argocd`, `monitoring`, `kube-system`, `ingress-nginx`).

#### 2. How to Query Logs (Explore → Elasticsearch-Logs)
1. Click **Explore** (compass icon) in the left sidebar.
2. Switch the top-left data source dropdown from `Prometheus` to **`Elasticsearch-Logs`**.
3. Set Query type to **`Logs`** and click **Run query**.

Useful Lucene filter queries:
* **All application logs**:
  ```text
  kubernetes.namespace_name:"task-app"
  ```
* **Go Gin backend logs only**:
  ```text
  kubernetes.namespace_name:"task-app" AND kubernetes.container_name:"backend"
  ```
* **ArgoCD controller / repo-server logs**:
  ```text
  kubernetes.namespace_name:"argocd"
  ```
* **Search for errors or failed requests**:
  ```text
  kubernetes.namespace_name:"task-app" AND (FATAL OR error OR 501)
  ```
* **Ingress-NGINX traffic logs**:
  ```text
  kubernetes.namespace_name:"ingress-nginx"
  ```

---

## ⚠️ Realistic Engineering Limitations

To keep the project transparent about what fits a local lab vs. cloud production:
1. **Local 2-Node Vagrant Lab**: Runs on local VMware VMs rather than a managed cloud Kubernetes cluster (AKS/EKS), with 1 control-plane node and 1 worker node.
2. **Monorepo GitOps Pattern**: Application code and Helm manifests live in one repository for easy portfolio browsing, with CI updating `values.yaml` via `sed` and `[skip ci]`. In larger production setups, application code and GitOps manifests are typically split into two repositories using `yq` + Pull Requests (for production approval gates) or **ArgoCD Image Updater**.
3. **Local ArgoCD Exposure (`server.insecure: true`)**: ArgoCD runs over HTTP on `NodePort 30400` with `dex` disabled for local lab simplicity; production clusters should expose ArgoCD behind TLS Ingress with SSO/RBAC.
4. **Unsecured Single-Node Elasticsearch & No Automated ILM Retention**: Elasticsearch runs as a single replica (`yellow` cluster health is expected with 1 node and default `1` replica shard), with `xpack.security.enabled=false` for local testing and no automated Index Lifecycle Management (ILM) cleanup job configured yet — old `k8s-logs-*` indices must be cleaned manually if disk space grows.
5. **Node-Pinned `hostPath` Storage**: Both PostgreSQL (`/mnt/data/postgres`) and Elasticsearch (`/mnt/data/elasticsearch`) store data on `worker-1`'s local filesystem. In cloud production, this would use CSI drivers (e.g., Azure Managed Disks), managed databases, or replicated storage.
6. **Demo Credentials in Repo**: `helm/task-app/values.yaml` (`postgres`) and `monitoring/prometheus-values.yaml` (`admin123`) contain demonstration defaults for easy reproduction; production setups should inject secrets via Azure Key Vault, HashiCorp Vault, or External Secrets Operator.

---

## 👤 Author & Related Repositories

**Mohammad Tarayra**  
* GitHub: [@MohammadTR10](https://github.com/MohammadTR10)
* Phase 1 Repository (Raw K8s + Docker Compose + CI/CD Foundations): [k8s-microservices-azure-devops](https://github.com/MohammadTR10/k8s-microservices-azure-devops)
* Cluster Infrastructure Repository (Vagrant + Ansible): [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible)
