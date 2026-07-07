# Kubernetes Setup on AWS EC2 with KIND

## 📌 Project Overview
This project demonstrates how to set up a local Kubernetes cluster using **KIND (Kubernetes IN Docker)** on an **AWS EC2 instance**, and deploy a sample **Nginx application** with scaling, rolling updates, and rollback.

## 🛠️ Tech Stack
- AWS EC2 (Ubuntu 22.04)
- Docker
- Kubernetes (kubectl)
- KIND

## 📂 Files
- `config.yml` → KIND cluster configuration (1 control-plane + 3 worker nodes)
- `deployment.yaml` → Nginx Deployment with 3 replicas
- `service.yaml` → NodePort Service to expose the app

## 🚀 Setup Steps

### 1. Install Docker
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

### 2. Install kubectl
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
kubectl version --client
```

### 3. Install KIND
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.21.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

### 4. Create Cluster
```bash
kind create cluster --name nginx-cluster --config config.yml
kubectl cluster-info --context kind-nginx-cluster
kubectl get nodes
```

### 5. Deploy Application
```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods
```

### 6. Expose as Service
```bash
kubectl apply -f service.yaml
kubectl get svc
```

### 7. Access Application
```bash
kubectl port-forward --address 0.0.0.0 svc/hello-service 8080:80
```
Open in browser: `http://<EC2_PUBLIC_IP>:8080`

### 8. Scale Application
```bash
kubectl scale deployment hello-deployment --replicas=5
kubectl get pods
```

### 9. Rolling Update & Rollback
```bash
kubectl set image deployment/hello-deployment hello-container=nginx:alpine
kubectl rollout status deployment/hello-deployment
kubectl rollout undo deployment/hello-deployment
```

### 10. Delete Cluster (if needed)
```bash
kind delete cluster --name nginx-cluster
docker system prune -af --volumes
```

## 📄 Configuration Files

### config.yml
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  image: kindest/node:v1.28.0
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
- role: worker
  image: kindest/node:v1.28.0
- role: worker
  image: kindest/node:v1.28.0
- role: worker
  image: kindest/node:v1.28.0
```

### deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      containers:
      - name: hello-container
        image: nginx:latest
        ports:
        - containerPort: 80
```

### service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  selector:
    app: hello-app
  type: NodePort
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30007
```

## 📖 Key Concepts
- **Pod** → Smallest deployable unit running one or more containers
- **Deployment** → Manages pod replicas, ensures desired state, handles updates/rollbacks
- **Service** → Provides a stable IP/DNS to access pods
- **NodePort** → Exposes the service outside the cluster on a fixed port

## ✅ Outcome
A fully functional local Kubernetes environment ready to deploy, scale, and manage containerized applications, simulating a real startup DevOps workflow.
