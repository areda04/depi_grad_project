# Smart Inventory Management System — Technical Project Report

**Status:** Existing documentation preserved — original `README.md` left untouched. This report is a new additive file at `docs/PROJECT_TECHNICAL_REPORT.md`.
**Repository:** `depi_grad_project` (branch `main`, remote `https://github.com/Omar-Barin/depi_grad_project.git`)
**Last commit:** `35ce4cb` — "adding a small version number to the navbar to demo CI/CD without code changes"
**Working tree:** clean (no uncommitted changes)

---

## 1. Executive Summary

The Smart Inventory Management System is a microservices-based inventory platform developed as a graduation (DEPI) project. It provides real-time stock tracking, automated low-stock alerting, and a web management UI. The project demonstrates a full DevOps lifecycle: containerization with Docker, local orchestration with Docker Compose, Kubernetes orchestration with Nginx ingress, IaC with Terraform (AWS VPC/EC2/S3), configuration management with Ansible, CI/CD via a declarative Jenkins pipeline, and observability with Prometheus and Grafana.

The codebase consists of four deployable services:

| Service | Technology | Port | Role |
|---|---|---|---|
| `server` | FastAPI (Python), SQLAlchemy, PostgreSQL | 8000 | Inventory tracking REST API |
| `alert-service` | FastAPI (Python) | 8001 | Periodic low-stock polling and alerting |
| `client` | React 19 + TypeScript + Vite + MUI, served by Nginx | 80 (container) | Web dashboard |
| `postgres` | PostgreSQL 17 | 5432 | Inventory database |

Supporting infrastructure: Prometheus (scraping + TSDB), Grafana (dashboards + datasource provisioning), node-exporter (host metrics).

---

## 2. Project Overview

**Project name:** Smart Inventory Management System  
**Purpose:** Real-time inventory/stock tracking with automated low-stock alerting and a browser-based management dashboard.  
**Team members (from existing README):** Omar Mohamed Abdelkader, Khaled Yousry Hassan, Ahmed Reda Ahmed, Yousef Ahmed Sayed, Mustafa Muhammad Abdulhammed.  
**Instructor:** Mohamed Rahim.  
**License:** MIT License (copyright 2026 Subhakanta Roul — note: name in LICENSE does not match the team list in README).

Scope as documented in the existing README:

- **In-scope:** real-time stock tracking service, automated low-stock alerting logic, Nginx-backed web management UI; Terraform for AWS networking/compute; Ansible for server bootstrapping; Git, Jenkins CI/CD, Docker builds, Kubernetes workloads; Prometheus/Grafana monitoring.
- **Out-of-scope:** AI/ML predictive analytics, multi-region failover, payment gateways, POS hardware, third-party ERP integrations.

---

## 3. Problem Statement

Small-to-medium inventory operations need a lightweight, self-hostable platform to:
1. Track product stock levels (create/read/update/delete products).
2. Detect low-stock and out-of-stock conditions automatically and surface alerts.
3. View inventory through a web dashboard with executive summary cards (total products, units, value, low-stock count).
4. Deploy the stack reproducibly on cloud infrastructure with a CI/CD pipeline and observability.

---

## 4. Project Objectives (from existing README)

1. **Containerization:** Package backend, alert service, and web dashboard into production-ready Docker containers.
2. **Infrastructure Automation (IaC):** Automate AWS provisioning (VPC, EC2, S3) using Terraform; host configuration using Ansible.
3. **Kubernetes Orchestration:** Deploy services on Kubernetes with self-healing, rolling updates, and Nginx ingress routing.
4. **Continuous Delivery (CI/CD):** Declarative Jenkins pipeline for testing, image building, and cluster deployment.
5. **System Observability:** Prometheus and Grafana for cluster, container, and application metric monitoring.

---

## 5. Technologies & Tools Used

| Category | Technology | Version / Source | Usage |
|---|---|---|---|
| Backend API | FastAPI | `fastapi==0.134.0` | REST API, `/products`, `/product`, `/health`, `/metrics` |
| Backend language | Python | `python:3.11-slim` image (`.python-version` pins `3.12.12` — mismatch, see §21) | Server and alert-service |
| ORM / DB | SQLAlchemy + psycopg2-binary | `SQLAlchemy==2.0.48`, `psycopg2-binary==2.9.11` | PostgreSQL access |
| Database | PostgreSQL | `postgres:17-alpine` | Inventory storage |
| Frontend | React 19 + TypeScript + Vite | `react^19.2.0`, `vite^7.3.1` | Dashboard UI |
| Frontend UI lib | MUI (Material UI) | `@mui/material^7.3.9` | Components |
| State mgmt | Redux Toolkit | `@reduxjs/toolkit^2.11.2` | Product list state |
| Web server | Nginx | `nginx:alpine` | Serves client build, reverse proxies `/api/` and `/alerts/` |
| Container runtime | Docker | Dockerfiles + docker-compose.yml | Local builds and multi-container orchestration |
| Orchestration | Kubernetes (K3s via Ansible) | k8s YAML manifests | Production deployment |
| Ingress | Nginx Ingress (manifest only) | `k8s/ingress.yaml` | Routes `/` to client service |
| IaC | Terraform | AWS provider `~> 5.0` | VPC, subnet, IGW, security group, EC2, S3 |
| Config management | Ansible | playbook.yml, hosts.ini, ansible.cfg | EC2 bootstrap: Docker, K3s, Jenkins, UFW, kubeconfig |
| CI/CD | Jenkins | Jenkinsfile (declarative pipeline) | Checkout → lint → build/push images → deploy to K8s |
| Container registry | Docker Hub | Referenced in Jenkinsfile (`$DOCKERHUB_CREDS`) | Image storage |
| Monitoring | Prometheus | `prom/prometheus:v2.54.1` | Metrics scraping and storage |
| Visualization | Grafana | `grafana/grafana:11.3.0` | Dashboards and datasource provisioning |
| Host metrics | node-exporter | `prom/node-exporter:v1.8.2` | Node-level metrics |
| App metrics | prometheus-fastapi-instrumentator | `>=7.0.0` | `/metrics` endpoint on FastAPI apps |
| Linting | ESLint | `eslint^9.39.1` | Frontend lint (CI stage `npm run lint`) |
| Python syntax check | `py_compile` | — | Backend syntax check in CI |

