# Chapter 02 — Deployment: Running Your First Application

In this chapter, we'll deploy a real application to Kubernetes. You'll learn how to write YAML manifests, create a [namespace](../core-concepts/README.md#namespace), deploy an app with a [Deployment](../core-concepts/README.md#deployment), and verify it's running — all using `kubectl`.

---

## Table of Contents

1. [Concepts: YAML & IaC](#1-concepts-yaml--iac)
2. [Set Up a 4-Node Cluster](#2-set-up-a-4-node-cluster)
3. [Create a Namespace](#3-create-a-namespace)
4. [Deploy an Application](#4-deploy-an-application)
5. [Inspect Deployments and Pods](#5-inspect-deployments-and-pods)
6. [Self-Healing in Action](#6-self-healing-in-action)
7. [Debug with Pod Events](#7-debug-with-pod-events)
8. [Test with BusyBox](#8-test-with-busybox)
9. [View Application Logs](#9-view-application-logs)
10. [Clean Up](#10-clean-up)
11. [Scale Up: Add Nodes and Increase Replicas](#11-scale-up-add-nodes-and-increase-replicas)

---

## 1. Concepts: YAML & IaC

### Infrastructure as Code (IaC)

**Infrastructure as Code (IaC)** means defining your infrastructure — servers, networks, deployments — in files that can be version-controlled, reviewed, and applied automatically. Instead of clicking through a UI or running one-off commands, you write a file that describes the desired state, and a tool (like Kubernetes) makes it so.

**GitOps** takes this further: your Git repository becomes the single source of truth. When you push a change to a YAML file, an automated system applies it to the cluster. This gives you:
- A full audit trail of every change
- Easy rollbacks (just revert the commit)
- Consistent, repeatable deployments

In Kubernetes, every resource — namespaces, deployments, services — is defined in YAML files. This is IaC in practice.

---

### YAML Basics

**YAML** (YAML Ain't Markup Language) is a human-readable data serialization language. It's the format Kubernetes uses for all its resource definitions. YAML makes data portable — you can write a deployment file on your laptop and apply it to any Kubernetes cluster in the world.

#### Key syntax rules

```yaml
---                          # Start of a document (optional but conventional)
# This is a comment

# Key-value pairs
name: my-app
version: "1.0.0"
port: 3000

# Nested key-value pairs (indent with 2 spaces)
metadata:
  name: my-deployment
  namespace: development

# Sequence (list) — items start with a dash
containers:
  - name: app
    image: nginx:latest
  - name: sidecar
    image: busybox:latest

# Nested list items with their own key-value pairs
spec:
  containers:
    - name: my-container
      image: my-app:v1
      ports:
        - containerPort: 3000
```

#### Rules to remember
- Use **spaces**, not tabs (YAML is whitespace-sensitive)
- Files use `.yaml` or `.yml` extension
- `---` marks the beginning of a document
- `#` starts a comment
- Indentation creates hierarchy — more indented = nested inside the parent
- Lists use `-` as a bullet

> 💡 **Validate your YAML** before applying it: paste it into [yamlchecker.com](https://yamlchecker.com/) to catch syntax errors.

---

## 2. Set Up a 4-Node Cluster

For this chapter, we'll create a cluster with **1 server (control plane) node and 3 agent (worker) nodes** — 4 nodes total. This lets us see how Kubernetes schedules pods across multiple nodes.

```bash
k3d cluster create mycluster --agents 3
```

**What this does:**
- Creates 1 server node (control plane): `k3d-mycluster-server-0`
- Creates 3 agent nodes (workers): `k3d-mycluster-agent-0`, `agent-1`, `agent-2`
- Automatically configures `kubectl` to connect to this cluster

Verify all 4 nodes are ready:

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                       STATUS   ROLES                  AGE   VERSION
k3d-mycluster-server-0     Ready    control-plane,master   1m    v1.31.x+k3s1
k3d-mycluster-agent-0      Ready    <none>                 1m    v1.31.x+k3s1
k3d-mycluster-agent-1      Ready    <none>                 1m    v1.31.x+k3s1
k3d-mycluster-agent-2      Ready    <none>                 1m    v1.31.x+k3s1
```

> 💡 Agent nodes have no `ROLES` label — they're pure workers. The server node runs the control plane and can also schedule workloads in k3d.

> ⚠️ If you still have `mycluster` from Chapter 01, delete it first:
> ```bash
> k3d cluster delete mycluster
> ```

---

## 3. Create a Namespace

A [**Namespace**](../core-concepts/README.md#namespace) is a virtual partition inside your cluster. We'll create a `development` namespace to isolate our workloads from the system components.

### The YAML file

**`namespace.yaml`**:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

Let's break this down:

| Field | Meaning |
|---|---|
| `apiVersion: v1` | Which Kubernetes API version to use. `v1` is the core API group. |
| `kind: Namespace` | The type of resource we're creating |
| `metadata.name` | The name of the namespace |

### Apply it

```bash
kubectl apply -f namespace.yaml
```

**Output:**
```
namespace/development created
```

### Verify it exists

```bash
kubectl get namespaces
```

You should now see `development` in the list alongside the default system namespaces.

### Delete it (if needed)

```bash
kubectl delete -f namespace.yaml
```

> 💡 `kubectl apply -f` is the idiomatic Kubernetes way to create or update resources. If the resource already exists, it updates it. If it doesn't, it creates it. This is the IaC pattern in action.

---

## 4. Deploy an Application

Now let's deploy an application. We'll use `pod-info-app` — a simple Node.js app that displays information about the pod it's running in (name, namespace, IP address).

### The YAML file

**`deployment.yaml`**:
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

### Anatomy of a Deployment YAML

```
apiVersion: apps/v1          ← Deployments live in the "apps" API group
kind: Deployment
metadata:
  name: pod-info-deployment  ← Name of this Deployment object
  namespace: development     ← Which namespace it belongs to
  labels:
    app: pod-info            ← Labels on the Deployment itself

spec:                        ← The desired state
  replicas: 3                ← Run 3 identical pods
  selector:
    matchLabels:
      app: pod-info          ← The Deployment manages pods with this label

  template:                  ← Blueprint for each pod
    metadata:
      labels:
        app: pod-info        ← Label applied to every pod (must match selector)
    spec:
      containers:
        - name: pod-info-container
          image: kimschles/pod-info-app:latest   ← Container image to pull
          ports:
            - containerPort: 3000               ← Port the app listens on
          env:                                  ← Environment variables
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name      ← Inject pod's own name
```

> 💡 The `selector.matchLabels` and `template.metadata.labels` **must match**. This is how the Deployment knows which pods it owns.

### Apply it

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/pod-info-deployment created
```

---

## 5. Inspect Deployments and Pods

### Check the Deployment

```bash
kubectl get deployments -n development
```

**Example output:**
```
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
pod-info-deployment   3/3     3            3           30s
```

| Column | Meaning |
|---|---|
| `READY` | `3/3` — all 3 desired pods are running and ready |
| `UP-TO-DATE` | Pods updated to the latest desired spec |
| `AVAILABLE` | Pods available to serve traffic |

### Check the Pods

```bash
kubectl get pods -n development
```

**Example output:**
```
NAME                                   READY   STATUS    RESTARTS   AGE
pod-info-deployment-7587d5cc86-6vvjk   1/1     Running   0          45s
pod-info-deployment-7587d5cc86-9xkpt   1/1     Running   0          45s
pod-info-deployment-7587d5cc86-m2r7b   1/1     Running   0          45s
```

Notice the pod names: `pod-info-deployment-` + a random hash. Kubernetes generates unique names for each pod automatically.

> 💡 With 4 nodes in our cluster, Kubernetes will spread these 3 pods across the worker nodes for better availability. You can see which node each pod is on with `kubectl get pods -n development -o wide`.

---

## 6. Self-Healing in Action

One of Kubernetes' most powerful features is **self-healing**: if a pod dies, the Deployment automatically creates a replacement to maintain the desired replica count.

Let's see it in action. First, grab a pod name:

```bash
kubectl get pods -n development
```

Now delete one of the pods:

```bash
kubectl delete pod pod-info-deployment-7587d5cc86-6vvjk -n development
```

**Output:**
```
pod "pod-info-deployment-7587d5cc86-6vvjk" deleted
```

Immediately check the pod list again:

```bash
kubectl get pods -n development
```

**Example output:**
```
NAME                                   READY   STATUS              RESTARTS   AGE
pod-info-deployment-7587d5cc86-9xkpt   1/1     Running             0          2m
pod-info-deployment-7587d5cc86-m2r7b   1/1     Running             0          2m
pod-info-deployment-7587d5cc86-tn8qw   0/1     ContainerCreating   0          2s   ← NEW
```

The Deployment detected that only 2 of the desired 3 pods were running and immediately scheduled a new one. Within seconds, you'll have 3 running pods again.

> 💡 This is why you should **never manually manage individual pods** in production. Always use a Deployment — it ensures your desired state is always maintained.

---

## 7. Debug with Pod Events

When a pod isn't behaving as expected, the first place to look is its **event log**. The `kubectl describe` command shows detailed information about a pod, including recent events at the bottom.

```bash
kubectl describe pod pod-info-deployment-7587d5cc86-9xkpt -n development
```

**Example output (truncated):**
```
Name:             pod-info-deployment-7587d5cc86-9xkpt
Namespace:        development
Node:             k3d-mycluster-agent-1/172.x.x.x
Status:           Running
IP:               10.244.x.x
...
Containers:
  pod-info-container:
    Image:          kimschles/pod-info-app:latest
    Port:           3000/TCP
    State:          Running
...
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  3m    default-scheduler  Successfully assigned development/pod-info-deployment-... to k3d-mycluster-agent-1
  Normal  Pulling    3m    kubelet            Pulling image "kimschles/pod-info-app:latest"
  Normal  Pulled     2m    kubelet            Successfully pulled image
  Normal  Created    2m    kubelet            Created container pod-info-container
  Normal  Started    2m    kubelet            Started container pod-info-container
```

**The Events section** (at the bottom) is your best debugging tool. Common things to look for:
- `Failed to pull image` → wrong image name or no internet access
- `CrashLoopBackOff` → the container keeps crashing; check your app logs
- `Insufficient memory/cpu` → the node doesn't have enough resources
- `Pending` with no events → no node has enough capacity to schedule the pod

---

## 8. Test with BusyBox

How do we verify our application is actually working inside the cluster? We can use **BusyBox** — a tiny Linux image that contains a collection of common Unix utilities (`wget`, `curl`, `ping`, etc.).

We'll deploy a BusyBox pod in the `default` namespace and use it to make HTTP requests to our `pod-info-app` pods in the `development` namespace.

### Deploy BusyBox

**`busybox.yaml`**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: busybox
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: busybox
  template:
    metadata:
      labels:
        app: busybox
    spec:
      containers:
        - name: busybox
          image: busybox:latest
          command: ["sleep", "3600"]
```

> 💡 We use `command: ["sleep", "3600"]` to keep the container running. Without it, BusyBox would exit immediately (it has no default long-running process).

```bash
kubectl apply -f busybox.yaml
kubectl get pods
```

**Output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
busybox-74b7c48b46-wcssp   1/1     Running   0          15s
```

### Find your app pod's IP address

```bash
kubectl get pods -n development -o wide
```

**Example output:**
```
NAME                                   READY   STATUS    RESTARTS   AGE   IP           NODE
pod-info-deployment-7587d5cc86-9xkpt   1/1     Running   0          5m    10.244.0.4   k3d-mycluster-agent-0
pod-info-deployment-7587d5cc86-m2r7b   1/1     Running   0          5m    10.244.1.3   k3d-mycluster-agent-1
pod-info-deployment-7587d5cc86-tn8qw   1/1     Running   0          3m    10.244.2.5   k3d-mycluster-agent-2
```

The `-o wide` flag shows extra columns including the pod's IP address and which node it's running on.

### Exec into BusyBox

```bash
kubectl exec -it busybox-74b7c48b46-wcssp -- /bin/sh
```

**What this does:**
- `kubectl exec` — run a command inside a running container
- `-it` — interactive terminal (like SSH into the container)
- `busybox-74b7c48b46-wcssp` — the pod name
- `--` — separator between kubectl args and the command
- `/bin/sh` — the shell to open

You'll get a shell prompt inside the BusyBox container:
```
/ #
```

### Make an HTTP request to your app

```sh
wget 10.244.0.4:3000
cat index.html
```

**Example output:**
```html
<html>
  <body>
    <h1>Pod Info</h1>
    <p>Pod Name: pod-info-deployment-7587d5cc86-9xkpt</p>
    <p>Pod Namespace: development</p>
    <p>Pod IP: 10.244.0.4</p>
  </body>
</html>
```

Your application is running and responding to HTTP requests inside the cluster! Type `exit` to leave the BusyBox shell.

> 💡 We're connecting directly to the pod's IP here for testing purposes. In production, you'd use a [Service](../core-concepts/README.md#service) to get a stable endpoint — we'll cover that in the next chapter.

---

## 9. View Application Logs

To see what your application is printing to stdout/stderr, use `kubectl logs`:

```bash
kubectl logs pod-info-deployment-7587d5cc86-6vvjk -n development
```

**Example output:**
```
Server running on port 3000
GET / 200 - 2ms
GET / 200 - 1ms
```

This is equivalent to running `docker logs <container-id>` — it streams the container's stdout.

**Useful flags:**

```bash
# Follow logs in real time (like tail -f)
kubectl logs -f pod-info-deployment-7587d5cc86-6vvjk -n development

# Show the last 50 lines
kubectl logs --tail=50 pod-info-deployment-7587d5cc86-6vvjk -n development

# Show logs from all pods in the deployment (using label selector)
kubectl logs -l app=pod-info -n development
```

---

## 11. Scale Up: Add Nodes and Increase Replicas

Now that you're comfortable with the basics, let's scale up the cluster and the deployment to handle more load.

### Add 4 More Agent Nodes

You can add nodes to a running k3d cluster with the `k3d node create` command. The name you provide becomes the **prefix** for the new node containers — it must not conflict with any existing node names in the cluster.

```bash
k3d node create mycluster-extra --cluster mycluster --role agent --replicas 4
```

**What this does:**
- Creates 4 new agent (worker) nodes and joins them to `mycluster`
- The new nodes will be named `k3d-mycluster-extra-0` through `k3d-mycluster-extra-3`

> ⚠️ **Avoid naming conflicts**: k3d derives container names from the prefix you give. If you use a prefix that matches existing nodes (e.g., `mycluster-agent` when `k3d-mycluster-agent-0` already exists), Docker will refuse to create the container. Use a unique prefix like `mycluster-extra` or `mycluster-worker`.

Verify all 8 nodes are ready (1 server + 3 original agents + 4 new agents):

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                       STATUS   ROLES                  AGE   VERSION
k3d-mycluster-server-0     Ready    control-plane,master   10m   v1.31.x+k3s1
k3d-mycluster-agent-0      Ready    <none>                 10m   v1.31.x+k3s1
k3d-mycluster-agent-1      Ready    <none>                 10m   v1.31.x+k3s1
k3d-mycluster-agent-2      Ready    <none>                 10m   v1.31.x+k3s1
k3d-mycluster-extra-0      Ready    <none>                 30s   v1.31.x+k3s1
k3d-mycluster-extra-1      Ready    <none>                 30s   v1.31.x+k3s1
k3d-mycluster-extra-2      Ready    <none>                 30s   v1.31.x+k3s1
k3d-mycluster-extra-3      Ready    <none>                 30s   v1.31.x+k3s1
```

### Scale the Deployment to 16 Replicas

With more nodes available, we can run more pods. Update `deployment.yaml` to set `replicas: 16`:

**`deployment.yaml`** (updated `spec.replicas`):
```yaml
spec:
  replicas: 16
```

Apply the change:

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/pod-info-deployment configured
```

Watch the pods roll out across all 7 worker nodes:

```bash
kubectl get pods -n development -o wide
```

**Example output:**
```
NAME                                   READY   STATUS    RESTARTS   AGE   IP            NODE
pod-info-deployment-7587d5cc86-2bkqp   1/1     Running   0          20s   10.244.3.2    k3d-mycluster-agent-3
pod-info-deployment-7587d5cc86-4fxnm   1/1     Running   0          20s   10.244.4.3    k3d-mycluster-agent-4
pod-info-deployment-7587d5cc86-6vvjk   1/1     Running   0          8m    10.244.0.4    k3d-mycluster-agent-0
pod-info-deployment-7587d5cc86-7hpqr   1/1     Running   0          20s   10.244.5.2    k3d-mycluster-agent-5
pod-info-deployment-7587d5cc86-9xkpt   1/1     Running   0          8m    10.244.1.3    k3d-mycluster-agent-1
pod-info-deployment-7587d5cc86-b2wlz   1/1     Running   0          20s   10.244.6.4    k3d-mycluster-agent-6
...
```

Confirm the deployment shows 16/16 ready:

```bash
kubectl get deployments -n development
```

**Expected output:**
```
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
pod-info-deployment   16/16   16           16          10m
```

> 💡 Kubernetes automatically spreads the 16 pods across all available worker nodes using its default scheduling strategy. No manual placement needed — the scheduler handles it.

---

## 10. Clean Up

When you're done with this chapter, stop and delete the cluster so the next chapter starts fresh:

```bash
k3d cluster stop mycluster
k3d cluster delete mycluster
```

This removes all nodes, pods, namespaces, and deployments in one shot — no need to delete individual resources first.

> 💡 Each chapter in this tutorial creates its own cluster from scratch. Deleting the cluster at the end of each chapter ensures you start the next one with a clean slate and no leftover resources.

---

## Summary

In this chapter, you:
- ✅ Learned YAML syntax and why it's used for IaC and GitOps
- ✅ Created a 4-node k3d cluster (1 server + 3 agents)
- ✅ Created a `development` namespace to isolate workloads
- ✅ Wrote and applied a Deployment YAML to run 3 replicas of an app
- ✅ Inspected deployments and pods with `kubectl get` and `kubectl describe`
- ✅ Witnessed Kubernetes self-healing by deleting a pod and watching it recover
- ✅ Used BusyBox to test your app from inside the cluster
- ✅ Viewed application logs with `kubectl logs`
- ✅ Scaled the cluster from 4 to 8 nodes by adding 4 more agent nodes
- ✅ Scaled the deployment from 3 to 16 replicas across all worker nodes

---

## Next Steps

- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Review [Deployments](../core-concepts/README.md#deployment), [Namespaces](../core-concepts/README.md#namespace), and [Pods](../core-concepts/README.md#pod)
- ⏭️ **Next Chapter**: [Chapter 03 — Services and Beyond](../03-services-and-beyond/README.md)
