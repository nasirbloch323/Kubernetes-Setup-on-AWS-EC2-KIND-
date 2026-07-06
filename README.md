# Kubernetes Setup on AWS EC2 (KIND)

Setup guide taken directly from the document: **Setup One EC2 Instance → Install KIND → Install kubectl**

## Repo Structure

```
kind-k8s-setup/
├── README.md
├── config.yml              # KIND cluster config
└── scripts/
    ├── 01-update-ubuntu.sh
    ├── 02-install-docker.sh
    ├── 03-install-kind.sh
    ├── 04-create-cluster.sh
    ├── 05-verify-cluster.sh
    └── 06-install-kubectl.sh
```

## 6. Setup One EC2 Instance (Ubuntu OS)

### Step 1: Launch EC2 Instance
- Select **Ubuntu 22.04 LTS** as AMI.
- Instance type: **t2.medium** (or as required).
- Configure security group:
  - Allow SSH (port 22)
  - Optional: HTTP (port 80), HTTPS (port 443)

### Step 2: Connect via SSH
```bash
ssh -i path/to/key.pem ubuntu@<EC2_PUBLIC_IP>
```

### Step 3: Update Ubuntu
```bash
sudo apt update && sudo apt upgrade -y
```

### Step 4: Install Docker (Required for KIND)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

## 7. Install KIND (Kubernetes IN Docker) Cluster

**Prerequisites:**
- Docker installed on the machine.
- Minimum you require t2.medium instance type

### Step 1: Install KIND
```bash
# Download latest Kind binary
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64

# Make it executable
chmod +x ./kind

# Move to PATH
sudo mv ./kind /usr/local/bin/kind

# Verify installation
kind --version
```

**Kind config.yml with:**
- 1 control-plane node (with Docker image)
- 3 worker nodes (with Docker image)
- Port mappings for 80 and 443 (TCP)

See [`config.yml`](./config.yml)

✅ Notes:
- `kindest/node:v1.28.0` → Official Kind Docker image (you can replace version if needed).
- `extraPortMappings` → Exposes ports from the control-plane container to your host machine (useful for Ingress or apps running on 80/443).
- Only the control-plane usually needs port mappings, since it acts as the entry point.

### Step 2: Create a Cluster
```bash
kind create cluster --name devops-cluster --config=config.yml
```

### Step 3: Verify Cluster
```bash
kubectl cluster-info --context kind-devops-cluster
kubectl get nodes
```

### Step 4: Install kubectl (Kubernetes CLI)
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

## kubectl (as explained in the document)

- **Definition**: kubectl is the command-line tool used to interact with a Kubernetes cluster.
- **Purpose**: It allows you to deploy applications, inspect and manage cluster resources, and view logs.
- **Examples**:
  - `kubectl get pods` → Lists all running pods.
  - `kubectl apply -f deployment.yaml` → Deploys resources from a YAML file.
  - `kubectl logs <pod-name>` → Shows logs of a specific pod.

In short, kubectl is the interface between you and the Kubernetes API server.
