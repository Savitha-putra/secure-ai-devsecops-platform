To simulate Node Drainage (#22) and Uncordoning (#23) locally, you need a multi-node local cluster (using kind or minikube) so Kubernetes has somewhere to reschedule evicted pods.

Prerequisites: Ensure a Multi-Node Cluster

If you are on a single-node cluster, draining the only worker node will leave your pods stuck in Pending (the exact "gotcha" mentioned in #22). Spin up a 3-node cluster (1 control-plane + 2 workers) using Kind:
bash
cat <<EOF | kind create cluster --name drain-lab --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF
Use code with caution.
(Alternatively, with Minikube: minikube start --nodes 3 -p drain-lab)
Verify all nodes are Ready:
bash
kubectl get nodes
Use code with caution.

Scenario 22: Simulate Node Drainage


1. Deploy a Multi-Replica Workload

Create a Deployment with 4 replicas spread across your worker nodes:
bash
kubectl create deployment web-app --image=nginx:alpine --replicas=4
Use code with caution.

2. Check Initial Pod Placement

Note which worker node (drain-lab-worker vs drain-lab-worker2) each pod is running on:
bash
kubectl get pods -o wide
Use code with caution.

3. Drain One Worker Node

Pick one of the worker nodes (e.g., drain-lab-worker) and drain it. This marks the node as SchedulingDisabled (cordons it) and safely evicts all pods:
bash
kubectl drain drain-lab-worker --ignore-daemonsets --force
Use code with caution.
• --ignore-daemonsets: Required because system pods (like kindnet or kube-proxy) run on every node and cannot be evicted.
• --force: Required if there are standalone pods not managed by a controller.

4. Verify Rescheduling & Node Status

Watch the pods terminate on drain-lab-worker and spin up on drain-lab-worker2:
bash
kubectl get pods -o wide
kubectl get nodes
Use code with caution.
You will see drain-lab-worker listed as Ready,SchedulingDisabled, and all 4 pods now running on drain-lab-worker2.
Simulating the Common Mistake (Single-Node Trap):
If you also run kubectl drain drain-lab-worker2 --ignore-daemonsets --force, all 4 pods will become Pending because the control-plane node has a NoSchedule taint and no other worker nodes are available.

Scenario 23: Uncordon Node (Return to Service)

Once simulated "maintenance" is complete, pods will not automatically move back to the drained node until you uncordon it—and even then, existing pods stay where they are unless rescheduled.

1. Uncordon the Node

Re-enable scheduling on the drained node:
bash
kubectl uncordon drain-lab-worker
Use code with caution.

2. Verify Node Status

Confirm SchedulingDisabled is gone:
bash
kubectl get nodes
Use code with caution.

3. Verify Scheduling Capability (Common Mistake Check)

Run kubectl get pods -o wide again. Notice that all 4 pods are still on drain-lab-worker2—Kubernetes does not rebalance existing pods automatically upon uncordon.
To prove the node accepts workloads again, scale the deployment up:
bash
kubectl scale deployment web-app --replicas=6
kubectl get pods -o wide
Use code with caution.
The 2 new pods will schedule onto drain-lab-worker.

Cleanup

bash
kind delete cluster --name drain-lab
Use code with caution.
Would you like to add PodDisruptionBudgets (PDBs) to this lab to see how Kubernetes blocks kubectl drain when minimum availability rules are at risk?
