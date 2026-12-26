---
id: KCNA02
aliases: [KCNA02]
title: Cloud Native Components
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [cloud-native, decoupling, configmap, secret, immutable-infrastructure, gitops, devops, change-management, multi-arch, arm64]
---

# KCNA02 — Cloud Native Components

## Summary
[[KCNA01 - Cloud Native Architecture]] listed the building blocks. This lesson adds the two ideas that make them work together: **decoupling** (the app knows nothing about the server or site it runs on) and **automated change** (small, frequent, predictable releases through DevOps and GitOps).

---

## Core Concepts

### Decoupled applications
The same image should run in dev, in production, in AWS or on your k3s lab. That only works if nothing site-specific is baked in.

| Site-specific detail | Don't | Do |
|----------------------|-------|----|
| Database address, feature flags | Hardcode in the image | **ConfigMap** |
| Passwords, API keys | Commit to the image or Git | **Secret** |
| Which server it runs on | Tie it to a node name or IP | Let the **scheduler** choose |
| Where other services are | Hardcode pod IPs | Use the **Service DNS name** |
| Files that must survive | Write inside the container | **Persistent volume** |

**Same image, different settings per cluster:**
```mermaid
flowchart LR
    IMG["One image<br/>app:1.2"] --> DEV & PROD
    subgraph DEV["dev cluster"]
        C1["ConfigMap<br/>DB_HOST=dev-db"] --> P1["app pod"]
        S1["Secret<br/>dev password"] --> P1
    end
    subgraph PROD["production cluster"]
        C2["ConfigMap<br/>DB_HOST=prod-db"] --> P2["app pod"]
        S2["Secret<br/>prod password"] --> P2
    end
```

### The components
| Component | Definition to remember |
|-----------|------------------------|
| Declarative API | Accepts the desired state you define as code |
| Containers | Runnable packages with the app and its dependencies |
| Immutable infrastructure | Never changed after deployment; replaced with a new version |
| Microservices | A distributed app made of separate components, usually in containers |
| Service mesh | Infrastructure layer for traffic between services |
| Change management | Automated process for frequent, predictable changes |

### Mutable vs immutable
```mermaid
flowchart TB
    subgraph MUT["Mutable: patch in place"]
        direction LR
        A["Server v1"] -->|"SSH, edit"| B["v1 + fix A"] -->|"SSH, edit"| C["v1 + fix A + ???"]
        C --> X["Every server is different,<br/>no clean rollback"]
    end
    subgraph IMM["Immutable: replace"]
        direction LR
        I["Image 1.1"] -->|"build new"| J["Image 1.2"] -->|"roll out"| K["New pods,<br/>old ones removed"]
        K -.->|"problem? roll back"| I
    end
    MUT ~~~ IMM
```

### DevOps and GitOps
```mermaid
flowchart LR
    DEV["Commit"] --> CI["CI: test,<br/>build image"] --> REG["Registry"]
    DEV --> GIT["Git: YAML<br/>(source of truth)"]
    GIT -->|"agent pulls and compares"| AG["Argo CD / Flux"]
    AG -->|"applies the difference"| K["Cluster"]
    REG --> K
```
| | DevOps | GitOps |
|---|--------|--------|
| What it is | A way of working: development and operations share the whole lifecycle | One method for doing deployments |
| Source of truth | Not specified | **Git** |
| How changes arrive | Often a pipeline **pushes** to the cluster | An agent in the cluster **pulls** from Git |
| Rollback | Depends on the pipeline | `git revert` |

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| Immutable applications "have the potential to grow when needed" | That's **scalability**. Immutable means *not modified after deployment*. The two are related: identical, unmodified copies are easy to add. **Likely exam trap** |
| Containers have everything "to run in any environment" | They share the host's **kernel** and must match its **CPU type**. An amd64 image won't run on an ARM64 node |
| Desired state is "pushed to the cloud" | True for `kubectl apply` and most pipelines. **GitOps pulls** |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Decoupling | Separating the app from its server, its configuration and other services |
| ConfigMap | Kubernetes object for non-secret configuration |
| Secret | Kubernetes object for sensitive values. Base64-encoded, which is **not** encryption |
| Immutable | Not changed in place; replaced instead |
| GitOps | Git holds the desired state and an agent keeps the cluster matching it |
| Multi-arch image | One image name that holds builds for several CPU types |

---

## Real-World Connections
**k3s lab:** your nodes are **ARM64**, so "runs anywhere" has a catch you can hit yourself. See the scenario below.

