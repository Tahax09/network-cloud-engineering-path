---
id: KCNA09
aliases: [KCNA09]
title: Job Roles in a Cloud Native Environment
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [roles, devops, sre, devsecops, sli, slo, sla, error-budget, reliability]
---

# KCNA09 — Job Roles in a Cloud Native Environment

## Summary
Cloud native work is split over new roles, such as cloud architect, DevOps engineer and **Site Reliability Engineer (SRE)**. The part to know best is how an SRE measures reliability: **SLI** is what you measure, **SLO** is your target, and **SLA** is the promise to customers, with consequences.

---

## Core Concepts

### Who does what
```mermaid
flowchart LR
    A["Cloud architect<br/>designs it"] --> B["Full stack developer<br/>builds the app"]
    B --> C["DevOps engineer<br/>automates build<br/>and release"]
    C --> D["SRE<br/>keeps it reliable"]
    S["Security engineer,<br/>DevSecOps engineer"] -.->|"in every step"| C
    E["Data engineer<br/>moves and stores data"] -.-> B
```
| Role | Main job | Typical question |
|------|----------|------------------|
| **Cloud architect** | Designs the infrastructure | Which regions, networks and services do we need? |
| **DevOps engineer** | Joins development and operations across the application's life | How does code get to production safely? |
| **Security engineer** | Protects the cloud environment | Who can access what? |
| **DevSecOps engineer** | DevOps with security built into every step | Does the pipeline catch unsafe images? |
| **Data engineer** | Manages large amounts of data | How does data get where it's needed? |
| **Full stack developer** | Builds the frontend, backend and database parts | How does this feature work from screen to database? |
| **SRE** | Keeps software reliable and scalable | Are we meeting our target, and what if we aren't? |

### DevOps and SRE
| | DevOps | SRE |
|---|--------|-----|
| What it is | A way of working | A concrete way to do it, started at **Google** |
| Main focus | Fast, safe delivery | Reliability, measured in numbers |
| Typical tools | CI/CD, infrastructure as code | SLOs, error budgets, monitoring, on-call |

Google's short description: SRE is what happens when you ask a **software engineer to design an operations team**.

### SLI, SLO, SLA
```mermaid
flowchart LR
    I["SLI<br/>what you measure<br/>99.95% of requests succeed"] -->|"compare with"| O["SLO<br/>your own target<br/>99.9%"]
    O -->|"stricter than"| A["SLA<br/>promise to customers<br/>99.5%, or money back"]
```
| | Question | Example | If you miss it |
|---|----------|---------|----------------|
| **SLI** (Indicator) | What do we measure? | 99.95% of requests succeeded | It's only a number |
| **SLO** (Objective) | What do we aim for? | 99.9% per month | The team changes priorities |
| **SLA** (Agreement) | What did we promise? | 99.5% per month | Customers get money back, for example |

**Memory aid:** **I** measure, **O**bjective is my goal, **A**greement is with someone else.

The SLO is stricter than the SLA on purpose, so you notice trouble **before** you break a promise.

### Error budget: how much may fail
| SLO | May fail in 30 days |
|-----|---------------------|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes |
| 99.95% | 22 minutes |
| 99.99% | 4 minutes |

```mermaid
flowchart TD
    A["SLO 99.9% in 30 days<br/>= 43 minutes may fail"] --> B{"Budget left?"}
    B -->|"yes"| C["Keep releasing<br/>new features"]
    B -->|"nearly gone"| D["Smaller, safer releases"]
    B -->|"no"| E["Stop risky releases,<br/>fix reliability first"]
```
100% is the wrong target. It's extremely expensive, and you could never release anything.

### Where to measure
```mermaid
flowchart LR
    U["User"] --> L["Load balancer"] --> W["Pods"] --> DB[("Database")]
    L -.->|"good place to measure:<br/>closest to the user"| M["Prometheus"]
    W -.->|"helps find the cause"| M
    M --> G["Grafana:<br/>SLI against SLO"]
```
Measure what the **user** experiences. "CPU is at 40%" isn't a good SLI, because users don't notice CPU.

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| The days of developers and administrators are over | Those jobs still exist, and network and system administrators are still needed. The work now overlaps more, and titles differ per company |
| SREs focus on "integration of software in the cloud" | Their focus is **reliability**: automation, monitoring, incidents, capacity |
| SLO example: latency under 50 ms | Add **how many** requests and **over what time**: "99% of requests under 50 ms, over 30 days". An average hides slow requests |
| SLAs are important for SREs | Yes, but business and legal teams usually write them. SREs mostly own the SLIs and SLOs |

---

## Key Terms
| Term | Definition |
|------|-----------|
| SLI | A measured value of service quality: latency, error rate, throughput, availability |
| SLO | Target for an SLI over a period |
| SLA | Agreement with users, with consequences |
| Error budget | How much failure the SLO allows: 100% minus the SLO |
| p99 latency | 99% of requests are faster than this value |
| On-call | Being the person who reacts when an alert comes in |