---

## 6. System Architecture

### High-level architecture (Mermaid)

```mermaid
graph TB
    subgraph Client_Browser [Client Browser]
        UI[React Dashboard / MUI]
    end

    subgraph Docker_Compose [Local Stack — Docker Compose]
        subgraph Client [client]
            NGINX[Nginx:80 — static + reverse proxy]
        end
        subgraph Server [server]
            API[FastAPI:8000 — inventory API]
            DB[(PostgreSQL:17 — inventory DB)]
        end
        subgraph Alert [alert-service]
            ALERT[FastAPI:8001 — low-stock poller]
        end
        subgraph Monitoring [Monitoring]
            PROM[Prometheus:9090]
            GRAFANA[Grafana:3000]
            NODE[node-exporter:9100]
        end
    end

    UI -->|HTTP /api, /alerts| NGINX
    NGINX -->|proxy /api/| API
    NGINX -->|proxy /alerts/| ALERT
    API --> DB
    ALERT -->|GET /products| API
    PROM -->|scrape /metrics| API
    PROM -->|scrape /metrics| ALERT
    PROM -->|scrape| NODE
    GRAFANA -->|datasource| PROM
```

### Kubernetes architecture (cluster target)

```mermaid
graph TB
    subgraph Internet [External]
        USER[User / Jenkins]
    end

    subgraph K8s [Kubernetes Cluster (K3s)]
        subgraph Ingress_Layer [Ingress]
            ING[Nginx Ingress — / → client:80]
        end
        subgraph Services [ClusterIP Services]
            CLIENT[client:80]
            SERVER[server:8000]
            ALERT[alert-service:8001]
            PROM[prometheus:9090 — LoadBalancer]
            GRAFANA[grafana:3001 — LoadBalancer]
            NODEX[node-exporter:9100]
            PG[postgres:5432]
        end
        subgraph Workloads [Deployments]
            cD[client x2 replicas]
            sD[server x2 replicas + initContainer wait-for-postgres]
            aD[alert-service x1 replica]
            pD[prometheus x1]
            gD[grafana x1]
            nD[node-exporter x1]
            pgD[postgres x1]
        end
        subgraph Config [Config & Secrets]
            CM[inventory-config ConfigMap]
            SC[inventory-secrets Secret]
            PC[prometheus-config ConfigMap]
            GD[grafana datasource + dashboards ConfigMaps]
        end
        subgraph Storage [Storage]
            PVC[postgres-pvc (2Gi, ReadWriteOnce)]
        end
    end

    USER --> ING
    ING --> CLIENT
    CLIENT --> SERVER
    CLIENT --> ALERT
    SERVER --> PG
    ALERT --> SERVER
    PROM --> SERVER
    PROM --> ALERT
    PROM --> NODEX
    GRAFANA --> PROM
    sD -.-> CM
    sD -.-> SC
    aD -.-> CM
    pgD -.-> CM
    pgD -.-> SC
    pgD --> PVC
```

---

## 7. Repository Structure

```
depi_grad_project/
├── README.md                      # Existing project README (PRESERVED, unmodified)
├── LICENSE                        # MIT License
├── .gitignore
├── .env.example                   # Environment variable template
├── docker-compose.yml             # Local multi-service stack (Compose)
├── Jenkinsfile                    # Declarative Jenkins CI/CD pipeline
├── docs/                          # New documentation (this report + README_PROJECT.md)
│   ├── PROJECT_TECHNICAL_REPORT.md
│   └── README_PROJECT.md
├── server/                        # Backend API (FastAPI)
│   ├── main.py                    # App entry point, routes, lifespan/seed
│   ├── dbconfig.py                # SQLAlchemy engine + session factory
│   ├── models/db_models.py        # SQLAlchemy Product table
│   ├── models/models.py           # Pydantic Product schema
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── .dockerignore
│   └── .python-version            # pins 3.12.12 (mismatch with Dockerfile 3.11)
├── alert-service/                 # Low-stock alert microservice (FastAPI)
│   ├── main.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
├── client/                        # React + TS + Vite frontend
│   ├── Dockerfile                 # multi-stage: vite build → nginx
│   ├── nginx.conf                 # static serving + /api/ and /alerts/ reverse proxy
│   ├── package.json
│   ├── vite.config.ts
│   ├── index.html
│   ├── eslint.config.js
│   ├── tsconfig*.json
│   ├── README.md                  # Vite template README (unmodified)
│   ├── public/vite.svg
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── Layout.tsx
│       ├── index.css
│       ├── api/products.api.ts    # Axios client for /products
│       ├── api/alerts.api.ts      # Axios client for /alerts
│       ├── store/store.ts         # Redux store
│       ├── store/product.slice.ts # Redux slice + async thunks
│       ├── hooks/redux.ts
│       ├── types/product.d.ts
│       ├── types/alert.d.ts
│       └── components/{navbar,footer,alerts,productform,producttable,summary}
├── k8s/                           # Kubernetes manifests
│   ├── postgres.yaml              # PVC, Deployment (1 replica), Service
│   ├── server.yaml                # Deployment (2 replicas, initContainer), Service
│   ├── alert-service.yaml         # Deployment (1 replica), Service
│   ├── client.yaml                # Deployment (2 replicas), Service
│   ├── ingress.yaml               # Ingress: / → client:80
│   ├── configmap.yaml             # inventory-config (placeholder ${VAR})
│   ├── secret.yaml                # inventory-secrets (placeholder ${VAR})
│   └── monitoring.yaml            # prometheus-config CM, prometheus deploy/svc LB,
│                                  # node-exporter deploy/svc, grafana CMs/deploy/svc LB
├── terraform/                     # AWS IaC
│   ├── main.tf                    # VPC, IGW, subnet, route table, SG, EC2, S3
│   ├── variables.tf               # region, ami, instance_type, key_name, s3_bucket
│   ├── outputs.tf                 # vpc_id, subnet_id, sg_id, ec2_public_ip, s3_bucket
│   ├── terraform.tfvars.example   # example tfvars
│   └── .terraform.lock.hcl        # AWS provider 5.100.0 lock
├── ansible/                       # Host configuration
│   ├── playbook.yml               # bootstrap: packages, UFW, Docker, K3s, Jenkins
│   ├── hosts.ini                  # inventory_server (IP + pem key reference)
│   └── ansible.cfg
└── monitoring/
    ├── prometheus/prometheus.yml  # scrape configs (Compose-local stack)
    └── grafana/provisioning/      # datasource.yml, dashboards/, dashboard-provider.yml,
                                   # inventory-overview.json
```

