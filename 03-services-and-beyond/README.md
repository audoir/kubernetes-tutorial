# Chapter 03 — Services, Resource Limits, and Kubernetes Architecture

In this chapter, we'll expose our application to the internet using a [**Service**](../core-concepts/README.md#service) and an [**Ingress**](../core-concepts/README.md#ingress), add resource limits to our pods, and then take a step back to understand how Kubernetes actually works under the hood — the control plane, worker nodes, and how they coordinate together.

---

## Table of Contents

1. [Set Up the Cluster and Namespace](#1-set-up-the-cluster-and-namespace)
2. [Deploy the Application](#2-deploy-the-application)
3. [Expose Your App with a Service and Ingress](#3-expose-your-app-with-a-service-and-ingress)
4. [Add Resource Requests and Limits](#4-add-resource-requests-and-limits)
5. [Clean Up](#5-clean-up)
6. [Kubernetes Architecture](#6-kubernetes-architecture)
   - [The Control Plane](#the-control-plane)
   - [Worker Nodes](#worker-nodes)
   - [How They Work Together](#how-they-work-together)

---

## 1. Set Up the Cluster and Namespace

Let's start fresh with a new k3d cluster. This time we'll add a **port mapping** when creating the cluster so that traffic from your computer reaches the cluster's built-in load balancer.

```bash
k3d cluster create mycluster --agents 2 -p "8080:80@loadbalancer"
```

**What this does:**
- Creates a cluster with 1 server node and 2 agent (worker) nodes
- Maps port `8080` on your computer to port `80` on the k3d load balancer container
- k3d comes with [Traefik](https://traefik.io/) pre-installed as an ingress controller — it listens on port 80 inside the cluster and routes incoming HTTP requests to the right service

Verify the cluster is running:

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                     STATUS   ROLES                  AGE   VERSION
k3d-mycluster-server-0   Ready    control-plane,master   1m    v1.31.x+k3s1
k3d-mycluster-agent-0    Ready    <none>                 1m    v1.31.x+k3s1
k3d-mycluster-agent-1    Ready    <none>                 1m    v1.31.x+k3s1
```

### Create the namespace

We'll use the same `development` [namespace](../core-concepts/README.md#namespace) from the previous chapter.

**`namespace.yaml`:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

```bash
kubectl apply -f namespace.yaml
```

**Output:**
```
namespace/development created
```

---

## 2. Deploy the Application

Apply the same `pod-info-app` [deployment](../core-concepts/README.md#deployment) from Chapter 02.

**`deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pod-info-deployment
  namespace: development
  labels:
    app: pod-info
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pod-info
  template:
    metadata:
      labels:
        app: pod-info
    spec:
      containers:
        - name: pod-info-container
          image: kimschles/pod-info-app:latest
          ports:
            - containerPort: 3000
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
```

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/pod-info-deployment created
```

Verify the pods are running:

```bash
kubectl get pods -n development
```

**Expected output:**
```
NAME                                   READY   STATUS    RESTARTS   AGE
pod-info-deployment-7587d5cc86-4xkqp   1/1     Running   0          20s
pod-info-deployment-7587d5cc86-9bwlz   1/1     Running   0          20s
pod-info-deployment-7587d5cc86-m2r7b   1/1     Running   0          20s
```

---

## 3. Expose Your App with a Service and Ingress

Right now, our pods are running but they're only reachable from inside the cluster. To access the app from your browser, we need two things:

1. A **Service** — gives the pods a stable internal IP address inside the cluster
2. An **Ingress** — routes HTTP traffic from outside the cluster to the Service

Here's how the traffic flows:

```
Browser (localhost:8080)
        │
        ▼
┌───────────────────────┐
│  k3d load balancer    │  ← Docker container that proxies your computer's
│  (serverlb)           │    port 8080 into the cluster network
└──────────┬────────────┘
           │  forwards to port 80 on the server node
           ▼
┌───────────────────────┐
│  Traefik Ingress      │  ← reads your Ingress YAML rules and routes
│  Controller (pod)     │    requests to the right Service
└──────────┬────────────┘
           │  looks up Service endpoints
           ▼
      ┌────┴────┐
      ▼    ▼    ▼
    Pod  Pod  Pod       ← Traefik connects directly to pod IPs (port 3000)
```

> 💡 **Why two layers?** They solve different problems:
>
> - The **k3d load balancer** is a Docker networking trick — it's just a proxy that bridges your computer's network into the Docker network where the cluster lives. It has no knowledge of Kubernetes.
>
> - **Traefik** is a Kubernetes-aware ingress controller running as a pod inside the cluster. It reads your `Ingress` YAML and makes intelligent routing decisions (e.g., route `/api` to one service, `/` to another, add TLS, etc.).
>
> The `ClusterIP` Service is not a separate load balancer in the traffic path here — Traefik reads the Service's endpoints (the list of pod IPs) and connects directly to the pods. The Service is mainly used as a stable way to discover which pods to send traffic to.


### What is a Service?

A [**Service**](../core-concepts/README.md#service) provides a stable network endpoint to access a set of pods. Since pods are ephemeral — they can be created and destroyed at any time — their IP addresses change constantly. A Service gives you a consistent way to reach them.

We'll use `type: ClusterIP`, which makes the service reachable only inside the cluster. The Ingress controller will route external traffic to it.

### What is an Ingress?

An [**Ingress**](../core-concepts/README.md#ingress) is a set of routing rules that tells the ingress controller (Traefik, in our case) how to route incoming HTTP requests to services. It's like a smart router sitting in front of your services.

k3d comes with Traefik pre-installed as the ingress controller, so we just need to create an Ingress resource and Traefik will pick it up automatically.

### The Service YAML

**`service.yaml`:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: pod-info-service
  namespace: development
spec:
  type: ClusterIP
  selector:
    app: pod-info
  ports:
    - port: 80
      targetPort: 3000
```

| Field | Meaning |
|---|---|
| `type: ClusterIP` | Only reachable inside the cluster — the Ingress will route traffic to it |
| `selector.app: pod-info` | Route traffic to pods with this label |
| `port: 80` | The port the service listens on |
| `targetPort: 3000` | The port the pods are actually listening on |

> ⚠️ **The selector must match the deployment's pod labels.** In our deployment, every pod has the label `app: pod-info`. The service's `selector.app: pod-info` matches this exactly. If they don't match, the service won't route any traffic.

### The Ingress YAML

**`ingress.yaml`:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: pod-info-ingress
  namespace: development
  annotations:
    ingress.kubernetes.io/ssl-redirect: "false"
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: pod-info-service
            port:
              number: 80
```

| Field | Meaning |
|---|---|
| `annotations` | Extra configuration for the ingress controller. Here we disable HTTPS redirect so plain HTTP works. |
| `rules` | The routing rules |
| `path: /` | Match all requests (any path starting with `/`) |
| `backend.service.name` | Forward matching requests to this service |
| `backend.service.port.number: 80` | On this port |

### Apply both resources

```bash
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

**Output:**
```
service/pod-info-service created
ingress.networking.k8s.io/pod-info-ingress created
```

### Check the service and ingress

```bash
kubectl get services -n development
kubectl get ingress -n development
```

**Example output:**
```
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
pod-info-service   ClusterIP   10.43.145.212   <none>        80/TCP    10s

NAME               CLASS     HOSTS   ADDRESS      PORTS   AGE
pod-info-ingress   traefik   *       172.18.0.3   80      10s
```

### Open the app in your browser

Navigate to **http://localhost:8080** in your browser, or run:

```bash
curl http://localhost:8080
```

**Example output:**
```json
{"pod_name":"pod-info-deployment-7587d5cc86-4xkqp","pod_namespace":"development","pod_ip":"10.42.1.3"}
```

Run it a few more times:

```bash
curl http://localhost:8080
curl http://localhost:8080
curl http://localhost:8080
```

**Example output:**
```
{"pod_name":"pod-info-deployment-7587d5cc86-4xkqp","pod_namespace":"development","pod_ip":"10.42.1.3"}
{"pod_name":"pod-info-deployment-7587d5cc86-9bwlz","pod_namespace":"development","pod_ip":"10.42.2.4"}
{"pod_name":"pod-info-deployment-7587d5cc86-m2r7b","pod_namespace":"development","pod_ip":"10.42.0.4"}
```

The `pod_name` and `pod_ip` change with each request — Traefik is load-balancing across all 3 pods!

> 💡 **In production**, this same pattern works on any cloud provider. You'd create a `LoadBalancer` service for the ingress controller (or use a managed one), and it gets a real public IP. Your `Ingress` resources stay exactly the same — only the IP address changes.

---

## 4. Add Resource Requests and Limits

So far, our pods have no constraints on how much CPU or memory they can use. In a shared cluster, a runaway pod could consume all the resources on a node and starve other pods. **Resource requests and limits** prevent this.

### Requests vs. Limits

| | What it means |
|---|---|
| **Request** | The minimum amount of CPU/memory the pod needs. The scheduler uses this to decide which node to place the pod on. |
| **Limit** | The maximum amount of CPU/memory the pod is allowed to use. If it exceeds this, it gets throttled (CPU) or killed (memory). |

Think of it like booking a hotel room:
- **Request** = the room you reserved (guaranteed for you)
- **Limit** = the maximum space you're allowed to use (you can't take over the whole floor)

### CPU and memory units

**CPU** is measured in "millicores":
- `1000m` = 1 CPU core
- `500m` = half a CPU core
- `250m` = a quarter of a CPU core

**Memory** is measured in bytes with standard suffixes:
- `128Mi` = 128 mebibytes (≈ 134 MB)
- `1Gi` = 1 gibibyte (≈ 1.07 GB)

### Update the deployment

Add a `resources` section to the container spec in `deployment.yaml`:

**`deployment.yaml`** (updated):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pod-info-deployment
  namespace: development
  labels:
    app: pod-info
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pod-info
  template:
    metadata:
      labels:
        app: pod-info
    spec:
      containers:
        - name: pod-info-container
          image: kimschles/pod-info-app:latest
          ports:
            - containerPort: 3000
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

The `resources` block is added at the same indentation level as `image`, `ports`, and `env` — it's a property of the container.

Apply the updated deployment:

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/pod-info-deployment configured
```

Kubernetes will perform a **rolling update** — it replaces pods one at a time so the app stays available throughout the update. Check the pods:

```bash
kubectl get pods -n development
```

You'll briefly see some pods in `Terminating` and new ones in `ContainerCreating` as the rolling update proceeds. Within a few seconds, all 3 pods will be running with the new resource limits applied.

### Verify the resources

```bash
kubectl describe pod -n development -l app=pod-info | grep -A 6 "Limits:"
```

**Example output:**
```
    Limits:
      cpu:     500m
      memory:  128Mi
    Requests:
      cpu:      250m
      memory:   64Mi
```

> 📖 For more details on resource management, see the official Kubernetes docs: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/

---

## 5. Clean Up

When you're done, delete the Kubernetes objects and then shut down the cluster.

### Delete the Kubernetes objects

```bash
kubectl delete -f ingress.yaml
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f namespace.yaml
```

> 💡 Deleting a namespace deletes **everything** inside it — all pods, services, deployments, ingresses, etc. You could also just run `kubectl delete -f namespace.yaml` and skip the other delete commands.

### Delete the cluster

```bash
k3d cluster delete mycluster
```

**Output:**
```
INFO[0000] Deleting cluster 'mycluster'
INFO[0001] Deleted cluster 'mycluster'!
```

---

## 6. Kubernetes Architecture

Now that you've deployed applications, created services, and managed resources, let's zoom out and understand **how Kubernetes actually works** under the hood. This will help you reason about what's happening when you run `kubectl apply` or when a pod gets rescheduled.

A Kubernetes [**cluster**](../core-concepts/README.md#cluster) has two main parts: the **control plane** and the **worker nodes**.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Cluster                                 │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    Control Plane                         │   │
│  │  ┌──────────────┐  ┌──────┐  ┌───────────┐  ┌───────┐    │   │
│  │  │  API Server  │  │ etcd │  │ Scheduler │  │  CM   │    │   │
│  │  └──────────────┘  └──────┘  └───────────┘  └───────┘    │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   Worker Node   │  │   Worker Node   │  │   Worker Node   │  │
│  │  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │  │
│  │  │  kubelet  │  │  │  │  kubelet  │  │  │  │  kubelet  │  │  │
│  │  │kube-proxy │  │  │  │kube-proxy │  │  │  │kube-proxy │  │  │
│  │  │  runtime  │  │  │  │  runtime  │  │  │  │  runtime  │  │  │
│  │  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │  │
│  │   Pod  Pod      │  │   Pod  Pod      │  │   Pod  Pod      │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

### The Control Plane

The **control plane** is the brain of the cluster. It makes all the decisions — where to schedule pods, how to respond to failures, how to maintain the desired state you declared in your YAML files.

The control plane runs these key components:

#### Kube API Server

The **API server** is the front door to Kubernetes. Every interaction with the cluster goes through it — whether you're using `kubectl`, a CI/CD pipeline, or another Kubernetes component.

- Exposes the Kubernetes API as a REST interface
- Validates and processes requests (e.g., "create this deployment")
- `kubectl` and `kubeadm` are CLI tools that communicate with the API server

```bash
# This command talks to the API server to list pods in kube-system
kubectl get pods -n kube-system
```

#### etcd

**etcd** is a distributed key-value store that holds the entire state of the cluster.

- Stores all cluster data: what pods exist, what nodes are available, what the desired state is
- If etcd is lost, the cluster loses its memory — this is why etcd backups are critical in production
- Think of it as the cluster's database

#### Kube Scheduler

The **scheduler** watches for newly created [pods](../core-concepts/README.md#pod) that haven't been assigned to a [node](../core-concepts/README.md#node) yet, and decides which node they should run on.

It considers:
- Available resources on each node (CPU, memory)
- Resource requests from the pod (the `requests` we set in Section 4)
- Any constraints you've specified (e.g., "only run on nodes with SSDs")

#### Controller Manager

The **controller manager** runs a set of control loops that continuously watch the cluster state and take action to reconcile it with the desired state.

For example, the **Deployment controller** watches your deployments. If you asked for 3 replicas and only 2 are running (because one crashed), the controller notices the discrepancy and creates a new pod. This is what powers Kubernetes' self-healing behavior.

#### Cloud Controller Manager

If you're running Kubernetes on a cloud provider (AWS, GCP, Azure), the **cloud controller manager** connects Kubernetes to the cloud provider's API. It handles things like:
- Provisioning a cloud load balancer when you create a `LoadBalancer` service
- Attaching cloud storage volumes to nodes

> ⚠️ If you're using a **managed Kubernetes service** like AWS EKS, Google GKE, or Azure AKS, you cannot see or access the control plane directly — the cloud provider manages it for you. You only interact with the worker nodes and the API server endpoint they provide.

---

### Worker Nodes

[**Worker nodes**](../core-concepts/README.md#node) are where your application pods actually run. A production cluster typically has a minimum of 3 worker nodes for high availability.

Each worker node runs three components:

#### kubelet

The **kubelet** is an agent that runs on every worker node. It's the node's representative to the control plane.

- Watches the API server for pods assigned to its node
- Starts and stops containers via the container runtime
- Reports the node's health and pod status back to the control plane
- Ensures the containers described in a pod spec are running and healthy

#### Container Runtime

When the kubelet needs to start a container, it uses the **Container Runtime Interface (CRI)** to talk to the container runtime (e.g., containerd, CRI-O). The runtime actually pulls the image and starts the container.

> 💡 Docker used to be the default container runtime in Kubernetes, but it was replaced by **containerd** in Kubernetes 1.24. containerd is lighter and implements the CRI directly.

#### kube-proxy

**kube-proxy** runs on every node and maintains network rules that allow pods and services to communicate.

- When you create a Service, kube-proxy sets up the network rules so traffic to the service's IP gets forwarded to the right pods
- Handles load balancing across pod replicas at the network level

---

### How They Work Together

Here's the sequence of events when you run `kubectl apply -f deployment.yaml`:

```
You
 │
 │  kubectl apply -f deployment.yaml
 ▼
API Server ──── stores desired state ────► etcd
 │
 │  "new Deployment created"
 ▼
Controller Manager (Deployment Controller)
 │
 │  "need 3 pods, 0 exist — create 3"
 ▼
API Server ──── stores new pods (Pending) ──► etcd
 │
 │  "3 unscheduled pods"
 ▼
Scheduler
 │
 │  "assign pods to nodes based on resources"
 ▼
API Server ──── updates pods (node assigned) ──► etcd
 │
 │  "pod assigned to node-1"
 ▼
kubelet (on node-1)
 │
 │  "start this pod"
 ▼
Container Runtime
 │
 │  pulls image, starts container
 ▼
Pod is Running ✅
```

Every step goes through the **API server** — it's the single source of truth. Components don't talk to each other directly; they all read from and write to the API server (which persists to etcd).

This design makes Kubernetes highly resilient: if the scheduler crashes and restarts, it just re-reads the pending pods from etcd and picks up where it left off.

---

## Summary

In this chapter, you:
- ✅ Created a k3d cluster with a port mapping (`-p "8080:80@loadbalancer"`) to expose services locally
- ✅ Deployed the `pod-info-app` with 3 replicas
- ✅ Created a `ClusterIP` Service to give the pods a stable internal endpoint
- ✅ Created an `Ingress` to route external traffic through Traefik to the Service
- ✅ Opened the app at `http://localhost:8080` and saw the load balancer distribute requests across all 3 pods
- ✅ Added CPU and memory resource requests and limits to the deployment
- ✅ Cleaned up all resources and deleted the cluster
- ✅ Learned how the Kubernetes control plane (API server, etcd, scheduler, controller manager) and worker nodes (kubelet, container runtime, kube-proxy) work together

---

## Next Steps

- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Review [Services](../core-concepts/README.md#service), [Ingress](../core-concepts/README.md#ingress), [Clusters](../core-concepts/README.md#cluster), and [Nodes](../core-concepts/README.md#node)
- ⏭️ **Next Chapter**: [Chapter 04 - Helm](../04-helm/README.md)
