# Chapter 07 — Deploy a Custom App

In this chapter, you'll go through the full end-to-end workflow of deploying a **real application you built yourself** into Kubernetes. Instead of using a pre-built image from Docker Hub, you'll:

1. Clone a real GitHub repository
2. Write a `Dockerfile` for one of its services
3. Build the Docker image locally
4. Import that image into your k3d cluster
5. Deploy it with a `Deployment`, expose it with a `Service` and an `Ingress`, and hit the live API

The app we'll deploy is the **FastAPI service** from [audoir/ts-python-api-tutorial](https://github.com/audoir/ts-python-api-tutorial) — a simple CRUD REST API written in Python with auto-generated Swagger documentation.

---

## Table of Contents

1. [Set Up the Cluster](#1-set-up-the-cluster)
2. [Clone the Repository](#2-clone-the-repository)
3. [Write a Dockerfile](#3-write-a-dockerfile)
4. [Build the Docker Image](#4-build-the-docker-image)
5. [Import the Image into the Cluster](#5-import-the-image-into-the-cluster)
6. [Deploy the Application](#6-deploy-the-application)
7. [Expose the App with a Service and Ingress](#7-expose-the-app-with-a-service-and-ingress)
8. [Verify the Deployment](#8-verify-the-deployment)
9. [Clean Up](#9-clean-up)
10. [How This Works in the Cloud](#10-how-this-works-in-the-cloud)

---

## 1. Set Up the Cluster

Create a fresh k3d cluster with a port mapping so traffic from your machine reaches the cluster's built-in load balancer (same pattern as Chapter 03):

```bash
k3d cluster create mycluster --agents 2 -p "8080:80@loadbalancer"
```

**What this does:**
- Creates a cluster with 1 server node and 2 agent (worker) nodes
- Maps port `8080` on your computer to port `80` inside the cluster
- k3d comes with [Traefik](https://traefik.io/) pre-installed as the ingress controller

Verify the nodes are ready:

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

## 2. Clone the Repository

Clone the tutorial repo and navigate into the FastAPI sub-project:

```bash
git clone https://github.com/audoir/ts-python-api-tutorial.git
cd ts-python-api-tutorial/fastapi-api
```

Take a moment to look at the files:

```bash
ls
```

**Output:**
```
.gitignore  .python-version  README.md  main.py  pyproject.toml  uv.lock
```

The key file is **`main.py`** — it defines a FastAPI CRUD REST API with the following endpoints:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/items` | List all items |
| `GET` | `/api/items/{id}` | Get a single item by ID |
| `POST` | `/api/items` | Create a new item |
| `PUT` | `/api/items/{id}` | Update an item |
| `DELETE` | `/api/items/{id}` | Delete an item |

The app runs on port **3004** and also serves auto-generated API docs at `/docs` (Swagger UI) and `/redoc`.

> 📖 You can view the source at [fastapi-api/main.py](https://github.com/audoir/ts-python-api-tutorial/blob/main/fastapi-api/main.py).

---

## 3. Write a Dockerfile

The repository doesn't include a `Dockerfile` — we need to write one. This is the typical real-world scenario: you have source code, and it's your job to containerize it.

The FastAPI app uses [UV](https://docs.astral.sh/uv/) to manage its Python dependencies (declared in `pyproject.toml`). Our Dockerfile will:

1. Start from an official Python base image
2. Install UV
3. Copy the project files
4. Install the dependencies with `uv sync`
5. Run the app with `uvicorn`

Create the file inside `ts-python-api-tutorial/fastapi-api/`:

**`Dockerfile`:**
```dockerfile
FROM python:3.12-slim

# Install UV (the Python package manager used by this project)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

WORKDIR /app

# Copy dependency files first to leverage Docker layer caching
COPY pyproject.toml uv.lock ./

# Install dependencies into the system Python (no virtual environment needed in a container)
RUN uv sync --frozen --no-dev --no-editable

# Copy the application source code
COPY main.py ./

EXPOSE 3004

# Run the app with uvicorn
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3004"]
```

> 💡 **Why `uv sync --frozen`?**
> The `--frozen` flag tells UV to use the exact package versions recorded in `uv.lock` rather than resolving them fresh. This makes builds reproducible — the same `uv.lock` always produces the same environment.
>
> **Why `--no-dev`?**
> Skips any dev-only dependencies (linters, test runners, etc.) to keep the image small.

---

## 4. Build the Docker Image

From inside the `fastapi-api/` directory, build the image and tag it as `ts-python-api:latest`:

```bash
docker build -t ts-python-api:latest .
```

**Example output:**
```
[+] Building 12.3s (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => [internal] load metadata for docker.io/library/python:3.12-slim
 => CACHED [1/5] FROM docker.io/library/python:3.12-slim
 => COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
 => [2/5] WORKDIR /app
 => [3/5] COPY pyproject.toml uv.lock ./
 => [4/5] RUN uv sync --frozen --no-dev --no-editable
 => [5/5] COPY main.py ./
 => exporting to image
 => => naming to docker.io/library/ts-python-api:latest
```

Verify the image was built:

```bash
docker images ts-python-api
```

**Output:**
```
REPOSITORY       TAG       IMAGE ID       CREATED          SIZE
ts-python-api    latest    a1b2c3d4e5f6   10 seconds ago   185MB
```

### Test the image locally (optional)

Before deploying to Kubernetes, it's a good idea to verify the container starts correctly:

```bash
docker run --rm -p 3004:3004 ts-python-api:latest
```

In a separate terminal, send a quick request:

```bash
curl http://localhost:3004/api/items
```

**Output:**
```json
[]
```

The empty array is correct — we haven't created any items yet. Stop the container with `Ctrl-C`.

---

## 5. Import the Image into the Cluster

This is the step that often trips people up when working with local images and k3d.

When k3d creates a cluster, each node runs as a Docker container. The **container runtime inside those nodes** (containerd) is completely separate from your local Docker daemon. A locally built Docker image lives in your machine's Docker daemon — the cluster nodes cannot see it unless you explicitly push it in.

k3d provides the `k3d image import` command for exactly this:

```bash
k3d image import ts-python-api:latest -c mycluster
```

**Output:**
```
INFO[0000] Importing image(s) into cluster 'mycluster'
INFO[0000] Starting new tools node...
INFO[0001] Starting node 'k3d-mycluster-tools'
INFO[0004] Importing image 'ts-python-api:latest' into all nodes of cluster 'mycluster'
INFO[0010] Removing tools node...
INFO[0010] Successfully imported image(s)
```

> 💡 **What `k3d image import` does:**
> It saves the image from your local Docker daemon to a `.tar` archive, then loads that archive into containerd on every node in the cluster using `ctr images import`. After this, every node has the image cached locally and can start containers from it without pulling from any registry.
>
> This is why we set `imagePullPolicy: Never` in the deployment YAML — it tells Kubernetes "don't try to pull this from Docker Hub; it's already on the nodes."

---


## 6. Deploy the Application

Now apply the deployment. The manifest references the image we just imported and sets `imagePullPolicy: Never` to prevent Kubernetes from attempting a remote pull.

**`deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ts-python-api-deployment
  namespace: development
  labels:
    app: ts-python-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ts-python-api
  template:
    metadata:
      labels:
        app: ts-python-api
    spec:
      containers:
        - name: fastapi-container
          image: ts-python-api:latest
          imagePullPolicy: Never
          ports:
            - containerPort: 3004
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

> ⚠️ **`imagePullPolicy: Never` is required here.** Without it, Kubernetes defaults to `Always` (or `IfNotPresent`) and will try to pull `ts-python-api:latest` from Docker Hub — which doesn't exist there and will fail with `ErrImagePull`.

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/ts-python-api-deployment created
```

Verify the pods come up:

```bash
kubectl get pods -n development
```

**Expected output:**
```
NAME                                        READY   STATUS    RESTARTS   AGE
ts-python-api-deployment-7d8f9b6c4-k2xpq   1/1     Running   0          20s
ts-python-api-deployment-7d8f9b6c4-n8rtz   1/1     Running   0          20s
```

If a pod shows `ErrImagePull` or `ImagePullBackOff`, the most likely cause is that the image wasn't imported successfully. Re-run the `k3d image import` command and then delete the failing pods so they get recreated:

```bash
kubectl delete pods -n development --all
```

---

## 7. Expose the App with a Service and Ingress

The pods are running, but they're only reachable from inside the cluster. We'll use the same two-layer approach from Chapter 03:

```
Browser (localhost:8080)
        │
        ▼
┌───────────────────────┐
│  k3d load balancer    │  ← Docker container proxying your port 8080 into the cluster
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│  Traefik Ingress      │  ← reads your Ingress rules and routes to the right Service
│  Controller (pod)     │
└──────────┬────────────┘
           │
      ┌────┴────┐
      ▼         ▼
    Pod        Pod          ← FastAPI containers listening on port 3004
```

### The Service YAML

**`service.yaml`:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ts-python-api-service
  namespace: development
spec:
  type: ClusterIP
  selector:
    app: ts-python-api
  ports:
    - port: 80
      targetPort: 3004
```

| Field | Meaning |
|---|---|
| `type: ClusterIP` | Only reachable inside the cluster — the Ingress routes external traffic to it |
| `selector.app: ts-python-api` | Matches pods with this label from the deployment |
| `port: 80` | Port the service listens on inside the cluster |
| `targetPort: 3004` | Port the FastAPI app actually listens on inside the container |

### The Ingress YAML

**`ingress.yaml`:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ts-python-api-ingress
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
            name: ts-python-api-service
            port:
              number: 80
```

### Apply both resources

```bash
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

**Output:**
```
service/ts-python-api-service created
ingress.networking.k8s.io/ts-python-api-ingress created
```

Confirm they're ready:

```bash
kubectl get services -n development
kubectl get ingress -n development
```

**Example output:**
```
NAME                    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
ts-python-api-service   ClusterIP   10.43.201.87    <none>        80/TCP    10s

NAME                    CLASS     HOSTS   ADDRESS      PORTS   AGE
ts-python-api-ingress   traefik   *       172.18.0.3   80      10s
```

---


## 8. Verify the Deployment

> ⚠️ **Heads up — load balancing + in-memory state**
>
> The deployment runs **2 replicas**, and Traefik load-balances requests across both pods. Because this API stores items in a plain Python dictionary inside each pod's memory, each pod has its own completely independent copy of the data — there is no shared database.
>
> This means if you `POST` an item and it lands on pod A, a subsequent `GET` that Traefik routes to pod B will return `[]` — the item genuinely doesn't exist on pod B. This is not a bug; it's the expected behaviour of in-memory state in a replicated deployment.
>
> **To keep the tutorial commands predictable**, scale down to 1 replica before running the steps below:
>
> ```bash
> kubectl scale deployment ts-python-api-deployment -n development --replicas=1
> ```
>
> Once you're done experimenting, scale back up to see the real load-balancing behaviour:
>
> ```bash
> kubectl scale deployment ts-python-api-deployment -n development --replicas=2
> ```

### Hit the API

```bash
curl http://localhost:8080/api/items
```

**Output:**
```json
[]
```

### Create an item

```bash
curl -X POST http://localhost:8080/api/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Widget", "description": "A reusable widget"}'
```

**Output:**
```json
{"id":1,"name":"Widget","description":"A reusable widget"}
```

### List all items

```bash
curl http://localhost:8080/api/items
```

**Output:**
```json
[{"id":1,"name":"Widget","description":"A reusable widget"}]
```

### Get a single item

```bash
curl http://localhost:8080/api/items/1
```

**Output:**
```json
{"id":1,"name":"Widget","description":"A reusable widget"}
```

### Update an item

```bash
curl -X PUT http://localhost:8080/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"description": "An updated widget"}'
```

**Output:**
```json
{"id":1,"name":"Widget","description":"An updated widget"}
```

### Delete an item

```bash
curl -X DELETE http://localhost:8080/api/items/1
```

**Output:**
```json
{"message":"Item 1 deleted"}
```

### Explore the Swagger UI

FastAPI automatically generates interactive API documentation. Open the following URL in your browser:

```
http://localhost:8080/docs
```

You'll see the full Swagger UI where you can read about each endpoint, see the request/response schemas, and make live API calls right from the browser — no `curl` needed.

For the alternative ReDoc interface:

```
http://localhost:8080/redoc
```

> 💡 **Why this matters in production**: In-memory state works fine for a single-replica service, but it breaks down the moment you scale. The standard fix is to move state out of the application process entirely — into a shared database like PostgreSQL or a cache like Redis — so every pod reads and writes to the same source of truth. Chapter 05 shows a PostgreSQL deployment as a concrete example: [Chapter 05 - Advanced Topics](../05-advanced-topics/README.md).

---

## 9. Clean Up

### Delete the Kubernetes resources

```bash
kubectl delete -f ingress.yaml
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f namespace.yaml
```

> 💡 Deleting the namespace will cascade-delete everything inside it (pods, services, deployments, ingresses). You can also just run `kubectl delete -f namespace.yaml` to achieve the same result in one command.

### Delete the cluster

```bash
k3d cluster delete mycluster
```

**Output:**
```
INFO[0000] Deleting cluster 'mycluster'
INFO[0001] Deleted cluster 'mycluster'!
```

### (Optional) Remove the local Docker image and cloned repo

```bash
docker rmi ts-python-api:latest
rm -rf ts-python-api-tutorial/
```

---

## 10. How This Works in the Cloud

Everything you did in this chapter — the `Dockerfile`, the `Deployment`, `Service`, and `Ingress` YAML — transfers directly to a cloud cluster like EKS, GKE, or AKS. The **only part that changes** is how the image gets onto the nodes.

### What's different: the image delivery pipeline

In k3d you used two workarounds specific to a local cluster:

| Step | k3d (this chapter) | Cloud cluster (EKS / GKE / AKS) |
|---|---|---|
| Store the image | Local Docker daemon | Container registry (ECR, Artifact Registry, ACR) |
| Deliver it to nodes | `k3d image import` | Nodes pull from the registry automatically |
| `imagePullPolicy` | `Never` | `IfNotPresent` or `Always` (default) |

In the cloud, nodes are real VMs with their own network access. When a pod is scheduled, the kubelet on that node reaches out to the registry, authenticates, pulls the image, and caches it — no manual import needed.

### The cloud workflow

Replace steps 4 and 5 from this chapter with the following:

#### 1. Create a private registry

Each cloud provider has a managed container registry:

```bash
# AWS — Elastic Container Registry (ECR)
aws ecr create-repository --repository-name ts-python-api --region us-east-1

# GCP — Artifact Registry
gcloud artifacts repositories create ts-python-api \
  --repository-format=docker --location=us-central1

# Azure — Azure Container Registry (ACR)
az acr create --resource-group myResourceGroup \
  --name myregistry --sku Basic
```

#### 2. Build and push the image

Tag the image with the registry address and push it:

```bash
# AWS ECR
docker build -t 123456789.dkr.ecr.us-east-1.amazonaws.com/ts-python-api:latest .
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/ts-python-api:latest

# GCP Artifact Registry
docker build -t us-central1-docker.pkg.dev/my-project/ts-python-api/ts-python-api:latest .
gcloud auth configure-docker us-central1-docker.pkg.dev
docker push us-central1-docker.pkg.dev/my-project/ts-python-api/ts-python-api:latest

# Azure ACR
docker build -t myregistry.azurecr.io/ts-python-api:latest .
az acr login --name myregistry
docker push myregistry.azurecr.io/ts-python-api:latest
```

#### 3. Update the deployment manifest

Change `image` to the registry URL and remove `imagePullPolicy: Never`:

```yaml
# Before (k3d)
image: ts-python-api:latest
imagePullPolicy: Never

# After (cloud — using ECR as an example)
image: 123456789.dkr.ecr.us-east-1.amazonaws.com/ts-python-api:latest
# imagePullPolicy defaults to IfNotPresent — nodes pull from ECR automatically
```

Everything else in the manifest — the `Deployment` structure, `Service`, `Ingress`, resource limits, labels, namespace — stays exactly the same.

### What the cloud provides instead of k3d's workarounds

| k3d mechanism | What replaces it in the cloud |
|---|---|
| `k3d image import` | Kubelet pulls from the registry automatically when a pod is scheduled |
| `imagePullPolicy: Never` | Removed — nodes have real internet/VPC access to the registry |
| Traefik (bundled with k3d) | A cloud load balancer + ingress controller you provision (ALB on EKS, Cloud Load Balancer on GKE, App Gateway on AKS) — or a self-managed Traefik/nginx-ingress installed via Helm |
| Port mapping `-p 8080:80@loadbalancer` | A real public IP assigned to a `LoadBalancer` service or cloud ingress |

### Registry authentication

Cloud clusters need permission to pull from your private registry. Each provider has a native way to grant this without storing credentials in your YAML:

| Provider | Mechanism |
|---|---|
| **EKS** | Attach an ECR pull policy to the node IAM role — nodes can pull from ECR in the same account automatically |
| **GKE** | Artifact Registry is accessible by default to GKE nodes in the same project via the Compute Engine service account |
| **AKS** | Run `az aks update --attach-acr myregistry` to grant the cluster's managed identity pull access to ACR |

This is the same principle as `imagePullPolicy: Never` in reverse — instead of telling Kubernetes "don't pull", you're configuring the nodes so that when they do pull, they have the credentials to succeed.

### The Ingress in the cloud

The `ingress.yaml` from this chapter works as-is on any cluster that has Traefik or nginx-ingress installed. On cloud clusters you typically install an ingress controller via Helm first, then your existing Ingress resource is picked up automatically:

```bash
# Install nginx-ingress on any cloud cluster
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx
```

Cloud providers also offer their own native ingress controllers (AWS Load Balancer Controller, GKE's built-in Ingress, Azure Application Gateway Ingress Controller) that provision a real cloud load balancer directly from an `Ingress` resource. The Ingress YAML remains the same — the controller behind it changes.

> 💡 See [Chapter 06 - Kubernetes in Production](../06-kubernetes-in-production/README.md) for a full breakdown of EKS, GKE, and AKS — including how load balancers, storage, and IAM work on each platform.

---

## Summary

In this chapter, you went through the complete workflow for deploying your own application to Kubernetes:

- ✅ Cloned a real GitHub repository ([audoir/ts-python-api-tutorial](https://github.com/audoir/ts-python-api-tutorial))
- ✅ Wrote a `Dockerfile` for the FastAPI sub-project from scratch
- ✅ Built the Docker image locally with `docker build`
- ✅ Imported the local image into the k3d cluster with `k3d image import` (because local images are invisible to the cluster's container runtime without this step)
- ✅ Deployed the application with `imagePullPolicy: Never` so Kubernetes uses the locally imported image
- ✅ Exposed the app externally with a `ClusterIP` Service and a Traefik `Ingress`
- ✅ Exercised the full CRUD API with `curl` and explored the auto-generated Swagger UI at `/docs`
- ✅ Cleaned up all resources and deleted the cluster
- ✅ Understood how the k3d-specific steps (`k3d image import`, `imagePullPolicy: Never`) map to the real cloud workflow: push to a container registry (ECR, Artifact Registry, ACR) and let nodes pull automatically

---

## Next Steps

- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Review [Deployments](../core-concepts/README.md#deployment), [Services](../core-concepts/README.md#service), and [Ingress](../core-concepts/README.md#ingress)
- ⏭️ **Previous Chapter**: [Chapter 06 - Kubernetes in Production](../06-kubernetes-in-production/README.md)

