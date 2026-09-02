# Kubernetes Cluster Deployment On AWS EC2 Using Kubeadm, Containerd & Flannel-Based Kubernetes Cluster V2.0

# Project Introduction

**Kubernetes Cluster Deployment On AWS EC2 Using Kubeadm, Containerd & Calico V2.0** Is An Advanced Version Of My Previous Kubernetes Practice Project. In V2.0, I Focused On Moving From A Mostly Manual Kubernetes Setup Toward A More **Automated And Repeatable Deployment Process Using Bash Scripts**. The Project Uses AWS EC2 Instances With Ubuntu To Build A Kubernetes Cluster Consisting Of A Master Node And Worker Node. The Environment Is Configured With Containerd As The Container Runtime, Kubeadm For Cluster Initialization, Kubelet And Kubectl For Kubernetes Management, And Calico For Cluster Networking.

# Project Summary

In This Hands-On DevOps Practice, I Rebuilt A Kubernetes Cluster On AWS EC2 And Automated The Common Configuration Tasks Using Shell Scripts. The Setup Included Preparing Both Master And Worker Nodes, Disabling Swap, Loading Required Kernel Modules, Configuring Linux Network Parameters, Installing And Configuring Containerd, And Installing Kubernetes Components Such As Kubeadm, Kubelet, Kubectl, And Crictl.

The **Master Initialization Script** Was Used To Initialize The Kubernetes Control Plane And Configure Kubectl Access. **Calico** Was Deployed As The CNI Plugin To Provide Kubernetes Cluster Networking. A Separate **Worker Join Script** Was Created To Simplify Joining Worker Nodes To The Cluster Using The Kubeadm Join Command.

After Building The Cluster, I Practiced Basic Kubernetes Operations Including Verifying Nodes, Creating Pods, Creating Services, Exposing Applications Through NodePort, And Managing Kubernetes Resources Using Kubectl.

The Main Focus Of V2.0 Was **Automation, Reusability, And Better Understanding Of Kubernetes Cluster Deployment** Rather Than Repeating Every Configuration setup Manually.

# Architecture

![ChatGPT Image Aug 30, 2026, 10_09_50 PM.png](/Images/ChatGPT_Image_Aug_30_2026_10_09_50_PM.png)

# Implementation Step

## 1. Create The Master Node

**Name:** `K8S-Master`

**OS:** `Ubuntu`

**Instance Type:** `t3.small`

**Security Group:** `Master/Slave`

![image.png](/Images/image.png)

### 1.1 Create The Security Group For The Master Node

**Name:** `Master/Slave`

**Description:** `Allows All Ports For Master Node`

| Port Range | Protocol | Purpose |
| --- | --- | --- |
| 6443 | TCP | Kubernetes API server |
| 10250 | TCP | Kubelet API |
| 22 | TCP | SSH |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |

![image.png](/Images/image%201.png)

## 2. Create The Worker (Slave) Node

**Name:** `K8S-Slave`

**OS:** `Ubuntu`

**Instance Type:** `t3.micro`

**Security Group:** `Master/Slave`

![image.png](/Images/image%202.png)

## 3. Common Setup Script

Run On Both Master And Slave Nodes

### 3.1 Master Node

![image.png](/Images/image%203.png)

#### 3.1.1 Create The Script

```jsx
vim k8s-common-containerd.sh
```

```jsx
#!/bin/bash
set -e

echo "==== COMMON: Starting Kubernetes base setup (containerd + kubeadm) ===="

# Disable swap (required for Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
echo "Swap disabled."

# Load kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Apply sysctl parameters
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

# Install dependencies
sudo apt-get update -y
sudo apt-get install -y apt-transport-https ca-certificates curl gpg lsb-release

# Remove any old Docker/containerd versions
sudo apt-get remove -y docker docker-engine docker.io containerd runc || true

# Setup Docker repository (for containerd)
sudo rm -f /etc/apt/keyrings/docker.gpg
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y containerd.io

# Configure containerd for CRI
sudo mkdir -p /etc/containerd

containerd config default | \
sudo tee /etc/containerd/config.toml > /dev/null

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' \
/etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd

echo "Containerd configured successfully."

# Setup Kubernetes repository
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | \
sudo tee /etc/apt/sources.list.d/kubernetes.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y kubelet kubeadm kubectl cri-tools

sudo apt-mark hold kubelet kubeadm kubectl

echo "==== COMMON: Completed successfully ===="
```

