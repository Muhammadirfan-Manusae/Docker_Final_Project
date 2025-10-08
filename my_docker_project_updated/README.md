
# Flask + Multi-Database Docker Project

## 📌 Introduction
In modern software development, applications need to be **portable, scalable, and reliable** across different environments. Docker provides a solution by allowing developers to package applications into **containers** that run consistently anywhere — from local machines to production servers and the cloud.

This project is a **Flask web application** running on Docker with three databases: **PostgreSQL**, **InfluxDB**, and **Cassandra**.  
We use **Docker Compose** to manage multiple containers, making development, testing, and deployment simple and efficient.

---

## 🐳 What is Docker?
Docker is an **open-source platform** designed to simplify building, shipping, and running applications.

Think of Docker like a **shipping container for software**:  
- Package your app + all dependencies inside a container  
- That container runs identically on any system  
- Eliminates the “it works on my machine” problem

**Key Concepts:**
- **Image**: A template or snapshot containing your application and all dependencies  
- **Container**: A running instance of an image, isolated and portable  
- **Dockerfile**: Instructions to build your custom Docker image  
- **Docker Compose**: Tool to run multi-container applications with a single configuration file

---

## ⚡ Why Use Docker?
Docker solves many challenges in software development:

- **Portability**: Run the same container on Windows, Mac, or Linux  
- **Consistency**: Avoid dependency conflicts  
- **Speed**: Containers start in seconds (faster than virtual machines)  
- **Isolation**: Each container runs independently  
- **Resource Efficiency**: Multiple containers share the host OS  
- **Scalability**: Easily scale apps by adding/removing containers  
- **DevOps Friendly**: Integrates with CI/CD pipelines, Kubernetes, and cloud platforms

---

## 🥡 What is a Container?
A **container** is a lightweight, isolated environment that contains everything your app needs: code, libraries, and runtime.  

**Analogy:** Think of a container as a **lunchbox**:  
- It carries the entire meal (application + dependencies)  
- You can take it anywhere and it will work the same  
- No need for a full kitchen (OS setup)  

### Container vs Virtual Machine
| Feature           | Virtual Machine (VM) | Container (Docker)       |
|------------------|--------------------|-------------------------|
| OS               | Full guest OS      | Shares host OS kernel    |
| Size             | Large (GBs)        | Small (MBs)              |
| Startup Time     | Minutes            | Seconds                  |
| Performance      | Heavy, more overhead | Lightweight, efficient |
| Isolation        | Full OS level       | Process-level isolation |

---

## 🖼 Docker Images
A **Docker image** is a snapshot that contains everything your app needs. Containers are created from these images.

**Examples of popular images:**
- `postgres:15` → Official PostgreSQL database  
- `influxdb:2.7` → Official InfluxDB time-series database  
- `cassandra:4.1` → Official Cassandra NoSQL database  
- `nginx:latest` → Official Nginx web server  

**Pulling an image:**
```bash
docker pull postgres:15
```

---

## 🛠 Docker Compose
**Docker Compose** lets you run multiple containers together using a single `docker-compose.yml` file.  

**Benefits:**
- Manage complex apps easily  
- Define networks, volumes, and environment variables in one file  
- Start/stop multiple services at once  

**Example `docker-compose.yml`:**
```yaml
version: '3.9'

services:
  web:
    build: .
    container_name: flask_app
    ports:
      - "5000:5000"
    depends_on:
      - postgres
      - influxdb
      - cassandra
    env_file:
      - .env
    restart: unless-stopped

  postgres:
    image: postgres:15
    container_name: postgres_db
    env_file:
      - .env
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  influxdb:
    image: influxdb:2.7
    container_name: influxdb
    env_file:
      - .env
    ports:
      - "8086:8086"
    volumes:
      - influxdb_data:/var/lib/influxdb2
    restart: unless-stopped

  cassandra:
    image: cassandra:4.1
    container_name: cassandra_db
    environment:
      CASSANDRA_CLUSTER_NAME: "MyCluster"
      CASSANDRA_START_RPC: "true"
      CASSANDRA_ENDPOINT_SNITCH: GossipingPropertyFileSnitch
    ports:
      - "9042:9042"
    volumes:
      - cassandra_data:/var/lib/cassandra
    restart: unless-stopped

volumes:
  postgres_data:
  influxdb_data:
  cassandra_data:
```

---

## 📝 Flask App Example
**`app/app.py`:**
```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def home():
    db_host = os.getenv('DB_HOST', 'localhost')
    return f"Hello! Connected to database at {db_host}"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Access your app at [http://localhost:5000](http://localhost:5000) once it’s running.

---

## 📦 Dockerfile
```dockerfile
FROM python:3.11-slim

# Create non-root user
RUN useradd -m appuser || true
WORKDIR /app

# Copy requirements and install
COPY requirements.txt /app/requirements.txt
RUN apt-get update     && apt-get install -y --no-install-recommends gcc libpq-dev curl     && pip install --no-cache-dir -r /app/requirements.txt     && apt-get remove -y gcc     && apt-get autoremove -y     && rm -rf /var/lib/apt/lists/*

# Copy app source
COPY . /app
RUN chown -R appuser:appuser /app

USER appuser
EXPOSE 5000
CMD ["python", "app/app.py"]
```

---

## 📄 Example `.env`
```ini
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin123
POSTGRES_DB=mydb

INFLUXDB_ADMIN_USER=admin
INFLUXDB_ADMIN_PASSWORD=admin123
INFLUXDB_DB=mydb
```

---

## 🐳 Basic Docker Commands
- **Check Docker version:**  
```bash
docker --version
```
- **List running containers:**  
```bash
docker ps
```
- **List all containers:**  
```bash
docker ps -a
```
- **Run a container:**  
```bash
docker run -d -p 8080:80 nginx
```
- **Stop a container:**  
```bash
docker stop <container_id>
```
- **Remove a container:**  
```bash
docker rm <container_id>
```

---

## ✅ Summary
- Docker → Run apps in portable containers  
- Containers → Lightweight, isolated environments  
- Images → Templates to create containers  
- Docker Compose → Manage multiple containers in one file  
- Benefit → Faster, portable, consistent, efficient development
