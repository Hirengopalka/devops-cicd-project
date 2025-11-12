# Prometheus Setup Guide

## Step 1: Install Prometheus
```bash
wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-2.54.1.linux-amd64.tar.gz
tar xvf prometheus-*.tar.gz
sudo mv prometheus-*/prometheus /usr/local/bin/
sudo mv prometheus-*/promtool /usr/local/bin/
sudo mkdir /etc/prometheus
sudo mv prometheus-*/prometheus.yml /etc/prometheus/
```

---

## Step 2: Configure Prometheus
Edit `/etc/prometheus/prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'jenkins'
    static_configs:
      - targets: ['localhost:8080']
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

---

## Step 3: Run Prometheus
```bash
prometheus --config.file=/etc/prometheus/prometheus.yml
```

---

## Step 4: Access UI
```
http://<server-ip>:9090
```
