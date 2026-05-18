# Chapter 05 — Advanced Topics

In this chapter, we'll explore several advanced Kubernetes topics by running real commands against a k3d cluster. We'll cover different ways to manage pods, persistent storage, security hardening, logging and monitoring with Prometheus and Grafana, and automatic scaling with the Horizontal Pod Autoscaler.

---

## Table of Contents

1. [Set Up the Cluster](#1-set-up-the-cluster)
2. [Ways to Manage Pods](#2-ways-to-manage-pods)
   - [Deployment: Rolling Updates](#deployment-rolling-updates)
   - [DaemonSet: One Pod Per Node](#daemonset-one-pod-per-node)
   - [Job: Run to Completion](#job-run-to-completion)
3. [Persistent Volumes](#3-persistent-volumes)
4. [Kubernetes Security](#4-kubernetes-security)
   - [Security Context in Action](#security-context-in-action)
   - [Scanning with Snyk](#scanning-with-snyk)
5. [Logging and Monitoring with Prometheus and Grafana](#5-logging-and-monitoring-with-prometheus-and-grafana)
6. [Horizontal Pod Autoscaler (HPA)](#6-horizontal-pod-autoscaler-hpa)
7. [Clean Up](#7-clean-up)

---

## 1. Set Up the Cluster

Create a k3d cluster with 2 agent nodes and a port mapping so we can reach services from our browser:

```bash
k3d cluster create mycluster --agents 2 -p "8080:80@loadbalancer"
```

**What this does:**
- Creates a cluster with 1 server node and 2 agent (worker) nodes
- Maps port `8080` on your computer to port `80` on the k3d load balancer

Verify all nodes are ready:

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

Create a namespace for this chapter:

```bash
kubectl create namespace advanced
```

**Output:**
```
namespace/advanced created
```

---

## 2. Ways to Manage Pods

Kubernetes provides several different controllers for managing pods. Each is designed for a specific use case. In this section we'll run all three hands-on.

### Deployment: Rolling Updates

You've used [Deployments](../core-concepts/README.md#deployment) in every chapter so far. Here we'll focus on the **rolling update** strategy — how Kubernetes replaces pods one at a time with zero downtime.

#### Deploy version 1

**`deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pod-info-deployment
  namespace: advanced
  labels:
    app: pod-info
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pod-info
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1   # At most 1 pod can be unavailable during an update
      maxSurge: 1         # At most 1 extra pod can be created during an update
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
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "250m"
```

```bash
kubectl apply -f deployment.yaml
```

**Output:**
```
deployment.apps/pod-info-deployment created
```

Watch the rollout:

```bash
kubectl rollout status deployment/pod-info-deployment -n advanced
```

**Output:**
```
deployment "pod-info-deployment" successfully rolled out
```

Check the pods:

```bash
kubectl get pods -n advanced
```

**Expected output:**
```
NAME                                   READY   STATUS    RESTARTS   AGE
pod-info-deployment-7587d5cc86-4xkqp   1/1     Running   0          30s
pod-info-deployment-7587d5cc86-9bwlz   1/1     Running   0          30s
pod-info-deployment-7587d5cc86-m2r7b   1/1     Running   0          30s
```

#### Trigger a rolling update

Update the image tag to simulate deploying a new version. Open `deployment.yaml` and change the image line:

```yaml
image: kimschles/pod-info-app:0.0.5
```

Apply the change:

```bash
kubectl apply -f deployment.yaml
```

Watch the rolling update happen in real time — open a second terminal and run:

```bash
kubectl get pods -n advanced --watch
```

**Example output (while update is in progress):**
```
NAME                                   READY   STATUS              RESTARTS   AGE
pod-info-deployment-7587d5cc86-4xkqp   1/1     Running             0          2m
pod-info-deployment-7587d5cc86-9bwlz   1/1     Running             0          2m
pod-info-deployment-7587d5cc86-m2r7b   1/1     Terminating         0          2m
pod-info-deployment-84c9b7d6f5-xk2pq   1/1     Running             0          5s
pod-info-deployment-84c9b7d6f5-vn4lm   0/1     ContainerCreating   0          1s
```

Kubernetes replaces pods one at a time — at no point are all 3 pods unavailable. Check the rollout history:

```bash
kubectl rollout history deployment/pod-info-deployment -n advanced
```

**Output:**
```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Roll back to the previous version:

```bash
kubectl rollout undo deployment/pod-info-deployment -n advanced
```

**Output:**
```
deployment.apps/pod-info-deployment rolled back
```

---

### DaemonSet: One Pod Per Node

A [**DaemonSet**](../core-concepts/README.md#daemonset) ensures that exactly **one copy of a pod runs on every node**. We'll deploy a simple log collector that mounts each node's `/var/log` directory.

**`daemonset.yaml`:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: advanced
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
          image: busybox:latest
          command: ["sh", "-c", "while true; do echo 'Collecting logs from node'; sleep 30; done"]
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
          resources:
            requests:
              memory: "16Mi"
              cpu: "10m"
            limits:
              memory: "32Mi"
              cpu: "50m"
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

```bash
kubectl apply -f daemonset.yaml
```

**Output:**
```
daemonset.apps/log-collector created
```

Check the DaemonSet status:

```bash
kubectl get daemonset -n advanced
```

**Expected output:**
```
NAME            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
log-collector   3         3         3       3            3           <none>          20s
```

`DESIRED: 3` — one pod per node (1 server + 2 agents = 3 nodes).

Verify one pod is running on each node:

```bash
kubectl get pods -n advanced -l app=log-collector -o wide
```

**Expected output:**
```
NAME                  READY   STATUS    RESTARTS   AGE   NODE
log-collector-4xkqp   1/1     Running   0          30s   k3d-mycluster-server-0
log-collector-9bwlz   1/1     Running   0          30s   k3d-mycluster-agent-0
log-collector-m2r7b   1/1     Running   0          30s   k3d-mycluster-agent-1
```

The `-o wide` flag shows which node each pod is running on. Each node has exactly one `log-collector` pod.

View the logs from one of the pods:

```bash
kubectl logs -l app=log-collector -n advanced
```

**Output:**
```
Collecting logs from node
Collecting logs from node
```

> 💡 In production, you'd replace the `busybox` image with a real log shipper like [Fluent Bit](https://fluentbit.io/) that forwards logs to a central logging system.

---

### Job: Run to Completion

A [**Job**](../core-concepts/README.md#job--cronjob) creates pods that run until a task completes successfully. We'll run a simple computation job.

**`job.yaml`:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calculator
  namespace: advanced
spec:
  completions: 1
  backoffLimit: 3
  ttlSecondsAfterFinished: 120   # Auto-delete 2 minutes after completion
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: pi
          image: perl:5.34
          command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(100)"]
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

```bash
kubectl apply -f job.yaml
```

**Output:**
```
job.batch/pi-calculator created
```

Watch the job run:

```bash
kubectl get jobs -n advanced --watch
```

**Expected output:**
```
NAME           COMPLETIONS   DURATION   AGE
pi-calculator  0/1           5s         5s
pi-calculator  1/1           12s        12s
```

Once `COMPLETIONS` shows `1/1`, the job is done. Check the pod:

```bash
kubectl get pods -n advanced -l job-name=pi-calculator
```

**Expected output:**
```
NAME                  READY   STATUS      RESTARTS   AGE
pi-calculator-xk2pq   0/1     Completed   0          20s
```

The pod is in `Completed` state — it ran successfully and stopped. View the output:

```bash
kubectl logs -n advanced -l job-name=pi-calculator
```

**Output:**
```
3.141592653589793238462643383279502884197169399375105820974944592307816406286208998628034825342117068
```

The job computed π to 100 decimal places. Now let's try a **parallel Job** that runs multiple pods simultaneously:

**`parallel-job.yaml`:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-worker
  namespace: advanced
spec:
  completions: 6       # Complete 6 tasks total
  parallelism: 3       # Run 3 pods at a time
  backoffLimit: 2
  ttlSecondsAfterFinished: 120
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: worker
          image: busybox:latest
          command: ["sh", "-c", "echo 'Processing task'; sleep 5; echo 'Done'"]
          resources:
            requests:
              memory: "16Mi"
              cpu: "10m"
            limits:
              memory: "32Mi"
              cpu: "50m"
```

```bash
kubectl apply -f parallel-job.yaml
```

Watch 3 pods run simultaneously, then the next 3 start:

```bash
kubectl get pods -n advanced -l job-name=parallel-worker --watch
```

**Example output:**
```
NAME                    READY   STATUS      RESTARTS   AGE
parallel-worker-4xkqp   1/1     Running     0          3s
parallel-worker-9bwlz   1/1     Running     0          3s
parallel-worker-m2r7b   1/1     Running     0          3s
parallel-worker-4xkqp   0/1     Completed   0          8s
parallel-worker-vn4lm   1/1     Running     0          8s
...
```

**Comparison summary:**

| Controller | Pods | Lifecycle | Use Case |
|---|---|---|---|
| **Deployment** | Multiple identical | Run forever, replace on crash | Stateless web apps, APIs |
| **DaemonSet** | One per node | Run forever on every node | Log agents, monitoring, networking |
| **Job** | One or more | Run until completion | Migrations, batch processing, one-off tasks |

---

## 3. Persistent Volumes

By default, data written inside a container is lost when the pod restarts. **PersistentVolumeClaims (PVCs)** let pods request durable storage that survives pod restarts.

We'll deploy a PostgreSQL database with a PVC so its data persists even if the pod is restarted.

### Create the namespace resources

**`postgres-secret.yaml`:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: advanced
type: Opaque
stringData:
  POSTGRES_PASSWORD: "mysecretpassword"
  POSTGRES_DB: "mydb"
```

**`postgres-pvc.yaml`:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: advanced
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**`postgres-deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: advanced
spec:
  replicas: 1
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
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: POSTGRES_PASSWORD
            - name: POSTGRES_DB
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: POSTGRES_DB
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "500m"
          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-data
```

Apply all three:

```bash
kubectl apply -f postgres-secret.yaml
kubectl apply -f postgres-pvc.yaml
kubectl apply -f postgres-deployment.yaml
```

**Output:**
```
secret/postgres-secret created
persistentvolumeclaim/postgres-data created
deployment.apps/postgres created
```

Check the PVC — it should be `Bound`:

```bash
kubectl get pvc -n advanced
```

**Expected output:**
```
NAME            STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
postgres-data   Bound    pvc-a1b2c3d4-e5f6-7890-abcd-ef1234567890   1Gi        RWO            local-path     15s
```

`STATUS: Bound` means k3d's built-in `local-path` StorageClass automatically provisioned a volume for us.

Wait for the postgres pod to be ready:

```bash
kubectl wait --for=condition=ready pod -l app=postgres -n advanced --timeout=60s
```

**Output:**
```
pod/postgres-7d9b4c8f7d-xk2pq condition met
```

### Write data and verify persistence

Connect to the postgres pod and create a table:

```bash
kubectl exec -it -n advanced deployment/postgres -- psql -U postgres -d mydb
```

Inside the psql shell, run:

```sql
CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT);
INSERT INTO users (name) VALUES ('Alice'), ('Bob');
SELECT * FROM users;
```

**Output:**
```
 id | name
----+-------
  1 | Alice
  2 | Bob
(2 rows)
```

Exit psql:

```sql
\q
```

Now delete the pod to simulate a crash:

```bash
kubectl delete pod -n advanced -l app=postgres
```

**Output:**
```
pod "postgres-7d9b4c8f7d-xk2pq" deleted
```

The Deployment automatically creates a new pod. Wait for it:

```bash
kubectl wait --for=condition=ready pod -l app=postgres -n advanced --timeout=60s
```

Connect again and verify the data is still there:

```bash
kubectl exec -it -n advanced deployment/postgres -- psql -U postgres -d mydb -c "SELECT * FROM users;"
```

**Output:**
```
 id | name
----+-------
  1 | Alice
  2 | Bob
(2 rows)
```

The data survived the pod restart because it was stored on the PersistentVolume, not inside the container's ephemeral filesystem.

> 💡 For production databases, use a managed service (AWS RDS, Google Cloud SQL) or a [StatefulSet](../core-concepts/README.md#statefulset) instead of a Deployment. See [Core Concepts](../core-concepts/README.md#statefulset) for details.

---

## 4. Kubernetes Security

### Security Context in Action

A [**Security Context**](../core-concepts/README.md#security-context) controls what a container process is allowed to do. We'll deploy the same `pod-info-app` twice — once insecure (default settings) and once hardened — and compare the results.

#### Insecure deployment (default)

**`insecure-deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: insecure-app
  namespace: advanced
spec:
  replicas: 1
  selector:
    matchLabels:
      app: insecure-app
  template:
    metadata:
      labels:
        app: insecure-app
    spec:
      containers:
        - name: app
          image: kimschles/pod-info-app:latest
          ports:
            - containerPort: 3000
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "250m"
```

```bash
kubectl apply -f insecure-deployment.yaml
kubectl wait --for=condition=ready pod -l app=insecure-app -n advanced --timeout=30s
```

Check what user the container is running as:

```bash
kubectl exec -n advanced deployment/insecure-app -- id
```

**Output:**
```
uid=0(root) gid=0(root) groups=0(root)
```

The container is running as **root** (uid=0). This is a security risk.

#### Secure deployment (with Security Context)

**`secure-deployment.yaml`:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  namespace: advanced
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      securityContext:
        runAsNonRoot: true              # Reject if image tries to run as root
        runAsUser: 1000                 # Run as user ID 1000
        runAsGroup: 3000                # Run as group ID 3000
      containers:
        - name: app
          image: kimschles/pod-info-app:latest
          ports:
            - containerPort: 3000
          securityContext:
            allowPrivilegeEscalation: false   # Can't gain more privileges
            readOnlyRootFilesystem: true       # Filesystem is read-only
            capabilities:
              drop:
                - ALL                          # Drop all Linux capabilities
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "250m"
          volumeMounts:
            - name: tmp
              mountPath: /tmp                  # App needs to write to /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

```bash
kubectl apply -f secure-deployment.yaml
kubectl wait --for=condition=ready pod -l app=secure-app -n advanced --timeout=30s
```

Check the user now:

```bash
kubectl exec -n advanced deployment/secure-app -- id
```

**Output:**
```
uid=1000 gid=3000 groups=3000
```

The container is running as user `1000`, not root. Verify the filesystem is read-only:

```bash
kubectl exec -n advanced deployment/secure-app -- touch /test-file
```

**Output:**
```
touch: /test-file: Read-only file system
```

The write was blocked. But writing to `/tmp` (our `emptyDir` volume) still works:

```bash
kubectl exec -n advanced deployment/secure-app -- touch /tmp/test-file && echo "Write to /tmp succeeded"
```

**Output:**
```
Write to /tmp succeeded
```

> ⚠️ **Important trade-off**: When running as a non-root user, you **cannot install software inside a running pod** (e.g., `apt install`). This is intentional — your container image should be immutable and contain everything it needs at build time.

---

### Scanning with Snyk

[**Snyk**](https://snyk.io/) can scan your YAML files for security misconfigurations before you deploy them. Let's scan the insecure deployment we created.

**Install Snyk CLI:**

```bash
npm install -g snyk
```

**Authenticate:**

```bash
snyk auth
```

**Scan the insecure deployment:**

```bash
snyk iac test insecure-deployment.yaml
```

**Example output:**
```
Snyk Infrastructure as Code

✔ Test completed.

Issues

Low Severity Issues: 4

  [Low] Container's or Pod's UID could clash with host's UID
  Path:    [DocId: 0] > input > spec > template > spec > containers[app] > securityContext > runAsUser
  File:    insecure-deployment.yaml

  [Low] Container is running without liveness probe
  Path:    [DocId: 0] > spec > template > spec > containers[app] > livenessProbe
  File:    insecure-deployment.yaml

  [Low] Container could be running with outdated image
  Path:    [DocId: 0] > spec > template > spec > containers[app] > imagePullPolicy
  File:    insecure-deployment.yaml

  [Low] Container is running with writable root filesystem
  Path:    [DocId: 0] > spec > template > spec > containers[app] > securityContext > readOnlyRootFilesystem
  File:    insecure-deployment.yaml

Medium Severity Issues: 3

  [Medium] Container or Pod is running without root user control
  Path:    [DocId: 0] > input > spec > template > spec > containers[app] > securityContext > runAsNonRoot
  File:    insecure-deployment.yaml

  [Medium] Container does not drop all default capabilities
  Path:    [DocId: 0] > input > spec > template > spec > containers[app] > securityContext > capabilities > drop
  File:    insecure-deployment.yaml

  [Medium] Container is running without privilege escalation control
  Path:    [DocId: 0] > spec > template > spec > containers[app] > securityContext > allowPrivilegeEscalation
  File:    insecure-deployment.yaml

-------------------------------------------------------

Test Summary

✔ Files without issues: 0
✗ Files with issues: 1
  Total issues: 7 [ 0 critical, 0 high, 3 medium, 4 low ]
```

Now scan the secure deployment:

```bash
snyk iac test secure-deployment.yaml
```

**Example output:**
```
Snyk Infrastructure as Code

✔ Test completed.

Issues

Low Severity Issues: 3

  [Low] Container's or Pod's UID could clash with host's UID
  Path:    [DocId: 0] > input > spec > template > spec > containers[app] > securityContext > runAsUser
  File:    secure-deployment.yaml

  [Low] Container is running without liveness probe
  Path:    [DocId: 0] > spec > template > spec > containers[app] > livenessProbe
  File:    secure-deployment.yaml

  [Low] Container could be running with outdated image
  Path:    [DocId: 0] > spec > template > spec > containers[app] > imagePullPolicy
  File:    secure-deployment.yaml

-------------------------------------------------------

Test Summary

✔ Files without issues: 0
✗ Files with issues: 1
  Total issues: 3 [ 0 critical, 0 high, 0 medium, 3 low ]
```

The 3 medium-severity issues from the insecure deployment are gone — the security context settings we applied (`runAsNonRoot`, `readOnlyRootFilesystem`, and dropped capabilities) address all of Snyk's medium-severity findings. The remaining low-severity findings are about `runAsUser` being below 10000, a missing liveness probe, and image pull policy — improvements you can make to further harden the deployment.

> 💡 Integrate `snyk iac test` into your CI/CD pipeline so every pull request is automatically scanned before it reaches production.

---

## 5. Logging and Monitoring with Prometheus and Grafana

We'll install the **kube-prometheus-stack** — a Helm chart that bundles Prometheus, Grafana, and pre-built Kubernetes dashboards — and use it to monitor our cluster.

### Install the stack

Add the Prometheus community Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

**Output:**
```
"prometheus-community" has been added to your repositories
...Successfully got an update from the "prometheus-community" chart repository
```

Create a namespace for monitoring:

```bash
kubectl create namespace monitoring
```

Install the stack:

```bash
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --set grafana.adminPassword=admin123 --set prometheus.prometheusSpec.retention=1h
```

This takes a minute or two. Wait for all pods to be ready:

```bash
kubectl get pods -n monitoring --watch
```

**Expected output (once stable):**
```
NAME                                                     READY   STATUS    RESTARTS   AGE
alertmanager-prometheus-kube-prometheus-alertmanager-0   2/2     Running   0          2m
prometheus-grafana-6d9b4c8f7d-xk2pq                     3/3     Running   0          2m
prometheus-kube-prometheus-operator-7b9f5d6c8-vn4lm     1/1     Running   0          2m
prometheus-kube-state-metrics-5c8d9f7b6-p2qrs            1/1     Running   0          2m
prometheus-prometheus-kube-prometheus-prometheus-0       2/2     Running   0          2m
prometheus-prometheus-node-exporter-4xkqp                1/1     Running   0          2m
prometheus-prometheus-node-exporter-9bwlz                1/1     Running   0          2m
prometheus-prometheus-node-exporter-m2r7b                1/1     Running   0          2m
```

Notice the `node-exporter` pods — there's one per node (a DaemonSet!). They collect node-level metrics like CPU and memory usage.

### View logs with kubectl

Before opening Grafana, let's use `kubectl logs` for quick debugging. Check the logs from our pod-info deployment:

```bash
kubectl logs -l app=pod-info -n advanced --tail=20
```

Stream logs in real time:

```bash
kubectl logs -f -l app=pod-info -n advanced
```

Press `Ctrl+C` to stop streaming.

View logs from a crashed pod (the `--previous` flag):

```bash
# This shows logs from the previous container instance — useful after a crash
kubectl logs --previous <pod-name> -n advanced 2>/dev/null || echo "No previous container found"
```

### Access Grafana

Forward the Grafana service to your local machine:

```bash
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring
```

Open **http://localhost:3000** in your browser. Log in with:
- **Username**: `admin`
- **Password**: `admin123`

### Explore the dashboards

Navigate to **Dashboards** in the left sidebar. You'll find pre-built dashboards:

- **Kubernetes / Cluster** — overall cluster health (nodes, pods, CPU, memory)
- **Node Exporter / Nodes** — per-node CPU, memory, disk, and network
- **Kubernetes / Pods** — resource usage per pod

Click on **Node Exporter / Nodes** and you'll see real-time graphs of CPU and memory usage for each of your 3 k3d nodes.

### Query metrics with PromQL

Click **Explore** in the left sidebar (the compass icon) to run ad-hoc queries.

Try these PromQL queries:

```promql
# CPU usage per node (cores used)
rate(node_cpu_seconds_total{mode!="idle"}[5m])
```

```promql
# Memory usage per pod in the 'advanced' namespace (bytes)
container_memory_working_set_bytes{namespace="advanced", container!=""}
```

```promql
# Number of running pods per namespace
count by (namespace) (kube_pod_status_phase{phase="Running"})
```

Press `Shift+Enter` or click **Run query** to execute. The results appear as a time-series graph.

> 💡 Press `Ctrl+C` in the terminal to stop the port-forward when you're done exploring Grafana.

---

## 6. Horizontal Pod Autoscaler (HPA)

The [**Horizontal Pod Autoscaler**](../core-concepts/README.md#horizontalpodautoscaler) automatically scales the number of pod replicas based on CPU or memory usage. We'll set it up and then generate load to watch it scale.

### Install the Metrics Server

HPA requires the **Metrics Server** to be running. Install it:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

k3d uses self-signed certificates, so we need to patch the Metrics Server to skip TLS verification:

```bash
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

Wait for it to be ready:

```bash
kubectl rollout status deployment/metrics-server -n kube-system
```

**Output:**
```
deployment "metrics-server" successfully rolled out
```

Verify it's working:

```bash
kubectl top nodes
```

**Expected output:**
```
NAME                     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
k3d-mycluster-server-0   120m         6%     512Mi           26%
k3d-mycluster-agent-0    85m          4%     384Mi           19%
k3d-mycluster-agent-1    90m          4%     390Mi           20%
```

### Deploy a CPU-intensive app

We'll deploy a small app that we can stress-test. First, make sure the `pod-info-deployment` from Section 2 is still running:

```bash
kubectl get deployment pod-info-deployment -n advanced
```

If it's not running, re-apply `deployment.yaml` from Section 2.

### Create the HPA

**`hpa.yaml`:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pod-info-hpa
  namespace: advanced
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pod-info-deployment
  minReplicas: 2              # Never scale below 2 replicas
  maxReplicas: 8              # Never scale above 8 replicas
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 30    # Scale up when average CPU exceeds 30%
```

```bash
kubectl apply -f hpa.yaml
```

**Output:**
```
horizontalpodautoscaler.autoscaling/pod-info-hpa created
```

Check the HPA status:

```bash
kubectl get hpa -n advanced
```

**Expected output:**
```
NAME           REFERENCE                        TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
pod-info-hpa   Deployment/pod-info-deployment   2%/30%    2         8         3          30s
```

- `TARGETS`: `2%/30%` — current CPU is 2%, target is 30%
- `REPLICAS`: currently 3 (from our deployment)

> ⚠️ **Why doesn't it scale down immediately?** You might wonder: the Deployment has `replicas: 3` — does that override the HPA's `minReplicas: 2`? The answer is **no** — once the HPA takes ownership of a Deployment, it controls the replica count. The `replicas` field in `deployment.yaml` only sets the initial count before the HPA is applied. After that, the HPA is in charge.
>
> However, the scale-down doesn't happen instantly. By default, the HPA waits **5 minutes** (the `stabilizationWindowSeconds` for scale-down) before reducing replicas, even when CPU is already below the target. This prevents unnecessary churn if load spikes again shortly after. So after applying the HPA, you'll need to wait roughly 5 minutes before seeing the replica count drop from 3 to 2.

Since 2% < 30%, the HPA will eventually scale down to the minimum of 2 replicas. Wait about 5 minutes, then check again:

```bash
# Wait ~5 minutes, then check
kubectl get hpa -n advanced
```

**Output:**
```
NAME           REFERENCE                        TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
pod-info-hpa   Deployment/pod-info-deployment   1%/30%    2         8         2          6m
```

The HPA scaled down to 2 replicas.

### Generate load and watch the HPA scale up

Open a second terminal and run a load generator — a BusyBox pod that sends continuous requests to the app:

First, expose the deployment with a ClusterIP service:

```bash
kubectl expose deployment pod-info-deployment \
  --name=pod-info-service \
  --port=80 \
  --target-port=3000 \
  --namespace=advanced
```

Now run the load generator:

```bash
kubectl run load-generator \
  --image=busybox:latest \
  --namespace=advanced \
  --restart=Never \
  -- sh -c "while true; do wget -q -O- http://pod-info-service.advanced.svc.cluster.local/; done"
```

In your first terminal, watch the HPA respond:

```bash
kubectl get hpa -n advanced --watch
```

**Example output (over ~2 minutes):**
```
NAME           REFERENCE                        TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
pod-info-hpa   Deployment/pod-info-deployment   1%/30%     2         8         2          3m
pod-info-hpa   Deployment/pod-info-deployment   45%/30%    2         8         2          3m30s
pod-info-hpa   Deployment/pod-info-deployment   45%/30%    2         8         4          3m45s
pod-info-hpa   Deployment/pod-info-deployment   28%/30%    2         8         4          4m
```

The HPA detected CPU above 30% and scaled up from 2 to 4 replicas. Stop the load generator:

```bash
kubectl delete pod load-generator -n advanced
```

Watch the HPA scale back down (this takes a few minutes — the HPA waits 5 minutes by default before scaling down to avoid flapping):

```bash
kubectl get hpa -n advanced --watch
```

**Output (after ~5 minutes):**
```
NAME           REFERENCE                        TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
pod-info-hpa   Deployment/pod-info-deployment   1%/30%    2         8         4          10m
pod-info-hpa   Deployment/pod-info-deployment   1%/30%    2         8         2          11m
```

The HPA scaled back down to 2 replicas once CPU dropped below the target.

> 💡 The scale-down delay (5 minutes by default) is intentional — it prevents the HPA from rapidly scaling down during a brief traffic dip, only to need to scale back up moments later. You can tune this with `spec.behavior.scaleDown.stabilizationWindowSeconds`.

---

## 7. Clean Up

Delete all the resources we created in this chapter:

```bash
# Delete the HPA and service
kubectl delete hpa pod-info-hpa -n advanced
kubectl delete service pod-info-service -n advanced

# Delete the deployments
kubectl delete -f deployment.yaml
kubectl delete -f insecure-deployment.yaml
kubectl delete -f secure-deployment.yaml

# Delete the DaemonSet
kubectl delete -f daemonset.yaml

# Delete the Jobs
kubectl delete -f job.yaml
kubectl delete -f parallel-job.yaml

# Delete the PostgreSQL resources
kubectl delete -f postgres-deployment.yaml
kubectl delete -f postgres-pvc.yaml
kubectl delete -f postgres-secret.yaml

# Uninstall Prometheus/Grafana
helm uninstall prometheus -n monitoring
kubectl delete namespace monitoring

# Delete the namespace
kubectl delete namespace advanced
```

Delete the cluster:

```bash
k3d cluster delete mycluster
```

**Output:**
```
INFO[0000] Deleting cluster 'mycluster'
INFO[0001] Successfully deleted cluster mycluster!
```

---

## Summary

In this chapter, you:
- ✅ Deployed a **Deployment** and triggered a **rolling update** — watching pods replaced one at a time with zero downtime
- ✅ Created a **DaemonSet** and verified one pod ran on every node
- ✅ Ran a **Job** to completion and used a **parallel Job** to process multiple tasks simultaneously
- ✅ Created a **PersistentVolumeClaim**, deployed PostgreSQL with it, and verified data survived a pod restart
- ✅ Compared an insecure deployment (running as root) with a hardened one using a **Security Context** (`runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities)
- ✅ Scanned YAML files with **Snyk** and fixed all reported issues
- ✅ Installed **Prometheus + Grafana** with Helm and explored pre-built Kubernetes dashboards
- ✅ Created an **HPA**, generated load, and watched it automatically scale pods up and back down

---

## Next Steps

- 🚀 **Next**: [06 - Kubernetes in Production](../06-kubernetes-in-production/README.md) — Compare on-prem vs cloud Kubernetes, deep dive into AWS EKS, Google GKE, and Azure AKS
- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Review [DaemonSet](../core-concepts/README.md#daemonset), [Job & CronJob](../core-concepts/README.md#job--cronjob), [StatefulSet](../core-concepts/README.md#statefulset), [HPA](../core-concepts/README.md#horizontalpodautoscaler), [Security Context](../core-concepts/README.md#security-context), and [PersistentVolumes](../core-concepts/README.md#volume--persistentvolume)
- 🔗 **Prometheus**: [prometheus.io/docs](https://prometheus.io/docs/introduction/overview/)
- 🔗 **Grafana**: [grafana.com/docs](https://grafana.com/docs/grafana/latest/)
- 🔗 **kube-prometheus-stack**: [github.com/prometheus-community/helm-charts](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- 🔗 **Snyk IaC**: [docs.snyk.io/scan-infrastructure](https://docs.snyk.io/scan-infrastructure)
- 🔗 **HPA docs**: [kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- 🔗 **StatefulSets**: [kubernetes.io/docs/concepts/workloads/controllers/statefulset](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
