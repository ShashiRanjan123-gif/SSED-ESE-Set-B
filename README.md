# SSED End Semester Examination (SET-B) — Online Food Ordering System

> The original examination specification has been preserved verbatim in [EXAM_REQUIREMENTS.md](./EXAM_REQUIREMENTS.md).

## Student Submission Details

| Field | Details |
|---|---|
| **Student Name** | Shashi Ranjan |
| **University Roll Number** | 202401100400171 |
| **Branch** | CSE-AIML |
| **Section** | C |
| **Original Repository** | https://github.com/atindeRR/SSED-ESE-Set-B |
| **Forked Repository** | https://github.com/ShashiRanjan123-gif/SSED-ESE-Set-B |
| **Frontend Docker Hub Image** | `shashi3669/food-ordering-frontend:latest` ([Docker Hub](https://hub.docker.com/r/shashi3669/food-ordering-frontend)) |
| **Backend Docker Hub Image** | `shashi3669/food-ordering-backend:latest` ([Docker Hub](https://hub.docker.com/r/shashi3669/food-ordering-backend)) |

---

## Architecture Overview

```
                         ┌─────────────────────────┐
                         │  Browser / Client       │
                         │  http://localhost:30080 │
                         └────────────┬────────────┘
                                      │ NodePort 30080
                                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Kubernetes Namespace: food-ordering                                  │
│                                                                      │
│  ┌─────────────────────┐        ┌─────────────────────┐              │
│  │  frontend (Nginx)   │ /api/* │  backend (Spring    │   3306/TCP   │
│  │  Angular 18 UI      ├───────►│  Boot 3.3.5 / JRE17)├─────────────►│ mysql:8.0
│  │  Port 80            │        │  Port 8080          │  Service DNS │ (mysql-pvc 1Gi)
│  └─────────────────────┘        └──────────▲──────────┘              │
└────────────────────────────────────────────┼─────────────────────────┘
                                             │ /actuator/prometheus (15s)
┌────────────────────────────────────────────┼─────────────────────────┐
│ Kubernetes Namespace: monitoring           │                         │
│                                            │                         │
│  ┌─────────────────────┐        ┌──────────┴──────────┐              │
│  │  Grafana 11.3.0     ├───────►│  Prometheus v2.55.1 │              │
│  │  NodePort 30300     │ PromQL │  NodePort 30090     │              │
│  └─────────────────────┘        └──────────┬──────────┘              │
│                                            │ /metrics                │
│                                 ┌──────────▼──────────┐              │
│                                 │ kube-state-metrics  │              │
│                                 │ v2.13.0             │              │
│                                 └─────────────────────┘              │
└──────────────────────────────────────────────────────────────────────┘
```

## Technology Stack

- **Frontend:** Angular 18.2 (`@angular-devkit/build-angular:application`), served by `nginx:alpine`
- **Backend:** Java 17, Spring Boot 3.3.5, Spring Web, Spring Boot Actuator, Micrometer Prometheus Registry, MySQL Connector/J
- **Database:** MySQL 8.0 with `1Gi` `PersistentVolumeClaim` (`standard` StorageClass)
- **Containerization:** Multi-stage Dockerfiles (`backend/Dockerfile`, `frontend/Dockerfile`)
- **Orchestration:** Kubernetes (Kind v0.25.0 / Kubernetes v1.31.2)
- **Monitoring & Alerting:** Prometheus (`v2.55.1`), `kube-state-metrics` (`v2.13.0`), Grafana (`11.3.0`)

## Prerequisites

- Docker Desktop / Docker Engine
- `kubectl`
- `kind` (or Minikube / any Kubernetes cluster)
- `git`

---

## Q1: Containerization & Kubernetes Deployment

### 1. Docker Build & Push Commands

```powershell
# Build multi-stage images
docker build -t shashi3669/food-ordering-backend:latest ./backend
docker build -t shashi3669/food-ordering-frontend:latest ./frontend

# Push to Docker Hub
docker push shashi3669/food-ordering-backend:latest
docker push shashi3669/food-ordering-frontend:latest
```

### 2. Kubernetes Deployment Commands

Apply manifests in dependency order inside the `food-ordering` namespace:

```powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
kubectl apply -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml
kubectl apply -f k8s/06-frontend.yaml
kubectl apply -f k8s/07-ingress.yaml
```

### 3. Namespace, Services & Access URLs

- **Namespace:** `food-ordering`
- **Services:**
  - `mysql` (`ClusterIP`, port `3306`) — used via Kubernetes DNS (`jdbc:mysql://mysql:3306/food?...`)
  - `backend` (`ClusterIP`, port `8080`) — proxied by Nginx `/api/` and `/actuator/`
  - `frontend` (`NodePort`, port `80:30080`)
- **Frontend Application URL:** `http://localhost:30080/` (via Kind NodePort mapping; or `kubectl port-forward -n food-ordering svc/frontend 8081:80`)
- **Backend Health & Metrics (via Frontend Nginx proxy or port-forward):**
  - `http://localhost:30080/api/menu`
  - `http://localhost:30080/api/orders`
  - `http://localhost:30080/actuator/prometheus`
  - In-pod / port-forward `/health`: `kubectl exec -n food-ordering deployment/backend -- wget -qO- http://localhost:8080/health`

### 4. API Verification Commands

```powershell
# Retrieve menu
Invoke-RestMethod -Uri "http://localhost:30080/api/menu"

# Submit demo order (exact schema from MenuController.java)
Invoke-RestMethod -Uri "http://localhost:30080/api/orders" `
  -Method POST `
  -ContentType "application/json" `
  -Body '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'

# Backend health probe
kubectl exec -n food-ordering deployment/backend -- wget -qO- http://localhost:8080/health
```

---

## Q2: Performance Monitoring, Dashboarding & Alerting

### 1. Application Metrics Configuration

In `backend/src/main/resources/application.properties`:
- `management.endpoints.web.exposure.include=health,info,prometheus`
- `management.endpoint.health.probes.enabled=true`
- `management.prometheus.metrics.export.enabled=true`
- `management.metrics.distribution.percentiles-histogram.http.server.requests=true` (required so Micrometer emits `http_server_requests_seconds_bucket` for P95 latency calculation)

### 2. Prometheus & Grafana Deployment

```powershell
kubectl apply -f monitoring/00-namespace.yaml
kubectl apply -f monitoring/01-kube-state-metrics.yaml
kubectl apply -f monitoring/02-prometheus.yaml

kubectl create configmap grafana-dashboard-json -n monitoring `
  --from-file=food-ordering-dashboard.json=monitoring/grafana-dashboard.json `
  --dry-run=client -o yaml | kubectl apply -f -

kubectl create configmap grafana-alerting -n monitoring `
  --from-file=grafana-alert-rule.yaml=monitoring/grafana-alert-rule.yaml `
  --dry-run=client -o yaml | kubectl apply -f -

kubectl apply -f monitoring/03-grafana.yaml
```

- **Prometheus URL:** `http://localhost:30090` (NodePort `30090`, targets at `/targets`)
- **Grafana URL:** `http://localhost:30300` (NodePort `30300`, default credentials `admin` / `admin`)

### 3. PromQL Queries & Explanations

1. **HTTP Request Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Computes the per-second rate of all HTTP requests handled by the Spring Boot backend averaged over a 5-minute window.
   - Observed result: `0.024986666666666664` req/s (and `0.0526` req/s under subsequent load).

2. **95th Percentile HTTP Response Latency**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Aggregates histogram buckets across all endpoints/statuses and estimates the 95th percentile response time in seconds.
   - Observed result: `0.2639615312` s (and `0.08437` s during Grafana evaluation).

3. **HTTP 5xx Response Rate**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Measures the rate of HTTP 5xx server error responses over 5 minutes.
   - Observed result: empty vector (`0` 5xx errors; the Grafana panel uses `or vector(0)` so `0` is graphed cleanly).

### 4. Grafana Dashboard Configuration

- **Dashboard Name:** `Food Ordering Application Performance`
- **Exported JSON Path:** [`monitoring/grafana-dashboard.json`](./monitoring/grafana-dashboard.json)
- **Panels:**
  1. **HTTP Request Rate** (`timeseries`)
  2. **P95 HTTP Response Latency** (`timeseries`, unit `s`, red threshold at `1`)
  3. **HTTP 5xx Response Rate** (`timeseries`)
  4. **Backend Pod Availability / Readiness** (`stat`, using `kube_pod_status_ready{namespace="food-ordering", pod=~"backend-.*", condition="true"}` from `kube-state-metrics`)

### 5. Latency Alert Configuration

- **Alert Rule Name:** `Food Ordering High P95 Latency`
- **Provisioning File:** [`monitoring/grafana-alert-rule.yaml`](./monitoring/grafana-alert-rule.yaml)
- **Evaluation Interval:** `30s`
- **Pending Duration (`for`):** `2m`
- **Condition (`C`):** `$A > 1 && $B > 0.01`
  - `A`: `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
  - `B` (minimum-traffic guard): `sum(rate(http_server_requests_seconds_count[5m]))` — prevents false alerts when traffic is idle.
- **No-Data / Error Handling:** `noDataState: OK`, `execErrState: OK`
- **Evaluation Status:** Active in Grafana (`Normal` / `inactive`, `health: ok`). Controlled threshold evaluation verified via `/api/v1/eval` (documented in `evidence/q2-grafana-alert-eval-test.txt`).

---

## Evidence Directory

All genuine command outputs and browser screenshots are stored in [`evidence/`](./evidence/):

| File | Description |
|---|---|
| `evidence/q1-docker-images.txt` | Local Docker image list and Docker Hub `manifest inspect` outputs |
| `evidence/q1-k8s-verification.txt` | `kubectl get pods/deployments/svc/pvc/configmap/secret/ingress` and `describe pods` |
| `evidence/q1-frontend-demo-order.png` | Browser screenshot of Campus Eats UI showing menu and submitted demo order |
| `evidence/q2-prometheus-targets.png` | Prometheus `/targets` UI showing `food-ordering-spring` and `kube-state-metrics` `UP` |
| `evidence/q2-prometheus-promql.png` | Prometheus `/graph` UI showing PromQL query result |
| `evidence/q2-prometheus-verification.txt` | Prometheus targets and all PromQL API query responses |
| `evidence/q2-grafana-dashboard.png` | Grafana `Food Ordering Application Performance` dashboard with all 4 panels |
| `evidence/q2-grafana-alert-list.png` | Grafana Alerting list showing `Food Ordering High P95 Latency` |
| `evidence/q2-grafana-alert-detail.png` | Grafana Alerting rule detail view showing Query A, Query B, Condition C |
| `evidence/q2-grafana-alert-verification.txt` | Grafana provisioned alert rule and live evaluation state |
| `evidence/q2-grafana-alert-eval-test.txt` | Controlled threshold evaluation test via Grafana `/api/v1/eval` |

## Known Limitations

- **Ingress Controller:** Kind's default cluster does not include an Ingress controller by default; therefore, `k8s/07-ingress.yaml` is provided for standard Ingress environments while `frontend` is exposed reliably via `NodePort` `30080` (mapped to `localhost:30080`).
- **Database Schema Initialization:** Per the starter `application.properties` (`spring.sql.init.mode=never`) and `MenuController.java` (in-memory `CopyOnWriteArrayList` menu + demo order ID generation), MySQL is deployed with a bound `1Gi` PVC and connected via Kubernetes DNS, while the starter Java controller handles demo menu/orders in memory.

## Final Completion Checklist

- [x] Multi-stage Dockerfiles for Angular frontend and Spring Boot backend
- [x] Images built, tagged, and pushed to Docker Hub (`shashi3669`)
- [x] `food-ordering` Namespace, ConfigMap, Secret, PVC, MySQL, Backend, Frontend, and Ingress manifests
- [x] All pods `1/1 Running` and `mysql-pvc` `Bound`
- [x] Frontend UI, `/api/menu`, `POST /api/orders`, `/health`, and `/actuator/prometheus` verified
- [x] Prometheus deployed and scraping `food-ordering-spring` and `kube-state-metrics` (`UP`)
- [x] All 3 PromQL queries executed and documented
- [x] Grafana dashboard `Food Ordering Application Performance` provisioned and exported (`monitoring/grafana-dashboard.json`)
- [x] Grafana alert rule `Food Ordering High P95 Latency` provisioned and evaluated (`monitoring/grafana-alert-rule.yaml`)
- [x] Evidence screenshots and command logs collected in `evidence/`
