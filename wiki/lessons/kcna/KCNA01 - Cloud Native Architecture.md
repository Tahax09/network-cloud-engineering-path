---
id: KCNA01
aliases: [KCNA01]
title: Cloud Native Architecture
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [cloud-native, cncf, containers, declarative-api, desired-state, serverless, service-mesh, microservices, immutable-infrastructure]
---

# KCNA01 — Cloud Native Architecture

## Summary
Cloud native means building applications as **small, loosely coupled pieces** that run on any cloud and are managed by automation. The lecture introduces five building blocks: **containers, declarative APIs, microservices, service mesh and serverless**. The one to understand deeply is the declarative API, because all of Kubernetes works that way.

---

## Core Concepts

### How the pieces fit
```mermaid
flowchart TB
    YOU["You: YAML in Git"] -->|"desired state"| API["Declarative API<br/>(Kubernetes API server)"]
    API --> CTRL["Controllers<br/>keep actual = desired"]
    CTRL --> A & B & C
    subgraph APP["One application, split into microservices"]
        A["web<br/>container"] <-->|"service mesh:<br/>routing, mTLS, metrics"| B["orders<br/>container"]
        B <--> C["payments<br/>container"]
    end
    APP --> SRV["Servers: still there, hidden from the app"]
```

### The building blocks
| Block | In plain words | Problem it solves |
|-------|----------------|-------------------|
| **Containers** | App plus its dependencies in one package | "Works on my machine" |
| **Declarative API** | You state the result you want; the system gets there and stays there | Manual steps, drift |
| **Microservices** | One app split into small services, each deployed on its own | One change means redeploying everything |
| **Service mesh** | A layer that handles service-to-service traffic | Retries, encryption and metrics rewritten in every app |
| **Serverless** | You ship code or a container; the provider runs the servers | Managing and paying for idle machines |

CNCF's own definition (v1.1) adds two more: **immutable infrastructure** (replace, don't patch) and **multi-tenancy** (several teams safely sharing one platform).

### Declarative vs imperative
| | Imperative | Declarative |
|---|-----------|-------------|
| You say | *How*: "start 3 containers" | *What*: "3 should be running" |
| Example | `docker run ...` three times | `replicas: 3` in YAML |
| One dies at 3 a.m. | Stays dead until someone acts | Replaced automatically |

Kubernetes controllers compare desired and actual state **continuously**. Terraform is declarative too, but it only compares when you run `plan` or `apply`.

**The reconciliation loop**, which never stops running:
```mermaid
flowchart LR
    D["You declare:<br/>replicas: 3"] --> C{"Controller:<br/>actual = desired?"}
    C -->|"yes"| W["Do nothing,<br/>keep watching"]
    C -->|"no, only 2 running"| F["Start 1 pod"]
    W --> C
    F --> C
```

### Monolith vs microservices
```mermaid
flowchart TB
    subgraph MONO["Monolith: one package, one release"]
        direction LR
        M["web + orders + payments"] --> MDB[("one database")]
    end
    subgraph MICRO["Microservices: separate releases and scaling"]
        direction LR
        W["web"] --> O["orders"]
        W --> P["payments"]
        O --> ODB[("orders DB")]
        P --> PDB[("payments DB")]
    end
    MONO ~~~ MICRO
```

### Service vs service mesh
```mermaid
flowchart TB
    subgraph S1["Kubernetes Service only"]
        direction LR
        A1["web"] -->|"plain traffic"| SV["Service:<br/>orders"]
        SV --> B1["orders pod 1"]
        SV --> B2["orders pod 2"]
    end
    subgraph S2["With a service mesh"]
        direction LR
        A2["web app"] --> X1["proxy"]
        X1 <-->|"mTLS, retries, metrics"| X2["proxy"]
        X2 --> B3["orders app"]
        CP["mesh control plane"] -.->|"rules, certificates"| X1
        CP -.-> X2
    end
    S1 ~~~ S2
```

This shows the common sidecar design, with one proxy beside each app. Some meshes run a shared proxy per node instead.

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| Cloud native applications "are serverless" | Serverless is **one option**. Most Kubernetes apps run on nodes that someone manages, and they're still cloud native |
| Applications "communicate to the declarative API" | Usually **you and your tools** (`kubectl`, CI/CD) do. The application itself often never calls it |
| Service mesh directs traffic between applications | Basic routing is already done by a Kubernetes **Service**. A mesh is optional and adds mTLS, retries, traffic splitting and metrics |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Cloud native | Loosely coupled, automated systems that are resilient, manageable and observable, on public, private or hybrid cloud |
| Desired state | What you declared should exist |
| Reconciliation | The loop that moves actual state toward desired state |
| Loose coupling | One part can change or fail without breaking the others |
| mTLS | Both sides of a connection prove their identity and encrypt traffic |
| Immutable infrastructure | Servers and containers are replaced with a new version, never edited in place |

