---
id: KCNA05
aliases: [KCNA05]
title: Microservices
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [microservices, monolith, rolling-update, zero-downtime, readiness-probe, cicd, service-discovery, east-west-traffic]
---

# KCNA05 — Microservices

## Summary
A microservices application is split into **small services that are built, updated and scaled separately**. Updating one part doesn't touch the rest, so releases are smaller and safer. The price: calls that used to stay inside one program now cross the **network**.

---

## Core Concepts

### What it looks like
```mermaid
flowchart LR
    U["User"] --> W["web"]
    W --> O["orders"]
    W --> C["catalog"]
    O --> P["payments"]
    O -->|"message, no waiting"| Q["queue"]
    Q --> E["email"]
    C --> CDB[("catalog DB")]
    O --> ODB[("orders DB")]
    P --> PDB[("payments DB")]
```
- Each service does **one job** and keeps **its own data**.
- Services talk through APIs, or through a queue when nobody needs to wait for the answer.

### Monolith vs microservices
| | Monolith | Microservices |
|---|----------|---------------|
| Update | The whole application | One service |
| Scale | Everything together | Only the busy part |
| If one part crashes | Often everything stops | The rest can keep working, if it's built to cope |
| Calls between parts | Inside one program: fast, reliable | Over the network: slower, can fail |
| Finding a bug | One log, one program | Follow a request through many services |
| Best for | Small teams, new products | Several teams releasing separately |

### How services find each other
```mermaid
flowchart LR
    CM["ConfigMap:<br/>PAYMENTS_URL=<br/>http://payments"] -->|"tells the address"| O["orders pod"]
    O -->|"1. who is payments?"| DNS["CoreDNS"]
    DNS -->|"2. Service IP"| O
    O -->|"3. request"| S["Service:<br/>payments"]
    S --> P1["payments pod 1"]
    S --> P2["payments pod 2"]
```
The ConfigMap only holds the **address**. The connection itself uses **DNS** and a **Service**, which spreads requests over the pods. Pods come and go, but the name `payments` stays the same.

### How an update avoids downtime
```mermaid
flowchart LR
    A["3 pods on v1"] --> B["Start one<br/>v2 pod"]
    B --> C{"Readiness<br/>probe passes?"}
    C -->|"no"| H["Rollout stops,<br/>v1 keeps serving"]
    C -->|"yes"| D["Send it traffic,<br/>stop one v1 pod"]
    D --> E{"Any v1<br/>pods left?"}
    E -->|"yes"| B
    E -->|"no"| F["Done: all on v2"]
```
This is a **rolling update**, the default for a Kubernetes Deployment. By default it may add 25% extra pods and take away 25%. With 3 pods that rounds to **1 extra, 0 missing**.

It takes three things to get zero downtime:
1. **More than one pod**
2. A **readiness probe**, so new pods get traffic only when they're ready
3. A **clean shutdown**, so old pods finish the requests they've started

### One pipeline per service
```mermaid
flowchart LR
    subgraph T1["Catalog team"]
        direction LR
        G1["code"] --> C1["test, build"] --> I1["catalog:2.4"]
    end
    subgraph T2["Payments team"]
        direction LR
        G2["code"] --> C2["test, build"] --> I2["payments:7.1"]
    end
    I1 -->|"deploys today"| K["Same cluster"]
    I2 -->|"deploys next week"| K
```
CI/CD tests, builds and deploys each service on its own schedule. No team waits for another.

### Do you need microservices?
```mermaid
flowchart TD
    A{"Several teams blocked<br/>by one release?"} -->|"yes"| M["Microservices make sense"]
    A -->|"no"| B{"One part needs very<br/>different scaling?"}
    B -->|"yes"| S["Split out only that part"]
    B -->|"no"| MO["Start with a monolith,<br/>in a container"]
```

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| Cloud native apps are microservices "by nature" | Very common, not required. A monolith can run well in a container too |
| Components are independent | Only with their own data and stable APIs. If they share a database and must be released together, it's a **distributed monolith**: the costs without the benefits |
| It makes development easier | Each **service** is simpler. The **whole system** is harder to test, secure and debug |
| Zero downtime comes from scalability | It comes from **rolling updates and readiness probes**. Several pods are needed, but aren't enough |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Microservice | A small service with one job, deployed on its own |
| Monolith | One application, built and deployed as a whole |
| Rolling update | Replacing old pods with new ones a few at a time |
| Readiness probe | A check that decides whether a pod gets traffic |
| Service discovery | Finding another service by name instead of IP address |
| Distributed monolith | Split into services, but they still have to be released together |

