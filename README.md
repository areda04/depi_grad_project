# Smart Inventory Management System

> **Note:** This document (`docs/README_PROJECT.md`) is supplementary project documentation.
> The original repository `README.md` has been preserved unchanged at the repository root.

A microservices-based inventory platform featuring real-time stock tracking, automated low-stock alerting, and a web management dashboard, deployed through an automated DevOps pipeline using Docker, Kubernetes, Jenkins CI/CD, Terraform, Ansible, and Prometheus/Grafana.

---

## Table of Contents

1. [Project Description](#project-description)
2. [Key Features](#key-features)
3. [Project Objectives](#project-objectives)
4. [Technologies & Tools](#technologies--tools)
5. [Architecture Overview](#architecture-overview)
6. [Repository Structure](#repository-structure)
7. [Prerequisites](#prerequisites)
8. [Installation & Setup](#installation--setup)
9. [Environment Configuration](#environment-configuration)
10. [Running the Project](#running-the-project)
11. [Docker Instructions](#docker-instructions)
12. [CI/CD Workflow](#cicd-workflow)
13. [Deployment Instructions](#deployment-instructions)
14. [Networking & Ports](#networking--ports)
15. [Testing Instructions](#testing-instructions)
16. [Troubleshooting](#troubleshooting)
17. [Security Notes](#security-notes)
18. [Known Limitations](#known-limitations)
19. [Future Improvements](#future-improvements)
20. [Project Documentation Links](#project-documentation-links)
21. [Contributors](#contributors)

---

## Project Description

The Smart Inventory Management System is a containerized, microservices inventory platform. It lets users track product stock levels (create, read, update, delete), automatically detects low-stock and out-of-stock products, and exposes the data through a React-based web dashboard with an executive summary.

### Components

| Component | Technology | Responsibility |
|---|---|---|
| `server` | FastAPI (Python) + SQLAlchemy | Inventory REST API (`/products`, `/product`, `/health`, `/metrics`) |
| `postgres` | PostgreSQL 17 | Persistent inventory database |
| `alert-service` | FastAPI (Python) | Periodically polls the backend and raises low-stock alerts |
| `client` | React 19 + TypeScript + Vite + MUI (served by Nginx) | Web dashboard |
| `prometheus` | Prometheus | Metrics collection and storage |
| `grafana` | Grafana | Dashboards and datasource provisioning |
| `node-exporter` | node-exporter | Host-level metrics |

### How it works (start to finish)

1. The **server** starts, connects to PostgreSQL, creates the `products` table if missing, and seeds five demo products if the table is empty.
2. The **client** (Nginx) serves the React SPA and proxies `/api/` to the server and `/alerts/` to the alert service.
3. The **alert-service** polls `GET /products` from the server every `CHECK_INTERVAL` seconds and flags any product with `quantity <= LOW_STOCK_THRESHOLD` as WARNING (`quantity > 0`) or CRITICAL (`quantity == 0`).
4. **Prometheus** scrapes `/metrics` from the server and alert-service every 5s, plus host metrics from node-exporter.
5. **Grafana** visualizes the metrics using a pre-provisioned Prometheus datasource and an inventory overview dashboard.

---

## Key Features

- Real-time product stock tracking (CRUD) via REST API
- Automated low-stock / out-of-stock alerting with severity levels (WARNING / CRITICAL)
- Web dashboard with product table, add/update form, alert banner, and executive summary cards
- Docker containers for every service with resource limits
- Docker Compose for local, single-command deployment
- Kubernetes manifests for production orchestration (initContainer dependencies, liveness/readiness probes, rolling updates)
- Nginx Ingress manifest routing traffic to the frontend
- Jenkins declarative CI/CD pipeline (lint → build/push images → deploy to cluster)
- Terraform IaC for AWS (VPC, subnet, internet gateway, security group, EC2, S3 with versioning + encryption)
- Ansible playbook for host bootstrapping (Docker, K3s, Jenkins, UFW firewall, kubeconfig)
- Prometheus + Grafana observability stack with node-exporter and a prebuilt dashboard

---

## Project Objectives

As documented in the existing repository README:

1. **Containerization:** Package the inventory backend, alert service, and web dashboard into production-ready Docker containers.
2. **Infrastructure Automation (IaC):** Automate AWS provisioning (VPC, EC2, S3) using Terraform, and host configuration using Ansible.
3. **Kubernetes Orchestration:** Deploy services on a Kubernetes cluster with self-healing, rolling updates, and Nginx ingress routing.
4. **Continuous Delivery (CI/CD):** Build a declarative Jenkins pipeline to automate code testing, image building, and cluster deployment.
5. **System Observability:** Implement Prometheus and Grafana for real-time cluster, container, and application metric monitoring.

**Out of scope:** AI/ML predictive analytics, multi-region failover, payment gateways, POS hardware, third-party ERP integrations.

---

## Technologies & Tools

| Category | Technology |
|---|---|
| Backend | FastAPI, Python 3.11, SQLAlchemy, psycopg2-binary, uvicorn |
| Frontend | React 19, TypeScript, Vite, MUI, Redux Toolkit, Axios |
| Web server | Nginx |
| Database | PostgreSQL 17 |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes (K3s target) |
| Ingress | Nginx Ingress (manifest provided) |
| CI/CD | Jenkins (declarative pipeline) |
| Registry | Docker Hub |
| IaC | Terraform (AWS provider) |
| Configuration management | Ansible |
| Monitoring | Prometheus, node-exporter |
| Visualization | Grafana |
| Linting | ESLint, `py_compile` |

---

## Architecture Overview

```mermaid
graph TB
    subgraph Browser [Client Browser]
        UI[React Dashboard]
    end

    subgraph Compose [Local Stack — Docker Compose]
        subgraph C [client]
            N[Nginx:80]
        end
        subgraph S [server]
            API[FastAPI:8000]
        end
        subgraph A [alert-service]
            ALERT[FastAPI:8001]
        end
        subgraph DB [(PostgreSQL:17)]
            PG[(inventory DB)]
        end
        subgraph M [Monitoring]
            PROM[Prometheus:9090]
            GRAFANA[Grafana:3000]
            NODE[node-exporter:9100]
        end
    end

    UI -->|HTTP /api + /alerts| N
    N -->|proxy /api/| API
    N -->|proxy /alerts/| ALERT
    API --> PG
    ALERT -->|GET /products| API
    PROM -->|scrape /metrics| API
    PROM -->|scrape /metrics| ALERT
    PROM -->|scrape| NODE
    GRAFANA -->|datasource| PROM
```

**Production target (Kubernetes):** Terraform provisions an AWS EC2 instance; Ansible installs Docker, K3s, and Jenkins on it; Jenkins builds images and applies `k8s/*.yaml` (with `envsubst`) to the cluster. All inter-service traffic uses ClusterIP services and Kubernetes DNS; Prometheus and Grafana are exposed via LoadBalancer services.

---

## Repository Structure

```
depi_grad_project/
├── README.md                      # Original project README (preserved)
├── LICENSE                        # MIT License
├── .gitignore
├── .env.example                   # Environment variable template
├── docker-compose.yml             # Local multi-service stack
├── Jenkinsfile                    # Jenkins CI/CD pipeline
├── docs/
│   ├── PROJECT_TECHNICAL_REPORT.md  # Full technical report
│   └── README_PROJECT.md            # This file
├── server/                        # Backend API (FastAPI)
│   ├── main.py                    # App entry point and routes
│   ├── dbconfig.py                # SQLAlchemy engine / session
│   ├── models/db_models.py        # SQLAlchemy Product table
│   ├── models/models.py           # Pydantic Product schema
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── .dockerignore
│   └── .python-version
├── alert-service/                 # Low-stock alert microservice
│   ├── main.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
├── client/                        # React + TypeScript + Vite frontend
│   ├── Dockerfile                 # Multi-stage: build → nginx
│   ├── nginx.conf                 # Static serving + reverse proxy
│   ├── package.json
│   ├── vite.config.ts
│   ├── src/
│   │   ├── api/products.api.ts    # Axios client for backend
│   │   ├── api/alerts.api.ts      # Axios client for alert service
│   │   ├── store/product.slice.ts # Redux state for products
│   │   └── components/...         # UI components
│   └── README.md                  # Vite template README (unchanged)
├── k8s/                           # Kubernetes manifests
│   ├── postgres.yaml, server.yaml, alert-service.yaml, client.yaml
│   ├── configmap.yaml, secret.yaml, ingress.yaml, monitoring.yaml
├── terraform/                     # AWS infrastructure (VPC, EC2, S3, …)
│   ├── main.tf, variables.tf, outputs.tf, terraform.tfvars.example
├── ansible/                       # Host bootstrap playbook
│   ├── playbook.yml, hosts.ini, ansible.cfg
└── monitoring/
    ├── prometheus/prometheus.yml
    └── grafana/provisioning/{datasources,dashboards}/
```

---

## Prerequisites

### For local Docker Compose deployment
- Docker Engine and Docker Compose (Compose V2 plugin)
- A copy of `.env` created from `.env.example` with values filled in

### For Kubernetes deployment (via Jenkins)
- A Jenkins instance with:
  - Docker and `kubectl` available on the agent
  - Cluster access configured (`~/.kube/config` or in-cluster)
  - Credential `dockerhub-creds` (Docker Hub username/password or token)
  - Credential `inventory-env` (file credential containing environment variables)
- A running Kubernetes cluster (the project targets K3s installed by Ansible on an EC2 instance)

### For infrastructure provisioning
- Terraform >= 1.5.0
- AWS credentials configured (env vars, shared config, or instance profile)
- Ansible (to run `ansible/playbook.yml` on the target EC2)

### For frontend development
- Node.js and npm

---

## Environment Configuration

Copy `.env.example` to `.env` and adjust values:

```bash
cp .env.example .env
```

Relevant variables (defaults shown):

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER` | `postgres` | Database username |
| `POSTGRES_PASSWORD` | `postgres` | Database password |
| `POSTGRES_DB` | `inventory_management` | Database name |
| `DB_HOST` | `postgres` | Database host (Compose service name) |
| `DB_PORT` | `5432` | Database port |
| `BACKEND_URL` | `http://server:8000` | Backend URL used by alert-service |
| `CHECK_INTERVAL` | `15` | Alert check interval in seconds |
| `LOW_STOCK_THRESHOLD` | `10` | Quantity threshold for low-stock alerts |
| `VITE_API_URL` | `http://localhost:8000` | Frontend build-time API URL |
| `VITE_ALERT_API_URL` | `http://localhost:8001` | Frontend build-time alert API URL |
| `GRAFANA_ADMIN_USER` | `admin` | Grafana admin username |
| `GRAFANA_ADMIN_PASSWORD` | `admin` | Grafana admin password |
| `DOCKERHUB_USER` | — | Docker Hub username for image tags |

The `.env` file is gitignored and must not be committed. Jenkins sources this file (via the `inventory-env` credential) and applies it to Kubernetes manifests using `envsubst`.

---

## Running the Project

### Option 1: Docker Compose (local development)

From the repository root:

```bash
# 1. Create environment file
cp .env.example .env
# 2. Edit .env as needed, then start the stack
docker compose up -d
```

Services and their local ports:

- PostgreSQL: `localhost:5432`
- Inventory API: `http://localhost:8000`
- Alert service: `http://localhost:8001`
- Frontend dashboard: `http://localhost:3000`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3001`

Stop the stack:

```bash
docker compose down
```

To rebuild after code changes:

```bash
docker compose up -d --build
```

### Option 2: Frontend only (development)

```bash
cd client
npm install
npm run dev   # Vite dev server on http://localhost:5173
```

### Option 3: Backend only (development)

```bash
cd server
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

---

## Docker Instructions

Build and run individual images:

```bash
# Server
docker build -t inventory-server ./server
docker run -p 8000:8000 \
  -e DB_HOST=postgres -e DB_PORT=5432 \
  -e DB_USER=postgres -e DB_PASSWORD=postgres -e DB_NAME=inventory_management \
  inventory-server

# Alert service
docker build -t inventory-alert ./alert-service
docker run -p 8001:8001 \
  -e BACKEND_URL=http://server:8000 \
  -e CHECK_INTERVAL=15 -e LOW_STOCK_THRESHOLD=10 \
  inventory-alert

# Client (build args baked at image build time)
docker build -t inventory-client \
  --build-arg VITE_API_URL=http://localhost:8000 \
  --build-arg VITE_ALERT_API_URL=http://localhost:8001 \
  ./client
docker run -p 3000:80 inventory-client
```

Push to Docker Hub (used by the Jenkins pipeline):

```bash
docker login
docker build -t <dockerhub-user>/inventory-server:latest ./server
docker push <dockerhub-user>/inventory-server:latest
```

---

## CI/CD Workflow

The pipeline is defined in `Jenkinsfile` (declarative pipeline, `agent any`):

1. **Checkout** — `checkout scm`
2. **Lint & Syntax Check** — `py_compile` on Python backend files; `npm ci && npm run lint` on the client
3. **Build & Push Docker Images** — logs into Docker Hub using credential `dockerhub-creds`; builds and pushes `inventory-server`, `inventory-alert`, `inventory-client` tagged with `${BUILD_NUMBER}` and `latest`
4. **Deploy to Kubernetes** — sources the `inventory-env` file credential, runs `envsubst` over all `k8s/*.yaml`, applies them with `kubectl apply -f -`, then verifies rollout status and restarts server, alert-service, client, and grafana deployments

Post-build: `docker logout` on completion; success/failure notifications echoed.

Required Jenkins credentials:
- `dockerhub-creds` — Docker Hub registry credentials
- `inventory-env` — file credential containing environment variables for `envsubst`

Trigger configuration (GitHub webhook or polling) is set in Jenkins and is not defined in the repository.

---

## Deployment Instructions

### Infrastructure (Terraform)

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # edit values as needed
terraform init
terraform plan
terraform apply
```

Outputs include `ec2_public_ip`, `vpc_id`, `public_subnet_id`, `security_group_id`, and `s3_bucket_name`.

### Host bootstrap (Ansible)

```bash
cd ansible
# Edit hosts.ini with the target host (IP, user, SSH key)
ansible-playbook -i hosts.ini playbook.yml
```

The playbook installs Docker, K3s, Jenkins (Java 21), configures UFW, copies kubeconfig to the `ubuntu` and `jenkins` users, and prints the Jenkins initial admin password.

### Application deployment (Kubernetes / Jenkins)

Once Jenkins is reachable and the cluster is running, trigger the Jenkins pipeline. It builds images and applies:

```bash
kubectl apply -f k8s/
```

Key resources:
- `postgres` — PVC + Deployment (1 replica) + ClusterIP Service
- `server` — Deployment (2 replicas) with `wait-for-postgres` initContainer + ClusterIP Service
- `alert-service` — Deployment (1 replica) + ClusterIP Service
- `client` — Deployment (2 replicas) + ClusterIP Service
- `inventory-ingress` — Ingress routing `/` to `client:80`
- `prometheus`, `grafana`, `node-exporter` — monitoring stack (Prometheus/Grafana exposed as LoadBalancer)

Check rollout status:

```bash
kubectl rollout status deployment/server
kubectl rollout status deployment/alert-service
kubectl rollout status deployment/client
kubectl get pods -o wide
```

---

## Networking & Ports

### Docker Compose (published host ports)

| Port | Service | Container port |
|---|---|---|
| 5432 | postgres | 5432 |
| 8000 | server (API) | 8000 |
| 8001 | alert-service | 8001 |
| 3000 | client (frontend) | 80 |
| 5173 | client (duplicate mapping) | 80 |
| 9090 | prometheus | 9090 |
| 3001 | grafana | 3000 |
| 9100 | node-exporter | 9100 |

All containers share the `inventory-net` bridge network and resolve each other by Compose service name.

### Kubernetes (cluster-internal)

All services are `ClusterIP` except `prometheus` and `grafana`, which are `LoadBalancer` (ports 9090 and 3001 respectively). Ingress `inventory-ingress` routes path `/` → `client:80`. The client's Nginx reverse-proxies `/api/` → `server:8000` and `/alerts/` → `alert-service:8001` using Kubernetes DNS names.

### Terraform security group

Ingress open to `0.0.0.0/0`: 22 (SSH), 80 (HTTP), 443 (HTTPS), 3000 (frontend), 8000 (backend), 8001 (alert), 9090 (Prometheus), 3001 (Grafana), 8080 (Jenkins). Full egress allowed.

---

## Testing Instructions

There is no automated test suite in the repository. The CI pipeline's "Lint & Syntax Check" stage is the only automated validation:

- Python: `python -m py_compile` on `server/main.py`, `server/dbconfig.py`, `server/models/db_models.py`, `server/models/models.py`, `alert-service/main.py`
- Frontend: `npm ci && npm run lint` inside `./client` (ESLint)

Manual smoke-test commands after starting the stack:

```bash
# Backend health
curl -f http://localhost:8000/health

# List products
curl -s http://localhost:8000/products | head -c 500

# Add a product
curl -X POST http://localhost:8000/product \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Item","description":"test","price":9.99,"quantity":5}'

# Alert service health
curl -f http://localhost:8001/health

# Current alerts
curl -s http://localhost:8001/alerts

# Prometheus metrics
curl -s http://localhost:8000/metrics | head -n 20
```

**Note:** No `npm test` script and no Python test files exist in the repository.

---

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Server crashes/restarts | PostgreSQL not ready | Server retries DB init for up to 15 attempts; ensure postgres is healthy first (`depends_on: service_healthy`) |
| `pg_isready` fails | Wrong DB credentials/host | Verify `POSTGRES_USER/PASSWORD/DB`/`DB_HOST/DB_PORT` in `.env` |
| Client cannot reach API | Nginx proxy target mismatch | Check `VITE_API_URL` build arg and `nginx.conf` upstream (`server:8000`) |
| Alerts empty | Alert service not polling or backend down | Check `http://localhost:8001/alerts` and alert-service logs |
| `kubectl apply` fails | env vars not substituted | Jenkins uses `envsubst` on `k8s/*.yaml`; run locally with `envsubst < file.yaml kubectl apply -f -` |
| Images not found in cluster | Image not pushed / wrong tag | Jenkins pushes `${DOCKERHUB_USER}/inventory-*:${BUILD_NUMBER}` and `:latest`; ensure `imagePullPolicy: Always` |
| Grafana login fails | Wrong admin credentials | Check `GRAFANA_ADMIN_USER/PASSWORD` (default `admin`/`admin`) |
| `5173` port unreachable | Compose maps `5173:80` redundantly | Use port `3000` for the frontend; `5173` is a duplicate mapping to container port 80 |

### Viewing logs

```bash
docker compose logs -f server
docker compose logs -f alert-service
docker compose logs -f client
```

---

## Security Notes

- `.env` is gitignored; only `.env.example` is tracked. Fill in real values locally and never commit `.env`.
- Kubernetes `Secret` objects (`inventory-secrets`) are base64-encoded only; they are **not encrypted at rest** unless cluster encryption is configured separately.
- All FastAPI endpoints allow all CORS origins (`allow_origins=["*"]`) and there is **no authentication or authorization** on any API.
- The Terraform security group and Ansible UFW rules open several ports (including 5432 PostgreSQL and 8080 Jenkins) to `0.0.0.0/0`. Restrict these to trusted CIDRs for production.
- Containers run as root (no `USER` directive in any Dockerfile).
- `ansible.cfg` has `host_key_checking = False`.
- `ansible/hosts.ini` contains a hardcoded IP address and references an SSH private key (`./depi_grad_ec2.pem`); treat it as environment-specific and do not generalize.

---

## Known Limitations

- Single-node K3s on one EC2 instance; no multi-AZ or control-plane HA.
- PostgreSQL runs as a single replica with a `ReadWriteOnce` PVC — no read replicas or automatic failover.
- No automated test suite (CI runs lint/syntax checks only).
- Alerts are held **in-memory** in the alert-service and are lost on restart/redeploy.
- No centralized log aggregation; applications log to stdout/`print()`.
- Prometheus scrapes metrics but no alerting rules or Alertmanager are configured.
- Ingress is HTTP-only (no TLS).
- Jenkins pipeline pushes a mutable `:latest` tag alongside versioned tags and has no automated rollback step.
- The `k8s/server.yaml` `wait-for-postgres` initContainer references `${DB_HOST}`, `${DB_PORT}`, `${POSTGRES_USER}`, `${POSTGRES_DB}` but declares no `envFrom`, so those values will not resolve inside the init container.
- Python version mismatch: `server/.python-version` pins `3.12.12` while `server/Dockerfile` uses `python:3.11-slim`.
- Compose maps `5173:80` in addition to `3000:80` for the client (redundant).
- `terraform.tfvars.example` references `project_name` and `environment`, which are not declared in `variables.tf`.

---

## Future Improvements

- Fix the K8s `wait-for-postgres` initContainer environment variable resolution.
- Add a test suite (pytest backend, frontend tests) and a test stage to Jenkins.
- Add image vulnerability scanning (e.g., Trivy) to the CI pipeline.
- Run containers as a non-root user.
- Restrict security group/UFW rules (especially 5432, 8080) to trusted CIDRs.
- Persist alert-service state (DB-backed alerts) instead of in-memory storage.
- Add Prometheus alerting rules and Alertmanager.
- Add Ingress TLS (e.g., cert-manager/Let's Encrypt) and Kubernetes NetworkPolicies.
- Add K8s encryption at rest for Secrets.
- Package manifests with Helm or Kustomize for multi-environment support.
- Align `.python-version` with Dockerfile base image; fix Compose port mapping.

---

## Project Documentation Links

| Document | Location | Notes |
|---|---|---|
| Original project README | `README.md` | Preserved, unchanged |
| This guide | `docs/README_PROJECT.md` | Project introduction and usage |
| Full technical report | `docs/PROJECT_TECHNICAL_REPORT.md` | Detailed architecture, audit, and recommendations |
| Client template README | `client/README.md` | Vite + React template documentation (unchanged) |
| License | `LICENSE` | MIT License |
| Environment template | `.env.example` | Copy to `.env` for local use |

---

## Contributors

As listed in the existing repository README:

- Omar Mohamed Abdelkader
- Khaled Yousry Hassan
- Ahmed Reda Ahmed
- Yousef Ahmed Sayed
- Mustafa Muhammad Abdulhammed

**Instructor:** Mohamed Rahim

---

*Generated as supplementary documentation. The original `README.md` at the repository root remains intact and unmodified.*
