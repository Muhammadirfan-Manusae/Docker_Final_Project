
# Flask + Multi-Database Docker Project

## 📌 Overview
This project is a **Flask web application** running on **Docker** with three databases: **PostgreSQL**, **InfluxDB**, and **Cassandra**.  
It uses **Docker Compose** to manage multiple containers simultaneously, making development and testing fast and easy.

- Language: Python 3.11  
- Framework: Flask  
- Databases: PostgreSQL, InfluxDB, Cassandra  
- Containerization: Docker + Docker Compose  

---

## 🐳 Why Docker?
Docker allows your application to run **the same way in any environment**, eliminating issues with dependencies or operating system differences.

**Benefits:**
- **Portability**: Runs on Windows, Mac, or Linux  
- **Consistency**: Everyone uses the same environment  
- **Isolation**: Each container runs independently without conflicts  
- **Speed**: Containers start in seconds  
- **DevOps Friendly**: Works seamlessly with CI/CD, Kubernetes, and cloud platforms  

---

## ⚙️ Project Structure

- `app/app.py` → Flask web application  
- `Dockerfile` → Builds the Flask app image  
- `docker-compose.yml` → Runs multiple containers together  
- `.env` → Stores database credentials  
- `requirements.txt` → Python dependencies  

---

## 📝 Flask App

Example `app.py`:

\```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def home():
    db_host = os.getenv('DB_HOST', 'localhost')
    return f"Hello! Connected to database at {db_host}"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
\```

Access it at: http://localhost:5000

---

## 🐘 Databases

| Database   | Type       | Port  |
|------------|------------|-------|
| PostgreSQL | Relational | 5432  |
| InfluxDB   | Time-series| 8086  |
| Cassandra  | NoSQL      | 9042  |

Example `.env` file:

\```
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin123
POSTGRES_DB=mydb

INFLUXDB_ADMIN_USER=admin
INFLUXDB_ADMIN_PASSWORD=admin123
INFLUXDB_DB=mydb
\```

---

## 🐳 Docker Commands

Build & Run All Containers:

\```bash
docker-compose up --build -d
\```

Check Running Containers:

\```bash
docker ps
\```

Stop Containers:

\```bash
docker-compose down
\```

Remove All Containers:

\```bash
docker rm -f $(docker ps -a -q)
\```

---

## 🛠 Docker Compose Example

\```yaml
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
\```

---

## 🔧 Dockerfile

\```dockerfile
FROM python:3.11-slim

RUN useradd -m appuser || true
WORKDIR /app

COPY requirements.txt /app/requirements.txt
RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev curl \
    && pip install --no-cache-dir -r /app/requirements.txt \
    && apt-get remove -y gcc \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

COPY . /app
RUN chown -R appuser:appuser /app

USER appuser
EXPOSE 5000

CMD ["python", "app/app.py"]
\```

---

## 📦 Python Requirements

\```
flask==2.3.2
psycopg2-binary==2.9.6
influxdb-client==1.35.0
cassandra-driver==3.25.0
\```

---

## ✅ Summary
- Flask app running on Docker  
- Managed multiple databases via **Docker Compose**  
- Ideal for **DevOps beginners** to learn containerization  
- Easy to customize and scale