---

## Real-World Connections
| Block | k3s lab | AWS | Google Cloud |
|-------|---------|-----|--------------|
| Containers | containerd | ECS, EKS | GKE |
| Declarative API | `kubectl apply` | CloudFormation | Infrastructure Manager |
| Service mesh | Not installed by default (Linkerd or Istio) | VPC Lattice (closest) | Cloud Service Mesh |
| Serverless | Not built in (Knative) | Lambda, Fargate | Cloud Run |

**Networking view:** the declarative API is a control plane and the running containers are the data plane, the same split as SDN in [[L08 - Modern Networks]]. Service mesh repeats it: a control plane programs proxies, and the proxies carry the traffic.

---

## Troubleshooting Scenario
**Scenario:** traffic is high, so you run `kubectl scale deployment web --replicas=5`. The next morning there are 2 replicas again, and nobody admits touching it.

1. Nothing is broken. Something else **declares** `replicas: 2` and put it back.
2. Find out what:
   - `kubectl get hpa`: is an autoscaler controlling the count?
   - `kubectl get deployment web -o yaml --show-managed-fields`: which tool last set `replicas`?
   - Does a pipeline, Helm release, Argo CD or Flux apply this app from Git?
3. **Fix:** change the source, either the YAML in Git or the autoscaler's `minReplicas`. A manual change lasts only until the next sync.

**Flowchart:**
```mermaid
flowchart TD
    S["Replicas went back to 2"] --> H{"kubectl get hpa:<br/>autoscaler on this app?"}
    H -->|"yes"| H1["Raise minReplicas"]
    H -->|"no"| M{"--show-managed-fields:<br/>who set replicas?"}
    M -->|"Argo CD or Flux"| G["Change the YAML in Git"]
    M -->|"Helm"| V["Change the values,<br/>then helm upgrade"]
    M -->|"pipeline or kubectl"| P["Change the file<br/>that gets applied"]
```

**Lesson:** in a declarative system, fix the declaration, not the running object.

---

## Hands-On Ideas
Watch reconciliation in the k3s lab, in a throwaway namespace:
```bash
kubectl create namespace cn-demo
kubectl create deployment web --image=nginx --replicas=2 -n cn-demo
kubectl get pods -n cn-demo                    # note the pod names
kubectl delete pod -n cn-demo -l app=web       # "kill" both
kubectl get pods -n cn-demo                    # two new pods, new names
kubectl delete namespace cn-demo               # clean up
```
The pods came back because you deleted the pods, not the declaration. Delete the Deployment and they stay gone.

---

## Quiz
1. What makes an API declarative?
   - A) It uses JSON  B) You describe the desired state and the system works to reach it  C) You list each step in order  D) It only runs in public clouds

2. What does "serverless" mean?
   - A) There are no servers  B) The app runs in the browser  C) The servers exist, but the provider manages them  D) Kubernetes isn't allowed

3. Which feature needs a service mesh rather than a plain Kubernetes Service?
   - A) A stable IP for a group of pods  B) Spreading connections across pods  C) A DNS name  D) Automatic mTLS and retries between services

4. You delete a pod that belongs to a Deployment. What happens?
   - A) A replacement pod is created  B) The Deployment is deleted  C) Nothing runs until you reapply the YAML  D) The node restarts

5. What is the main benefit of microservices?
   - A) Fewer network calls  B) Each service can be deployed and scaled on its own  C) No monitoring needed  D) One database for everything

6. A security patch is out. Which approach is immutable infrastructure?
   - A) SSH in and run `apt upgrade`  B) Edit files inside the container  C) Build a new image and roll it out  D) Restart the old container

**Answers:** 1-B, 2-C, 3-D, 4-A, 5-B, 6-C

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Linked Pages
- [[KCNA02 - Cloud Native Components]] — next lesson
- [[cloud-native]] — quick reference · [[kcna]] — course progress
- [[cloud-fundamentals]] · [[L08 - Modern Networks]] · [[k3s-lab]]
