
# M5_Brief_1 : Stack de Monitoring & Application – FastAPI / Streamlit

Ce projet met en place une **application backend FastAPI**, un **frontend Streamlit**, et une **stack complète de monitoring** basée sur **Prometheus, Grafana, Node Exporter et Uptime Kuma**.

L’objectif est de surveiller :
- la **santé système** (CPU, RAM, disque, réseau),
- la **santé applicative** (disponibilité, latence, erreurs),
- et d’avoir des **alertes et dashboards centralisés**.

> Basé sur la configuration `docker-compose.yml` du projet.

---

## Architecture globale

```
docker-compose-app/
├── .env
├── .gitignore
├── README.md
├── docker-compose.yml
│
├── fastapi_app/
│   ├── main.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── streamlit_app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── prometheus/
│   └── prometheus.yml
│
├── grafana/
│   ├── dashboards.py
│   │   ├── dashboards.json
│   │   └── dashboards.yml
└── └── datasources
        └── datasources.yml
```

Tous les services communiquent via le réseau Docker `app_network`.

---

**Fichier `.env` :**

```
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin
FASTAPI_PORT=8080
STREAMLIT_PORT=8501
PROMETHEUS_PORT=9090
GRAFANA_PORT=3000
```


## Services

### API – FastAPI
- **Service** : `api`
- **Port** : `${FASTAPI_PORT}` (ex : 8000)
- **Endpoints clés** :
  - `/health` → healthcheck
  - `/metrics` → métriques Prometheus
  - `/docs` → Swagger UI
- **Rôle** :
  - Fournit la logique métier
  - Expose les métriques applicatives (HTTP, latence, erreurs)

---

### Frontend – Streamlit
- **Service** : `streamlit`
- **Port** : `${STREAMLIT_PORT}` (ex : 8501)
- **Rôle** :
  - Interface utilisateur
  - Appelle l’API via `http://api:${FASTAPI_PORT}`
- **Volumes** :
  - `./logs:/logs` → stockage des logs

---

### Prometheus
- **Service** : `prometheus`
- **Port** : `${PROMETHEUS_PORT}` (ex : 9090)
- **Rôle** :
  - Collecte les métriques de :
    - l’API FastAPI
    - Node Exporter
    - Prometheus lui-même
- **Configuration** :
  - `./prometheus/prometheus.yml`

**Jobs scrapés** :
- `api` → `api:8000/metrics`
- `node_exporter` → `node_exporter:9100`
- `prometheus` → `prometheus:9090`

---

### Grafana
- **Service** : `grafana`
- **Port** : `${GRAFANA_PORT}` (ex : 3000)
- **Identifiants** :
  - utilisateur : `${GRAFANA_ADMIN_USER}`
  - mot de passe : `${GRAFANA_ADMIN_PASSWORD}`
- **Rôle** :
  - Visualisation des métriques
  - Dashboards système & applicatifs
  - Alertes (ex : Discord)
- **Provisioning** :
  - Datasource Prometheus
  - Dashboards préconfigurés

---

### Node Exporter
- **Service** : `node_exporter`
- **Port interne** : `9100`
- **Rôle** :
  - Expose les métriques système :
    - CPU
    - RAM
    - Disque
    - Réseau
    - Uptime
- **Utilisé par** :
  - Prometheus
  - Dashboard Grafana **#1860**

---

### Uptime Kuma
- **Service** : `uptime-kuma`
- **Port** : `3001`
- **Rôle** :
  - Surveillance de disponibilité (HTTP)
  - Mesure de latence
  - Notifications (Discord, email, etc.)
- **Monitor typique** :
  - `http://api:8000/health`

---

## Dashboards Grafana

### Dashboard système
- **Nom** : Node Exporter Full
- **ID Grafana** : **1860**
- **Source** : Node Exporter
- **Contenu** :
  - CPU, Load
  - RAM / Swap
  - Disque
  - Réseau
  - Uptime machine

---

### Dashboard API (personnalisé)
- **Nom** : API – FastAPI Monitoring
- **Contenu** :
  - API UP / DOWN
  - Requêtes par seconde (RPS)
  - Latence p50 / p95 / p99
  - Erreurs 5xx
  - Top endpoints

Basé sur les métriques :
- `http_requests_total`
- `http_request_duration_seconds_bucket`
- `up{job="api"}`

---

## Alertes

### Grafana
- API DOWN (`up{job="api"} == 0`)
- Taux d’erreurs 5xx

### Uptime Kuma
- API indisponible
- Reprise du service
- Latence anormale

Notifications possibles :
- Discord

---

## Lancer la stack

```bash
docker compose up -d --build
```

---

## Accès aux services

| Service | URL |
|-----|-----|
| API (docs) | http://localhost:${FASTAPI_PORT}/docs |
| API (health) | http://localhost:${FASTAPI_PORT}/health |
| Streamlit | http://localhost:${STREAMLIT_PORT} |
| Prometheus | http://localhost:${PROMETHEUS_PORT} |
| Grafana | http://localhost:${GRAFANA_PORT} |
| Uptime Kuma | http://localhost:3001 |

