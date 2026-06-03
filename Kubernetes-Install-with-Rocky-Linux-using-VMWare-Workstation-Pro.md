Kubernetes Cluster Setup on Rocky Linux 9 (kubeadm)
3‑Node Cluster: 1 Control Plane + 2 Workers
Container Runtime: containerd
CNI: Calico
1. Set Hostnames
Run on each node:

Control Plane

bash
sudo hostnamectl set-hostname k8s-master-1
Worker 1

bash
sudo hostnamectl set-hostname k8s-worker-1
Worker 2

bash
sudo hostnamectl set-hostname k8s-worker-2
Reboot:

bash
sudo reboot
2. System Update
Run on all nodes:

bash
sudo dnf update -y
sudo dnf install -y vim git curl wget
3. Disable Swap
Kubernetes requires swap to be off.

bash
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab
4. Enable Kernel Modules
Run on all nodes:

bash
sudo modprobe overlay
sudo modprobe br_netfilter
Persistent config:

bash
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
Apply:

bash
sudo sysctl --system
5. Install containerd
bash
sudo dnf install -y containerd.io
Generate default config:

bash
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
Enable systemd cgroup driver:
Edit /etc/containerd/config.toml and set:

Code
SystemdCgroup = true
Restart containerd:

bash
sudo systemctl restart containerd
sudo systemctl enable containerd
6. Install Kubernetes Components
Add Kubernetes repo:

bash
sudo tee /etc/yum.repos.d/kubernetes.repo <<EOF
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/repodata/repomd.xml.key
EOF
Install:

bash
sudo dnf install -y kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
7. Initialize Control Plane
Run only on k8s-master-1:

bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
Configure kubectl:

bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
8. Install Calico CNI
Run on master:

bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
9. Join Worker Nodes
Copy the join command from the kubeadm output, example:

bash
sudo kubeadm join <MASTER-IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
Run on both workers.

10. Verify Cluster
On master:

bash
kubectl get nodes
Expected output:

Code
k8s-master-1   Ready   control-plane
k8s-worker-1   Ready   worker
k8s-worker-2   Ready   worker
11. Test Deployment
bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl get pods -o wide

