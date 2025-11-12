# Nexus Repository Setup Guide

## Step 1: Run Nexus in Docker
```bash
docker run -d --name nexus -p 8081:8081 sonatype/nexus3:latest
```

---

## Step 2: Access Nexus
URL: `http://<server-ip>:8081`

Get admin password:
```bash
docker exec -it nexus cat /nexus-data/admin.password
```

---

## Step 3: Configure Repositories
1. Login to Nexus.
2. Create Maven hosted repository for releases.
3. Create Docker (hosted) repository if needed.

---

## Step 4: Connect Maven to Nexus
Edit `~/.m2/settings.xml`:
```xml
<server>
  <id>nexus</id>
  <username>admin</username>
  <password>yourpassword</password>
</server>
```
