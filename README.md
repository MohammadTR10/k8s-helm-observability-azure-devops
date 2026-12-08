# Helm-Packaged Microservices & Full-Stack Observability on Kubernetes (Prometheus, Grafana, Fluent Bit & Elasticsearch)

An end-to-end Kubernetes delivery and observability project that packages a fullstack microservices application into a custom **Helm Chart**, automates builds and atomic rollouts with an **auto-triggered Azure DevOps CI/CD pipeline**, and monitors both cluster/pod **Metrics** and centralized container **Logs** inside **Grafana** using **Prometheus**, **Fluent Bit**, and **Elasticsearch**.

---

## 📖 Overview & Project Evolution

This repository is the **second phase** built on top of two foundational repositories:

* **Phase 1 — Foundational DevOps & Raw Kubernetes**: [k8s-microservices-azure-devops](https://github.com/MohammadTR10/k8s-microservices-azure-devops)  
  In Phase 1, an open-source fullstack microservices application (React frontend, Go Gin backend, PostgreSQL, Redis) was hardened with non-root container users (`appuser`), wired locally with Docker Compose + Nginx, and deployed using raw `k8s/*.yaml` manifests with manual pipeline triggers.
* **Cluster Infrastructure as Code (Vagrant & Ansible)**: [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible)  
  A local 2-node Ubuntu 22.04 Kubernetes (`v1.34.2`) cluster using `containerd`, Calico CNI, and Ingress-NGINX.

*(Note: The original `k8s/` folder is kept in this repository purely as historical reference to show the progression from raw manifests to Helm. Active deployment is now 100% managed by Helm).*

### What was engineered in this repository:
1. **Custom Helm Chart (`helm/task-app/`)**: Replaced static Kubernetes YAML files with parameterized Helm templates driven by a single `values.yaml`, dynamic build image tags, and reusable `{{ .Release.Namespace }}` scoping.
2. **Auto-Triggered Helm CI/CD Pipeline (`azure-pipelines.yml`)**: Upgraded the Azure DevOps pipeline to trigger automatically on `git push` (with path exclusions), run `helm lint`, and deploy atomically with `helm upgrade --install --wait`.
3. **Unified Metrics & Logging Stack (`monitoring/`)**: Deployed **Prometheus** (`kube-prometheus-stack`) for cluster/pod metrics alongside **Fluent Bit + Elasticsearch** for container logs — feeding directly into **Grafana** as a single UI without needing Kibana.
4. **Cluster Resource Tuning**: Scaled the Vagrant VMs (`master`: 4 vCPUs / 4 GB RAM, `worker-1`: 2 vCPUs / 6 GB RAM) so the application, CI/CD agent, Prometheus, Grafana, and Elasticsearch run smoothly together.

---

## 📁 Repository Structure

```text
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
│       ├── backend.yaml            # Go Gin API Deployment (2 replicas) + Service
│       ├── frontend.yaml           # React SPA Deployment (2 replicas) + Service
│       └── ingress.yaml            # Ingress-NGINX routing (/ and /api/*)
├── monitoring/                     # Observability configuration files
│   ├── elasticsearch.yaml          # Single-node Elasticsearch 8.15.3 Deployment + Service
│   ├── prometheus-values.yaml      # Helm overrides for kube-prometheus-stack + Grafana
│   └── fluentbit-values.yaml       # Helm overrides for Fluent Bit DaemonSet (containerd -> ES)
├── azure-pipelines.yml             # Auto-triggered Buildx + Helm CI/CD pipeline
├── app-screeshots/                 # Screenshots of pipeline, Helm release, Grafana & app tests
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
* **Single source of truth (`values.yaml`)**: Replicas, CPU/memory limits, probe timings, database settings, and persistence paths live in one file instead of being scattered across 9 manifests.
* **Dynamic image tagging at deploy time**: The CI/CD pipeline passes `--set backend.image.tag=$(Build.BuildId)` directly during deployment rather than patching deployments afterwards with `kubectl set image`.
* **Environment reusability**: `namespace.yaml` was removed from the templates; instead every template uses `namespace: {{ .Release.Namespace }}`, allowing the same chart to be installed into any namespace (`task-app`, `staging`, etc.) via `--namespace <name> --create-namespace`.
* **Atomic rollouts & instant rollbacks**: `helm upgrade --install --wait` tracks all resources together and enables one-command `helm rollback` if an update misbehaves.

### Chart Walkthrough

| File | Purpose |
|---|---|
| `Chart.yaml` | Defines chart `name: task-app`, `type: application`, `version: 1.0.0`, and `appVersion: "1.0.0"`. |
| `values.yaml` | Holds all configurable defaults: `imagePullSecrets` (`acr-secret`), `config` (hosts/user/db), `secrets` (`postgresPassword`), `backend` & `frontend` (2 replicas, image repo/tag, ports `8080`/`5000`, CPU/memory requests & limits, probe settings), `redis` (`redis:7-alpine`), `postgres` (`postgres:13.2-alpine`, `pgdata`, `1Gi` `local-storage` PV on `/mnt/data/postgres` pinned to `worker-1`), and `ingress` (`nginx`). |
| `templates/_helpers.tpl` | Defines `task-app.labels` (`helm.sh/chart`, `app.kubernetes.io/instance`, `app.kubernetes.io/managed-by`) injected into every resource. |
| `templates/configmap.yaml` & `secret.yaml` | Generate `app-config` and `app-secrets` inside `{{ .Release.Namespace }}` using `\| quote` filters. |
| `templates/postgres-pv.yaml` & `postgres-pvc.yaml` | Conditionally create `postgres-pv` (with `nodeAffinity` to `worker-1`) and `postgres-pvc` when `postgres.persistence.enabled` and `createPV` are `true`. |
| `templates/postgres.yaml` & `redis.yaml` | Separated cleanly from Phase 1's combined file. PostgreSQL uses `strategy: Recreate` (to avoid `ReadWriteOnce` volume lock conflicts), sets `PGDATA`, and probes via `pg_isready -U postgres`. Redis probes via `redis-cli ping`. |
| `templates/backend.yaml` & `frontend.yaml` | Deploy 2 replicas each with `imagePullSecrets`, resource bounds, and HTTP `livenessProbe` / `readinessProbe` (`/ping` on `8080` and `/` on `5000`). |
| `templates/ingress.yaml` | Conditionally creates `app-ingress` with `nginx` regex rewrites routing `/api/?(.*)` → `backend-service:8080` and `/(.*)` → `frontend-service:5000`. |

---

## 🚀 Part 2: Auto-Triggered CI/CD Pipeline (`azure-pipelines.yml`)

The pipeline runs automatically on self-hosted Azure DevOps agents whenever code is pushed to `master` or `main`:

```text
 [ git push (excluding README / screenshots / monitoring) ]
                           │
                           ▼
┌────────────────────────────────────────────────────────┐
│  Job 1: BuildPush (Pool: 'cluster agent')              │
│  • Login to GHCR via Service Connection (myACRConnection)
│  • Setup Docker Buildx                                 │
│  • Build & push frontend + backend with registry cache │
│  • Tag images with $(Build.BuildId) and :latest        │
└──────────────────────────┬─────────────────────────────┘
                           │ (dependsOn: BuildPush)
                           ▼
┌────────────────────────────────────────────────────────┐
│  Job 2: ApplyK8s (Pool: 'k8s-cluster-agent')           │
│  • Ensure Helm 3 CLI is installed on master            │
│  • Ensure namespace 'task-app' & acr-secret exist      │
│  • Run `helm lint ./helm/task-app`                     │
│  • Run `helm upgrade --install task-app ... --wait`    │
│    passing --set backend/frontend.image.tag=$(BuildId) │
│  • Verify release (`helm list`) & pods (`kubectl get`) │
└────────────────────────────────────────────────────────┘
```

### Key Pipeline Improvements
* **Smart Auto-Trigger (`trigger`)**: Watches `master` and `main`, while excluding `README.md`, `app-screeshots/*`, and `monitoring/*` so documentation or monitoring config updates don't trigger unnecessary 10-minute container builds.
* **Self-Bootstrapping Helm Step**: Checks `command -v helm` on `k8s-cluster-agent` and installs Helm 3 automatically if missing, then verifies `task-app` namespace and `acr-secret`.
* **Single-Command Deployment**: Replaces 13 sequential `kubectl apply`, `kubectl set image`, and `kubectl rollout status` calls from Phase 1 with `helm lint` + `helm upgrade --install --wait --timeout 300s`.

![Azure DevOps Helm CI/CD Pipeline](app-screeshots/CI-CD-Build-Push%20%26%20Helm%20Deploy.png)

![Helm Release and Pods After Pipeline](app-screeshots/output%20after%20helm%20pipeline%20completed.png)

---

## 📊 Part 3: Observability Architecture — Metrics & Logs (`monitoring/`)

**Prometheus collects metrics only — it does not collect logs.**  
Instead of deploying a heavy full ELK stack (Elasticsearch + Logstash + Kibana), I combined **Prometheus** for metrics with lightweight **Fluent Bit + single-node Elasticsearch** for logs, and connected **both** into **Grafana**. Skipping Kibana saved ~1 GB of RAM while giving one unified interface for metrics and logs.

```text
┌─────────────────────────────────────┐       ┌──────────────────────────────────────────────┐
│        MASTER NODE (4vCPU, 4GB)     │       │         WORKER-1 NODE (2vCPU, 6GB)           │
│   Taint: control-plane:NoSchedule   │       │      Application + Central Observability     │
│                                     │       │                                              │
│  [DaemonSets via Tolerations]       │       │  [DaemonSets]                                │
│  • node-exporter  (VM metrics) ─────┼──Scrape──► Prometheus (`kube-prometheus-stack`)      │
│  • Fluent Bit     (CRI logs) ───────┼──Ship────► Elasticsearch 8.15.3 (`k8s-logs-*`)       │
│                                     │       │       ▲                       ▲              │
│  Control Plane:                     │       │       │ PromQL                │ Lucene       │
│  • kube-apiserver, etcd, scheduler  │       │  ┌────┴───────────────────────┴─────┐        │
│  • Azure DevOps k8s-cluster-agent   │       │  │      Grafana (:30300 NodePort)    │        │
│                                     │       │  └──────────────────────────────────┘        │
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

Follow these steps from a fresh setup to run the cluster, deploy the Helm chart, and bring up the full monitoring & logging stack.

### Step 1: Provision & Size the Kubernetes Cluster

1. Follow the [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible) repository to spin up the 2-node cluster with Vagrant + Ansible.
2. Adjust VM resources in your `Vagrantfile` before/after provisioning so the control-plane agent and Elasticsearch run comfortably:
   * **`master`**: `4096` MB RAM, **`4` vCPUs** (`numvcpus = 4` prevents CPU saturation during simultaneous `calico` / `kube-apiserver` / Azure DevOps agent activity).
   * **`worker-1`**: **`6144` MB (6 GB) RAM**, `2` vCPUs (`vagrant reload worker-1` applies the change without re-running Ansible).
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

#### Option A: Automated CI/CD Pipeline via Azure DevOps (Recommended)
1. **Azure DevOps Setup** *(covered with UI screenshots in the [Phase 1 repo](https://github.com/MohammadTR10/k8s-microservices-azure-devops))*:
   * Configure two self-hosted agent pools in Azure DevOps: `cluster agent` (Docker + Buildx host) and `k8s-cluster-agent` (on `master` with `kubectl` & `helm` access).
   * Create a Docker Registry Service Connection named `myACRConnection` (type **Others**, registry `https://ghcr.io`) using a GitHub PAT (`read:packages`, `write:packages`).
   * Create the GHCR pull secret once in the `task-app` namespace:
     ```bash
     kubectl create namespace task-app --dry-run=client -o yaml | kubectl apply -f -
     kubectl create secret docker-registry acr-secret \
       --docker-server=ghcr.io \
       --docker-username=<YOUR_GITHUB_USERNAME> \
       --docker-password=<YOUR_GITHUB_PAT> \
       --namespace=task-app
     ```
2. **Push Code to Trigger Automatic Build & Helm Deploy**:
   ```powershell
   git remote add azure https://dev.azure.com/<YOUR_ORG>/<YOUR_PROJECT>/_git/<YOUR_REPO>
   git push azure main:master
   ```
3. **Verify on `master`**:
   ```bash
   helm list -n task-app
   kubectl get all,pvc,ingress -n task-app
   ```

#### Option B: Direct Manual Helm Deployment (Without Azure DevOps)
If you want to deploy the pre-built images or your own registry directly from `master`:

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
Port-forward Ingress-NGINX on `master` to expose the app to your host browser:
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80 --address 0.0.0.0
```
Open `http://10.10.1.139:8080` (your `master` VM IP) and click all test buttons (Exercises 1.12, 1.14, 2.4, 2.6, 2.8) + send a test message to verify Frontend, Backend, Redis, PostgreSQL, and Ingress routing end-to-end.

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

Because Grafana is exposed as a **`NodePort`** on port **`30300`**, you do **not** need `kubectl port-forward` — open your host browser directly to `worker-1` (where the Grafana pod runs) or `master`:
* **URL**: `http://10.10.1.140:30300` *(or `http://10.10.1.139:30300`)*
* **Username**: `admin`
* **Password**: `admin123` *(configured in `monitoring/prometheus-values.yaml`)*

#### 1. How to Read Metrics (Dashboards)
Navigate to **Dashboards** in the left sidebar and focus on these 3 core dashboards:
* **`Kubernetes / Compute Resources / Namespace (Pods)`** *(select `namespace: task-app` at the top)*:
  * **CPU / Memory Utilisation (from limits)**: Shows how close pods are to hitting their `limits` (`95%–100%` memory indicates risk of `OOMKilled`, `100%` CPU indicates throttling).
  * **CPU Usage & Memory Usage**: Real-time per-pod resource breakdown for `backend`, `frontend`, `postgres`, and `redis`.
* **`Node Exporter / Nodes`**: Switch between `master` (`10.10.1.139:9100`) and `worker-1` (`10.10.1.140:9100`) to inspect host VM CPU load, available RAM, and root disk usage.
* **`Kubernetes / Compute Resources / Cluster`**: Compares resource consumption across namespaces (`task-app`, `monitoring`, `kube-system`, `ingress-nginx`).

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
* **PostgreSQL logs only**:
  ```text
  kubernetes.namespace_name:"task-app" AND kubernetes.container_name:"postgres"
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
2. **Unsecured Single-Node Elasticsearch & No Automated ILM Retention**: Elasticsearch runs as a single replica (`yellow` cluster health is expected with 1 node and default `1` replica shard), with `xpack.security.enabled=false` for local testing and no automated Index Lifecycle Management (ILM) cleanup job configured yet — old `k8s-logs-*` indices must be cleaned manually if disk space grows.
3. **Node-Pinned `hostPath` Storage**: Both PostgreSQL (`/mnt/data/postgres`) and Elasticsearch (`/mnt/data/elasticsearch`) store data on `worker-1`'s local filesystem. In cloud production, this would use CSI drivers (e.g., Azure Managed Disks), managed databases, or replicated storage.
4. **Demo Credentials in Repo**: `helm/task-app/values.yaml` (`postgres`) and `monitoring/prometheus-values.yaml` (`admin123`) contain demonstration defaults for easy reproduction; production setups should inject secrets via Azure Key Vault, HashiCorp Vault, or External Secrets Operator.

---

## 👤 Author & Related Repositories

**Mohammad Tarayra**  
* GitHub: [@MohammadTR10](https://github.com/MohammadTR10)
* Phase 1 Repository (Raw K8s + Docker Compose + CI/CD Foundations): [k8s-microservices-azure-devops](https://github.com/MohammadTR10/k8s-microservices-azure-devops)
* Cluster Infrastructure Repository (Vagrant + Ansible): [k8s-cluster-vagrant-ansible](https://github.com/MohammadTR10/k8s-cluster-vagrant-ansible)
