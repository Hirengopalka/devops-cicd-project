# Grafana Monitoring Setup Guide

## Step 1: Install Grafana
```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install grafana -y
sudo systemctl enable --now grafana-server
```

---

## Step 2: Access Grafana
```
http://<server-ip>:3000
```
Default login:
```
admin / admin
```

---

## Step 3: Add Prometheus as Data Source
1. Go to **Configuration → Data Sources**
2. Choose **Prometheus**
3. Enter URL: `http://localhost:9090`
4. Click **Save & Test**

---

## Step 4: Import Dashboards
Recommended IDs:
- Node Exporter: **1860**
- Jenkins: **9964**
- Prometheus 2.0 Overview: **3662**