**Full-stack work:** a Next.js app that reads `DATABASE_URL` from its environment is already decoupled. Put the value in a Secret and the same image works everywhere. One catch: `NEXT_PUBLIC_*` values are fixed at **build** time, so changing them needs a new image.

| Need | Kubernetes | AWS | Google Cloud |
|------|------------|-----|--------------|
| Configuration | ConfigMap | SSM Parameter Store | Parameter Manager |
| Secrets | Secret | Secrets Manager | Secret Manager |
| Image registry | Any OCI registry | ECR | Artifact Registry |

---

## Troubleshooting Scenario
**Scenario:** an image works on a colleague's Intel laptop. On your k3s lab the pod goes into `CrashLoopBackOff`.

1. `kubectl logs <pod>` prints `exec format error`. The program couldn't start at all, so this isn't an application bug.
2. `kubectl get nodes -L kubernetes.io/arch` shows `arm64`.
3. `docker buildx imagetools inspect <image>` lists only `linux/amd64`.

**Cause:** the image was built for a different CPU type.

**Fix:** build for both and roll it out:
```bash
docker buildx build --platform linux/amd64,linux/arm64 -t <registry>/app:1.2 --push .
```
It also happens in reverse: an image built on an Apple Silicon Mac is ARM64 by default and fails on ordinary amd64 cloud nodes.

**Flowchart for any pod that won't run:**
```mermaid
flowchart LR
    S["Pod won't run"] --> T{"kubectl get pods:<br/>status?"}
    T -->|"Pending"| N["describe pod: no node fits<br/>(CPU, memory, taints)"]
    T -->|"ImagePullBackOff"| I["describe pod: wrong tag,<br/>no credentials, or no image<br/>for this CPU type"]
    T -->|"CrashLoopBackOff"| L{"kubectl logs"}
    L -->|"exec format error"| A["Wrong CPU type:<br/>build a multi-arch image"]
    L -->|"config or connection error"| C["Check ConfigMap, Secret<br/>and Service name"]
    L -->|"empty"| E["kubectl logs --previous"]
```

---

## Hands-On Ideas
**1. Keep configuration out of the image**
```bash
kubectl create namespace cn-demo
kubectl create configmap app-config --from-literal=GREETING="hello from the lab" -n cn-demo
kubectl create deployment web --image=nginx:1.28 -n cn-demo
kubectl set env deployment/web --from=configmap/app-config -n cn-demo
kubectl rollout status deployment/web -n cn-demo
kubectl exec deploy/web -n cn-demo -- printenv GREETING
```
**2. See why patching in place fails**
```bash
kubectl exec deploy/web -n cn-demo -- sh -c 'echo patched > /usr/share/nginx/html/index.html'
kubectl delete pod -l app=web -n cn-demo
kubectl rollout status deployment/web -n cn-demo
kubectl exec deploy/web -n cn-demo -- head -4 /usr/share/nginx/html/index.html   # your edit is gone
```
**3. Change it the immutable way, then undo it**
```bash
kubectl set image deployment/web nginx=nginx:1.29 -n cn-demo
kubectl rollout undo deployment/web -n cn-demo
kubectl delete namespace cn-demo      # clean up
```

---

## Quiz
1. What does *immutable* infrastructure mean?
   - A) It grows when needed  B) It can't be deleted  C) It's replaced, not modified, after deployment  D) It runs only on physical servers

2. Where should a decoupled app get its database address?
   - A) From external configuration such as a ConfigMap  B) From a value hardcoded in the image  C) From the node's hostname  D) From the Dockerfile

3. In GitOps, how do changes normally reach the cluster?
   - A) An admin runs commands over SSH  B) Developers edit pods directly  C) The registry restarts the nodes  D) An agent in the cluster pulls the desired state from Git

4. A pod's log shows `exec format error`. What's the likely cause?
   - A) A missing Secret  B) The image was built for a different CPU type  C) DNS failure  D) Too few replicas

5. Which statement about Kubernetes Secrets is true?
   - A) They're encrypted because they use base64  B) They belong in the image  C) Base64 is only encoding, so access still has to be restricted  D) They can't be used by pods

6. You fixed a bug by editing a file inside a running container. What happens when the pod is replaced?
   - A) The fix is lost  B) The fix is saved to the image  C) The fix is copied to every replica  D) The fix is written to Git

**Answers:** 1-C, 2-A, 3-D, 4-B, 5-C, 6-A

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Linked Pages
- [[KCNA01 - Cloud Native Architecture]] · [[KCNA03 - Serverless Computing]] · [[cloud-native]] · [[kcna]]
- [[k3s-lab]]
