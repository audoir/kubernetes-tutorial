# Kubernetes Tutorial

Welcome to this hands-on Kubernetes tutorial! This guide will take you from zero to deploying and managing containerized applications on a local Kubernetes cluster.

---

## What is Kubernetes?

**Kubernetes** (often abbreviated as **K8s**) is an open-source container orchestration platform originally developed by Google. It automates the deployment, scaling, and management of containerized applications across a cluster of machines.

At its core, Kubernetes answers the question: *"I have many containers — how do I run them reliably, at scale, across multiple machines?"*

> 💡 New to containers or Docker? Check out the [Core Concepts reference guide](./core-concepts/README.md) first.

### Key capabilities:
- **Self-healing**: Automatically restarts failed [containers](./core-concepts/README.md#1-what-is-a-container), replaces and reschedules them when nodes die.
- **Horizontal scaling**: Scale your application up or down with a single command or automatically based on CPU/memory usage.
- **Load balancing**: Distributes network traffic so [deployments](./core-concepts/README.md#deployment) are stable.
- **Rolling updates & rollbacks**: Deploy new versions with zero downtime; roll back instantly if something goes wrong.
- **Service discovery**: [Containers](./core-concepts/README.md#1-what-is-a-container) can find each other by name without hardcoded IPs.
- **Secret & config management**: Store and manage sensitive information separately from your container image using [ConfigMaps & Secrets](./core-concepts/README.md#configmap--secret).

---

## When Should You Use Kubernetes?

Kubernetes is a powerful tool, but it's not always the right one. Here's how it compares to other deployment strategies:

### ✅ Use Kubernetes when:
- You have **multiple microservices** that need to communicate, scale independently, and be deployed separately.
- You need **fine-grained control** over resource allocation (CPU, memory limits per service).
- You're running **stateful workloads** (databases, queues) alongside stateless ones.
- You need **multi-cloud or hybrid-cloud** portability — your app runs the same way on AWS, GCP, Azure, or on-prem.
- Your team needs **advanced deployment strategies** like canary releases, blue/green deployments, or A/B testing.
- You're operating at **significant scale** (dozens of services, hundreds of instances).

### ⚡ Use Serverless (e.g., Vercel / Next.js) when:
- You're building a **frontend-heavy or full-stack web app** where the platform handles all infrastructure.
- You want **zero infrastructure management** — just push code and it's live.
- Your traffic is **unpredictable or low** — serverless scales to zero and you only pay for what you use.
- You don't need persistent connections, long-running processes, or custom networking.
- **Speed of deployment** matters more than control.

> **Example**: A Next.js marketing site or SaaS frontend deployed on Vercel is a perfect serverless use case. You don't need Kubernetes for that.

### 🖥️ Use Provisioned Resources (e.g., AWS EC2) when:
- You need a **specific OS environment** or custom kernel configuration.
- You're running **legacy applications** that aren't containerized.
- You need **persistent, long-running processes** with full root access to the machine.
- You're doing **GPU-intensive workloads** (ML training) where you need direct hardware access.
- Your team is more comfortable with traditional server management.

> **Example**: A machine learning training job that needs a specific CUDA version and direct GPU access is better suited for a dedicated EC2 instance than Kubernetes (though Kubernetes *can* handle GPUs too, with more complexity).

### Summary Table

| Scenario | Best Choice |
|---|---|
| Microservices at scale | ✅ Kubernetes |
| Simple web app / frontend | ⚡ Serverless (Vercel, Netlify) |
| Full control over OS/hardware | 🖥️ EC2 / VMs |
| Multi-service backend with APIs | ✅ Kubernetes |
| Unpredictable traffic, pay-per-use | ⚡ Serverless |
| Legacy app, not containerized | 🖥️ EC2 / VMs |
| Portable, cloud-agnostic deployment | ✅ Kubernetes |

---

## Chapters

| Chapter | Topic |
|---|---|
| [01 - Setup](./01-setup/README.md) | Install tools, create your first k3d cluster, and explore it with kubectl |
| [02 - Deployment](./02-deployment/README.md) | Write YAML manifests, create namespaces, deploy an application, and verify it with BusyBox |
| [03 - Services and Beyond](./03-services-and-beyond/README.md) | Expose your app with a LoadBalancer Service, add resource limits, and learn Kubernetes architecture |
| [04 - Helm](./04-helm/README.md) | Use Helm to install, upgrade, and roll back applications on a k3d cluster with podinfo |
| [05 - Advanced Topics](./05-advanced-topics/README.md) | Pod controllers (Deployment, DaemonSet, Job), stateful workloads, security contexts, Snyk scanning, Prometheus & Grafana monitoring, and Horizontal Pod Autoscaler |
| [06 - Kubernetes in Production](./06-kubernetes-in-production/README.md) | How this tutorial compares to on-prem and managed cloud Kubernetes; deep dive on AWS EKS, Google GKE, and Azure AKS |
| [07 - Deploy a Custom App](./07-deploy-a-custom-app/README.md) | Clone a real GitHub repo, write a Dockerfile, build and import a local image, then deploy and expose it with a Service and Ingress |

---

## Reference

| Guide | Description |
|---|---|
| [Core Concepts](./core-concepts/README.md) | What is Docker? What is a container? Kubernetes building blocks explained |

---

## Prerequisites

Before starting, make sure you have:
- A computer running macOS, Linux, or Windows (WSL2 recommended on Windows)
- Basic familiarity with the command line / terminal
- [Docker](https://docs.docker.com/get-docker/) installed and running

Let's get started! 🚀
