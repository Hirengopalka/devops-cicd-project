# Kubernetes Deployment Guide

## Step 1: Verify Cluster Access
```bash
kubectl cluster-info
kubectl get nodes
```

---

## Step 2: Deploy Application
```bash
kubectl apply -f deployment-service.yaml
```

---

## Step 3: Check Deployment
```bash
kubectl get pods -n webapps
kubectl get svc -n webapps
```

---

## Step 4: Access Application
If service type is NodePort:
```
http://<node-ip>:<nodePort>
```

---

## Step 5: Delete Resources
```bash
kubectl delete -f deployment-service.yaml
```