---

## Real-World Connections
**You've already met an SLA:** Google Cloud HA VPN promises **99.99%**, but only if you build it the required way, with redundant tunnels and dynamic routing ([[GCP58 - Lab - Configuring Google Cloud HA VPN]]). An SLA usually has conditions, so read them.

**SLOs add up.** An app that needs five services, each at 99.9%, reaches only about 99.5% ([[KCNA05 - Microservices]]).

**Which work in this wiki fits which role:**
| Work | Closest role |
|------|--------------|
| VPC, VPN, load balancing labs | Cloud or network engineer, cloud architect |
| k3s cluster with Kubeshark, Elasticsearch and Kibana | SRE, DevOps engineer |
| Next.js and PostgreSQL projects | Full stack developer |
| Wireshark analysis | Network engineer, SRE during incidents |

| | AWS | Google Cloud |
|---|-----|--------------|
| SLO tooling | CloudWatch Application Signals | Cloud Monitoring SLOs |

---

## Troubleshooting Scenario
**Scenario:** the SLO is 99.9% successful requests in 30 days. On day 12, a dashboard shows 99.85%.

1. The budget is 0.1%, and 0.15% failed. The budget is **used up**, with 18 days to go.
2. The failures all come from two releases, not from steady background errors.
3. **Now:** pause risky releases and fix the release process, for example with the missing readiness probe from [[KCNA05 - Microservices]].
4. **Check the SLA:** it's 99.5%, so no promise to customers is broken yet. That's what the gap is for.

**Flowchart:**
```mermaid
flowchart LR
    S["SLO missed"] --> Q{"Which SLI<br/>got worse?"}
    Q -->|"errors"| E{"Just after<br/>a release?"}
    E -->|"yes"| R["Roll back first,<br/>investigate later"]
    E -->|"no"| X["Check what it depends on:<br/>database, DNS, other services"]
    Q -->|"latency"| L{"CPU or memory<br/>at the limit?"}
    L -->|"yes"| H["Add pods"]
    L -->|"no"| T["Trace a slow request:<br/>query, network, other service"]
    Q -->|"throughput"| N["Is less traffic arriving?<br/>Load balancer, DNS"]
```

---

## Hands-On Ideas
**Measure an SLI, then spend some error budget:**
```bash
kubectl create namespace cn-demo
kubectl create deployment web --image=nginx --port=80 -n cn-demo
kubectl expose deployment web --port=80 -n cn-demo
kubectl rollout status deployment/web -n cn-demo

# 300 requests: status code and time for each one
kubectl run probe --image=curlimages/curl --restart=Never -n cn-demo -- sh -c 'for i in $(seq 300); do curl -s -o /dev/null -m 1 -w "%{http_code} %{time_total}\n" http://web; sleep 0.2; done'

# cause a short outage while it runs
sleep 20; kubectl scale deployment web --replicas=0 -n cn-demo
sleep 5;  kubectl scale deployment web --replicas=1 -n cn-demo

kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/probe --timeout=300s -n cn-demo
kubectl logs probe -n cn-demo > result.txt
awk '$1=="200"{ok++} END{printf "SLI: %.1f%% succeeded\n", ok/NR*100}' result.txt
awk '$1=="200"{print $2}' result.txt | sort -n | awk '{a[NR]=$1} END{print "median", a[int(NR*0.5)], " p99", a[int(NR*0.99)]}'

kubectl delete namespace cn-demo; rm result.txt    # clean up
```
**Question to answer:** would this meet an SLO of 99%? How many of the 300 requests may fail? (Three.)

---

## Quiz
1. "99% of requests finish within 200 ms over 30 days" is an example of what?
   - A) SLA  B) SLO  C) SLI  D) Error log

2. What makes an SLA different from an SLO?
   - A) It's a contract with consequences  B) It's always stricter  C) It's measured in milliseconds  D) Only developers use it

3. Where did SRE start?
   - A) Amazon  B) The CNCF  C) Microsoft  D) Google

4. The SLO is 99.9% over 30 days. About how much downtime is allowed?
   - A) 4 minutes  B) 7 hours  C) 43 minutes  D) None

5. The error budget is used up. What should the team do?
   - A) Lower the SLO quietly  B) Pause risky releases and work on reliability  C) Release faster  D) Turn off monitoring

6. Which is the best SLI for a web shop?
   - A) CPU use of the nodes  B) Number of pods  C) Size of the image  D) Share of requests that succeed

**Answers:** 1-B, 2-A, 3-D, 4-C, 5-B, 6-D

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
Google SRE book: [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/), [Introduction](https://sre.google/sre-book/introduction/). Checked 2026-12-26.

## Linked Pages
- [[KCNA08 - The Role of the CNCF]] · [[KCNA10 - Exploring Containers]] · [[KCNA05 - Microservices]] · [[KCNA04 - Scalability]] · [[cloud-native]] · [[kcna]]
- [[GCP58 - Lab - Configuring Google Cloud HA VPN]] · [[k3s-lab]]
