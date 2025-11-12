# Jenkins CI/CD Setup Guide

## Overview
Jenkins is an automation server used to build, test, and deploy applications. This guide helps you install and configure Jenkins from scratch.

---

## Step 1: Install Java
Jenkins requires Java 11 or 17.

```bash
sudo apt update
sudo apt install openjdk-17-jre -y
java -version
```

---

## Step 2: Install Jenkins
```bash
wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
```

Enable and start Jenkins:
```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Access Jenkins in your browser:
```
http://<server-ip>:8080
```

Get the admin password:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

## Step 3: Install Required Plugins
After login, install these plugins:
- Git
- Pipeline
- Docker Pipeline
- SonarQube Scanner
- Kubernetes Plugin
- Email Extension
- Prometheus Metrics Plugin

---

## Step 4: Configure Jenkins Tools
Go to **Manage Jenkins → Global Tool Configuration** and add:
- JDK 17
- Maven
- SonarQube Scanner
- Docker

---

## Step 5: Setup Jenkins Pipeline
Create a pipeline job and paste your `Jenkinsfile` content.

Run the build to test the CI/CD flow.

---

## Validation
- Jenkins Dashboard → Build → Console Output → Check for SUCCESS
- Trivy and Docker stages should execute successfully
