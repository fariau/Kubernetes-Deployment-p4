# Todo Chatbot Kubernetes Deployment Guide

## Overview
This guide describes how to deploy the Todo Chatbot application (frontend React + backend FastAPI) to a local Kubernetes cluster using Minikube and Helm charts.

## Prerequisites
- Docker (v29.1.3+)
- kubectl (v1.35.0+)
- Minikube (v1.38.0+)
- Helm (v3.20.0+)
- kubectl-ai plugin

## Quick Start

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Build Docker Images
```bash
# Build frontend image
docker build -t todo-chatbot-frontend:latest ./frontend

# Build backend image
docker build -t todo-chatbot-backend:latest ./backend
```

### 3. Start Minikube
```bash
minikube start --driver=docker --memory=2048mb --cpus=2
```

### 4. Enable Required Addons
```bash
minikube addons enable ingress
minikube addons enable metrics-server
```

### 5. Deploy Using Helm
```bash
# Navigate to the Helm chart directory
cd k8s-deployment/todo-chatbot-chart

# Install the chart
helm install todo-chatbot . --values values.yaml
```

### 6. Access the Application
```bash
# Get the service URL
minikube service todo-chatbot-frontend --url
```

## Helm Chart Configuration

The chart can be customized using the values.yaml file:

- `frontend.replicaCount`: Number of frontend replicas (default: 2)
- `backend.replicaCount`: Number of backend replicas (default: 2)
- `frontend.resources`: Resource limits and requests for frontend
- `backend.resources`: Resource limits and requests for backend
- Probes and service configurations

## Scaling the Application
```bash
# Scale frontend
kubectl scale deployment todo-chatbot-frontend --replicas=3

# Scale backend
kubectl scale deployment todo-chatbot-backend --replicas=3
```

## Checking Application Status
```bash
# Check pods
kubectl get pods

# Check services
kubectl get services

# Check deployment status
kubectl get deployments

# View logs
kubectl logs -l app=frontend
kubectl logs -l app=backend
```

## Uninstalling
```bash
helm uninstall todo-chatbot
```

## Troubleshooting
- If pods fail to start, check logs with `kubectl logs <pod-name>`
- Ensure Docker images are available locally before deploying
- Check resource availability on Minikube cluster
- Verify service connectivity between frontend and backend