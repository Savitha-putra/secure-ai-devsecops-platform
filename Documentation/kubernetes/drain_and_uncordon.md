# Kubernetes Lab: Simulating Node Drainage & Uncordoning

This lab demonstrates how to safely drain a Kubernetes node for maintenance (**Scenario 22**) and return it to service (**Scenario 23**) using a local multi-node cluster.

---

## Prerequisites: Ensure a Multi-Node Cluster

Draining the only available worker node in a single-node setup will leave evicted pods stuck in a `Pending` state. Spin up a 3-node cluster (`1 control-plane` + `2 workers`) using **Kind** so Kubernetes has another node available for rescheduling:

```bash
cat <<EOF | kind create cluster --name drain-lab --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF
```

> **Alternative (Minikube):**
> ```bash
> minikube start --nodes 3 -p drain-lab
> ```

Verify all nodes are `Ready`:

```bash
kubectl get nodes
```

---

## Scenario 22: Simulate Node Drainage

### 1. Deploy a Multi-Replica Workload
Create a Deployment with 4 replicas spread across your worker nodes:

```bash
kubectl create deployment web-app --image=nginx:alpine --replicas=4
```

### 2. Check Initial Pod Placement
Note which worker node (`drain-lab-worker` vs `drain-lab-worker2`) each pod is running on:

```bash
kubectl get pods -o wide
```

### 3. Drain One Worker Node
Pick one of the worker nodes (e.g., `drain-lab-worker`) and drain it. This marks the node as `SchedulingDisabled` (cordons it) and safely evicts all pods:

```bash
kubectl drain drain-lab-worker --ignore-daemonsets --force
```

* `--ignore-daemonsets`: Required because system pods (like `kindnet` or `kube-proxy`) run on every node and cannot be evicted.
* `--force`: Required if there are standalone pods not managed by a controller.

### 4. Verify Rescheduling & Node Status
Watch the pods terminate on `drain-lab-worker` and spin up on `drain-lab-worker2`:

```bash
kubectl get pods -o wide
kubectl get nodes
```

You will see `drain-lab-worker` listed as `Ready,SchedulingDisabled`, and all 4 pods running on `drain-lab-worker2`.

> **Simulating the Common Mistake (Single-Node Trap):**
> If you also run `kubectl drain drain-lab-worker2 --ignore-daemonsets --force`, all 4 pods will become `Pending` because the `control-plane` node has a `NoSchedule` taint and no other worker nodes are available.

---

## Scenario 23: Uncordon Node (Return to Service)

Once simulated maintenance is complete, pods **will not** automatically move back to the drained node until you uncordon it—and even then, existing pods stay where they are unless rescheduled.

### 1. Uncordon the Node
Re-enable scheduling on the drained node:

```bash
kubectl uncordon drain-lab-worker
```

### 2. Verify Node Status
Confirm `SchedulingDisabled` is removed:

```bash
kubectl get nodes
```

### 3. Verify Scheduling Capability (Common Mistake Check)
Run `kubectl get pods -o wide` again. Notice that all 4 pods are **still** on `drain-lab-worker2`—Kubernetes does not rebalance existing pods automatically upon uncordon.

To prove the node accepts workloads again, scale the deployment up:

```bash
kubectl scale deployment web-app --replicas=6
kubectl get pods -o wide
```

The 2 new pods will schedule onto `drain-lab-worker`.

---

## Cleanup

Delete the local lab cluster when finished:

```bash
kind delete cluster --name drain-lab
```