---

## 8. Detailed Component Analysis

### 8.1 Server (`server/`) — Inventory Tracking API

**Entry point:** `server/main.py` — FastAPI app with `lifespan` context manager.

**Lifecycle:**
1. On startup, `lifespan` retries DB initialization up to 15 times (2s sleep between attempts): `db_models.Base.metadata.create_all(bind=engine)` creates tables if missing, then `seed_initial_data()` inserts five demo products only if the `products` table is empty, guarded by a PostgreSQL advisory transaction lock (`pg_advisory_xact_lock(1)`).
2. `Instrumentator().instrument(app).expose(app)` exposes Prometheus metrics at `/metrics` (http_requests_total, http_request_duration_seconds_bucket, etc.).
3. CORS middleware allows all origins/methods/headers.

**Endpoints:**
- `GET /` — welcome message.
- `GET /health` — `{"status": "healthy"}` (used by Compose healthcheck and K8s liveness/readiness probes).
- `GET /products` — list all products.
- `GET /products/{id}` — single product; returns string `"product not found"` when missing.
- `POST /product` — create product (Pydantic `Product`); pops `id` if `None`.
- `PUT /products/{id}` — full update; returns plain string `"Product Updated"` / `"did not find product with id {id}"` (note: literal `{id}` not interpolated).
- `DELETE /products/{id}` — delete; returns string when missing.

**Database config:** `server/dbconfig.py` reads `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME` from env (defaults `postgres`/`postgres`/`localhost`/`5432`/`inventory_management`), supports `DATABASE_URL` override via SQLAlchemy `URL.create`. Engine created at import time; `session = sessionmaker(...)`.

**Data model:** `db_models.Product(id, name, description, price, quantity)` mapped to table `products`. Pydantic schema in `models/models.py` mirrors it with `id: Optional[int] = None`.

**Dockerfile:** `python:3.11-slim`, installs gcc/libpq-dev/curl, `pip install -r requirements.txt`, runs `uvicorn main:app --host 0.0.0.0 --port 8000`.

**Gaps/observations:** No database migration tool (Alembic) — relies on `create_all`; no connection pool tuning; `PUT`/`DELETE` return plain strings instead of JSON; no authentication/authorization; CORS `allow_origins=["*"]`.

### 8.2 Alert Service (`alert-service/`)

**Entry point:** `alert-service/main.py` — FastAPI app.

**Behavior:**
- On startup (`lifespan`), spawns `periodic_checker()` as an asyncio task: waits 5s, then loops `check_low_stock()` every `CHECK_INTERVAL` seconds.
- `check_low_stock()` calls `GET {BACKEND_URL}/products` (5s timeout); for each product with `quantity <= LOW_STOCK_THRESHOLD`, appends an alert dict with `severity = "CRITICAL"` if `quantity == 0` else `"WARNING"`, UTC timestamp. Replaces `active_alerts` in memory each run.
- Endpoints: `GET /`, `GET /health`, `GET /alerts` (returns current in-memory alerts), `POST /alerts/check` (manual trigger).
- Prometheus `/metrics` exposed.
- Alerts are **in-memory only** — lost on restart/redeploy.

**Config env:** `BACKEND_URL` (default `http://localhost:8000`), `CHECK_INTERVAL` (default 30 in code; 15 in `.env.example`/Compose), `LOW_STOCK_THRESHOLD` (default 10).

**Dockerfile:** `python:3.11-slim`, `uvicorn main:app --host 0.0.0.0 --port 8001`.

### 8.3 Client (`client/`)

**Stack:** React 19, TypeScript, Vite, MUI, Redux Toolkit, Axios.

**Entry point:** `src/main.tsx` → `<Provider store={store}><App /></Provider>`.

**Pages/flow:** `App.tsx` renders `Layout` (NavBar + Footer) containing `AlertsBanner`, `Summary`, `ProductForm`, `ProductTable`.

**API layer (`src/api/`):**
- `products.api.ts`: `getAllProductsApi`, `getProductApi`, `addProductApi`, `updateProductApi`, `deleteProductApi` against `VITE_API_URL` (default `http://localhost:8000`).
- `alerts.api.ts`: `getAlertsApi` against `VITE_ALERT_API_URL` (default `http://localhost:8001`).

**State (`src/store/`):** Redux store with `productSlice` — async thunks `getProducts`, `getProduct`, `createProduct`, `updateProduct`, `deleteProduct`; reducers `editField`, `clearForm`, `fillForm`.

**Components:** `AlertsBanner` (polls `/alerts` every 15s, shows success/warning/error MUI Alert with chips), `Summary` (executive cards: total products, units, value, low-stock count), `ProductForm` (create/update), `ProductTable` (list with edit/delete), `NavBar` (shows `APP_VERSION = 'v1.0.0'`), `Footer`.

