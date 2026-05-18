# Chapter 04 — Helm: The Kubernetes Package Manager

In this chapter, we'll use **[Helm](../core-concepts/README.md#helm)** — the package manager for Kubernetes — to deploy a real application to our k3d cluster. Instead of writing and managing individual YAML files for every resource, Helm lets you install a complete application with a single command and customize it with a simple values file.

We'll deploy [**podinfo**](https://github.com/stefanprodan/podinfo), a small Go web application purpose-built for demonstrating Kubernetes features. It's a great learning target because it's lightweight, has a clean API, and its Helm chart exposes many real-world configuration options.

---

## Table of Contents

1. [Install Helm](#1-install-helm)
2. [Set Up the Cluster](#2-set-up-the-cluster)
3. [Add the podinfo Helm Repository](#3-add-the-podinfo-helm-repository)
4. [Explore the Chart](#4-explore-the-chart)
5. [Install podinfo with a Values File](#5-install-podinfo-with-a-values-file)
6. [Verify the Deployment](#6-verify-the-deployment)
7. [Upgrade a Release](#7-upgrade-a-release)
8. [Roll Back a Release](#8-roll-back-a-release)
9. [Uninstall a Release](#9-uninstall-a-release)
10. [Clean Up](#10-clean-up)

---

## 1. Install Helm

[**Helm**](../core-concepts/README.md#helm) is a separate CLI tool you install alongside `kubectl`.

### macOS (Homebrew)

```bash
brew install helm
```

### Linux

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### Windows (Chocolatey)

```powershell
choco install kubernetes-helm
```

### Windows (Scoop)

```powershell
scoop install helm
```

### Verify Helm is installed

```bash
helm version
```

**Example output:**
```
version.BuildInfo{Version:"v3.x.x", ...}
```

---

## 2. Set Up the Cluster

Create a fresh k3d cluster with a port mapping so we can reach the app from our browser:

```bash
k3d cluster create mycluster --agents 1 -p "8080:80@loadbalancer"
```

**What this does:**
- Creates a cluster with 1 server node and 1 agent (worker) node
- Maps port `8080` on your computer to port `80` on the k3d load balancer
- k3d comes with [Traefik](https://traefik.io/) pre-installed as an [ingress](../core-concepts/README.md#ingress) controller

Verify the cluster is ready:

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                     STATUS   ROLES                  AGE   VERSION
k3d-mycluster-server-0   Ready    control-plane,master   1m    v1.31.x+k3s1
k3d-mycluster-agent-0    Ready    <none>                 1m    v1.31.x+k3s1
```

---

## 3. Add the podinfo Helm Repository

A **[Helm repository](../core-concepts/README.md#helm-repository)** is a collection of charts hosted at a URL — similar to how `apt` or `brew` have package repositories.

Add the podinfo chart repository:

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
```

**Output:**
```
"podinfo" has been added to your repositories
```

Update your local cache of all repositories:

```bash
helm repo update
```

**Output:**
```
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "podinfo" chart repository
Update Complete. ⎈Happy Helming!⎈
```

List your configured repositories:

```bash
helm repo list
```

**Example output:**
```
NAME     URL
podinfo  https://stefanprodan.github.io/podinfo
```

---

## 4. Explore the Chart

Before installing anything, it's good practice to inspect a chart to understand what it will create and what you can configure.

### View chart metadata

```bash
helm show chart podinfo/podinfo
```

**Output:**
```yaml
apiVersion: v1
appVersion: 6.11.2
description: Podinfo Helm chart for Kubernetes
home: https://github.com/stefanprodan/podinfo
name: podinfo
version: 6.11.2
```

### View the default values

Every Helm chart has a `values.yaml` file that defines all the configurable options and their defaults. This is the first place to look when you want to customize a chart.

```bash
helm show values podinfo/podinfo
```

This outputs a long YAML file. Some key sections:

```yaml
# How many pod replicas to run
replicaCount: 1

# The container image to use
image:
  repository: ghcr.io/stefanprodan/podinfo
  tag: 6.11.2

# Customize the web UI
ui:
  color: "#34577c"
  message: ""

# Kubernetes Ingress settings
ingress:
  enabled: false
  hosts:
    - host: podinfo.local
      paths:
        - path: /
          pathType: ImplementationSpecific

# CPU and memory resource limits
resources:
  requests:
    cpu: 1m
    memory: 16Mi
```

> 💡 You don't need to understand every option. The key insight is that **values are the knobs you turn** to customize a chart's behavior without modifying the chart itself.

### Search for charts

You can also search for charts on [Artifact Hub](https://artifacthub.io/) (the public Helm chart registry):

```bash
helm search hub podinfo
```

Or search within your added repositories:

```bash
helm search repo podinfo
```

---

## 5. Install podinfo with a Values File

Rather than passing every option on the command line, we'll create a `values.yaml` file to override the defaults we care about.

### Create the namespace

```bash
kubectl create namespace podinfo
```

**Output:**
```
namespace/podinfo created
```

### Create a values file

**`values.yaml`:**
```yaml
replicaCount: 2

ui:
  color: "#4CAF50"
  message: "Hello from Helm + k3d!"

ingress:
  enabled: true
  className: ""
  annotations:
    ingress.kubernetes.io/ssl-redirect: "false"
  hosts:
    - host: ""
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: 10m
    memory: 32Mi
  limits:
    memory: 64Mi
```

**What we're customizing:**
| Field | Value | Why |
|---|---|---|
| `replicaCount` | `2` | Run 2 pods instead of the default 1 |
| `ui.color` | `#4CAF50` | Change the UI accent color to green |
| `ui.message` | `"Hello from Helm + k3d!"` | Custom greeting shown in the UI |
| `ingress.enabled` | `true` | Create an Ingress so we can reach the app from our browser |
| `ingress.annotations` | ssl-redirect: false | Disable HTTPS redirect so plain HTTP works locally |
| `ingress.hosts[0].host` | `""` | Empty host = match all hostnames (works for localhost) |
| `resources` | small limits | Keep resource usage low for our local cluster |

### Install the chart

```bash
helm install podinfo podinfo/podinfo --namespace podinfo -f values.yaml
```

**Output:**
```
NAME: podinfo
LAST DEPLOYED: Tue May 19 16:51:37 2026
NAMESPACE: podinfo
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
```

Let's break down this command:
- `helm install` — the subcommand to install a new release
- `podinfo` — the **release name** (what you call this installation; you can have multiple releases of the same chart)
- `podinfo/podinfo` — the chart to install (`<repo-name>/<chart-name>`)
- `--namespace podinfo` — install into the `podinfo` namespace
- `-f values.yaml` — use our custom values file

> 💡 **Release vs. Chart**: A **chart** is the package (like a recipe). A **release** is a specific installation of that chart in your cluster (like a meal you cooked from the recipe). You can install the same chart multiple times with different release names and different values — for example, a `podinfo-staging` release and a `podinfo-production` release.

---

## 6. Verify the Deployment

### Check the pods

```bash
kubectl get pods -n podinfo
```

**Expected output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
podinfo-5d94944d8c-8p7nw   1/1     Running   0          20s
podinfo-5d94944d8c-v7lbx   1/1     Running   0          20s
```

Two pods are running — matching our `replicaCount: 2`.

### Check the Helm release

```bash
helm list -n podinfo
```

**Output:**
```
NAME     NAMESPACE  REVISION  UPDATED                              STATUS    CHART          APP VERSION
podinfo  podinfo    1         2026-05-19 16:51:37 -0700 PDT        deployed  podinfo-6.11.2  6.11.2
```

### Check the ingress

```bash
kubectl get ingress -n podinfo
```

**Output:**
```
NAME      CLASS    HOSTS   ADDRESS      PORTS   AGE
podinfo   <none>   *       172.18.0.3   80      30s
```

### Access the app

```bash
curl http://localhost:8080
```

**Example output:**
```json
{
  "hostname": "podinfo-5d94944d8c-8p7nw",
  "version": "6.11.2",
  "color": "#4CAF50",
  "message": "Hello from Helm + k3d!",
  "goos": "linux",
  "goarch": "amd64",
  "runtime": "go1.26.1",
  "num_goroutine": "8",
  "num_cpu": "16"
}
```

You can also open **http://localhost:8080** in your browser to see the podinfo web UI with the green color and custom message we set.

### Inspect what Helm created

Helm generated all the Kubernetes YAML for us. You can see exactly what it deployed:

```bash
helm get manifest podinfo -n podinfo
```

This shows the full YAML of every Kubernetes resource Helm created — the [Deployment](../core-concepts/README.md#deployment), [Service](../core-concepts/README.md#service), [Ingress](../core-concepts/README.md#ingress), etc. Notice how each resource has a `helm.sh/chart` label — Helm uses these to track which resources belong to which release.

---

## 7. Upgrade a Release

One of Helm's most powerful features is **upgrades**. You can change values and apply them to a running release without manually editing YAML files.

Let's scale up to 3 replicas:

```bash
helm upgrade podinfo podinfo/podinfo --namespace podinfo -f values.yaml --set replicaCount=3
```

**Output:**
```
Release "podinfo" has been upgraded. Happy Helming!
NAME: podinfo
LAST DEPLOYED: Tue May 19 16:52:03 2026
NAMESPACE: podinfo
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
```

> 💡 `--set` lets you override individual values on the command line. It takes precedence over `-f values.yaml`. This is useful for one-off changes without modifying your values file.

Verify the new pod count:

```bash
kubectl get pods -n podinfo
```

**Expected output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
podinfo-5d94944d8c-8p7nw   1/1     Running   0          90s
podinfo-5d94944d8c-v7lbx   1/1     Running   0          90s
podinfo-5d94944d8c-vjktm   1/1     Running   0          5s
```

Check the release history — Helm tracks every change:

```bash
helm history podinfo -n podinfo
```

**Output:**
```
REVISION  UPDATED                   STATUS      CHART          APP VERSION  DESCRIPTION
1         Tue May 19 16:51:37 2026  superseded  podinfo-6.11.2  6.11.2       Install complete
2         Tue May 19 16:52:03 2026  deployed    podinfo-6.11.2  6.11.2       Upgrade complete
```

---

## 8. Roll Back a Release

If an upgrade causes problems, you can instantly roll back to any previous revision:

```bash
helm rollback podinfo 1 -n podinfo
```

**Output:**
```
Rollback was a success! Happy Helming!
```

Check the history again:

```bash
helm history podinfo -n podinfo
```

**Output:**
```
REVISION  UPDATED                   STATUS      CHART          APP VERSION  DESCRIPTION
1         Tue May 19 16:51:37 2026  superseded  podinfo-6.11.2  6.11.2       Install complete
2         Tue May 19 16:52:03 2026  superseded  podinfo-6.11.2  6.11.2       Upgrade complete
3         Tue May 19 16:52:08 2026  deployed    podinfo-6.11.2  6.11.2       Rollback to 1
```

Notice that a rollback creates a **new revision** (revision 3) rather than deleting revision 2. Helm never loses history — you can always see what changed and when.

Verify we're back to 2 replicas:

```bash
kubectl get pods -n podinfo
```

**Expected output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
podinfo-5d94944d8c-8p7nw   1/1     Running   0          2m
podinfo-5d94944d8c-v7lbx   1/1     Running   0          2m
```

---

## 9. Uninstall a Release

When you're done with a release, uninstall it to remove all the Kubernetes resources Helm created:

```bash
helm uninstall podinfo -n podinfo
```

**Output:**
```
release "podinfo" uninstalled
```

This removes the [Deployment](../core-concepts/README.md#deployment), [Service](../core-concepts/README.md#service), [Ingress](../core-concepts/README.md#ingress), and any other resources the chart created — all with a single command. Compare this to manually running `kubectl delete` on each resource!

Verify everything is gone:

```bash
kubectl get all -n podinfo
```

**Output:**
```
No resources found in podinfo namespace.
```

---

## 10. Clean Up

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

## How Helm Works Under the Hood

When you run `helm install`, Helm:

1. **Reads the chart** — downloads the chart templates and your values file
2. **Renders the templates** — combines the chart's Go templates with your values to produce plain Kubernetes YAML
3. **Applies the manifests** — sends the rendered YAML to the Kubernetes API server (same as `kubectl apply`)
4. **Stores the release** — saves the release metadata (name, revision, values, rendered manifests) as a [Secret](../core-concepts/README.md#configmap--secret) in the cluster's namespace

This is why `helm get manifest` can show you exactly what was deployed — Helm stored it in the cluster itself.

```
helm install
     │
     ▼
┌─────────────────────────────────────────────────────┐
│  Chart Templates  +  Your values.yaml               │
│  (Go templates)      (overrides)                    │
└──────────────────────────┬──────────────────────────┘
                           │  render
                           ▼
              Plain Kubernetes YAML
                           │
                           │  kubectl apply (under the hood)
                           ▼
              Kubernetes API Server
                           │
                           ▼
         Deployment + Service + Ingress + ...
```

---

## Summary

In this chapter, you:
- ✅ Installed Helm and added the podinfo chart repository
- ✅ Explored a chart's metadata and default values with `helm show`
- ✅ Created a `values.yaml` file to customize the deployment
- ✅ Installed podinfo with `helm install` and accessed it at `http://localhost:8080`
- ✅ Upgraded the release with `helm upgrade` and verified the change
- ✅ Rolled back to a previous revision with `helm rollback`
- ✅ Uninstalled the release with `helm uninstall`
- ✅ Learned how Helm renders templates and stores release history in the cluster

---

## Next Steps
- 📖 **Reference**: [Core Concepts](../core-concepts/README.md) — Review [Helm](../core-concepts/README.md#helm) concepts
- ⏭️ **Next Chapter**: [Chapter 05 - Advanced Topics](../05-advanced-topics/README.md)
- 🔗 **Artifact Hub**: Browse thousands of public Helm charts at [artifacthub.io](https://artifacthub.io/)
- 🔗 **podinfo**: Explore the full podinfo chart options at [github.com/stefanprodan/podinfo](https://github.com/stefanprodan/podinfo)
