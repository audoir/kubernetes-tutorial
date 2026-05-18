# Chapter 06 — Kubernetes in Production: Local, On-Prem, and the Cloud

Throughout this tutorial, you've been running Kubernetes locally using **k3d** — a lightweight tool that runs a full Kubernetes cluster inside Docker containers on your computer. That's great for learning, but production Kubernetes looks very different.

In this chapter, we'll compare three ways to run Kubernetes in production:

1. **This tutorial (k3d / local)** — what you've been doing
2. **On-premises (self-managed)** — running Kubernetes on your own hardware or data center
3. **Managed Kubernetes on the cloud** — letting AWS, GCP, or Azure handle the heavy lifting

Then we'll compare the three major cloud providers' managed Kubernetes offerings: **Amazon EKS**, **Google GKE**, and **Microsoft AKS**.

---

## Table of Contents

1. [What You've Been Running: k3d](#1-what-youve-been-running-k3d)
2. [On-Premises Kubernetes](#2-on-premises-kubernetes)
3. [Managed Kubernetes on the Cloud](#3-managed-kubernetes-on-the-cloud)
4. [Side-by-Side Comparison](#4-side-by-side-comparison)
5. [Cloud Provider Comparison: EKS vs. GKE vs. AKS](#5-cloud-provider-comparison-eks-vs-gke-vs-aks)
   - [Amazon EKS](#amazon-eks-elastic-kubernetes-service)
   - [Google GKE](#google-gke-google-kubernetes-engine)
   - [Microsoft AKS](#microsoft-aks-azure-kubernetes-service)
   - [Which Should You Choose?](#which-should-you-choose)
6. [Key Concepts for Production Kubernetes](#6-key-concepts-for-production-kubernetes)
7. [Summary](#7-summary)

---

## 1. What You've Been Running: k3d

[**k3d**](../core-concepts/README.md#k3d) is a tool that runs [**k3s**](../core-concepts/README.md#k3s) — a lightweight, production-grade Kubernetes distribution — inside Docker containers on your local machine. It's designed for development and testing, not production.

### What k3d gives you

- A **full Kubernetes API** — everything you've learned (Deployments, Services, Ingress, HPA, etc.) works exactly the same in production
- **Fast cluster creation** — a new cluster in seconds
- **Multi-node simulation** — you can create clusters with multiple "nodes" (which are actually Docker containers)
- **Zero cost** — runs entirely on your computer

### What k3d doesn't give you

- **Real hardware isolation** — your "nodes" are Docker containers sharing your computer's CPU and memory, not separate machines
- **High availability** — if your computer dies, the cluster dies
- **Production-grade networking** — k3d uses simplified networking that doesn't reflect real cloud networking
- **Persistent storage** — k3d uses `local-path` storage backed by your computer's disk, not enterprise storage
- **Load balancers** — k3d simulates LoadBalancer services with port mappings, not real cloud load balancers
- **Scalability** — you can't add real nodes to handle more traffic

> 💡 Everything you've learned in this tutorial transfers directly to production Kubernetes. The concepts, YAML manifests, and `kubectl` commands are identical. Only the infrastructure underneath changes.

---

## 2. On-Premises Kubernetes

**On-premises Kubernetes** (often called "on-prem") means running Kubernetes on hardware that you own and operate — either in your own data center or in a co-location facility.

### How it works

You provision physical servers (or VMs on your own hypervisor), install a Kubernetes distribution on them, and manage everything yourself. Popular distributions for on-prem include:

| Distribution | Description |
|---|---|
| [**kubeadm**](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/) | The official Kubernetes bootstrapping tool. Gives you a vanilla upstream Kubernetes cluster. |
| [**k3s**](https://k3s.io/) | The same lightweight distribution behind k3d, but deployed on real servers. Great for edge computing and resource-constrained environments. |
| [**RKE2**](https://docs.rke2.io/) | Rancher's hardened Kubernetes distribution, focused on security and compliance. |
| [**OpenShift**](https://www.redhat.com/en/technologies/cloud-computing/openshift) | Red Hat's enterprise Kubernetes platform with additional developer tooling, built-in CI/CD, and stricter security defaults. |
| [**Talos Linux**](https://www.talos.dev/) | An immutable, API-driven OS designed specifically for running Kubernetes. |

### What you're responsible for

When you run Kubernetes on-prem, **you own the entire stack**:

```
┌─────────────────────────────────────────────────────────┐
│                  Your Responsibility                    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Kubernetes Control Plane              │    │
│  │  (API server, etcd, scheduler, controllers)     │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Worker Nodes                       │    │
│  │  (OS patching, kubelet, container runtime)      │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Networking (CNI plugin)               │    │
│  │  (Calico, Cilium, Flannel — you install & run)  │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Storage (CSI driver)                  │    │
│  │  (NFS, Ceph, iSCSI — you provision & manage)    │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Physical Hardware                     │    │
│  │  (servers, networking, power, cooling)          │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

This includes:
- **Hardware procurement and maintenance** — buying servers, replacing failed disks, managing network switches
- **OS installation and patching** — keeping the underlying Linux OS up to date
- **Kubernetes upgrades** — manually upgrading the control plane and worker nodes (a complex, multi-step process)
- **etcd backups** — the cluster's state database must be backed up regularly
- **High availability** — running multiple control plane nodes so the cluster survives a server failure
- **Networking** — installing and configuring a [CNI plugin](../core-concepts/README.md#cni-plugin) (Calico, Cilium, etc.)
- **Storage** — provisioning a storage backend and installing a [CSI driver](../core-concepts/README.md#csi-driver)
- **Load balancing** — deploying [MetalLB](https://metallb.universe.tf/) or a hardware load balancer for `LoadBalancer` services
- **Certificate management** — rotating TLS certificates before they expire
- **Security** — hardening nodes, managing RBAC, network policies

### When on-prem makes sense

- **Data sovereignty / compliance**: Your data cannot leave your own infrastructure (healthcare, government, finance)
- **Existing hardware investment**: You already own servers and want to use them
- **Air-gapped environments**: No internet connectivity (military, classified systems)
- **Predictable, high-volume workloads**: You know exactly how much compute you need and cloud costs would be prohibitive
- **Latency requirements**: Ultra-low latency applications that can't tolerate the overhead of cloud networking

### The real cost of on-prem

On-prem is often perceived as "cheaper" than cloud, but the **total cost of ownership (TCO)** includes:
- Hardware purchase and depreciation
- Data center space, power, and cooling
- Network infrastructure
- **Engineering time** — a dedicated platform/infrastructure team to manage the cluster
- Downtime risk from hardware failures

> ⚠️ Running production Kubernetes on-prem is a significant operational undertaking. Unless you have a strong reason (compliance, existing hardware, air-gap), most teams are better served by a managed cloud offering.

---

## 3. Managed Kubernetes on the Cloud

A **managed Kubernetes service** means the cloud provider handles the control plane for you. You focus on deploying your applications; they handle the infrastructure.

### What "managed" means

```
┌─────────────────────────────────────────────────────────┐
│              Cloud Provider's Responsibility            │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Kubernetes Control Plane              │    │
│  │  (API server, etcd, scheduler, controllers)     │    │
│  │         ← fully managed, highly available       │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                  Your Responsibility                    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Worker Nodes                       │    │
│  │  (you choose instance type and count;           │    │
│  │   provider handles OS patching optionally)      │    │
│  └─────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────┐    │
│  │           Your Applications                     │    │
│  │  (Deployments, Services, Ingress, etc.)         │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

The cloud provider:
- Runs and maintains the **control plane** (API server, etcd, scheduler) — you never touch it
- Provides **automatic control plane upgrades** (or one-click upgrades)
- Handles **control plane high availability** — it's their SLA, not yours
- Integrates with their **cloud-native services**: load balancers, storage, IAM, container registries, DNS

You still manage:
- **Worker nodes** (though [node auto-provisioning](../core-concepts/README.md#node-auto-provisioning) can automate this)
- **Your application workloads** — Deployments, Services, Ingress, etc.
- **Cluster add-ons** — monitoring, logging, service mesh (though providers offer managed versions)

### Key advantages over on-prem

| Advantage | Details |
|---|---|
| **No control plane ops** | Never worry about etcd backups, API server upgrades, or certificate rotation |
| **Cloud-native integrations** | LoadBalancer services automatically provision real cloud load balancers; PVCs provision real cloud disks |
| **Cluster Autoscaler** | Automatically add or remove worker nodes based on pending pods |
| **Pay-as-you-go** | Pay only for the worker nodes you use (control plane is often free) |
| **Managed upgrades** | Upgrade Kubernetes versions with a single API call or click |
| **Global availability** | Deploy clusters in any region worldwide in minutes |

---

## 4. Side-by-Side Comparison

| | **k3d (this tutorial)** | **On-Premises** | **Managed Cloud** |
|---|---|---|---|
| **Purpose** | Local development & learning | Production with full control | Production with managed infrastructure |
| **Control plane** | Runs in Docker on your computer | You install and manage it | Cloud provider manages it |
| **Worker nodes** | Docker containers on your computer | Physical servers or VMs you own | Cloud VMs (EC2, Compute Engine, etc.) |
| **Networking** | Simplified (Docker bridge) | CNI plugin you install (Calico, Cilium) | Managed CNI, integrates with cloud VPC |
| **Storage** | `local-path` (computer disk) | NFS, Ceph, iSCSI — you provision | Cloud disks (EBS, Persistent Disk, Azure Disk) auto-provisioned |
| **Load balancers** | Port mappings on localhost | MetalLB or hardware LB | Real cloud load balancers (ALB, NLB, etc.) |
| **High availability** | No (single computer) | You configure multi-master | Built-in (provider SLA) |
| **Kubernetes upgrades** | Recreate the cluster | Manual, complex process | One-click or automated |
| **Scaling** | Limited to your computer's resources | Add physical servers | Add cloud VMs in minutes; Cluster Autoscaler |
| **Cost** | Free | Hardware + ops team | Pay-per-use (worker nodes) |
| **Ops burden** | None | Very high | Low to medium |
| **Best for** | Learning, local dev, CI | Compliance, air-gap, existing hardware | Most production workloads |

---

## 5. Cloud Provider Comparison: EKS vs. GKE vs. AKS

All three major cloud providers offer managed Kubernetes. They all run standard Kubernetes under the hood — your YAML manifests work on all three. The differences are in the surrounding ecosystem, pricing, and operational experience.

---

### Amazon EKS (Elastic Kubernetes Service)

[**Amazon EKS**](https://aws.amazon.com/eks/) is AWS's managed Kubernetes service. It's the most widely adopted managed Kubernetes offering, largely because AWS is the dominant cloud provider.

#### Key characteristics

- **Control plane cost**: $0.10/hour per cluster (~$73/month) — one of the few providers that charges for the control plane
- **Node options**: EC2 instances (self-managed or managed node groups), [AWS Fargate](../core-concepts/README.md#fargate) (serverless nodes)
- **Networking**: Uses the [AWS VPC CNI](../core-concepts/README.md#vpc-cni) plugin — pods get real VPC IP addresses, enabling direct communication with other AWS services
- **Storage**: Deep integration with [EBS](../core-concepts/README.md#ebs) (block storage), [EFS](../core-concepts/README.md#efs) (shared file storage), and [FSx](https://aws.amazon.com/fsx/)
- **Load balancers**: [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/) provisions ALB (Application Load Balancer) for Ingress and NLB (Network Load Balancer) for Services
- **IAM integration**: [IRSA (IAM Roles for Service Accounts)](../core-concepts/README.md#irsa) lets pods assume IAM roles without storing credentials
- **Registry**: [Amazon ECR](https://aws.amazon.com/ecr/) for private container images

#### EKS-specific tooling

```bash
# Install eksctl — the official CLI for EKS
brew install eksctl

# Create a cluster (provisions EKS + managed node group)
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3

# Update kubeconfig to connect kubectl to EKS
aws eks update-kubeconfig --region us-east-1 --name my-cluster
```

#### Strengths
- **Broadest AWS ecosystem integration** — if you're already on AWS (RDS, S3, SQS, etc.), EKS fits naturally
- **Fargate support** — run pods without managing nodes at all (serverless Kubernetes)
- **Mature, battle-tested** — used by the largest organizations in the world
- **eksctl** makes cluster creation straightforward

#### Weaknesses
- **Control plane costs money** — $73/month per cluster adds up if you run many clusters
- **More complex setup** — networking, IAM, and add-ons require more manual configuration than GKE
- **Slower to adopt new Kubernetes versions** — EKS typically lags behind upstream Kubernetes releases
- **Add-ons are not pre-installed** — you must manually install the VPC CNI, CoreDNS, kube-proxy, and other components

---

### Google GKE (Google Kubernetes Engine)

[**Google GKE**](https://cloud.google.com/kubernetes-engine) is Google's managed Kubernetes service — and it's the most mature, since Google invented Kubernetes. GKE is widely considered the gold standard for managed Kubernetes.

#### Key characteristics

- **Control plane cost**: Free on Standard tier; $0.10/hour on Enterprise tier. **Autopilot mode** is fully serverless (you pay per pod, not per node)
- **Node options**: Compute Engine VMs (standard), or **Autopilot** (Google manages nodes entirely)
- **Networking**: Uses [VPC-native networking](../core-concepts/README.md#vpc-native-networking) — pods get real VPC IPs. Also supports [Dataplane V2](https://cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2) (powered by Cilium/eBPF)
- **Storage**: Integration with [Persistent Disk](../core-concepts/README.md#persistent-disk) (block), [Filestore](https://cloud.google.com/filestore) (NFS), and [Cloud Storage FUSE](https://cloud.google.com/storage/docs/gcs-fuse)
- **Load balancers**: GKE automatically provisions [Google Cloud Load Balancers](https://cloud.google.com/load-balancing) for Services and Ingress
- **IAM integration**: [Workload Identity](../core-concepts/README.md#workload-identity) lets pods authenticate to Google Cloud APIs without service account keys
- **Registry**: [Google Artifact Registry](https://cloud.google.com/artifact-registry) for private container images

#### GKE Autopilot

GKE's **Autopilot** mode is unique — Google manages not just the control plane but also the worker nodes. You simply deploy pods and Google handles:
- Node provisioning and scaling
- Node OS patching and upgrades
- Node security hardening
- Bin-packing (efficiently placing pods on nodes)

You pay per pod's requested CPU and memory, not per node. This is the closest thing to "serverless Kubernetes."

```bash
# Install gcloud CLI
brew install --cask google-cloud-sdk

# Create a Standard GKE cluster
gcloud container clusters create my-cluster \
  --region us-central1 \
  --num-nodes 3 \
  --machine-type e2-medium

# Create an Autopilot cluster (Google manages nodes)
gcloud container clusters create-auto my-autopilot-cluster \
  --region us-central1

# Get credentials for kubectl
gcloud container clusters get-credentials my-cluster --region us-central1
```

#### Strengths
- **Best Kubernetes experience** — Google invented Kubernetes; GKE gets new features first
- **Autopilot mode** — truly hands-off node management
- **Fastest Kubernetes version upgrades** — GKE supports new Kubernetes versions faster than EKS or AKS
- **Release channels** — subscribe to `rapid`, `regular`, or `stable` channels for automatic upgrades
- **Built-in observability** — Google Cloud Monitoring and Logging integrate seamlessly
- **Free control plane** on Standard tier

#### Weaknesses
- **Smaller ecosystem than AWS** — if your stack is heavily AWS-based, GKE requires more cross-cloud work
- **Autopilot limitations** — some advanced features (DaemonSets, privileged containers, host networking) are restricted in Autopilot mode
- **GCP lock-in** — deep integration with Google Cloud services means migrating away is non-trivial

---

### Microsoft AKS (Azure Kubernetes Service)

[**Microsoft AKS**](https://azure.microsoft.com/en-us/products/kubernetes-service) is Azure's managed Kubernetes service. It's the most popular choice for organizations already invested in the Microsoft ecosystem (Azure AD, .NET, Windows workloads).

#### Key characteristics

- **Control plane cost**: **Free** — AKS does not charge for the control plane
- **Node options**: Azure VMs (Linux and **Windows** nodes), [Azure Container Instances (ACI)](../core-concepts/README.md#aci) for virtual nodes (serverless burst)
- **Networking**: [Azure CNI](../core-concepts/README.md#azure-cni) (pods get VNet IPs) or kubenet (simpler, NAT-based). Also supports [Azure CNI Overlay](https://learn.microsoft.com/en-us/azure/aks/azure-cni-overlay) and [Cilium](https://learn.microsoft.com/en-us/azure/aks/azure-cni-powered-by-cilium)
- **Storage**: Integration with [Azure Disk](../core-concepts/README.md#azure-disk) (block), [Azure Files](../core-concepts/README.md#azure-files) (SMB/NFS), and [Azure Blob](https://azure.microsoft.com/en-us/products/storage/blobs)
- **Load balancers**: AKS automatically provisions [Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) and [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/overview) for Ingress
- **IAM integration**: [Azure AD Workload Identity](../core-concepts/README.md#azure-workload-identity) lets pods authenticate to Azure services without storing credentials
- **Registry**: [Azure Container Registry (ACR)](https://azure.microsoft.com/en-us/products/container-registry) for private container images
- **Windows nodes**: AKS is the only major managed Kubernetes service with first-class support for Windows Server containers

#### AKS-specific tooling

```bash
# Install Azure CLI
brew install azure-cli

# Log in
az login

# Create a resource group
az group create --name myResourceGroup --location eastus

# Create an AKS cluster
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --node-vm-size Standard_D2s_v3 \
  --generate-ssh-keys

# Get credentials for kubectl
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
```

#### Strengths
- **Free control plane** — no per-cluster charge
- **Windows container support** — run Windows Server workloads alongside Linux workloads in the same cluster
- **Azure AD integration** — deep integration with enterprise identity (Active Directory, SSO, MFA)
- **Virtual nodes (ACI)** — burst to serverless containers instantly without pre-provisioning nodes
- **Best for Microsoft shops** — if you use Azure DevOps, .NET, SQL Server, or Active Directory, AKS fits naturally
- **Azure Policy integration** — enforce governance and compliance policies across clusters

#### Weaknesses
- **Historically slower Kubernetes version support** — AKS has improved but still sometimes lags behind GKE
- **Networking complexity** — Azure CNI can exhaust IP addresses in large clusters; requires careful subnet planning
- **Smaller Kubernetes community presence** — fewer community-contributed integrations compared to AWS/GCP
- **Azure-specific quirks** — some features (like the Application Gateway Ingress Controller) have a steeper learning curve

---

### Which Should You Choose?

There's no universally "best" choice — it depends on your existing cloud footprint and requirements:

| Scenario | Recommendation |
|---|---|
| **Already on AWS** (RDS, S3, Lambda, etc.) | **EKS** — native integration with your existing AWS services |
| **Best Kubernetes experience / greenfield** | **GKE** — most mature, fastest upgrades, Autopilot for hands-off ops |
| **Microsoft / Azure ecosystem** (.NET, Azure AD, Windows) | **AKS** — free control plane, Windows node support, AD integration |
| **Serverless / no node management** | **GKE Autopilot** or **EKS Fargate** |
| **Multi-cloud / cloud-agnostic** | Any — Kubernetes abstracts the cloud; use the same YAML everywhere |
| **Cost-sensitive, many small clusters** | **AKS** (free control plane) or **GKE Standard** (free control plane) |

> 💡 **The good news**: Because Kubernetes is an open standard, your application YAML manifests are **portable across all three providers**. The differences are in the surrounding infrastructure (load balancers, storage, IAM). Tools like [Crossplane](https://www.crossplane.io/) and [Terraform](https://www.terraform.io/) can help manage cloud-specific resources in a cloud-agnostic way.

---

## 6. Key Concepts for Production Kubernetes

Production Kubernetes introduces several concepts that don't apply to local development. Here are the most important ones — they're also documented in the [Core Concepts reference](../core-concepts/README.md).

### Node Auto-Provisioning / Cluster Autoscaler

The [**Cluster Autoscaler**](../core-concepts/README.md#cluster-autoscaler) automatically adjusts the number of worker nodes in your cluster based on pending pods and node utilization.

- **Scale up**: When pods can't be scheduled because there aren't enough nodes, the Cluster Autoscaler adds nodes
- **Scale down**: When nodes are underutilized, the Cluster Autoscaler removes them (after safely evicting pods)

All three cloud providers support the Cluster Autoscaler. GKE Autopilot and EKS Fargate go further — they eliminate nodes entirely.

```
HPA (scales pods) + Cluster Autoscaler (scales nodes) = fully elastic infrastructure
```

### RBAC (Role-Based Access Control)

[**RBAC**](../core-concepts/README.md#rbac) controls who can do what in your cluster. In production, you never give everyone `cluster-admin` access. Instead, you define fine-grained roles:

```yaml
# A Role that allows reading pods in the "production" namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

All three cloud providers integrate RBAC with their IAM systems (AWS IAM, Google Cloud IAM, Azure AD).

### Network Policies

[**Network Policies**](../core-concepts/README.md#network-policy) are Kubernetes firewall rules for pods. By default, all pods in a cluster can communicate with each other. Network Policies let you restrict this:

```yaml
# Only allow the "api" pods to receive traffic from "frontend" pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-frontend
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
```

Network Policies require a CNI plugin that supports them (Calico, Cilium, or the cloud provider's CNI).

### Pod Disruption Budgets

A [**Pod Disruption Budget (PDB)**](../core-concepts/README.md#pod-disruption-budget) limits how many pods of a Deployment can be unavailable at the same time during voluntary disruptions (node upgrades, cluster maintenance):

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2    # At least 2 pods must always be available
  selector:
    matchLabels:
      app: api
```

Without a PDB, a node upgrade could evict all your pods simultaneously, causing downtime.

### Resource Quotas

[**Resource Quotas**](../core-concepts/README.md#resource-quota) limit the total resources a namespace can consume. This prevents one team's workload from starving another:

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
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"                # Maximum number of pods
```

---

## 7. Summary

Here's the big picture of where you've been and where production Kubernetes lives:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Kubernetes Deployment Options                    │
│                                                                     │
│  ┌─────────────┐   ┌─────────────────┐   ┌─────────────────────┐    │
│  │    k3d      │   │   On-Premises   │   │   Managed Cloud     │    │
│  │  (this      │   │  (self-managed) │   │  (EKS / GKE / AKS)  │    │
│  │  tutorial)  │   │                 │   │                     │    │
│  │             │   │  Full control   │   │  Provider manages   │    │
│  │  Learning   │   │  Full burden    │   │  control plane      │    │
│  │  & dev      │   │                 │   │                     │    │
│  │  Free       │   │  High TCO       │   │  Pay-per-use        │    │
│  └─────────────┘   └─────────────────┘   └─────────────────────┘    │
│                                                    │                │
│                                    ┌───────────────┼───────────┐    │
│                                    │               │           │    │
│                                  ┌─▼──┐         ┌──▼─┐     ┌──▼─┐   │
│                                  │EKS │         │GKE │     │AKS │   │
│                                  │AWS │         │GCP │     │Azure│  │
│                                  └────┘         └────┘     └────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

| | k3d | On-Prem | EKS | GKE | AKS |
|---|---|---|---|---|---|
| **Control plane cost** | Free | Your ops team | $73/mo | Free (Standard) | Free |
| **Node management** | Docker containers | You manage | Managed node groups | Autopilot available | Virtual nodes available |
| **Best for** | Learning | Compliance/air-gap | AWS shops | Best K8s experience | Microsoft shops |
| **Windows nodes** | No | Yes (with effort) | Limited | No | ✅ Yes |
| **Serverless nodes** | No | No | Fargate | Autopilot | ACI virtual nodes |
| **Kubernetes version pace** | Fast (k3s) | Manual | Moderate | Fastest | Moderate |

### What you've learned transfers everywhere

Every concept in this tutorial — Pods, Deployments, Services, Ingress, ConfigMaps, Secrets, PVCs, DaemonSets, Jobs, HPA, Security Contexts, Helm — works identically on EKS, GKE, AKS, and any on-prem cluster. The Kubernetes API is the same everywhere.

The cloud-specific differences are in the **infrastructure layer beneath Kubernetes**: how load balancers are provisioned, how storage is allocated, and how IAM is integrated. Once you understand those integrations for your chosen provider, you're ready to run production workloads.

---

## Next Steps

- 🔗 **EKS**: [docs.aws.amazon.com/eks](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html)
- 🔗 **GKE**: [cloud.google.com/kubernetes-engine/docs](https://cloud.google.com/kubernetes-engine/docs/quickstarts/create-cluster)
- 🔗 **AKS**: [learn.microsoft.com/azure/aks](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-cli)
- 🔗 **kubeadm (on-prem)**: [kubernetes.io/docs/setup/production-environment/tools/kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- 🔗 **k3s (lightweight on-prem)**: [k3s.io](https://k3s.io/)
- 🔗 **Cluster Autoscaler**: [github.com/kubernetes/autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)
- 🔗 **Kubernetes RBAC**: [kubernetes.io/docs/reference/access-authn-authz/rbac](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- 🔗 **Network Policies**: [kubernetes.io/docs/concepts/services-networking/network-policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