**Build:** `npm run build` → `tsc -b && vite build` → `dist/`.

**Dockerfile:** multi-stage — `node:20-alpine` build stage installs deps, builds with build args `VITE_API_URL`/`VITE_ALERT_API_URL`; `nginx:alpine` stage serves `dist/` via `nginx.conf`.

**nginx.conf:** listens 80; `try_files $uri $uri/ /index.html` (SPA fallback); `location /api/` → `http://server:8000/`; `location /alerts/` → `http://alert-service:8001/`. In Compose and K8s, `server`/`alert-service` resolve via service DNS.

### 8.4 Database (`postgres:17-alpine`)

- Compose: image `postgres:17-alpine`, env `POSTGRES_USER/PASSWORD/DB`, volume `postgres_data`, healthcheck `pg_isready`.
- K8s: PVC `postgres-pvc` (2Gi, RWO), Deployment 1 replica, Service `postgres:5432` ClusterIP, envFrom `inventory-config` + `inventory-secrets`, readiness probe `pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}`.

### 8.5 Monitoring Stack

**Prometheus:**
- Compose: `prom/prometheus:v2.54.1`, config bind-mounted from `./monitoring/prometheus/prometheus.yml`, targets `server:8000`, `alert-service:8001`, `node-exporter:9100`, itself; scrape interval 5s.
- K8s: ConfigMap `prometheus-config`, Deployment 1 replica, Service type LoadBalancer port 9090, args `--config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/prometheus`, volume-mounted ConfigMap.

**Grafana:**
- Compose: `grafana/grafana:11.3.0`, provisioning bind-mounted from `./monitoring/grafana/provisioning`, admin creds from env, port 3001 → 3000.
- K8s: Deployment 1 replica, Service type LoadBalancer port 3001 → 3000, env from `inventory-secrets`, volume-mounted datasource + dashboards ConfigMaps, preloaded dashboard `inventory-overview.json` (uptime stat, request rate timeseries, p95 latency).

**node-exporter:** `prom/node-exporter:v1.8.2`, port 9100, in both Compose and K8s.

---

## 9. Application Execution Flow

### 9.1 Local (Docker Compose)

1. `docker compose up` starts `postgres` first.
2. `server` starts only after `postgres` is healthy (`condition: service_healthy`). On startup, server creates tables and seeds demo data (retrying up to 15×).
3. `alert-service` starts after `server` is healthy; begins polling `GET http://server:8000/products` every 15s.
4. `client` (Nginx) serves the SPA and proxies `/api/` → `server:8000`, `/alerts/` → `alert-service:8001`.
5. Prometheus scrapes `/metrics` from server and alert-service; Grafana visualizes.

**Execution flow (Mermaid):**

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant C as client (Nginx)
    participant S as server (FastAPI)
    participant DB as PostgreSQL
    participant A as alert-service
    participant P as Prometheus

    U->>C: GET / (SPA)
    C-->>U: HTML/JS assets
    U->>C: GET /api/products
    C->>S: GET /products (proxy)
    S->>DB: SELECT * FROM products
    DB-->>S: rows
    S-->>C: JSON
    C-->>U: product list
    A->>S: GET /products (periodic, 15s)
    S-->>A: products
    A-->>A: evaluate qty <= threshold; store alerts in memory
    U->>C: GET /alerts
    C->>A: GET /alerts (proxy)
    A-->>C: alerts JSON
    C-->>U: alert banner
    P->>S: GET /metrics (scrape 5s)
    P->>A: GET /metrics (scrape 5s)
