---
id: KCNA06
aliases: [KCNA06]
title: The 12-Factor App
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [12-factor, config, stateless, backing-services, build-release-run, logs, disposability, dev-prod-parity]
---

# KCNA06 — The 12-Factor App

## Summary
The 12-Factor App is a **checklist for applications that run well in the cloud**. It was written by developers who worked on the Heroku platform, before Kubernetes existed, and it still fits containers well. The core idea: **keep the app stateless, keep settings outside the code, and make every copy replaceable**.

---

## Core Concepts

### The 12 factors in four groups
```mermaid
flowchart LR
    subgraph A["Build it"]
        direction TB
        F1["1 Codebase"] ~~~ F2["2 Dependencies"] ~~~ F5["5 Build, release, run"]
    end
    subgraph B["Connect it"]
        direction TB
        F3["3 Config"] ~~~ F4["4 Backing services"] ~~~ F7["7 Port binding"]
    end
    subgraph C["Run and scale it"]
        direction TB
        F6["6 Processes"] ~~~ F8["8 Concurrency"] ~~~ F9["9 Disposability"]
    end
    subgraph E["Operate it"]
        direction TB
        F10["10 Dev/prod parity"] ~~~ F11["11 Logs"] ~~~ F12["12 Admin processes"]
    end
    A --> B --> C --> E
```
The grouping is only a memory aid. The official list is just numbered 1 to 12.

| # | Factor | In plain words | In Kubernetes |
|---|--------|----------------|---------------|
| 1 | **Codebase** | One repository per app, deployed many times | Git repository with a Dockerfile |
| 2 | **Dependencies** | List every library; assume nothing is installed | `package.json` and lock file, built into the image |
| 3 | **Config** | Settings live outside the code | ConfigMap, Secret |
| 4 | **Backing services** | Database, cache and queue are swappable by changing a setting | A URL in config, a Service name |
| 5 | **Build, release, run** | Three separate steps; never change code in production | CI builds an image, Helm or GitOps releases it |
| 6 | **Processes** | Keep nothing important in the app's memory or disk | Deployment, with data in a database |
| 7 | **Port binding** | The app listens on a port itself | `containerPort`, with a Service in front |
| 8 | **Concurrency** | Grow by running more copies | Replicas, HPA |
| 9 | **Disposability** | Start fast, stop cleanly | SIGTERM handling, probes |
| 10 | **Dev/prod parity** | Keep all environments alike | Same image everywhere |
| 11 | **Logs** | Write to standard output, don't manage log files | `kubectl logs`, log agent |
| 12 | **Admin processes** | Run one-time tasks separately, with the same code and config | Job, CronJob |

### Factor 3: one image, different settings
```mermaid
flowchart LR
    I["One image<br/>shop:1.4"] --> D["dev"]
    I --> S["staging"]
    I --> P["production"]
    CD["DB_HOST=db-dev"] --> D
    CS["DB_HOST=db-staging"] --> S
    CP["DB_HOST=db-prod"] --> P
```
**Quick test:** could you make the code public right now without leaking a password? If not, some config is still in the code.

### Factor 5: build, release, run
```mermaid
flowchart LR
    G["Code in Git"] -->|"build"| I["Image<br/>shop:1.4"]
    I --> R["Release 42 =<br/>image + config"]
    C["Config for<br/>production"] --> R
    R -->|"run"| P["Pods"]
    P -.->|"problem? go back"| O["Release 41"]
```
A release is an **image plus its config**, and it has its own number. That's what makes going back quick.

### Factor 6: why "stateless" matters
```mermaid
flowchart LR
    subgraph X["Breaks: session kept in the pod"]
        direction LR
        U1["User"] -->|"1. log in"| A1["pod A<br/>has the session"]
        U1 -->|"2. next click"| B1["pod B<br/>who are you?"]
    end
    subgraph Y["Works: session kept outside"]
        direction LR
        U2["User"] --> A2["pod A"]
        U2 --> B2["pod B"]
        A2 --> R[("Redis")]
        B2 --> R
    end
    X ~~~ Y
```
Any pod can disappear at any time. If the session is in its memory, the user is logged out.

### Factor 11: where logs go
```mermaid
flowchart LR
    A["App writes<br/>to stdout"] --> K["Log file<br/>on the node"]
    K -->|"kubectl logs"| Y["You"]
    K --> F["Log agent<br/>on every node"]
    F --> E[("Elasticsearch")]
    E --> B["Kibana"]
```

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| Dependencies use probes or init containers | This factor is about **libraries**: list them and package them with the app. Probes check health (factor 9). Init containers prepare things before the app starts |
| Separate build and run | There are **three** stages. *Release* sits in between and adds the config |
| Port binding happens in Services and routes | The **app** opens the port. A Service only sends traffic to it. "Routes" are an OpenShift feature |
| "Process module" | Process **model**: scale by adding processes |
| Logs are stored in the orchestration layer | Kubernetes keeps only **short-lived files on the node** (by default 5 files of 10 MiB per container), and they go when the pod is evicted. You add your own log storage |
| Ansible playbooks for admin tasks | A Kubernetes **Job** fits better, because it runs the same image and config as the app |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Stateless | The app keeps nothing it needs later in its own memory or disk |
| Backing service | Anything the app uses over the network: database, cache, queue, email |
| Release | A build combined with the config for one environment |
| SIGTERM | The signal asking a program to stop cleanly. Kubernetes waits 30 seconds by default, then forces it |
| Dev/prod parity | Development and production are as similar as possible |

