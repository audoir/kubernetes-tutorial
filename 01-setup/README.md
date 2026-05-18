# Chapter 01 — Setup: Your First Kubernetes Cluster

In this chapter, we'll install all the tools you need and spin up a local Kubernetes cluster using **k3d**. By the end, you'll have a running cluster and know how to inspect it with `kubectl`.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install Docker](#2-install-docker)
3. [Install kubectl](#3-install-kubectl)
4. [Install k3d](#4-install-k3d)
5. [Create Your First Cluster](#5-create-your-first-cluster)
6. [Explore the Cluster](#6-explore-the-cluster)
   - [kubectl cluster-info](#kubectl-cluster-info)
   - [kubectl get nodes](#kubectl-get-nodes)
   - [kubectl get namespaces](#kubectl-get-namespaces)
   - [kubectl get pods -A](#kubectl-get-pods--a)
   - [kubectl get services -A](#kubectl-get-services--a)
7. [Stop the Cluster](#7-stop-the-cluster)

---

## 1. Prerequisites

Before we begin, make sure you have:
- A computer running **macOS**, **Linux**, or **Windows** (WSL2 strongly recommended on Windows)
- A terminal / command-line interface
- An internet connection (to pull Docker images)

---

## 2. Install Docker

k3d runs Kubernetes nodes as [Docker containers](../core-concepts/README.md#2-what-is-docker), so Docker is required.

### macOS
Download and install **Docker Desktop** from the official site:
👉 https://docs.docker.com/desktop/install/mac-install/

After installation, open Docker Desktop and make sure it's running (you'll see the whale icon in your menu bar).

### Linux
Run the convenience install script:
```bash
curl -fsSL https://get.docker.com | sh
```
Then add your user to the `docker` group so you don't need `sudo`:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Windows
Install **Docker Desktop** with WSL2 backend:
👉 https://docs.docker.com/desktop/install/windows-install/

Make sure WSL2 is enabled and Docker Desktop is set to use the WSL2 backend in Settings.

### Verify Docker is working
```bash
docker --version
docker run hello-world
```
You should see something like `Docker version 27.x.x` and a "Hello from Docker!" message.

---

## 3. Install kubectl

`kubectl` is the command-line tool for interacting with any Kubernetes cluster.

### macOS (Homebrew)
```bash
brew install kubectl
```

### Linux
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

### Windows (via Chocolatey)
```powershell
choco install kubernetes-cli
```

### Verify kubectl is installed
```bash
kubectl version --client
```

---

## 4. Install k3d

**k3d** is a lightweight wrapper that runs [k3s](https://k3s.io/) (a minimal Kubernetes distribution) inside Docker containers. It makes creating local Kubernetes clusters incredibly fast and easy.

### macOS / Linux (install script)
```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

### macOS (Homebrew)
```bash
brew install k3d
```

### Windows (Chocolatey)
```powershell
choco install k3d
```

### Windows (Scoop)
```powershell
scoop install k3d
```

### Verify k3d is installed
```bash
k3d --version
```

---

## 5. Create Your First Cluster

Now for the fun part — let's create a Kubernetes cluster! With k3d, this is a single command:

```bash
k3d cluster create mycluster
```

**What's happening here?**
- k3d pulls the k3s Docker image (if not already cached)
- It starts a Docker container that acts as your Kubernetes **server node** (control plane)
- It automatically configures `kubectl` to connect to this new cluster by updating your `~/.kube/config` file
- The cluster is named `mycluster`

You'll see output like:
```
INFO[0000] Pulling image 'ghcr.io/k3d-io/k3d-tools:5.x.x'
INFO[0000] Creating cluster 'mycluster'
INFO[0000] Creating initializing server node
INFO[0001] Creating node 'k3d-mycluster-server-0'
...
INFO[0020] Cluster 'mycluster' created successfully!
INFO[0020] You can now use it like this:
kubectl cluster-info
```

> 💡 **Tip**: k3d also automatically merges the cluster's connection details into your kubeconfig and switches your active context to the new cluster. You're ready to use `kubectl` immediately!

---

## 6. Explore the Cluster

Now let's use `kubectl` to inspect what's running in our new cluster.

---

### `kubectl cluster-info`

```bash
kubectl cluster-info
```

**What it does**: Displays the addresses of the Kubernetes control plane and core services (like CoreDNS).

**Example output**:
```
Kubernetes control plane is running at https://0.0.0.0:PORT
CoreDNS is running at https://0.0.0.0:PORT/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

This confirms your `kubectl` is connected to the right cluster and the control plane is reachable.

---

### `kubectl get nodes`

```bash
kubectl get nodes
```

**What it does**: Lists all the **[nodes](../core-concepts/README.md#node)** in your cluster. A node is a machine (physical or virtual — in our case, a Docker container) that runs your workloads.

**Example output**:
```
NAME                     STATUS   ROLES                  AGE   VERSION
k3d-mycluster-server-0   Ready    control-plane,master   2m    v1.31.x+k3s1
```

- **NAME**: The name of the node (k3d prefixes it with `k3d-mycluster-`)
- **STATUS**: `Ready` means the node is healthy and can accept workloads
- **ROLES**: `control-plane,master` means this node runs the Kubernetes API server and scheduler
- **AGE**: How long the node has been running
- **VERSION**: The Kubernetes version running on this node

> 💡 In a production cluster, you'd typically have multiple nodes — some as control-plane nodes and others as worker nodes. Our k3d cluster combines both roles in one node for simplicity.

---

### `kubectl get namespaces`

```bash
kubectl get namespaces
```

**What it does**: Lists all **[namespaces](../core-concepts/README.md#namespace)** in the cluster. Namespaces are a way to divide cluster resources between multiple users or teams — think of them as virtual sub-clusters within your cluster.

**Example output**:
```
NAME              STATUS   AGE
default           Active   3m
kube-system       Active   3m
kube-public       Active   3m
kube-node-lease   Active   3m
```

| Namespace | Purpose |
|---|---|
| `default` | Where your workloads go if you don't specify a namespace |
| `kube-system` | System components like CoreDNS, the scheduler, and the API server |
| `kube-public` | Publicly readable resources (rarely used directly) |
| `kube-node-lease` | Used internally for node heartbeats to detect node failures |

> 💡 When you deploy your own applications, you'll typically create a custom namespace (e.g., `my-app`) to keep things organized and isolated.

---

### `kubectl get pods -A`

```bash
kubectl get pods -A
```

**What it does**: Lists all **[pods](../core-concepts/README.md#pod)** across **all namespaces** (`-A` is short for `--all-namespaces`). A pod is the smallest deployable unit in Kubernetes — it wraps one or more [containers](../core-concepts/README.md#1-what-is-a-container).

**Example output**:
```
NAMESPACE     NAME                                      READY   STATUS    RESTARTS   AGE
kube-system   coredns-7b98449c4-xk9p2                  1/1     Running   0          4m
kube-system   local-path-provisioner-595dcfc56f-8j7kl  1/1     Running   0          4m
kube-system   metrics-server-cdcc87586-vxn4t           1/1     Running   0          4m
kube-system   traefik-d7c9c5778-bqxkp                  1/1     Running   0          3m
```

| Column | Meaning |
|---|---|
| `NAMESPACE` | Which namespace this pod lives in |
| `NAME` | The pod's unique name (often auto-generated) |
| `READY` | `1/1` means 1 out of 1 containers in the pod are ready |
| `STATUS` | `Running` is healthy; you might also see `Pending`, `CrashLoopBackOff`, etc. |
| `RESTARTS` | How many times the container has restarted (0 is ideal) |
| `AGE` | How long the pod has been running |

These are the **system pods** that k3s starts automatically:
- **CoreDNS**: Handles DNS resolution inside the cluster (so services can find each other by name)
- **local-path-provisioner**: Provides local storage for persistent volumes
- **metrics-server**: Collects CPU/memory metrics from nodes and pods
- **traefik**: An ingress controller that routes external HTTP/HTTPS traffic into the cluster

---

### `kubectl get services -A`

```bash
kubectl get services -A
```

**What it does**: Lists all **[services](../core-concepts/README.md#service)** across all namespaces. A service is a stable network endpoint that exposes a set of [pods](../core-concepts/README.md#pod). Since pods are ephemeral (they can be created and destroyed), services provide a consistent way to reach them.

**Example output**:
```
NAMESPACE     NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
default       kubernetes       ClusterIP      10.43.0.1       <none>        443/TCP                      5m
kube-system   kube-dns         ClusterIP      10.43.0.10      <none>        53/UDP,53/TCP,9153/TCP        5m
kube-system   metrics-server   ClusterIP      10.43.x.x       <none>        443/TCP                      5m
kube-system   traefik          LoadBalancer   10.43.x.x       172.x.x.x     80:xxxxx/TCP,443:xxxxx/TCP   4m
```

| Column | Meaning |
|---|---|
| `NAME` | The service name |
| `TYPE` | How the service is exposed (see below) |
| `CLUSTER-IP` | The internal IP address of the service within the cluster |
| `EXTERNAL-IP` | An external IP (only for `LoadBalancer` type services) |
| `PORT(S)` | The ports the service listens on |

**Service Types**:
- **ClusterIP** (default): Only accessible from within the cluster. Used for internal communication between services.
- **NodePort**: Exposes the service on a static port on each node's IP. Accessible from outside the cluster.
- **LoadBalancer**: Provisions an external load balancer (in cloud environments). k3d simulates this locally.
- **ExternalName**: Maps the service to an external DNS name.

> 💡 The `kubernetes` service in the `default` namespace is the Kubernetes API server itself — it's how `kubectl` communicates with the cluster.

---

## 7. Clean Up

When you're done with this chapter, stop and delete the cluster so the next chapter starts fresh:

```bash
k3d cluster stop mycluster
k3d cluster delete mycluster
```

This stops all the Docker containers that make up your cluster and removes them entirely, freeing up CPU, memory, and disk space.

**To list all your k3d clusters**:
```bash
k3d cluster list
```

> 💡 Each chapter in this tutorial creates its own cluster from scratch. Deleting the cluster at the end of each chapter ensures you start the next one with a clean slate and no leftover resources.

---

## Summary

In this chapter, you:
- ✅ Installed Docker, kubectl, and k3d
- ✅ Created a local Kubernetes cluster with `k3d cluster create mycluster`
- ✅ Explored the cluster using `kubectl cluster-info`, `get nodes`, `get namespaces`, `get pods -A`, and `get services -A`
- ✅ Learned how to stop and manage your cluster

---

## Next Steps

- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Brush up on Docker, containers, and Kubernetes building blocks any time you need a refresher
- ⏭️ **Next Chapter**: [Chapter 02 — Deployment](../02-deployment/README.md) — Write YAML manifests, deploy your first application, and verify it's running
