Here is the Minikube on WSL2 Ubuntu setup guide in raw Markdown format, ready to copy and paste directly into your Git repository:
markdown
# Installing Minikube on Ubuntu (WSL2)

Yes, you can install **Minikube** directly inside your Ubuntu WSL2 environment using the **Docker driver**. Because WSL2 runs inside a lightweight utility VM, nested virtualization drivers (like VirtualBox or KVM) are not supported, making Docker the standard driver for WSL2.

---

## 1. Prerequisites

* **WSL2:** Confirm your Ubuntu distro is running on WSL2 by running `wsl -l -v` in Windows PowerShell.
* **Docker:** Ensure Docker is accessible inside Ubuntu using one of two methods:
  * **Docker Desktop (Windows):** Enable **WSL integration** for your Ubuntu distro under *Settings > Resources > WSL integration*.
  * **Docker Engine (Native in Ubuntu):** Install Docker CE directly inside Ubuntu and add your user to the `docker` group (`sudo usermod -aG docker $USER`) so you can run Docker without `sudo`.

Verify Docker works inside your Ubuntu terminal before proceeding:

```bash
docker ps
```

---

## 2. Install Minikube & `kubectl` in Ubuntu

Run the following commands inside your Ubuntu WSL terminal to install the latest binaries (for standard `x86-64` systems):

### Install Minikube
```bash
curl -LO https://github.com
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

### Install `kubectl` (if not already installed)
```bash
curl -LO "https://k8s.io(curl -L -s https://k8s.io)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl
```

---

## 3. Start a Multi-Node Cluster

Set Docker as your default driver and launch a 3-node cluster (`1 control-plane` + `2 workers`) for the node drainage and uncordoning lab:

```bash
minikube config set driver docker
minikube start --nodes 3 -p drain-lab
```

Check that all 3 nodes (`drain-lab`, `drain-lab-m02`, `drain-lab-m03`) are `Ready`:

```bash
kubectl get nodes
```

---

## WSL2 Networking Caveat

Because the Minikube nodes run inside Docker containers in WSL2, you cannot reach `minikube ip` directly from your Windows browser. To access exposed services later, use one of the following commands to tunnel traffic through `127.0.0.1`:

```bash
minikube service <service-name> --url -p drain-lab
# OR
minikube tunnel -p drain-lab
```
Use code with caution.
Would you like me to combine the WSL2 setup guide and the Node Drainage & Uncordoning lab into a single unified Markdown file with Minikube node names (drain-lab-m02, drain-lab-m03)?