---

## Real-World Connections
**Check your own Next.js + PostgreSQL app:**

| Factor | Common problem | Fix |
|--------|----------------|-----|
| 3 | `.env` committed to Git | Keep it in `.gitignore`; use a Secret. Change any password that was already pushed |
| 3 | `NEXT_PUBLIC_` values are fixed at **build** time | One image can't serve several environments with them. Read settings on the server instead |
| 6 | Uploads saved to a local folder | Object storage: S3 or Cloud Storage |
| 10 | SQLite on the laptop, PostgreSQL in production | PostgreSQL in both, using a container |
| 12 | Database migration runs when the app starts | Run it once as a Job before the rollout |

**k3s lab:** your Elasticsearch and Kibana stack is factor 11 in practice. Apps only print; the platform collects.

**Networking:** factors 4 and 7 come down to **names and ports**. The app listens on a port and finds others by DNS name, so nothing depends on a fixed IP address ([[L04 - Ports, Protocols & Services]]).

---

## Troubleshooting Scenario
**Scenario:** a web app works with 1 pod. After scaling to 3, users are logged out at random.

1. Scale back to 1 and the problem disappears, so it depends on **which pod** answers.
2. The app keeps sessions **in memory**. Pod B doesn't know a login that happened on pod A.
3. That breaks factor 6.

**Fix:** store sessions in Redis or the database. Sending each user to the same pod ("sticky sessions") hides the problem, but they're still logged out when that pod restarts. The 12-factor text says not to rely on it.

**Flowchart** (factor numbers in brackets):
```mermaid
flowchart LR
    S["Fine with 1 pod,<br/>breaks with 3"] --> Q{"What<br/>breaks?"}
    Q -->|"users get logged out"| A["Session in memory (6):<br/>move it to Redis"]
    Q -->|"uploads go missing"| B["Files on the pod's disk (6):<br/>use object storage"]
    Q -->|"job runs 3 times"| C["Job in the web app (12):<br/>use a CronJob"]
    Q -->|"too many DB connections"| D["Every pod opens more (8):<br/>add a connection pooler"]
```

---

## Hands-On Ideas
**See factors 3, 9 and 11 in a few minutes:**
```bash
kubectl create namespace cn-demo
kubectl create configmap app --from-literal=DB_HOST=db-dev -n cn-demo
kubectl create deployment app --image=busybox -n cn-demo -- sh -c 'while true; do echo "db is $DB_HOST"; sleep 5; done'
kubectl set env deployment/app --from=configmap/app -n cn-demo
kubectl rollout status deployment/app -n cn-demo
sleep 40; kubectl logs deployment/app --tail=2 -n cn-demo    # db is db-dev

# change the setting, not the image
kubectl patch configmap app -n cn-demo -p '{"data":{"DB_HOST":"db-prod"}}'
kubectl logs deployment/app --tail=2 -n cn-demo              # still db-dev
kubectl rollout restart deployment/app -n cn-demo
sleep 40; kubectl logs deployment/app --tail=2 -n cn-demo    # db is db-prod
kubectl delete namespace cn-demo                             # clean up
```
- Environment variables are read **once, at start**. Changing the ConfigMap does nothing until the pod restarts.
- The waits are there because the old pod takes about 30 seconds to go: this small script ignores SIGTERM. That's factor 9 done badly.

---

## Quiz
1. Where should a database password be kept?
   - A) In the code  B) Outside the code, for example in a Secret  C) In the Dockerfile  D) In the README

2. Which factor is broken if uploads are saved on the pod's own disk?
   - A) Codebase  B) Port binding  C) Dev/prod parity  D) Processes

3. What is a *release*?
   - A) A build plus its config  B) A Git branch  C) A running pod  D) A new repository

4. How should a 12-factor app handle logs?
   - A) Write to a file and rotate it  B) Email them  C) Write to standard output  D) Save them in the database

5. You need to run a database migration once. What fits best in Kubernetes?
   - A) A DaemonSet  B) A readiness probe  C) A Service  D) A Job

6. You changed a ConfigMap used as environment variables, but the app still has the old value. Why?
   - A) ConfigMaps can't be changed  B) Environment variables are read only when the container starts  C) The Service is wrong  D) The image must be rebuilt

**Answers:** 1-B, 2-D, 3-A, 4-C, 5-D, 6-B

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[12factor.net](https://12factor.net/) · [Kubernetes logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/) · [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/). Checked 2026-12-26.

## Linked Pages
- [[KCNA05 - Microservices]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[KCNA04 - Scalability]] · [[KCNA02 - Cloud Native Components]] · [[cloud-native]] · [[kcna]]
- [[L04 - Ports, Protocols & Services]] · [[k3s-lab]]
