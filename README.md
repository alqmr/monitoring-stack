# Stack Monitoring - Prometheus & Grafana

## Vue d'ensemble

Stack de monitoring self-hosted pour surveiller différents services dont un site web (uptime, temps de réponse, certificats SSL).

**Composants**
- **Prometheus** : collecte et stocke les métriques
- **Grafana**: visualisation et dashboards
- **Blackbox Exporter**: effectue les checks HTTP sur les URLs externes

---

## Structure du projet
```
/opt/stacks/monitoring/
├── docker-compose.yml
├── .env
├── .gitignore
├── prometheus/
│   └── prometheus.yml
└── blackbox/
    └── blackbox.yml
```

## Fichiers de configuration 
### docker-compose.yml

```
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - 9090:9090
    restart: unless-stopped
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prom_data:/prometheus
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - 3000:3000
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_ADMIN_USER}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    volumes:
      - grafana_storage:/var/lib/grafana
  blackbox-exporter:
    image: prom/blackbox-exporter:latest
    container_name: blackbox-exporter
    ports:
      - 9115:9115
    restart: unless-stopped
    volumes:
      - ./blackbox/blackbox.yml:/config/blackbox.yml
volumes:
  prom_data:
  grafana_storage:
```
### .env

```
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=votre_mot_de_passe_secret
```

### .gitignore

```
.env
```

### prometheus.yml
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'blackbox'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://wrajaelhak.fr
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```
