# Core Concepts

> 📌 This is a **reference guide**, not a chapter. Refer back to it whenever you encounter an unfamiliar term in the tutorial. You don't need to read it cover to cover.

This guide covers the foundational concepts that Kubernetes is built on — the "what" and "why" behind containers, Docker, and the key Kubernetes objects.

---

## Table of Contents

1. [What is a Container?](#1-what-is-a-container)
2. [What is Docker?](#2-what-is-docker)
3. [Containers vs. Virtual Machines](#3-containers-vs-virtual-machines)
4. [What is a Container Image?](#4-what-is-a-container-image)
5. [What is a Container Registry?](#5-what-is-a-container-registry)
6. [Kubernetes Building Blocks](#6-kubernetes-building-blocks)
   - [Pod](#pod)
   - [Node](#node)
   - [Cluster](#cluster)
   - [Namespace](#namespace)
   - [Deployment](#deployment)
   - [Service](#service)
   - [ConfigMap & Secret](#configmap--secret)
   - [Ingress](#ingress)
   - [Volume & PersistentVolume](#volume--persistentvolume)
   - [DaemonSet](#daemonset)
   - [Job & CronJob](#job--cronjob)
   - [StatefulSet](#statefulset)
   - [HorizontalPodAutoscaler](#horizontalpodautoscaler)
   - [Security Context](#security-context)
7. [How It All Fits Together](#7-how-it-all-fits-together)
8. [YAML](#8-yaml)
9. [Infrastructure as Code (IaC) & GitOps](#9-infrastructure-as-code-iac--gitops)
10. [Helm](#10-helm)
11. [Production Kubernetes Concepts](#11-production-kubernetes-concepts)
    - [k3s](#k3s)
    - [k3d](#k3d)
    - [CNI Plugin](#cni-plugin)
    - [CSI Driver](#csi-driver)
    - [RBAC](#rbac)
    - [Network Policy](#network-policy)
    - [Pod Disruption Budget](#pod-disruption-budget)
    - [Resource Quota](#resource-quota)
    - [Cluster Autoscaler](#cluster-autoscaler)
    - [Node Auto-Provisioning](#node-auto-provisioning)
12. [Cloud Provider Concepts](#12-cloud-provider-concepts)
    - [EBS](#ebs)
    - [EFS](#efs)
    - [Fargate](#fargate)
    - [VPC CNI](#vpc-cni)
    - [IRSA](#irsa)
    - [Persistent Disk](#persistent-disk)
    - [VPC-Native Networking](#vpc-native-networking)
    - [Workload Identity](#workload-identity)
    - [ACI](#aci)
    - [Azure CNI](#azure-cni)
    - [Azure Disk](#azure-disk)
    - [Azure Files](#azure-files)
    - [Azure Workload Identity](#azure-workload-identity)

---

## 1. What is a Container?

A **container** is a lightweight, standalone, executable package that includes everything needed to run a piece of software:

- The application code
- Runtime (e.g., Node.js, Python, Java)
- System libraries and dependencies
- Configuration files

Think of a container like a **shipping container** on a cargo ship. The container standardizes how goods are packaged and transported — it doesn't matter what's inside, the ship, crane, and truck all handle it the same way. Similarly, a software container standardizes how applications are packaged and run — it doesn't matter what OS or environment the host machine has.

### Why containers?

The classic developer problem: *"It works on my machine!"*

Containers solve this by bundling the application **with its entire environment**. If it runs in a container on your laptop, it will run the same way in production.

**Key properties of containers:**
- **Isolated**: Each container has its own filesystem, network, and process space
- **Portable**: Run on any machine that has a container runtime (Docker, containerd, etc.)
- **Lightweight**: Share the host OS kernel — much less overhead than a full virtual machine
- **Fast**: Start in milliseconds, not minutes
- **Immutable**: The container image doesn't change; you replace it with a new version

---

## 2. What is Docker?

**Docker** is the most popular platform for building, running, and sharing containers. It consists of:

- **Docker Engine**: The runtime that actually runs containers on your machine
- **Docker CLI**: The `docker` command you use in your terminal
- **Docker Hub**: A public registry where you can find and share container images
- **Docker Desktop**: A GUI application for macOS and Windows that bundles all of the above

### Docker's core workflow

```
Write code  →  Write a Dockerfile  →  Build an image  →  Run a container
```

1. **Dockerfile**: A text file with instructions for building your container image (like a recipe)
2. **Build**: `docker build` reads the Dockerfile and creates an image
3. **Run**: `docker run` starts a container from that image

### A simple Dockerfile example

```dockerfile
# Start from an official Node.js base image
FROM node:20-alpine

# Set the working directory inside the container
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Tell Docker which port the app listens on
EXPOSE 3000

# The command to run when the container starts
CMD ["node", "server.js"]
```

### Common Docker commands

```bash
# Build an image from a Dockerfile in the current directory
docker build -t my-app:latest .

# Run a container from an image
docker run -p 3000:3000 my-app:latest

# List running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Stop a running container
docker stop <container-id>

# List downloaded images
docker images

# Pull an image from Docker Hub
docker pull nginx:latest

# Remove a container
docker rm <container-id>

# Remove an image
docker rmi my-app:latest
```

---

## 3. Containers vs. Virtual Machines

Both containers and VMs provide isolation, but they work very differently:

| | Virtual Machine (VM) | Container |
|---|---|---|
| **Isolation** | Full OS per VM | Shared OS kernel |
| **Size** | GBs (includes full OS) | MBs (just app + deps) |
| **Startup time** | Minutes | Milliseconds |
| **Performance** | Some overhead (hypervisor) | Near-native performance |
| **Portability** | Less portable (OS-specific) | Highly portable |
| **Use case** | Full OS isolation, legacy apps | Microservices, modern apps |

**VMs** virtualize the hardware — each VM has its own OS kernel, which makes them heavier but more isolated.

**Containers** virtualize the OS — they share the host's kernel but have isolated user spaces, making them much lighter and faster.

> 💡 In practice, containers often *run inside* VMs in production (e.g., your Kubernetes nodes are VMs on AWS, and your containers run inside those VMs). The two technologies complement each other.

---

## 4. What is a Container Image?

A **container image** is a read-only template used to create containers. It's like a snapshot of a filesystem at a point in time.

Images are built in **layers**:
- Each instruction in a Dockerfile creates a new layer
- Layers are cached and reused — if you change only your app code, Docker only rebuilds the layers after the `COPY . .` instruction
- Multiple containers can share the same base layers, saving disk space

```
┌─────────────────────────────┐
│   Your app code (layer 4)   │
├─────────────────────────────┤
│   npm install (layer 3)     │
├─────────────────────────────┤
│   WORKDIR /app (layer 2)    │
├─────────────────────────────┤
│   node:20-alpine (layer 1)  │  ← Base image from Docker Hub
└─────────────────────────────┘
```

Images are identified by a **name and tag**: `nginx:1.25`, `node:20-alpine`, `my-app:v1.2.3`

- The part before `:` is the image name
- The part after `:` is the tag (version). `latest` is the default if no tag is specified

---

## 5. What is a Container Registry?

A **container registry** is a storage and distribution system for container images — like GitHub, but for Docker images.

| Registry | Description |
|---|---|
| [Docker Hub](https://hub.docker.com) | The default public registry. Hosts official images for nginx, postgres, node, etc. |
| [GitHub Container Registry (GHCR)](https://ghcr.io) | Integrated with GitHub repos |
| [Amazon ECR](https://aws.amazon.com/ecr/) | AWS's private registry |
| [Google Artifact Registry](https://cloud.google.com/artifact-registry) | GCP's registry |
| [Azure Container Registry](https://azure.microsoft.com/en-us/products/container-registry) | Azure's registry |

When Kubernetes needs to run a container, it **pulls** the image from a registry. This is why your nodes need internet access (or access to a private registry) to start pods.

---

## 6. Kubernetes Building Blocks

Now that you understand containers, let's look at the Kubernetes objects that manage them.

---

### Pod

A **Pod** is the smallest deployable unit in Kubernetes. It represents one or more containers that:
- Are always scheduled together on the same node
- Share the same network namespace (same IP address and port space)
- Share the same storage volumes

```
┌─────────────────────────────────┐
│              Pod                │
│  ┌───────────┐ ┌─────────────┐  │
│  │ Container │ │  Sidecar    │  │
│  │  (app)    │ │ (log agent) │  │
│  └───────────┘ └─────────────┘  │
│         Shared Network          │
│         Shared Volumes          │
└─────────────────────────────────┘
```

Most of the time, a pod contains **a single container**. The multi-container pattern (called a "sidecar") is used for things like log shippers, proxies, or monitoring agents that need to run alongside the main app.

> ⚠️ Pods are **ephemeral** — they can be killed and replaced at any time. Never store important data inside a pod's filesystem. Use Volumes for persistence.

---

### Node

A **Node** is a worker machine in the cluster — it can be a physical server or a virtual machine. Each node runs:

- **kubelet**: An agent that communicates with the control plane and manages pods on the node
- **kube-proxy**: Handles network routing for services
- **Container runtime**: The software that actually runs containers (Docker, containerd, etc.)

```
┌──────────────────────────────────────┐
│                Node                  │
│  ┌──────────┐ ┌──────────┐           │
│  │  Pod A   │ │  Pod B   │  ...      │
│  └──────────┘ └──────────┘           │
│  kubelet  |  kube-proxy  |  runtime  │
└──────────────────────────────────────┘
```

---

### Cluster

A **Cluster** is the complete Kubernetes environment — it consists of:

- **Control Plane** (master node): The brain of the cluster. Runs the API server, scheduler, and controller manager.
- **Worker Nodes**: Where your application pods actually run.

```
┌─────────────────────────────────────────────────────┐
│                    Cluster                          │
│  ┌──────────────────┐   ┌────────┐   ┌────────┐     │
│  │  Control Plane   │   │ Node 1 │   │ Node 2 │     │
│  │  (API Server,    │   │        │   │        │     │
│  │   Scheduler,     │   │ Pods   │   │ Pods   │     │
│  │   etcd)          │   │        │   │        │     │
│  └──────────────────┘   └────────┘   └────────┘     │
└─────────────────────────────────────────────────────┘
```

In our k3d setup, the control plane and worker node are combined in a single Docker container for simplicity.

---

### Namespace

A **Namespace** is a virtual partition within a cluster. It lets you divide cluster resources between different teams, projects, or environments.

```bash
# Create a namespace
kubectl create namespace my-app

# Deploy resources into a specific namespace
kubectl apply -f deployment.yaml -n my-app

# View resources in a specific namespace
kubectl get pods -n my-app
```

Common patterns:
- `development`, `staging`, `production` — separate environments in one cluster
- `team-frontend`, `team-backend` — separate teams
- `monitoring`, `logging` — infrastructure concerns

Resources in different namespaces are isolated by default but can communicate if needed.

---

### Deployment

A **Deployment** is how you tell Kubernetes to run your application. It manages a set of identical pods and ensures the desired number are always running.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3          # Run 3 copies of the pod
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:v1.0.0
        ports:
        - containerPort: 3000
```

A Deployment gives you:
- **Self-healing**: If a pod crashes, the Deployment automatically creates a replacement
- **Scaling**: Change `replicas` to scale up or down
- **Rolling updates**: Update the image version with zero downtime
- **Rollback**: Instantly revert to a previous version if something goes wrong

---

### Service

A **Service** provides a stable network endpoint to access a set of pods. Since pods are ephemeral and their IPs change, a Service gives you a consistent way to reach them.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app        # Routes traffic to pods with this label
  ports:
  - port: 80           # The port the service listens on
    targetPort: 3000   # The port the pods listen on
  type: ClusterIP      # Only accessible within the cluster
```

Services use **label selectors** to find the right pods — any pod with the matching label gets traffic routed to it.

---

### ConfigMap & Secret

**ConfigMap** stores non-sensitive configuration data as key-value pairs:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "postgres-service"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
```

**Secret** stores sensitive data (passwords, API keys, tokens) in base64-encoded form:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  DATABASE_PASSWORD: cGFzc3dvcmQxMjM=   # base64 encoded
  API_KEY: c2VjcmV0a2V5MTIz             # base64 encoded
```

Both can be injected into pods as environment variables or mounted as files. This keeps configuration separate from your container image.

> ⚠️ Secrets are base64-encoded, **not encrypted** by default. For production, use tools like [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) or [HashiCorp Vault](https://www.vaultproject.io/) for proper secret management.

---

### Ingress

An **Ingress** manages external HTTP/HTTPS access to services within the cluster. It acts as a smart router:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

An Ingress requires an **Ingress Controller** to be running in the cluster (k3d comes with Traefik pre-installed). The controller watches for Ingress resources and configures the actual routing.

---

### Volume & PersistentVolume

Containers have ephemeral storage — when a container restarts, its filesystem is reset. **Volumes** provide persistent storage that survives container restarts.

- **Volume**: Tied to the lifecycle of a pod. Shared between containers in the same pod.
- **PersistentVolume (PV)**: A piece of storage provisioned in the cluster (e.g., an AWS EBS disk, an NFS share).
- **PersistentVolumeClaim (PVC)**: A request for storage by a pod. Kubernetes matches it to an available PV.
- **StorageClass**: Defines how storage is dynamically provisioned (e.g., "use AWS EBS gp3 disks").

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 5Gi    # Request 5 gigabytes of storage
```

**Access modes:**

| Mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | One node can read and write |
| `ReadOnlyMany` | ROX | Many nodes can read, none can write |
| `ReadWriteMany` | RWX | Many nodes can read and write (requires special storage like NFS) |

---

### DaemonSet

A **DaemonSet** ensures that exactly **one copy of a pod runs on every node** in the cluster. When a new node joins the cluster, the DaemonSet automatically schedules a pod on it. When a node is removed, the pod is garbage collected.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      containers:
        - name: log-collector
          image: fluent/fluent-bit:latest
```

**Common use cases:**
- **Log collection**: Fluentd, Fluent Bit — collect logs from every node
- **Metrics collection**: Prometheus Node Exporter — gather node-level metrics
- **Network plugins**: Calico, Cilium — must run on every node to manage networking
- **Security agents**: Falco — monitor system calls on every node

> 💡 Use a DaemonSet when you need a background process that must run on every node — typically for infrastructure concerns like logging, monitoring, or networking.

---

### Job & CronJob

A **Job** creates one or more pods and ensures they run **until successful completion**. Unlike a Deployment (which keeps pods running forever), a Job is designed for finite tasks.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: database-migration
spec:
  backoffLimit: 3             # Retry up to 3 times on failure
  ttlSecondsAfterFinished: 300  # Auto-delete 5 minutes after completion
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrate
          image: my-app:v2.0.0
          command: ["node", "scripts/migrate.js"]
```

A **CronJob** schedules a Job to run on a recurring schedule using standard cron syntax:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"        # Run at 2:00 AM every day
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: my-app:latest
              command: ["node", "scripts/generate-report.js"]
```

> 💡 Use a Job for one-off tasks (database migrations, batch processing). Use a CronJob for recurring scheduled tasks (nightly reports, cleanup jobs).

---

### StatefulSet

A **StatefulSet** is like a Deployment, but designed for stateful applications (like databases) that need:
- **Stable, unique pod names**: `postgres-0`, `postgres-1`, `postgres-2` (not random hashes)
- **Stable network identities**: Each pod gets a predictable DNS name
- **Ordered deployment and scaling**: Pods are created/deleted in order (0, 1, 2...)
- **Per-pod PersistentVolumeClaims**: Each pod gets its own dedicated storage that is not shared

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:           # Each pod gets its own PVC
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

> ⚠️ For most production databases, prefer a **managed database service** (AWS RDS, Google Cloud SQL) over running a StatefulSet yourself. StatefulSets are complex to operate correctly.

---

### HorizontalPodAutoscaler

A **HorizontalPodAutoscaler (HPA)** automatically scales the number of pod replicas in a Deployment up or down based on observed metrics (CPU, memory, or custom metrics).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2        # Never scale below 2
  maxReplicas: 10       # Never scale above 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50    # Target 50% CPU utilization
```

The HPA controller queries the **Metrics Server** every 15 seconds and adjusts the replica count using the formula:

```
desired replicas = ceil(current replicas × (current metric / target metric))
```

> 💡 HPA requires the Metrics Server to be installed in the cluster. Use `kubectl top pods` to verify it's working.

---

### Security Context

A **Security Context** defines privilege and access control settings for a pod or container. It controls what the container process is and isn't allowed to do at the Linux kernel level.

```yaml
spec:
  securityContext:                      # Pod-level: applies to all containers
    runAsNonRoot: true                  # Reject pod if it tries to run as root
    runAsUser: 1000                     # Run as user ID 1000
    fsGroup: 2000                       # Volume files owned by group 2000
  containers:
    - name: app
      securityContext:                  # Container-level: overrides pod-level
        allowPrivilegeEscalation: false # Prevent gaining more privileges
        readOnlyRootFilesystem: true    # Make the filesystem read-only
        capabilities:
          drop:
            - ALL                       # Drop all Linux capabilities
          add:
            - NET_BIND_SERVICE          # Only add back what's needed
```

**Key settings:**

| Setting | What it does |
|---|---|
| `runAsNonRoot: true` | Rejects the pod if the container image runs as root (UID 0) |
| `runAsUser: 1000` | Runs the container process as the specified user ID |
| `readOnlyRootFilesystem: true` | Prevents any writes to the container's filesystem |
| `allowPrivilegeEscalation: false` | Prevents the process from gaining more privileges than its parent |
| `capabilities.drop: [ALL]` | Removes all Linux capabilities (principle of least privilege) |

> 💡 If your app needs to write temporary files with `readOnlyRootFilesystem: true`, mount an `emptyDir` volume at the specific path (e.g., `/tmp`).

---

## 7. How It All Fits Together

Here's a bird's-eye view of how these concepts connect when you deploy a web application:

```
Internet
    │
    ▼
┌─────────┐
│ Ingress │  ← Routes myapp.com/api → api-service, myapp.com/ → frontend-service
└────┬────┘
     │
     ▼
┌──────────────────────────────────────────────────────┐
│                      Cluster                         │
│                                                      │
│  ┌─────────────────┐      ┌──────────────────────┐   │
│  │  frontend-svc   │      │      api-svc         │   │
│  │  (Service)      │      │      (Service)       │   │
│  └────────┬────────┘      └──────────┬───────────┘   │
│           │                          │               │
│  ┌────────▼────────┐      ┌──────────▼───────────┐   │
│  │ frontend-deploy │      │    api-deployment    │   │
│  │ (Deployment)    │      │    (Deployment)      │   │
│  │  Pod  Pod  Pod  │      │   Pod   Pod   Pod    │   │
│  └─────────────────┘      └──────────────────────┘   │
│                                      │               │
│                           ┌──────────▼───────────┐   │
│                           │   postgres-svc       │   │
│                           │   (Service)          │   │
│                           └──────────┬───────────┘   │
│                                      │               │
│                           ┌──────────▼───────────┐   │
│                           │  postgres-deploy     │   │
│                           │  Pod (with PVC)      │   │
│                           └──────────────────────┘   │
│                                                      │
│  ConfigMap: DB_HOST, LOG_LEVEL                       │
│  Secret: DB_PASSWORD, API_KEY                        │
└──────────────────────────────────────────────────────┘
```

**The flow**:
1. A user visits `myapp.com` → hits the **Ingress**
2. The Ingress routes to the appropriate **Service**
3. The Service load-balances across healthy **Pods** (managed by a **Deployment**)
4. Pods read configuration from **ConfigMaps** and **Secrets**
5. The database pod stores data on a **PersistentVolume**

---

## Summary

| Concept | What it is |
|---|---|
| **Container** | A lightweight, isolated package containing an app and all its dependencies |
| **Docker** | The platform for building and running containers |
| **Image** | A read-only template for creating containers |
| **Registry** | A storage system for container images (Docker Hub, ECR, etc.) |
| **Pod** | The smallest unit in Kubernetes — wraps one or more containers |
| **Node** | A machine (VM or physical) that runs pods |
| **Cluster** | The complete Kubernetes environment (control plane + nodes) |
| **Namespace** | A virtual partition to organize resources within a cluster |
| **Deployment** | Manages a set of identical pods, handles scaling and updates |
| **Service** | A stable network endpoint to access pods |
| **ConfigMap** | Stores non-sensitive configuration data |
| **Secret** | Stores sensitive data (passwords, keys) |
| **Ingress** | Routes external HTTP/HTTPS traffic to services |
| **PersistentVolume** | Persistent storage that survives pod restarts |
| **DaemonSet** | Runs exactly one pod per node — for log agents, monitoring, networking |
| **Job** | Runs pods until successful completion — for one-off tasks |
| **CronJob** | Schedules Jobs on a recurring cron schedule |
| **StatefulSet** | Like a Deployment but for stateful apps — stable pod names and per-pod storage |
| **HorizontalPodAutoscaler** | Automatically scales Deployment replicas based on CPU/memory/custom metrics |
| **Security Context** | Defines privilege and access control settings for pods and containers |

---

---

## 8. YAML

**YAML** (YAML Ain't Markup Language) is a human-readable data serialization language used to define Kubernetes resources. It makes configuration data portable — write a manifest on your laptop and apply it to any cluster in the world.

### Key syntax rules

```yaml
---                          # Start of a document (optional but conventional)
# This is a comment

# Key-value pairs
name: my-app
port: 3000

# Nested key-value pairs (indent with 2 spaces — never tabs)
metadata:
  name: my-deployment
  namespace: development

# Sequence (list) — items start with a dash
containers:
  - name: app
    image: nginx:latest
  - name: sidecar
    image: busybox:latest
```

**Rules to remember:**
- Use **spaces**, not tabs (YAML is whitespace-sensitive)
- Files use `.yaml` or `.yml` extension
- `---` marks the beginning of a document
- `#` starts a comment
- Indentation creates hierarchy — more indented = nested inside the parent
- Lists use `-` as a bullet

> 💡 Validate your YAML before applying it: [yamlchecker.com](https://yamlchecker.com/)

---

## 9. Infrastructure as Code (IaC) & GitOps

**Infrastructure as Code (IaC)** means defining your infrastructure — servers, networks, deployments — in files that can be version-controlled, reviewed, and applied automatically. Instead of clicking through a UI or running one-off commands, you write a file that describes the desired state, and a tool (like Kubernetes) makes it so.

In Kubernetes, every resource is defined in YAML files. When you run `kubectl apply -f deployment.yaml`, you're practicing IaC.

**GitOps** takes this further: your Git repository becomes the single source of truth for your infrastructure. When you push a change to a YAML file, an automated system applies it to the cluster. This gives you:
- A full audit trail of every change
- Easy rollbacks (just revert the commit)
- Consistent, repeatable deployments across environments

Popular GitOps tools: [Argo CD](https://argo-cd.readthedocs.io/), [Flux](https://fluxcd.io/)

---

---

## 10. Helm

**Helm** is the package manager for Kubernetes. Just as `apt` manages software packages on Ubuntu or `brew` manages packages on macOS, Helm manages Kubernetes applications.

Without Helm, deploying a complex application means writing and maintaining many individual YAML files — a Deployment, a Service, an Ingress, ConfigMaps, Secrets, and more. Helm bundles all of these into a single **chart** that can be installed, upgraded, and rolled back with one command.

### Key Helm concepts

#### Chart

A **chart** is a Helm package. It contains:
- **Templates**: Kubernetes YAML files with Go template placeholders (e.g., `{{ .Values.replicaCount }}`)
- **`values.yaml`**: Default values for all the template placeholders
- **`Chart.yaml`**: Metadata about the chart (name, version, description)

Think of a chart like a recipe — it describes how to create a complete application, but the actual ingredients (values) can vary.

```
my-chart/
├── Chart.yaml          # Chart metadata (name, version, description)
├── values.yaml         # Default configuration values
└── templates/          # Kubernetes YAML templates
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

#### Release

A **release** is a specific installation of a chart in your cluster. You can install the same chart multiple times with different release names and different values:

```bash
# Install podinfo as "podinfo-staging" with staging values
helm install podinfo-staging podinfo/podinfo -f staging-values.yaml

# Install podinfo as "podinfo-production" with production values
helm install podinfo-production podinfo/podinfo -f production-values.yaml
```

Both are separate releases of the same chart, running independently in the same cluster.

#### Values

**Values** are the configuration inputs to a chart. They override the chart's defaults. You can provide values in two ways:

```bash
# Using a values file
helm install my-release my-chart/chart -f values.yaml

# Using --set for individual overrides
helm install my-release my-chart/chart --set replicaCount=3
```

#### Helm Repository

A **Helm repository** is a collection of charts hosted at a URL — like a package registry. You add repositories to your local Helm installation and then install charts from them.

```bash
# Add a repository
helm repo add podinfo https://stefanprodan.github.io/podinfo

# Update your local cache
helm repo update

# Install a chart from the repository
helm install podinfo podinfo/podinfo
```

Popular public repositories:
- [Artifact Hub](https://artifacthub.io/) — the central index for public Helm charts
- [Bitnami](https://charts.bitnami.com/bitnami) — production-ready charts for common software (PostgreSQL, Redis, etc.)

### Core Helm commands

```bash
# Add a chart repository
helm repo add <name> <url>

# Update local repository cache
helm repo update

# Search for charts
helm search repo <keyword>

# View chart metadata
helm show chart <repo>/<chart>

# View chart's default values
helm show values <repo>/<chart>

# Install a chart (creates a new release)
helm install <release-name> <repo>/<chart> -f values.yaml

# List all releases in a namespace
helm list -n <namespace>

# Upgrade an existing release
helm upgrade <release-name> <repo>/<chart> -f values.yaml

# View release history
helm history <release-name> -n <namespace>

# Roll back to a previous revision
helm rollback <release-name> <revision> -n <namespace>

# View the Kubernetes manifests Helm deployed
helm get manifest <release-name> -n <namespace>

# Uninstall a release (removes all Kubernetes resources)
helm uninstall <release-name> -n <namespace>
```

### How Helm renders templates

When you run `helm install`, Helm:

1. **Reads the chart templates** — Go template files with `{{ .Values.xxx }}` placeholders
2. **Merges your values** — your `values.yaml` overrides the chart's defaults
3. **Renders the templates** — substitutes values into placeholders, producing plain Kubernetes YAML
4. **Applies the manifests** — sends the rendered YAML to the Kubernetes API server
5. **Stores the release** — saves the release metadata as a Secret in the cluster

```
Chart Templates + Your values.yaml
           │
           │  render (Go templating)
           ▼
    Plain Kubernetes YAML
           │
           │  kubectl apply (under the hood)
           ▼
    Kubernetes API Server
```

### Why use Helm?

| Without Helm | With Helm |
|---|---|
| Manage 10+ YAML files per app | One `helm install` command |
| Manual `kubectl apply` for each file | `helm upgrade` applies all changes atomically |
| No built-in rollback | `helm rollback` to any previous revision |
| Hard to share and reuse configs | Charts are shareable, versioned packages |
| No history of what changed | `helm history` shows every revision |

> 💡 Helm is especially powerful when deploying third-party software (databases, monitoring tools, ingress controllers) where the chart is maintained by the software vendor and you just need to provide your configuration values.

---

---

## 11. Production Kubernetes Concepts

These concepts come up when moving beyond local development into real production clusters — on-premises or in the cloud.

---

### k3s

**k3s** is a lightweight, production-grade Kubernetes distribution created by Rancher (now SUSE). It packages the entire Kubernetes control plane into a single binary under 100MB, making it ideal for:

- **Edge computing** — running Kubernetes on resource-constrained hardware (Raspberry Pi, IoT devices)
- **CI/CD pipelines** — fast cluster startup for automated testing
- **On-premises deployments** — simpler to install and operate than vanilla Kubernetes

k3s removes several optional Kubernetes components (legacy APIs, cloud-provider integrations) and replaces etcd with SQLite by default (though etcd is supported). It is fully conformant with the Kubernetes API — everything you've learned works on k3s.

> 💡 k3d (used throughout this tutorial) runs k3s inside Docker containers. When you run `k3d cluster create`, you're actually running k3s.

---

### k3d

**k3d** is a tool that runs [k3s](#k3s) clusters inside Docker containers on your local machine. It's designed for local development and testing, not production.

```bash
# Create a cluster with 2 worker nodes
k3d cluster create mycluster --agents 2

# List clusters
k3d cluster list

# Delete a cluster
k3d cluster delete mycluster
```

k3d wraps k3s in Docker, so each "node" in your local cluster is actually a Docker container. This makes it fast to create and destroy clusters, but it means the cluster shares your laptop's resources and doesn't reflect real production networking or storage.

---

### CNI Plugin

A **CNI (Container Network Interface) plugin** is the networking layer for a Kubernetes cluster. It is responsible for:

- Assigning IP addresses to pods
- Routing traffic between pods across nodes
- Enforcing [Network Policies](#network-policy)

Kubernetes does not include a built-in CNI — you must install one. Popular options:

| Plugin | Description |
|---|---|
| [**Calico**](https://www.tigera.io/project-calico/) | Widely used; supports Network Policies; works on-prem and in the cloud |
| [**Cilium**](https://cilium.io/) | eBPF-based; high performance; advanced observability and security |
| [**Flannel**](https://github.com/flannel-io/flannel) | Simple overlay network; no Network Policy support |
| [**AWS VPC CNI**](https://github.com/aws/amazon-vpc-cni-k8s) | AWS-specific; pods get real VPC IP addresses |
| [**Azure CNI**](https://learn.microsoft.com/en-us/azure/aks/configure-azure-cni) | Azure-specific; pods get real VNet IP addresses |

k3d uses **Flannel** by default. Managed cloud Kubernetes services (EKS, GKE, AKS) install their own CNI plugins automatically.

---

### CSI Driver

A **CSI (Container Storage Interface) driver** is the storage layer for a Kubernetes cluster. It connects Kubernetes to a specific storage backend, enabling dynamic provisioning of PersistentVolumes.

When you create a PersistentVolumeClaim, Kubernetes uses the StorageClass to call the appropriate CSI driver, which provisions the actual storage (an EBS volume, an Azure Disk, an NFS share, etc.).

| CSI Driver | Storage Backend |
|---|---|
| [aws-ebs-csi-driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) | AWS EBS (block storage) |
| [aws-efs-csi-driver](https://github.com/kubernetes-sigs/aws-efs-csi-driver) | AWS EFS (shared file storage) |
| [gce-pd-csi-driver](https://github.com/kubernetes-sigs/gcp-compute-persistent-disk-csi-driver) | Google Persistent Disk |
| [azuredisk-csi-driver](https://github.com/kubernetes-sigs/azuredisk-csi-driver) | Azure Disk |
| [azurefile-csi-driver](https://github.com/kubernetes-sigs/azurefile-csi-driver) | Azure Files |
| [local-path-provisioner](https://github.com/rancher/local-path-provisioner) | Local disk (used by k3d) |

Managed Kubernetes services install the appropriate CSI drivers automatically. On-prem clusters require you to install and configure them manually.

---

### RBAC

**RBAC (Role-Based Access Control)** is Kubernetes' authorization system. It controls which users and service accounts can perform which actions on which resources.

RBAC uses four key objects:

- **Role**: Grants permissions within a single namespace
- **ClusterRole**: Grants permissions cluster-wide (or reusable across namespaces)
- **RoleBinding**: Binds a Role to a user or service account within a namespace
- **ClusterRoleBinding**: Binds a ClusterRole to a user or service account cluster-wide

```yaml
# Role: allow reading pods in the "production" namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
# RoleBinding: grant the "pod-reader" role to user "jane"
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

> ⚠️ In production, never grant `cluster-admin` to application service accounts. Follow the **principle of least privilege** — grant only the permissions actually needed.

---

### Network Policy

A **Network Policy** is a Kubernetes resource that acts as a firewall for pods. By default, all pods in a cluster can communicate with each other freely. Network Policies let you restrict this.

```yaml
# Deny all ingress traffic to pods labeled "app: api" by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  # No ingress rules = deny all ingress
---
# Allow only "frontend" pods to reach "api" pods on port 8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - port: 8080
```

Network Policies require a [CNI plugin](#cni-plugin) that supports them (Calico, Cilium, or the cloud provider's CNI). Flannel does **not** support Network Policies.

---

### Pod Disruption Budget

A **Pod Disruption Budget (PDB)** limits how many pods of a Deployment or StatefulSet can be simultaneously unavailable during **voluntary disruptions** — planned events like node upgrades, cluster maintenance, or draining a node.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
  namespace: production
spec:
  minAvailable: 2    # At least 2 pods must always be available
  selector:
    matchLabels:
      app: api
```

You can specify either `minAvailable` (minimum pods that must stay up) or `maxUnavailable` (maximum pods that can be down at once).

> 💡 PDBs only protect against voluntary disruptions (node drains, upgrades). They do not protect against involuntary disruptions like hardware failures or OOM kills.

---

### Resource Quota

A **ResourceQuota** limits the total amount of compute resources (CPU, memory) and Kubernetes objects (pods, services, PVCs) that can be created within a namespace.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-frontend
spec:
  hard:
    requests.cpu: "10"        # Total CPU requests across all pods
    requests.memory: 20Gi     # Total memory requests
    limits.cpu: "20"          # Total CPU limits
    limits.memory: 40Gi       # Total memory limits
    pods: "50"                # Maximum number of pods
    services: "10"            # Maximum number of services
    persistentvolumeclaims: "5"
```

ResourceQuotas are typically used in multi-tenant clusters to prevent one team's workload from consuming all cluster resources.

---

### Cluster Autoscaler

The **Cluster Autoscaler** is a Kubernetes component that automatically adjusts the number of worker nodes in a cluster:

- **Scale up**: When pods are in `Pending` state because there aren't enough nodes to schedule them, the Cluster Autoscaler adds nodes to the cluster
- **Scale down**: When nodes are underutilized (running pods could fit on fewer nodes), the Cluster Autoscaler safely evicts pods and removes the node

```
┌─────────────────────────────────────────────────────┐
│                  Elastic Infrastructure             │
│                                                     │
│  HPA                    Cluster Autoscaler          │
│  (scales pods)    +     (scales nodes)              │
│                                                     │
│  More traffic →         More pods needed →          │
│  HPA adds pods →        No room on nodes →          │
│                         CA adds nodes               │
│                                                     │
│  Less traffic →         Fewer pods needed →         │
│  HPA removes pods →     Nodes underutilized →       │
│                         CA removes nodes            │
└─────────────────────────────────────────────────────┘
```

All three major cloud providers (EKS, GKE, AKS) support the Cluster Autoscaler. GKE Autopilot and EKS Fargate go further — they eliminate the concept of nodes entirely.

---

### Node Auto-Provisioning

**Node Auto-Provisioning (NAP)** is GKE's enhanced version of the Cluster Autoscaler. While the standard Cluster Autoscaler only scales existing node pools, NAP can automatically create new node pools with the right machine type for pending pods.

For example, if you deploy a GPU workload, NAP can automatically provision a node pool with GPU-enabled machines — without any manual configuration.

> 💡 In GKE Autopilot mode, node auto-provisioning is fully managed by Google — you never think about node pools at all.

---

## 12. Cloud Provider Concepts

These concepts are specific to the major cloud providers' Kubernetes offerings (EKS, GKE, AKS).

---

### EBS

**Amazon EBS (Elastic Block Store)** is AWS's block storage service. In Kubernetes on EKS, EBS volumes are the default storage backend for PersistentVolumeClaims.

- Each EBS volume can only be attached to **one EC2 instance at a time** (`ReadWriteOnce`)
- EBS volumes are tied to a specific **Availability Zone** — a pod using an EBS volume must run in the same AZ
- The [aws-ebs-csi-driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver) enables dynamic provisioning of EBS volumes from PVCs

```yaml
# StorageClass for EBS gp3 volumes
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
volumeBindingMode: WaitForFirstConsumer  # Provision in the same AZ as the pod
```

---

### EFS

**Amazon EFS (Elastic File System)** is AWS's managed NFS service. Unlike EBS, EFS volumes can be mounted by **multiple pods simultaneously** (`ReadWriteMany`), making it suitable for shared storage.

- EFS is **regional** — accessible from any AZ in the region
- More expensive than EBS, but supports concurrent access
- The [aws-efs-csi-driver](https://github.com/kubernetes-sigs/aws-efs-csi-driver) enables dynamic provisioning

---

### Fargate

**AWS Fargate** is a serverless compute engine for containers. When used with EKS, Fargate lets you run Kubernetes pods **without managing EC2 nodes**.

- You define a **Fargate Profile** that specifies which pods run on Fargate (by namespace or label selector)
- AWS provisions the underlying compute for each pod automatically
- You pay per pod's vCPU and memory, not per node
- Fargate pods cannot use DaemonSets, hostPath volumes, or privileged containers

```bash
# Create a Fargate profile for the "serverless" namespace
eksctl create fargateprofile \
  --cluster my-cluster \
  --name serverless-profile \
  --namespace serverless
```

---

### VPC CNI

The **AWS VPC CNI** (amazon-vpc-cni-k8s) is the default CNI plugin for EKS. It assigns each pod a **real IP address from the VPC subnet** — not a virtual overlay network IP.

This means:
- Pods can communicate directly with other AWS services (RDS, ElastiCache, etc.) without NAT
- Pod IPs are visible in VPC flow logs and security groups
- Each EC2 node can only host as many pods as it has available ENI (Elastic Network Interface) slots — this limits pod density per node

---

### IRSA

**IRSA (IAM Roles for Service Accounts)** is the mechanism EKS uses to grant Kubernetes pods access to AWS services (S3, DynamoDB, SQS, etc.) without storing AWS credentials.

Instead of putting AWS access keys in a Secret, you:
1. Create an IAM role with the required permissions
2. Annotate the Kubernetes ServiceAccount with the IAM role ARN
3. Pods using that ServiceAccount automatically receive temporary AWS credentials via the AWS SDK

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: s3-reader
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/S3ReaderRole
```

> 💡 IRSA is the AWS equivalent of GKE's [Workload Identity](#workload-identity) and AKS's [Azure Workload Identity](#azure-workload-identity).

---

### Persistent Disk

**Google Persistent Disk** is GCP's block storage service, used as the default storage backend for PersistentVolumeClaims on GKE.

- **Standard Persistent Disk (pd-standard)**: HDD-backed, lower cost, good for sequential workloads
- **SSD Persistent Disk (pd-ssd)**: SSD-backed, higher IOPS, good for databases
- **Balanced Persistent Disk (pd-balanced)**: Balance of cost and performance
- **Extreme Persistent Disk (pd-extreme)**: Highest IOPS, for demanding databases

Like EBS, standard Persistent Disks are `ReadWriteOnce`. Google also offers **Filestore** (managed NFS) for `ReadWriteMany` workloads.

---

### VPC-Native Networking

**VPC-native networking** (also called "alias IP" networking) is GKE's default networking mode. Pods receive IP addresses from a secondary IP range on the VPC subnet — not from an overlay network.

Benefits:
- Pod IPs are routable within the VPC without NAT
- Direct connectivity to other GCP services
- Better performance than overlay networks
- Required for GKE Autopilot

---

### Workload Identity

**Workload Identity** is GKE's mechanism for granting Kubernetes pods access to Google Cloud APIs (Cloud Storage, BigQuery, Pub/Sub, etc.) without storing service account keys.

You link a Kubernetes ServiceAccount to a Google Cloud service account:

```bash
# Annotate the Kubernetes ServiceAccount
kubectl annotate serviceaccount my-ksa \
  --namespace production \
  iam.gke.io/gcp-service-account=my-gsa@my-project.iam.gserviceaccount.com

# Allow the Kubernetes SA to impersonate the GCP SA
gcloud iam service-accounts add-iam-policy-binding my-gsa@my-project.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:my-project.svc.id.goog[production/my-ksa]"
```

Pods using the annotated ServiceAccount automatically receive Google Cloud credentials via the metadata server.

---

### ACI

**Azure Container Instances (ACI)** is Azure's serverless container service. When used with AKS as **virtual nodes**, ACI lets you burst workloads to serverless containers instantly — without pre-provisioning VM nodes.

- Virtual nodes appear as a special node in the cluster
- Pods scheduled to virtual nodes run on ACI infrastructure
- Useful for handling sudden traffic spikes without waiting for new VMs to provision
- Limitations: no DaemonSets, no hostPath volumes, limited networking features

---

### Azure CNI

**Azure CNI** is the default CNI plugin for AKS. It assigns pods IP addresses directly from the Azure Virtual Network (VNet) subnet.

- Pods get real VNet IPs — directly accessible from other Azure services
- Requires careful subnet planning — each node reserves a block of IPs, which can exhaust the subnet in large clusters
- **Azure CNI Overlay** (newer) uses an overlay network to avoid IP exhaustion while keeping VNet integration
- **Azure CNI powered by Cilium** adds eBPF-based networking and Network Policy enforcement

---

### Azure Disk

**Azure Disk** is Azure's block storage service, used as the default storage backend for PersistentVolumeClaims on AKS.

- **Standard HDD**: Lowest cost, for dev/test
- **Standard SSD**: Better performance, for general workloads
- **Premium SSD**: High IOPS, for production databases
- **Ultra Disk**: Highest IOPS and throughput, for demanding workloads

Azure Disks are `ReadWriteOnce` — they can only be attached to one node at a time. For shared storage, use [Azure Files](#azure-files).

---

### Azure Files

**Azure Files** is Azure's managed SMB/NFS file share service. It supports `ReadWriteMany` access — multiple pods can mount the same share simultaneously.

- Backed by Azure Storage (Standard or Premium)
- Supports both SMB (Windows-compatible) and NFS protocols
- Useful for shared configuration files, media storage, or legacy applications that expect a shared filesystem

---

### Azure Workload Identity

**Azure Workload Identity** is AKS's mechanism for granting Kubernetes pods access to Azure services (Blob Storage, Key Vault, Service Bus, etc.) without storing credentials.

It uses **federated identity credentials** to link a Kubernetes ServiceAccount to an Azure Managed Identity:

```bash
# Create a managed identity
az identity create --name my-identity --resource-group myRG

# Federate the Kubernetes ServiceAccount with the managed identity
az identity federated-credential create \
  --name my-federated-credential \
  --identity-name my-identity \
  --resource-group myRG \
  --issuer "$(az aks show --name myAKS --resource-group myRG --query oidcIssuerProfile.issuerUrl -o tsv)" \
  --subject "system:serviceaccount:production:my-ksa"
```

Pods using the annotated ServiceAccount automatically receive Azure credentials via the Azure SDK.

> 💡 Azure Workload Identity is the Azure equivalent of AWS [IRSA](#irsa) and GKE [Workload Identity](#workload-identity).

---

> 📌 This is a **reference guide** — you don't need to read it cover to cover. Refer back to it whenever you encounter an unfamiliar term in the tutorial chapters.
>
> 🛠️ Ready to get hands-on? Start with [Chapter 01 - Setup](../01-setup/README.md).
