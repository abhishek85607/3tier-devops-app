# Production-Grade 3-Tier Cloud-Native DevSecOps & GitOps Platform

![Kubernetes](https://img.shields.io/badge/Kubernetes-Multi--Node_Kind-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-DevSecOps_CI-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800?style=for-the-badge&logo=grafana&logoColor=white)

An end-to-end, enterprise-grade **3-Tier Task Management Platform** built from scratch using **Infrastructure as Code (Terraform)**, **Multi-Node Kubernetes (Kind)**, **Shift-Left DevSecOps CI (GitHub Actions + Gitleaks + Trivy)**, **Automated GitOps Continuous Delivery (Helm + ArgoCD)**, and **Full-Stack Observability (Prometheus + Grafana)**—architected to avoid managed cloud overhead (EKS/RDS/ALB) while preserving production topology.

---

## Architecture Overview

    Developer Push (GitHub: 3tier-devops-app)
           |
           v
    +-------------------------------------------------------------+
    |                    GitHub Actions (CI)                      |
    |  1. Gitleaks Secret Scan                                    |
    |  2. Docker Multi-Stage Build (Frontend & Backend)           |
    |  3. Trivy Container Vulnerability Scan                      |
    |  4. Push OCI-Labeled Images to GHCR                         |
    |  5. Auto-Bump Image SHA Tags in GitOps Repo                 |
    +------------------------------+------------------------------+
                                   |
                                   v
                     GitHub: 3tier-gitops-config
                       (Helm Chart + values.yaml)
                                   |
                                   v (Auto-Sync & Self-Heal)
    +-------------------------------------------------------------+
    |         AWS EC2 (Ubuntu) -- Multi-Node Kind Cluster         |
    |                                                             |
    |  [NGINX Ingress Controller] --+--> /         --> Frontend   |
    |                               +--> /api      --> Backend    |
    |                               +--> /grafana  --> Grafana    |
    |                                                             |
    |  Backend (Node.js/Express) ------> PostgreSQL StatefulSet   |
    |                                    (PersistentVolumeClaim)  |
    +-------------------------------------------------------------+

---

## Tech Stack & Engineering Decisions

| Layer | Tools & Technologies | Architectural Purpose |
| :--- | :--- | :--- |
| **Cloud & IaC** | AWS EC2 (`m7i-flex.large`), Terraform | Automated provisioning of compute, Security Groups, and key pairs via declarative HCL. |
| **Container Orchestration** | Kubernetes (Kind — 1 Control Plane + 2 Workers) | Multi-node cluster simulation with node labels (`tier=application`, `tier=database`) for workload isolation. |
| **Traffic Routing** | NGINX Ingress Controller | Path-based Layer-7 routing (`/`, `/api`, `/grafana`) through a single entry point without cloud LoadBalancer costs. |
| **3-Tier Application** | React/HTML UI, Node.js/Express REST API, PostgreSQL 15 | Decoupled frontend, stateless backend replicas (`replicas: 2`), and stateful DB with PersistentVolumeClaim (`1Gi`). |
| **DevSecOps CI** | GitHub Actions, Gitleaks, Trivy, GHCR | Secret detection before build, image CVE scanning, immutable 7-char Git SHA tagging, and OCI repo linking. |
| **GitOps CD** | Helm v3, ArgoCD | Pull-based continuous deployment with automated drift detection, pruning, and self-healing. |
| **Observability** | Prometheus, Grafana, Node Exporter, Kube-State-Metrics | Real-time cluster health, pod CPU/memory telemetry, and node-level metrics visualization. |

---

## Repository Structure

### 1. Application & CI Repository (`3tier-devops-app`)

    3tier-devops-app/
    ├── .github/
    │   └── workflows/
    │       └── devsecops-ci.yaml     # Gitleaks, Docker build, Trivy scan, GHCR push & GitOps commit
    ├── backend/
    │   ├── Dockerfile                # Node.js Alpine image with OCI source labels
    │   ├── package.json              # Express & PostgreSQL (pg) dependencies
    │   └── server.js                 # REST API (/api/health, /api/tasks) with DB auto-init
    ├── frontend/
    │   ├── Dockerfile                # Lightweight NGINX static web server
    │   ├── index.html                # Interactive Task Manager UI
    │   └── nginx.conf                # Reverse proxy configuration for /api requests
    ├── docker-compose.yml            # Local multi-container development stack
    └── README.md                     # Project documentation

### 2. GitOps Configuration Repository (`3tier-gitops-config`)

    3tier-gitops-config/
    ├── Chart.yaml                    # Helm chart metadata (3tier-app)
    ├── values.yaml                   # Environment configuration & CI-managed immutable image tags
    └── templates/
        ├── namespace.yaml            # Isolated 'task-app' namespace
        ├── postgres-statefulset.yaml # PostgreSQL StatefulSet with volumeClaimTemplates & Service
        ├── backend-deployment.yaml   # Backend Deployment (2 replicas) & ClusterIP Service
        ├── frontend-deployment.yaml  # Frontend Deployment (2 replicas) & ClusterIP Service
        └── ingress.yaml              # NGINX Ingress rules for frontend and backend API

---

## End-to-End Implementation Phases

### Phase 0 & 1: Infrastructure Provisioning & Multi-Node Cluster
- Provisioned an AWS EC2 Ubuntu instance using **Terraform** with required ingress rules (`22`, `80`, `443`, `30080`).
- Bootstrapped a **3-node Kind Kubernetes cluster** (`1 control-plane`, `2 worker` nodes) and applied node labels to schedule database workloads separately from stateless application pods.
- Installed the **NGINX Ingress Controller** mapped directly to host port `80`.

### Phase 2 & 3: 3-Tier Application & Helm Packaging
- Built a Node.js/Express API connected to PostgreSQL with automatic schema initialization and health probes.
- Packaged all Kubernetes manifests (`StatefulSet`, `PVC`, `Deployments`, `Services`, `Ingress`) into a reusable **Helm Chart**.

### Phase 4: Shift-Left DevSecOps CI Pipeline
- Configured **GitHub Actions** to trigger on pushes to `backend/**` or `frontend/**`:
  1. **Gitleaks** scans repository history for hardcoded credentials or tokens.
  2. **Docker Build** compiles images tagged with the short commit SHA (`${GITHUB_SHA::7}`).
  3. **Trivy** scans container layers for `HIGH` and `CRITICAL` vulnerabilities.
  4. **GHCR Push** publishes images to GitHub Container Registry.
  5. **GitOps Sync** clones `3tier-gitops-config`, updates `values.yaml` with the new SHA tag via `sed`, and pushes the commit.

### Phase 5: ArgoCD GitOps Continuous Delivery
- Deployed **ArgoCD** in the `argocd` namespace and exposed the UI via NodePort `30080`.
- Configured an ArgoCD `Application` pointing to `3tier-gitops-config` with `automated` sync, `prune: true`, and `selfHeal: true`—ensuring manual pod deletion or configuration drift is automatically reconciled within seconds.

### Phase 6: Production Monitoring & Observability
- Deployed `kube-prometheus-stack` in the `monitoring` namespace with tuned resource requests and limits.
- Exposed **Grafana** at `/grafana` via NGINX Ingress to monitor pod-level CPU/memory consumption, container restarts, and node utilization across the `task-app` namespace.

---

## Live Verification & Endpoints

- **3-Tier Web Application:** `http://<EC2_PUBLIC_IP>/`
- **Backend REST API Health:** `http://<EC2_PUBLIC_IP>/api/tasks`
- **ArgoCD GitOps Dashboard:** `http://<EC2_PUBLIC_IP>:30080`
- **Grafana Monitoring UI:** `http://<EC2_PUBLIC_IP>/grafana`

---

## Key Troubleshooting & Engineering Learnings

1. **GHCR Package Authorization & OCI Labels:** Resolved `403 Forbidden` image pull errors in Kubernetes by binding container images to the source repository via `org.opencontainers.image.source` Dockerfile labels and configuring public package visibility.
2. **GitOps Image Tag Drift Prevention:** Avoided mutable `:latest` tag caching issues by implementing immutable 7-character Git SHA tagging across CI builds and ArgoCD `values.yaml` updates.
3. **Subpath Ingress Routing for Observability:** Configured Grafana `root_url` and `serve_from_sub_path=true` to serve dashboards cleanly under `/grafana` alongside application routes on port `80`.

---

## Author

**Abhishek Kumar**  
DevOps & Cloud Engineer | Linux • Docker • Kubernetes • Terraform • CI/CD • GitOps  
GitHub: [@abhishek85607](https://github.com/abhishek85607)
