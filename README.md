# MEAN Stack CRUD Application - DevOps Deployment

A full-stack CRUD application built with **MongoDB, Express.js, Angular 15, and Node.js** — containerized with Docker and deployed via an automated CI/CD pipeline.

---

## 📋 Table of Contents

- [Application Overview](#application-overview)
- [Project Structure](#project-structure)
- [Local Development Setup](#local-development-setup)
- [Docker Setup](#docker-setup)
- [Cloud VM Deployment](#cloud-vm-deployment)
- [CI/CD Pipeline (GitHub Actions)](#cicd-pipeline-github-actions)
- [Nginx Reverse Proxy](#nginx-reverse-proxy)
- [Screenshots](#screenshots)

---

## Application Overview

This application manages a collection of **Tutorials**. Each tutorial has:
- Title, Description, Published status

Users can **Create, Read, Update, Delete** tutorials and search by title.

**Architecture:**
```
Internet → Nginx (Port 80) → Frontend (Angular)
                           → Backend API (Node/Express) → MongoDB
```

---

## Project Structure

```
.
├── backend/                  # Node.js + Express REST API
│   ├── app/
│   │   ├── config/db.config.js
│   │   ├── models/
│   │   ├── routes/
│   │   └── controllers/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
├── frontend/                 # Angular 15 application
│   ├── src/
│   ├── nginx.conf            # Nginx config for frontend container
│   ├── package.json
│   └── Dockerfile
├── nginx/
│   └── nginx.conf            # Nginx reverse proxy config
├── .github/
│   └── workflows/
│       └── cicd.yml          # GitHub Actions CI/CD pipeline
├── docker-compose.yml
└── README.md
```

---

## Local Development Setup

### Prerequisites
- Node.js 18+, MongoDB, Angular CLI (`npm install -g @angular/cli`)

### Backend
```bash
cd backend
npm install
node server.js
# API runs at http://localhost:8080
```

### Frontend
```bash
cd frontend
npm install
ng serve --port 8081
# UI runs at http://localhost:8081
```

---

## Docker Setup

### Build & Run with Docker Compose

```bash
# Set your Docker Hub username
export DOCKER_USERNAME=yourdockerhubusername

# Start all services (MongoDB, Backend, Frontend, Nginx)
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### Push Images to Docker Hub

```bash
docker login

docker build -t yourusername/mean-backend:latest ./backend
docker push yourusername/mean-backend:latest

docker build -t yourusername/mean-frontend:latest ./frontend
docker push yourusername/mean-frontend:latest
```

---

## Cloud VM Deployment

### 1. Provision Ubuntu VM
Launch Ubuntu 22.04 on AWS EC2, Azure, or similar. Open inbound **port 80** in firewall/security group.

### 2. Install Docker on the VM

```bash
ssh -i your-key.pem ubuntu@<VM_PUBLIC_IP>

sudo apt update && sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER && newgrp docker
```

### 3. Deploy

```bash
mkdir ~/mean-app && cd ~/mean-app
git clone https://github.com/yourusername/mean-app.git .

export DOCKER_USERNAME=yourdockerhubusername
docker-compose pull
docker-compose up -d
docker-compose ps
```

Access the app at `http://<VM_PUBLIC_IP>/`

---

## CI/CD Pipeline (GitHub Actions)

Triggers on every push to `main`. Stages:

```
Push to main → Build Backend Image → Build Frontend Image
             → Push both to Docker Hub
             → SSH into VM → Pull latest images → Restart containers
```

### Required GitHub Secrets

Go to: **Repo → Settings → Secrets and variables → Actions**

| Secret | Description |
|--------|-------------|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password or access token |
| `VM_HOST` | Public IP of your cloud VM |
| `VM_USER` | SSH user (e.g. `ubuntu`) |
| `VM_SSH_KEY` | Private SSH key content |

### Adding SSH Key
```bash
# Generate key pair
ssh-keygen -t rsa -b 4096 -C "github-actions" -f github-actions-key

# On VM: add public key
cat github-actions-key.pub >> ~/.ssh/authorized_keys

# Add private key content as VM_SSH_KEY GitHub secret
cat github-actions-key
```

---

## Nginx Reverse Proxy

Nginx routes all traffic through **port 80**:

| Path | Destination |
|------|-------------|
| `/` | Angular frontend container |
| `/api/*` | Node.js backend API container |

Config: `nginx/nginx.conf`

---

## Screenshots

> Add screenshots here showing CI/CD runs, Docker Hub images, running app UI, and VM deployment.

---

## Troubleshooting

```bash
# View logs
docker-compose logs backend
docker-compose logs nginx

# Restart a service
docker-compose restart backend

# Test Nginx config
docker exec -it nginx-proxy nginx -t
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Angular 15 |
| Backend | Node.js + Express.js |
| Database | MongoDB 6.0 |
| Containerization | Docker + Docker Compose |
| Reverse Proxy | Nginx |
| CI/CD | GitHub Actions |
| Cloud | AWS EC2 / Azure VM (Ubuntu 22.04) |