![image.png](/Images/image%204.png)

#### 3.1.2 Make The Script Executable And Run It

```jsx
sudo chmod +x k8s-common-containerd.sh
```

```jsx
sudo ./k8s-common-containerd.sh
```

![image.png](/Images/image%205.png)

### 3.2 Slave Node

![image.png](/Images/image%206.png)

#### 3.2.1 Create The Script

```jsx
vim k8s-common-containerd.sh
```

```jsx
#!/bin/bash
set -e

echo "==== COMMON: Starting Kubernetes base setup (containerd + kubeadm) ===="

# Disable swap (required for Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
echo "Swap disabled."

# Load kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Apply sysctl parameters
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

# Install dependencies
sudo apt-get update -y
sudo apt-get install -y apt-transport-https ca-certificates curl gpg lsb-release

# Remove any old Docker/containerd versions
sudo apt-get remove -y docker docker-engine docker.io containerd runc || true

# Setup Docker repository (for containerd)
sudo rm -f /etc/apt/keyrings/docker.gpg
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y containerd.io

# Configure containerd for CRI
sudo mkdir -p /etc/containerd

containerd config default | \
sudo tee /etc/containerd/config.toml > /dev/null

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' \
/etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd

echo "Containerd configured successfully."

# Setup Kubernetes repository
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | \
sudo tee /etc/apt/sources.list.d/kubernetes.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y kubelet kubeadm kubectl cri-tools

sudo apt-mark hold kubelet kubeadm kubectl

echo "==== COMMON: Completed successfully ===="
```

![image.png](/Images/image%207.png)

#### 3.2.2 Make The Script Executable And Run It

```jsx
sudo chmod +x k8s-common-containerd.sh
```

```jsx
sudo ./k8s-common-containerd.sh
```

![image.png](/Images/image%208.png)

## 4. Initialize The Cluster On The Master Node

### 4.1 Create The Master Initialization Script

```jsx
vim k8s-master-init.sh
```

```jsx
#!/bin/bash
set -e

echo "==== MASTER: Initializing Kubernetes Control Plane ===="

# Initialize Kubernetes with containerd
sudo kubeadm init \
  --cri-socket unix:///run/containerd/containerd.sock \
  --pod-network-cidr=10.244.0.0/16

# Setup kubeconfig for the ubuntu user automatically
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

echo "Kubeconfig setup complete."

# Deploy Flannel CNI plugin
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

echo "==== MASTER: Kubernetes Control Plane is ready ===="

echo "Run this command to get join token for workers:"
echo "  kubeadm token create --print-join-command"
```

![image.png](/Images/image%209.png)

### **4.2 Make The Script Executable And Run It**

```jsx
sudo chmod +x k8s-master-init.sh
```

```jsx
sudo ./k8s-master-init.sh
```

![image.png](/Images/image%2010.png)

### 4.3 Generate The Worker Join Command

After The Master Initialization, Run The Following Command:

```jsx
sudo kubeadm token create --print-join-command
```

You Will Get Something Similar To:

```jsx
kubeadm join 172.31.88.91:6443 --token md4ea7.5uhllbwykzb1ba4n --discovery-token-ca-cert-hash sha256:eaeb52a4760adad9a3da0a2eabb568ff8e579b48b6058f4c782214fff7eeddcf
```

**Copy This Command. You Will Need It On The Slave Node.**

## 5. Join Slave Node

### 5.1 Create The Slave Join Script

