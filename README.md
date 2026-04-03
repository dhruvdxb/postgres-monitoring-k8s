# 🚀 PostgreSQL Monitoring on Kubernetes (Minikube)

## 📌 Overview

This project demonstrates how to deploy PostgreSQL in Kubernetes with persistent storage and set up a complete monitoring stack using Prometheus and Grafana.

It includes integration of PostgreSQL metrics using `postgres-exporter` and visualization through Grafana dashboards.

---

## 🧱 Architecture

```
PostgreSQL (DB)
      ↓
postgres-exporter (metrics)
      ↓
Prometheus (scrapes metrics)
      ↓
Grafana (visualizes dashboards)
```

---

## ⚙️ Tech Stack

* Kubernetes (Minikube)
* PostgreSQL
* Prometheus
* Grafana
* Helm
* postgres-exporter

---

## 🚀 Features

* PostgreSQL deployed in `postgres` namespace
* Persistent storage using **5Gi PVC**
* Prometheus & Grafana deployed in `monitoring` namespace
* PostgreSQL metrics exposed via `postgres-exporter`
* Metrics scraped using `ServiceMonitor`
* Grafana dashboard for real-time monitoring

---

## 📂 Project Structure

```
k8s/
├── postgres/
│   ├── postgres-deployment.yaml
│   ├── postgres-service.yaml
│   ├── postgres-pvc.yaml
│   ├── postgres-secret.yaml
│   ├── postgres-exporter.yaml
│   ├── postgres-exporter-service.yaml
│   └── postgres-servicemonitor.yaml
```

---

## ▶️ Setup Instructions

### 1️⃣ Start Minikube

```bash
minikube start --memory=6144 --cpus=2
```

---

### 2️⃣ Create Namespaces

```bash
kubectl create namespace postgres
kubectl create namespace monitoring
```

---

### 3️⃣ Deploy PostgreSQL

```bash
kubectl apply -f k8s/postgres/
```

---

### 4️⃣ Install Prometheus & Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

---

### 5️⃣ Access Prometheus

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090
```

Open: http://localhost:9090

Test:

```
pg_up
```

---

### 6️⃣ Access Grafana

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Open: http://localhost:3000

Login:

* Username: `admin`
* Password:

```bash
kubectl get secret monitoring-grafana -n monitoring \
-o jsonpath="{.data.admin-password}" | base64 --decode
```

---

### 7️⃣ Import Dashboard

* Go to **Dashboards → Import**
* Enter ID: `9628`
* Select **Prometheus**
* Click **Import**

---

## ✅ Verification

* PostgreSQL Pod → Running
* PVC → Bound (5Gi)
* Prometheus Targets → `postgres-exporter` UP
* Query:

```
pg_up = 1
```

* Grafana dashboard shows metrics

---

## 🧠 Learning Outcomes

* Kubernetes resource management (Deployment, Service, PVC)
* Monitoring with Prometheus
* Metrics exposure using exporters
* Observability using Grafana dashboards
* Troubleshooting ServiceMonitor and scraping issues

---

## 🔥 Future Improvements

* Add Alertmanager alerts (DB down, high connections)
* Use StatefulSet for PostgreSQL
* Deploy on AWS EKS
* Add CI/CD pipeline using GitHub Actions

---

## 👨‍💻 Author

Dhruv Patel
DevOps Enthusiast 🚀
