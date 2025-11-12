# Trivy Vulnerability Scanner Setup Guide

## Step 1: Install Trivy
```bash
sudo apt-get install -y wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update && sudo apt-get install trivy -y
```

---

## Step 2: Run File System Scan
```bash
trivy fs .
```

---

## Step 3: Scan Docker Images
```bash
trivy image ubuntu:latest
```

---

## Step 4: Export Report
```bash
trivy image --format table -o trivy-report.html nginx:latest
```