---

## Real-World Connections
**Networking:** microservices turn function calls into **east-west traffic**, meaning traffic between servers inside the network ([[L06 - Network Topologies, Architectures & Traffic Flows]]). Two effects:
- **Delays add up.** Five calls in a row at 10 ms each is 50 ms before any work is done.
- **Failures add up.** Five services in a row, each up 99.9% of the time, give about **99.5%** together. That's why timeouts and retries matter.

**k3s lab:** Kubeshark shows the calls between services, and Kibana lets you search all their logs in one place. Without tools like these, finding a fault across services is guesswork.

| | AWS | Google Cloud |
|---|-----|--------------|
| Run services | EKS, ECS | GKE, Cloud Run |
| Queue between services | SQS | Pub/Sub |
| Pipelines | CodePipeline | Cloud Build, Cloud Deploy |

**Full-stack work:** a Next.js app with PostgreSQL is a monolith, and that's a good choice for one developer. Split something out when there's a reason, such as a slow report that keeps blocking the site.

---

## Troubleshooting Scenario
**Scenario:** every release of `orders` gives users about 10 seconds of `502` errors, although it runs 3 pods.

1. The errors appear only **while new pods start**, so the new version itself isn't broken.
2. `kubectl get endpointslices` shows new pods receiving traffic immediately.
3. The app needs 10 seconds to start, and there's no readiness probe. Kubernetes treats "container is running" as "ready".

**Fix:** add a readiness probe that calls a health page, such as `/healthz`. New pods then wait for traffic until they can answer.

**Flowchart:**
```mermaid
flowchart LR
    S["Users see errors<br/>during a release"] --> T{"When exactly?"}
    T -->|"new pods starting"| R["No readiness probe:<br/>traffic arrives too early"]
    T -->|"old pods stopping"| G["No graceful shutdown:<br/>handle SIGTERM,<br/>add a short preStop wait"]
    T -->|"until all pods are v2"| C["v1 and v2 don't get along:<br/>keep APIs and database<br/>changes compatible"]
    T -->|"still there afterwards"| B["Bug in v2:<br/>kubectl rollout undo"]
```

---

## Hands-On Ideas
**Do a rolling update, then a broken one:**
```bash
kubectl create namespace cn-demo
kubectl create deployment web --image=nginx:1.28 --replicas=3 --port=80 -n cn-demo
kubectl rollout status deployment/web -n cn-demo

kubectl set image deployment/web nginx=nginx:1.29 -n cn-demo
kubectl get pods -n cn-demo -w                     # old and new swap one by one (Ctrl+C to stop)

kubectl set image deployment/web nginx=nginx:does-not-exist -n cn-demo
kubectl get pods -n cn-demo                        # new pod fails, the 3 old ones keep running
kubectl rollout undo deployment/web -n cn-demo     # back to the working version
kubectl delete namespace cn-demo                   # clean up
```
The broken release never reached users, because Kubernetes doesn't remove old pods until new ones are ready.

---

## Quiz
1. What is the main advantage of microservices?
   - A) They use less memory  B) They need no network  C) Parts can be updated and scaled separately  D) They're easier to debug

2. What decides whether a new pod gets traffic during a rolling update?
   - A) The readiness probe  B) The ConfigMap  C) The image size  D) The namespace

3. Ten services share one database and must be released together. What is this?
   - A) Serverless  B) A service mesh  C) A good microservices design  D) A distributed monolith

4. How should `orders` reach `payments` in Kubernetes?
   - A) By pod IP address  B) By Service name through DNS  C) By node name  D) Through a shared disk

5. A Deployment with 3 pods uses the default settings. How many pods may be missing during an update?
   - A) 3  B) 2  C) 0  D) 1

6. What is the main cost of microservices?
   - A) Calls go over the network, so they can be slow or fail  B) They can't be scaled  C) They only run on AWS  D) They can't use CI/CD

**Answers:** 1-C, 2-A, 3-D, 4-B, 5-C, 6-A

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/). Checked 2026-12-26.

## Linked Pages
- [[KCNA04 - Scalability]] · [[KCNA06 - The 12-Factor App]] · [[KCNA01 - Cloud Native Architecture]] · [[cloud-native]] · [[kcna]]
- [[L06 - Network Topologies, Architectures & Traffic Flows]] · [[k3s-lab]]
