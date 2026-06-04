# Kubernetes Cluster Setup on Rocky Linux 9 (kubeadm)

A production‑style, CKA‑ready Kubernetes cluster using **kubeadm**, **containerd**, and **Calico**.

## Cluster Topology
- **1 Control Plane Node**
- **2 Worker Nodes**
- **3 OS:** Rocky Linux 9 (Minimal)
- **4 Container Runtime:** containerd
- **5 CNI:** Calico
- **6 Networking CIDR:** 192.168.0.0/16

---

## 1. Set Hostnames

### Control Plane

**bash**
`sudo hostnamectl set-hostname k8s-master-1`

### Worker 1
**Bash**

`sudo hostnamectl set-hostname k8s-worker-1`

### Worker 2
**Bash**

`sudo hostnamectl set-hostname k8s-worker-2`

### Reboot All Nodes
**Bash**

`sudo reboot`

## 2. System Update

### Run on all nodes:
**Bash**

`sudo dnf update -y`
 
`sudo dnf install -y vim git curl wget`

## 3. Disable Swap

### Kubernetes requires swap to be disabled. Run on all nodes:
**Bash**

`sudo swapoff -a`
 
`sudo sed -i '/swap/d' /etc/fstab`

## 4. Enable Kernel Modules & Network Bridging

### Run on all nodes:
**Bash**

`sudo modprobe overlay`

`sudo modprobe br_netfilter`

### Configure persistent kernel modules and sysctl settings:
**Bash**

`sudo tee /etc/modules-load.d/k8s.conf <<EOF`
`overlay`
`br_netfilter`
`EOF`
 
`sudo tee /etc/sysctl.d/k8s.conf <<EOF`
`net.bridge.bridge-nf-call-iptables = 1`
`net.bridge.bridge-nf-call-ip6tables = 1`
`net.ipv4.ip_forward = 1`
`EOF`

# Apply sysctl settings without rebooting
`sudo sysctl --system`

## 5. Install and Configure containerd

### Run on all nodes. First, set up the Docker repository to get the latest containerd.io:
**Bash**

`sudo dnf config-manager --add-repo [https://download.docker.com/linux/centos/docker-ce.repo](https://download.docker.com/linux/centos/docker-ce.repo)`
 
`sudo dnf install -y containerd.io`

### Generate the default configuration:
**Bash**

`sudo mkdir -p /etc/containerd`
`containerd config default | sudo tee /etc/containerd/config.toml > /dev/null`

### Enable Systemd Cgroup Driver

### Configure containerd to use SystemdCgroup. Update the file using sed:
**Bash**

`sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml`

### Restart and enable the service:
**Bash**

`sudo systemctl restart containerd`
 
`sudo systemctl enable containerd`

## 6. Install Kubernetes Components

### Run on all nodes. Add the official Kubernetes package repository:
**Bash**

`sudo tee /etc/yum.repos.d/kubernetes.repo <<EOF`
`[kubernetes]`
`name=Kubernetes`
`baseurl=[https://pkgs.k8s.io/core:/stable:/v1.30/rpm/](https://pkgs.k8s.io/core:/stable:/v1.30/rpm/)`
`enabled=1`
`gpgcheck=1`
`gpgkey=[https://pkgs.k8s.io/core:/stable:/v1.30/rpm/repodata/repomd.xml.key](https://pkgs.k8s.io/core:/stable:/v1.30/rpm/repodata/repomd.xml.key)`
`EOF`

### Install kubeadm, kubelet, and kubectl:
**Bash**

`sudo dnf install -y kubelet kubeadm kubectl --disableexcludes=kubernetes`
 
`sudo systemctl enable --now kubelet`

## 7. Initialize Control Plane

### Run only on k8s-master-1:
**Bash**

`sudo kubeadm init --pod-network-cidr=192.168.0.0/16`

### Configure kubectl for your non-root user:
**Bash**

`mkdir -p $HOME/.kube`
 
`sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
 
`sudo chown $(id -u):$(id -g) $HOME/.kube/config`
 

## 8. Install Calico CNI

### Run only on k8s-master-1 to install the Calico network plugin:
**Bash**

`kubectl apply -f [https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml](https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml)`

## 9. Join Worker Nodes

### Copy the custom kubeadm join command output from step 7 and run it on both worker nodes as ### root/sudo. It will look similar to this:
**Bash**

`sudo kubeadm join <MASTER-IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>`

## 10. Verify Cluster

**Run on k8s-master-1:**
**Bash**

### kubectl get nodes

### Expected Output
### Plaintext

`NAME           STATUS   ROLES           AGE   VERSION`
 
`k8s-master-1   Ready    control-plane   5m    v1.30.x`
 
`k8s-worker-1   Ready    <none>          3m    v1.30.x`
 
`k8s-worker-2   Ready    <none>          3m    v1.30.x`

## 11. Test Deployment

### Verify your cluster works by running a sample Nginx deployment:
**Bash**

`kubectl create deployment nginx --image=nginx`
 
`kubectl expose deployment nginx --port=80 --type=NodePort`
 
`kubectl get pods -o wide`

### Notes

###     [!IMPORTANT]

###         Networking: Ensure all nodes can communicate over the local network. Turn off or ### properly configure firewalld (sudo systemctl disable --now firewalld) if nodes are having trouble routing traffic.

###         Sizing: Use at least 2 vCPUs, 2GB RAM, and 30GB disk space per VM for smooth CKA ### practice.

###         Cgroups: containerd must use SystemdCgroup = true to remain compatible with the 
### kubelet configuration.

###         Exam Alignment: This environment configuration strictly aligns with real-world 
### production setups and CKA exam environments.