```

### 9.2 Production (Kubernetes)

1. Terraform provisions AWS VPC/subnet/IGW/security group/EC2/S3.
2. Ansible bootstraps the EC2: installs Docker, K3s, Jenkins (Java 21), configures UFW, copies kubeconfig to `ubuntu` and `jenkins` users.
3. Jenkins pipeline (triggered on change): checkout → lint → `docker build`/`push` server, alert-service, client images to Docker Hub tagged `${BUILD_NUMBER}` and `latest` → `envsubst` on `k8s/*.yaml` using `.env` values → `kubectl apply -f -` → rollout status/restart for server, alert-service, client, grafana.
4. K8s: postgres Deployment (with PVC) → server initContainer waits for postgres → server Deployment (2 replicas) → alert-service + client (2 replicas) → ingress routes `/` to client.

---

## 10. Infrastructure Architecture

### Terraform (AWS)

Defined in `terraform/main.tf`, variables in `terraform/variables.tf`, outputs in `terraform/outputs.tf`:

- **VPC** `inventory-vpc`: `10.0.0.0/16`, DNS support/hostnames enabled.
- **Internet Gateway** `inventory-igw` attached to VPC.
- **Public subnet** `inventory-public-subnet`: `10.0.1.0/24` in `${region}a`, `map_public_ip_on_launch = true`.
- **Route table** `inventory-public-rt`: `0.0.0.0/0` → IGW, associated with public subnet.
- **Security group** `inventory-app-sg`: ingress 0.0.0.0/0 for ports 22 (SSH), 80 (HTTP), 443 (HTTPS), 3000 (frontend), 8000 (backend), 8001 (alert), 9090 (Prometheus), 3001 (Grafana), 8080 (Jenkins); egress all.
- **EC2** `inventory-ec2-server`: Ubuntu 24.04 AMI (`ami-08e03b36885006906` for eu-north-1), `m7i-flex.large`, user-data installs Docker CE + Compose plugin, 30 GB gp3 root volume, public IP.
- **S3** `smart-inventory-depi-...` bucket: versioning enabled, SSE-AES256 default encryption, `force_destroy = true`.
- Outputs: `vpc_id`, `public_subnet_id`, `security_group_id`, `ec2_public_ip`, `s3_bucket_name`.

**Note:** Terraform provisions the host only; it does not deploy the K8s workloads (handled by Jenkins + kubectl) nor provision a managed K8s (K3s installed by Ansible on the EC2).

### Ansible

`ansible/playbook.yml` targets `app_servers` (`inventory_server` at `51.20.94.0`, user `ubuntu`, key `./depi_grad_ec2.pem` per `hosts.ini`):

1. Removes legacy docker.gpg/docker.list (idempotent cleanup of EC2 bootstrap artifacts).
2. Installs packages incl. `gettext-base` (provides `envsubst` used by Jenkins), `ufw`, `jq`, `htop`.
3. Configures UFW: deny incoming, allow ports 22/80/443/3000/8000/8001/9090/3001/8080/6443 (K3s API), enable.
4. Installs Docker CE + compose/buildx plugins; starts docker; adds `ubuntu` to docker group.
5. Installs K3s (`INSTALL_K3S_EXEC="--write-kubeconfig-mode 644"`), starts k3s, copies `/etc/rancher/k3s/k3s.yaml` to `/home/ubuntu/.kube/config` and `/var/lib/jenkins/.kube/config`.
6. Removes Java 17, installs Java 21 (`openjdk-21-jre`), adds Jenkins repo, installs Jenkins, adds `jenkins` to docker group, restarts Jenkins.
7. Waits for `/var/lib/jenkins/secrets/initialAdminPassword`, prints docker version, k8s nodes, and Jenkins admin password.

**Observation:** `hosts.ini` hardcodes an IP address and references a private key file `./depi_grad_ec2.pem` — both are environment-specific and should not be committed; `.gitignore` excludes `*.pem` but `hosts.ini` itself is tracked.

---

## 11. Docker & Containerization Analysis

### Docker Compose (`docker-compose.yml`)

Stack name `smart-inventory-system`, single bridge network `inventory-net`.

| Service | Image/Build | Ports | Healthcheck | Depends on |
|---|---|---|---|---|
| postgres | `postgres:17-alpine` | 5432:5432 | `pg_isready` 5s/5s/5 retries | — |
| server | `./server` Dockerfile | 8000:8000 | `curl -f http://localhost:8000/health` 10s | postgres (healthy) |
| alert-service | `./alert-service` Dockerfile | 8001:8001 | none | server (healthy) |
| client | `./client` Dockerfile | 3000:80, 5173:80 | none | server |
| prometheus | `prom/prometheus:v2.54.1` | 9090:9090 | none | — |
| grafana | `grafana/grafana:11.3.0` | 3001:3000 | none | prometheus |
| node-exporter | `prom/node-exporter:v1.8.2` | 9100:9100 | none | — |

Volumes: `postgres_data`, `prometheus_data`, `grafana_data` (local driver). Resource limits set per container (0.10–0.50 CPU, 128M–512M memory). All env vars with `${VAR:-default}` fallback referencing `.env`.

**Observations:**
- `client` exposes both `3000:80` and `5173:80` — port 5173 maps to container 80, which is redundant/likely a mistake; the container only listens on 80.
- No `healthcheck` on alert-service, client, prometheus, grafana, node-exporter.
- Compose is the primary local run path; there is no `docker-compose.override.yml` or separate prod compose file.

### Dockerfiles

All three service Dockerfiles follow a similar pattern: slim base image, `PYTHONDONTWRITEBYTECODE=1`, `PYTHONUNBUFFERED=1`, dependency install, copy, `EXPOSE`, `CMD`. The client uses a multi-stage build (vite build → nginx). Each has a `.dockerignore`.

**Inconsistency:** `server/.python-version` pins `3.12.12` but `server/Dockerfile` uses `python:3.11-slim`; alert-service and client have no `.python-version`.

### Container security

- No `USER` directive in any Dockerfile → containers run as root.
- No read-only rootfs, no `drop_capabilities`, no seccomp/AppArmor profiles.
- Images pull from public registries without digest pinning (except k8s monitoring images which are pinned by tag).
- Security group opens all listed ports to `0.0.0.0/0`.

---

## 12. CI/CD Pipeline Explanation (`Jenkinsfile`)

Declarative pipeline, `agent any`.

**Environment:** `DOCKERHUB_CREDS = credentials('dockerhub-creds')` (Jenkins secret text/username-password).

**Stages:**
1. **Checkout** — `checkout scm`.
2. **Lint & Syntax Check** — `python:3.11-slim` runs `py_compile` on `server/main.py`, `server/dbconfig.py`, `server/models/db_models.py`, `server/models/models.py`, `alert-service/main.py`; `node:20-alpine` runs `npm ci && npm run lint` in `./client`.
3. **Build & Push Docker Images** — `docker login` with `$DOCKERHUB_CREDS_USR`/`$DOCKERHUB_CREDS_PSW`; builds and pushes `inventory-server`, `inventory-alert`, `inventory-client` tagged `${BUILD_NUMBER}` and `latest`.
4. **Deploy to Kubernetes** — `withCredentials([file(credentialsId: 'inventory-env', variable: 'ENV_FILE')])`: strips CR from the env file, sources it (`set -a`/`. .env.tmp`), exports `DOCKERHUB_USER`, runs `envsubst` over all `k8s/*.yaml` piped to `kubectl apply -f -`, then `kubectl rollout status` for postgres and rollout restart + status for server, alert-service, client, grafana.

**Post:** `always` → `docker logout`; `success` → echo; `failure` → echo.

**Triggers:** not defined in the Jenkinsfile (assumed configured in Jenkins job — GitHub webhook or polling; not evidenced in repo).

**Artifacts/dependencies:** images pushed to Docker Hub; k8s manifests parameterized via envsubst; requires `envsubst` (provided by Ansible-installed `gettext-base`), `kubectl`, Docker, and cluster access (kubeconfig installed by Ansible).

**Gaps:** no test stage beyond syntax/lint; no image vulnerability scanning; no approval gates; `latest` tag mutable; no rollback mechanism beyond manual `kubectl rollout undo`; credentials IDs referenced but not stored in repo.

---

## 13. Networking Architecture

### Local (Compose)

Single bridge network `inventory-net`; all services on it. Published host ports:

| Host port | Container | Service |
|---|---|---|
| 5432 | postgres:5432 | PostgreSQL |
| 8000 | server:8000 | Inventory API |
| 8001 | alert-service:8001 | Alert API |
| 3000 | client:80 | Frontend |
| 5173 | client:80 | (duplicate mapping) |
| 9090 | prometheus:9090 | Prometheus |
| 3001 | grafana:3000 | Grafana |
| 9100 | node-exporter:9100 | Node exporter |

Inter-service DNS via Compose service names (`postgres`, `server`, `alert-service`, `prometheus`, `grafana`, `node-exporter`). Client Nginx reverse-proxies `/api/` → `server:8000` and `/alerts/` → `alert-service:8001`.

### Kubernetes

All Services are `ClusterIP` except prometheus and grafana (`LoadBalancer`). Ingress `inventory-ingress` routes path `/` (Prefix) → `client:80` only; `/api` and `/alerts` are handled client-side by the Nginx reverse proxy inside the client pod (which resolves `server`/`alert-service` via K8s DNS). No Ingress TLS, no ingress controller deployment in `k8s/` (assumed pre-installed on K3s via Traefik).

### Terraform security group

Opens 22, 80, 443, 3000, 8000, 8001, 9090, 3001, 8080 to `0.0.0.0/0`; full egress. Ansible UFW mirrors the same port set on the host.

**Gaps:** no network policies in K8s; no TLS/ingress certificates; DB port exposed to the internet in both Terraform SG and UFW rules.

---

## 14. Configuration & Environment Variables

### `.env.example` (template for `.env`, gitignored)

| Variable | Default | Used by |
|---|---|---|
| `POSTGRES_USER` | `postgres` | Compose postgres/server; k8s secret |
| `POSTGRES_PASSWORD` | `your_secure_postgres_password_here` | Compose postgres/server; k8s secret |
| `POSTGRES_DB` | `inventory_management` | Compose; k8s configmap |
| `DB_HOST` | `postgres` | Compose server; k8s configmap |
| `DB_PORT` | `5432` | Compose server; k8s configmap |
| `BACKEND_URL` | `http://server:8000` | alert-service |
| `CHECK_INTERVAL` | `15` | alert-service |
| `LOW_STOCK_THRESHOLD` | `10` | alert-service |
| `VITE_API_URL` | `http://localhost:8000` | client build arg |
| `VITE_ALERT_API_URL` | `http://localhost:8001` | client build arg |
| `GRAFANA_ADMIN_USER` | `admin` | Compose grafana; k8s secret |
| `GRAFANA_ADMIN_PASSWORD` | `your_secure_grafana_password_here` | Compose grafana; k8s secret |
| `DOCKERHUB_USER` | `your_dockerhub_username` | Jenkins deploy |

### Kubernetes config

`k8s/configmap.yaml` and `k8s/secret.yaml` use literal `${VAR}` placeholder syntax, resolved by Jenkins `envsubst` at deploy time. ConfigMap keys: `POSTGRES_DB`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `BACKEND_URL`, `CHECK_INTERVAL`, `LOW_STOCK_THRESHOLD`. Secret keys: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `DB_USER`, `DB_PASSWORD`, `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`.

**Observation:** The `k8s/server.yaml` initContainer references `${DB_HOST}`, `${DB_PORT}`, `${POSTGRES_USER}`, `${POSTGRES_DB}` in its command but declares **no `envFrom`/`env`**, so those variables will not be interpolated inside the init container (they expand to empty strings) — the wait-for-postgres command would invoke `pg_isready` with empty host/port/user/db. This is a defect.

### Client build-time config

`VITE_API_URL`/`VITE_ALERT_API_URL` are passed as Docker build args and baked into the build at image build time; runtime defaults in `products.api.ts`/`alerts.api.ts` fall back to `http://localhost:8000`/`http://localhost:8001`.

**Gaps:** no central configuration service; secrets stored as plaintext K8s `Secrets` (base64-encoded, not encrypted at rest by default); `.env` not in repo (`.env.example` only).

---

## 15. Security Analysis

| Area | Implementation | Assessment |
|---|---|---|
| Secrets | `.env` gitignored; `.env.example` with placeholders; K8s `Secret` objects injected via envFrom | Secrets in K8s are base64 only — not encrypted at rest unless encryption config is enabled (not evidenced) |
| Credentials in code | No hardcoded passwords in source; defaults in `.env.example` are placeholders | Good |
| Jenkins creds | `credentials('dockerhub-creds')`, `credentialsId: 'inventory-env'` | Referenced but not stored in repo |
| Network | Security group + UFW restrict to listed ports | All ingress from `0.0.0.0/0` including DB (5432) and Jenkins (8080) — overly broad |
| Container | No `USER`, runs as root; no capability dropping | Weak container hardening |
| API auth | CORS `allow_origins=["*"]`; no authN/authZ on any endpoint | Unauthorized access possible |
| Images | Public base images by tag, no digest pinning, no scanning in pipeline | Supply-chain risk |
| S3 | Versioning + SSE-AES256 enabled; `force_destroy` | Good for bucket |
| Host key | `ansible.cfg host_key_checking = False` | Accepts unknown host keys — MITM risk on first connect |
| PEM reference | `hosts.ini` references `./depi_grad_ec2.pem` and hardcodes IP | `*.pem` gitignored but hosts.ini contains environment-specific details |

**Potential risks:** exposed PostgreSQL port to public internet; mutable `latest` image tag; no rate limiting; no input validation beyond Pydantic; alert data volatile (in-memory); secrets not encrypted at rest in K8s.

---

## 16. Monitoring & Logging

### Logging
- `server`: `print()` statements in `main.py` (startup/seed logs); uvicorn default access logging.
- `alert-service`: Python `logging` with format `%(asctime)s [%(levelname)s] [Alert-Service]: %(message)s`, level INFO; logs each inventory check and alerts.
- No centralized log aggregation (no ELK/Loki/Fluentd); no structured JSON logging.

### Metrics
- Both FastAPI apps expose `/metrics` via `prometheus-fastapi-instrumentator` (`http_requests_total`, `http_request_duration_seconds_bucket`, etc.).
- Prometheus scrapes every 5s: `inventory-server` (`server:8000`), `inventory-alert-service` (`alert-service:8001`), `node-exporter` (`node-exporter:9100`), itself.

### Dashboards / Alerting
- Grafana provisioned with Prometheus datasource (`http://prometheus:9090`) and a preloaded `inventory-overview.json` dashboard: service uptime stat (`up`), backend/alert-service request rate timeseries, p95 HTTP latency.
- **No alerting rules** defined (no Alertmanager, no `groups:` in prometheus.yml) — despite the project being an "alerting" system, there are no infrastructure alerting rules.

### Health checks
- Compose: postgres `pg_isready`, server `curl -f /health`.
- K8s: server liveness/readiness `httpGet /health:8000`; alert-service liveness/readiness `/health:8001`; client readiness `GET /:80`; postgres readiness `pg_isready`.

**Gaps:** no SLO/SLI definitions, no alert notifications, no log retention policy.

---

## 17. Build, Test & Deployment Process

### Local build
```
docker compose up -d
# or per-service:
docker compose up server alert-service client postgres
```

### CI (Jenkins)
1. Checkout source.
2. Lint/syntax-check Python and frontend.
3. Build 3 images, tag with `${BUILD_NUMBER}` and `latest`, push to Docker Hub.
4. Apply k8s manifests with envsubst; verify rollouts.

### Deployment targets
- **Local:** Docker Compose (single host).
- **Production:** AWS EC2 via Terraform → Ansible (K3s + Jenkins) → Jenkins deploys to K3s via kubectl.

**No** test command is defined in `package.json` (only `dev`, `build`, `lint`, `preview`) and no Python test suite exists — CI's "Lint & Syntax Check" is the only validation.

---

## 18. DevOps Practices Implemented

| Practice | Evidence |
|---|---|
| Version control | Git, single `main` branch |
| CI/CD pipeline | Declarative Jenkinsfile with 4 stages |
| Containerization | Dockerfiles + docker-compose.yml for all services |
| IaC | Terraform for AWS infrastructure |
| Configuration management | Ansible playbook for host bootstrap |
| Container orchestration | Kubernetes manifests (K3s target) |
| Immutable infrastructure | EC2 user-data + Ansible-reproducible host setup |
| Rolling updates | `kubectl rollout restart` + `rollout status` in Jenkins |
| Health checks | Compose healthchecks + K8s liveness/readiness probes |
| Observability | Prometheus + Grafana + node-exporter + `/metrics` |
| Secrets management | `.env` gitignored; K8s Secrets |
| Resource limits | CPU/memory limits in Compose and K8s |
| Multi-stage builds | Client Dockerfile (build + nginx) |

**Not implemented (or only partially):** automated testing, image signing/scanning, blue/green or canary deployments, automated rollback, log centralization, K8s network policies, Ingress TLS, GitOps (ArgoCD/Flux), Helm charts.

---

## 19. Technical Challenges & Solutions

Evidence from commit history:
- **Postgres startup dependency:** commit `cdc8cb1` "fixed postgres startup by making the backend rely on it" — server lifespan retries DB connection for up to 15 attempts; Compose `depends_on` with `condition: service_healthy`; K8s initContainer `wait-for-postgres`.
- **K8s YAML separators in Jenkins:** commit `7f5ce70` "fixed k8s yaml separator in jenkinsfile" — `printf '\n---\n'` before each file so `kubectl apply -f -` parses multi-doc stream.
- **Visual stock alerts + parameterized env:** commit `843ac18` added alerts banner, executive reporting, parameterized env config.
- **Jenkins + Terraform + Ansible integration:** commit `1ad9d3b` added Jenkins to ansible/terraform/k8s configs; `74dc433` updated ansible for Jenkins, added host info from Terraform, moved to free-tier AWS.
- **Postgres URL encoding:** commit `b68ce74` fixed postgres URL encoding.

---

## 20. Current Limitations

1. **Single-node K3s** on one EC2 — no multi-AZ, no control-plane HA.
2. **PostgreSQL single replica** with RWO PVC — no read replicas, no failover; PVC ties data to one node.
3. **No automated tests** — CI runs lint/syntax check only.
4. **No authentication/authorization** on any API; CORS allows all origins.
5. **Alerts in-memory** — lost on alert-service restart.
6. **No log aggregation** — `print()`/stdout only.
7. **No infrastructure alerting** — Prometheus scrape only, no Alertmanager/alert rules.
8. **No Ingress TLS** — HTTP only.
9. **Mutable `latest` tag** pushed alongside versioned tags.
10. **`docker-compose.yml` maps `5173:80` redundantly.**
11. **K8s initContainer env vars unresolved** — `wait-for-postgres` command references `${DB_HOST}` etc. with no `envFrom` on the initContainer.
12. **Python version mismatch** — `.python-version` (3.12.12) vs Dockerfile (python:3.11-slim).
13. **Terraform `terraform.tfvars.example`** references variables (`project_name`, `environment`) not declared in `variables.tf`.
14. **Ansible `hosts.ini`** contains hardcoded IP and pem key reference — not portable.

---

## 21. Risks & Potential Issues

1. **Public DB exposure:** Terraform SG and Ansible UFW open 5432 to `0.0.0.0/0` — database directly reachable from the internet.
2. **Jenkins exposed:** port 8080 open to `0.0.0.0/0` with default admin password printed by Ansible.
3. **Secrets at rest:** K8s Secrets are base64-encoded plaintext; no encryption configuration evidenced.
4. **Root containers:** no non-root USER in Dockerfiles.
5. **`host_key_checking = False`** in Ansible — MITM risk on first connection.
6. **Hardcoded environment details** in `ansible/hosts.ini` (IP + key name).
7. **No rollback** in Jenkins pipeline; failed deploy requires manual `kubectl rollout undo`.
8. **`latest` tag overwrite** — rollback to previous version not tracked.
9. **In-memory alerts** — data loss on restart.
10. **SPA fallback reliance on Nginx `try_files`** in both Compose and K8s client pod.

---

## 22. Recommended Improvements

1. Add `envFrom`/`env` to the `wait-for-postgres` initContainer in `k8s/server.yaml` (or replace initContainer logic with a readiness dependency).
2. Pin container base images by digest; run containers as non-root (`USER` directive).
3. Restrict security group/UFW rules (especially 5432, 8080) to specific CIDRs/bastion.
4. Enable K8s encryption at rest for Secrets; consider an external secrets manager.
5. Add authentication/authorization (OAuth2/JWT) to FastAPI endpoints; narrow CORS.
6. Add a test suite (pytest for backend, vitest/playwright for frontend) and a test stage in Jenkins.
7. Add image vulnerability scanning (Trivy/Grype) and SBOM generation.
8. Add PersistentVolumeClaim for alert-state or switch alerts to DB-backed storage.
9. Deploy Prometheus Alertmanager + alerting rules (e.g., server down, high error rate).
10. Add Ingress TLS (cert-manager/Let's Encrypt) and K8s NetworkPolicies.
11. Fix Compose port mapping (`5173:80` duplicate) and align `.python-version` with Dockerfile.
12. Add Helm charts or Kustomize for environment-specific K8s manifests.
13. Parameterize `ansible/hosts.ini` (avoid hardcoded IP/key).

Items marked as recommendations are **suggestions only** — none are implemented in the current repository.

---

## 23. Future Development Roadmap

Suggested (not planned in repository):
- Short-term: fix initContainer env, add tests, container non-root user, narrow SG rules.
- Medium-term: Alertmanager integration, DB-backed alert persistence, TLS/Ingress, image scanning in CI.
- Long-term: multi-node HA K3s, PostgreSQL HA (replication/failover), GitOps with ArgoCD, Helm packaging, multi-environment staging/prod.

---

## 24. Conclusion

The Smart Inventory Management System is a complete, working demonstration of a DevOps graduation project: a containerized microservices inventory stack (FastAPI backend + PostgreSQL, alert service, React dashboard) orchestrated via Docker Compose locally and Kubernetes in AWS, with Terraform/Ansible infrastructure provisioning, a Jenkins CI/CD pipeline building and deploying images, and Prometheus/Grafana observability. The implementation is functional for demonstration purposes but has production gaps in security hardening, automated testing, alerting, and HA that should be addressed before any production use.

---

## 25. Technical References (actual files)

| File | Purpose |
|---|---|
| `README.md` | Existing project README (preserved, unmodified) |
| `docker-compose.yml` | Local stack definition (services, network, volumes, env) |
| `.env.example` | Environment variable template |
| `Jenkinsfile` | CI/CD pipeline |
| `server/main.py` | FastAPI entry point, routes, DB seed, lifespan |
| `server/dbconfig.py` | SQLAlchemy engine/session from env |
| `server/models/db_models.py` | SQLAlchemy `Product` table |
| `server/models/models.py` | Pydantic `Product` schema |
| `server/requirements.txt` | Python deps (server) |
| `server/Dockerfile` | Server container image |
| `alert-service/main.py` | Alert service entry point, polling loop |
| `alert-service/requirements.txt` | Python deps (alert-service) |
| `alert-service/Dockerfile` | Alert-service container image |
| `client/Dockerfile` | Multi-stage client image (vite + nginx) |
| `client/nginx.conf` | Nginx static serving + `/api/`, `/alerts/` proxy |
| `client/package.json` | Frontend deps and scripts |
| `client/src/api/products.api.ts` | Axos client for product API |
| `client/src/api/alerts.api.ts` | Axos client for alerts API |
| `client/src/store/product.slice.ts` | Redux slice + async thunks |
| `k8s/postgres.yaml` | PVC, postgres Deployment, Service |
| `k8s/server.yaml` | server Deployment (initContainer), Service |
| `k8s/alert-service.yaml` | alert-service Deployment, Service |
| `k8s/client.yaml` | client Deployment, Service |
| `k8s/configmap.yaml` | `inventory-config` (${VAR} placeholders) |
| `k8s/secret.yaml` | `inventory-secrets` (${VAR} placeholders) |
| `k8s/ingress.yaml` | Ingress `/` → client |
| `k8s/monitoring.yaml` | Prometheus/Grafana/node-exporter K8s resources |
| `terraform/main.tf` | AWS VPC, subnet, IGW, SG, EC2, S3 |
| `terraform/variables.tf` | Terraform input variables |
| `terraform/outputs.tf` | Terraform outputs |
| `ansible/playbook.yml` | EC2 bootstrap (Docker, K3s, Jenkins, UFW) |
| `ansible/hosts.ini` | Ansible inventory (hardcoded IP + key ref) |
| `ansible/ansible.cfg` | Ansible config |
| `monitoring/prometheus/prometheus.yml` | Compose Prometheus scrape config |
| `monitoring/grafana/provisioning/datasources/datasource.yml` | Grafana datasource provisioning |
| `monitoring/grafana/provisioning/dashboards/dashboard-provider.yml` | Grafana dashboard provider |
| `monitoring/grafana/provisioning/dashboards/inventory-overview.json` | Preloaded Grafana dashboard |
| `LICENSE` | MIT License |
| `.gitignore` | Git ignore rules |