On The Slave Node:

```jsx
vim k8s-slave-join.sh
```

```jsx
#!/bin/bash
set -e

echo "==== WORKER: Joining Kubernetes cluster ===="

read -p "Paste the kubeadm join command from master: " joincmd

sudo $joincmd --cri-socket unix:///run/containerd/containerd.sock

echo "==== WORKER: Successfully joined cluster! ===="
```

![image.png](/Images/image%2011.png)

### **5.2 Make The Script Executable And Run It**

```jsx
chmod +x k8s-slave-join.sh
```

```jsx
sudo ./k8s-slave-join.sh
```

![image.png](/Images/image%2012.png)

Paste The `kubeadm join ...` Command You Generated On The Master.

Expected Result:

```jsx
This node has joined the cluster
==== WORKER: Joined successfully! ====
```

![image.png](/Images/image%2013.png)

## 6. Verify The Cluster

Run This **On The Master Node**:

```jsx
sudo kubectl get nodes -o wide
```

![image.png](/Images/image%2014.png)

## 7. Create A Kubectl Shortcut

```jsx
vim /etc/profile
```

Add `alias kb='kubectl'` To The Very End Of The File.

![image.png](/Images/image%2015.png)


Appy Changes

```jsx
source /etc/profile
```

```jsx
sudo -i
kb get pods
```

![image.png](/Images/image%2016.png)

## 8. Create A Pod

```jsx
 kb run mypod --image=nginx --port=80
```

![image.png](/Images/image%2017.png)

```jsx
kb get pods
```

![image.png](/Images/image%2018.png)

View Services

```jsx
kb get svc
```

![image.png](/Images/image%2019.png)

## 9. Create A Service

```jsx
kb expose pod mypod --type=NodePort --port=80 --target-port=80
```

![image.png](/Images/image%2020.png)

Verify

```jsx
kb get svc
```

![image.png](/Images/image%2021.png)

### 9.1 Add Ports 30000–32767 To The Security Group → `Master/Slave`

![image.png](/Images/image%2022.png)

### 9.2 Verify In The Browser

Copy The `K8S-Slave` Node IP Address

```jsx
13.218.90.212:32253
```

![image.png](/Images/image%2023.png)

## 10. Deletion

### 10.1 Delete The Pod

```jsx
kb delete pod mypod
```

![image.png](/Images/image%2024.png)

Verify

```jsx
kb get pods
```

![image.png](/Images/image%2025.png)

### 10.2 Delete The Service

```jsx
kb delete svc mypod
```

![image.png](/Images/image%2026.png)

Verify

```jsx
kb get svc
```

![image.png](/Images/image%2027.png)

## 11. Additional Configuration

### Create The `.kube` Directory

```jsx
mkdir -p ~/.kube
```

### Copy The Kubernetes Configuration

```jsx
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
```

### Change Ownership

```jsx
sudo chown ubuntu:ubuntu ~/.kube/config
```

The `config` File Is Now Owned By `ubuntu`.

You Can Now Run `kubectl` Commands Without `sudo`.

```jsx
kubectl get nodes
```

![image.png](/Images/image%2028.png)

### Use The Alias

```jsx
kb get nodes
```

![image.png](/Images/image%2029.png)

# Summary

This V2.0 Practice Strengthened My Understanding Of How A Kubernetes Cluster Is Built And Configured From The Ground Up On AWS EC2. More Importantly, It Helped Me Understand How **Bash Scripting Can Be Used To Automate Infrastructure And Kubernetes Setup Tasks**.

Through This Project, I Gained Practical Experience With **AWS EC2, Linux, Containerd, Kubeadm, Kubelet, Kubectl, Crictl, Calico, Kubernetes Networking, Master/Slave Architecture, And Shell Scripting**.

Moving From Manual Configuration In My Previous Practice To A More **Script-Based And Repeatable Deployment Approach In V2.0** Was An Important Step In My DevOps Learning Journey.
