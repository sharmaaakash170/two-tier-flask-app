# Two-Tier Flask Application with MySQL

A production-ready **Two-Tier Web Application** built using **Python Flask** and **MySQL**, containerized with **Docker**, orchestrated using **Docker Compose**, and deployable on **Kubernetes** with a **Jenkins CI/CD pipeline**.

This project is ideal for **DevOps, Cloud, and Backend learning**, showcasing real-world practices like containerization, CI/CD, and infrastructure abstraction.

---

## 📌 Table of Contents
- Overview
- Architecture
- Tech Stack
- Features
- Prerequisites
- Project Structure
- Setup & Installation
- Running the Application
- Docker Details
- Kubernetes Deployment
- Jenkins CI/CD
- Database Schema
- Environment Variables
- Cleanup
- Best Practices
- License

---

## 📖 Overview

This repository demonstrates a **two-tier architecture** where:
- **Tier 1:** Flask-based web application
- **Tier 2:** MySQL relational database

The app allows users to submit messages via a web UI which are then stored in a MySQL database.

---

## 🧱 Architecture

```
+-------------+        +----------------+
|  Flask App  | -----> |  MySQL DB      |
|  (Docker)   |        |  (Docker)      |
+-------------+        +----------------+
```

---

## 🛠 Tech Stack

- **Backend:** Python, Flask
- **Database:** MySQL
- **Containerization:** Docker
- **Orchestration:** Docker Compose, Kubernetes
- **CI/CD:** Jenkins
- **Infra as Code:** YAML, Dockerfile

---

## ✨ Features

- Flask web application with HTML templates
- MySQL database integration
- Docker & Docker Compose support
- Multi-stage Docker build
- Kubernetes manifests for deployment
- Jenkins pipeline for CI/CD automation
- Clean and modular project structure

---

## ✅ Prerequisites

Ensure you have the following installed:
- Git
- Docker
- Docker Compose
- Kubernetes & kubectl
- Jenkins

---

## 📂 Project Structure

```
two-tier-flask-app/
├── app.py
├── requirements.txt
├── message.sql
├── docker-compose.yml
├── Dockerfile
├── Dockerfile-multistage
├── Jenkinsfile
├── Makefile
├── templates/
│   └── index.html
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
└── README.md
```

---

## 🚀 Setup & Installation

### Clone Repository
```bash
git clone https://github.com/sharmaaakash170/two-tier-flask-app.git
cd two-tier-flask-app
```

---

## 🐳 Run Using Docker Compose

### Step 1: Create `.env` file
```bash
MYSQL_HOST=mysql
MYSQL_USER=admin
MYSQL_PASSWORD=admin123
MYSQL_DB=messages_db
```

### Step 2: Start Containers
```bash
docker-compose up --build
```

### Step 3: Access Application
```
http://localhost:5000
```

---

## 🐋 Docker Details

### Build Image
```bash
docker build -t two-tier-flask-app .
```

### Multi-stage Build
Uses `Dockerfile-multistage` to reduce image size and improve security.

---

## ☸ Kubernetes Deployment

```bash
kubectl apply -f k8s/
```

Verify:
```bash
kubectl get pods
kubectl get svc
```

---

## 🔁 Jenkins CI/CD

The `Jenkinsfile` performs:
- Source code checkout
- Docker image build
- Image validation
- Deployment readiness

Integrate with DockerHub or ECR for production pipelines.

---

## 🗄 Database Schema

```sql
CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message TEXT
);
```

---

## 🔐 Environment Variables

| Variable | Description |
|--------|------------|
| MYSQL_HOST | Database hostname |
| MYSQL_USER | Database user |
| MYSQL_PASSWORD | Database password |
| MYSQL_DB | Database name |

---

## 🧹 Cleanup

```bash
docker-compose down
docker system prune
```

---

## 📌 Best Practices

- Never hardcode secrets
- Use `.env` and secret managers
- Use multi-stage builds
- Add health checks
- Add unit tests for Flask routes

---

## 📜 License

This project is open-source and free to use for learning and educational purposes.
