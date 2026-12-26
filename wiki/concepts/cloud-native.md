---
title: Cloud Native
type: concept
tags: [cloud-native, cncf, kubernetes, containers, declarative-api, service-mesh, microservices, serverless]
updated: 2026-12-26
---

# Cloud Native

**Definition:** a way to build and run workloads as loosely coupled systems that are secure, resilient, manageable and observable, on public, private or hybrid cloud. Based on the [CNCF definition v1.1](https://github.com/cncf/toc/blob/main/DEFINITION.md).

"Cloud native" describes **how** something is built, not **where** it runs. A k3s cluster at home can be cloud native. A VM patched by hand in AWS isn't.

## Building blocks
| Block | One line | Do you need it? |
|-------|----------|-----------------|
| [[containers\|Containers]] | App and dependencies in one image | Almost always |
| Declarative API | State the result, controllers keep it true | Always, with Kubernetes |
| Immutable infrastructure | Replace, never patch in place | Yes |
| Microservices | Small services deployed separately | When teams or scaling needs differ |
| Service mesh | mTLS, retries, traffic splitting, metrics between services | When you have many services |
| Serverless | Provider runs the servers | For event-driven or spiky work |
| Multi-tenancy | Teams share a platform safely | When clusters are shared |

## Which one do I need?
```mermaid
flowchart TD
    Q1{"Event-driven, or idle<br/>most of the time?"} -->|"yes"| SL["Serverless"]
    Q1 -->|"no"| Q2{"Do parts need separate<br/>releases or scaling?"}
    Q2 -->|"no"| MO["One container is fine<br/>(monolith)"]
    Q2 -->|"yes"| MS["Microservices"]
    MS --> Q3{"Need mTLS, retries or traffic<br/>splitting between services?"}
    Q3 -->|"no"| SVC["Kubernetes Services"]
    Q3 -->|"yes"| ME["Service mesh"]
```

## Decoupling
Keep anything site-specific out of the image: settings in a **ConfigMap**, passwords in a **Secret**, data in a **persistent volume**, other services by **DNS name**. Then one image runs everywhere.

## DevOps vs GitOps
DevOps is a way of working. GitOps is one deployment method: Git holds the desired state, and an agent (Argo CD, Flux) **pulls** it into the cluster and corrects drift.

## Serverless in one minute
The provider runs the servers; you pay for use. **FaaS** is one type. **Knative** brings it to Kubernetes, and **CloudEvents** gives events a common format. Trade-off: scaling to zero saves money but causes **cold starts**. Details: [[KCNA03 - Serverless Computing]].

## Scaling in one minute
| Need | Use |
|------|-----|
| More copies | HPA. Needs metrics-server and CPU **requests** |
| Bigger copies | VPA, or resize by hand |
| Scale on events, down to zero | KEDA |
| More nodes | Cluster Autoscaler, Karpenter |

HPA formula: pods × (current ÷ target), rounded up. Details: [[KCNA04 - Scalability]].

## Microservices in one minute
Small services, each updated and scaled separately. They find each other by **Service name through DNS**. Zero-downtime updates need several pods, a **readiness probe** and a clean shutdown. The cost: calls cross the network, so they can be slow or fail. Details: [[KCNA05 - Microservices]].

## 12-factor in one minute
A checklist for cloud apps. The four that cause most trouble: **config** outside the code (3), **stateless** processes (6), **clean shutdown** (9), **logs** to standard output (11). Details: [[KCNA06 - The 12-Factor App]].

## Standards in one minute
| Standard | Covers | Example |
|----------|--------|---------|
| OCI | Image format, registries, running a container | Docker images, runc |
| CRI | Kubernetes to container runtime | containerd |
| CNI | Pod networking | Flannel, Cilium |
| CSI | Storage | AWS EBS driver, Longhorn |

SMI (service mesh) was archived in 2023; **Gateway API** replaced it. Details: [[KCNA07 - Standards in Cloud Native Computing]].

## CNCF in one minute
Neutral home of Kubernetes, part of the Linux Foundation. Stages: **Sandbox** (experiment) → **Incubating** (growing) → **Graduated** (proven); **archived** means move away. The **TOC** votes on stages, and projects govern themselves. Details: [[KCNA08 - The Role of the CNCF]].

## SLI, SLO, SLA in one minute
**SLI** is what you measure, **SLO** is your target, **SLA** is a promise with consequences. The **error budget** is what the SLO allows to fail: 99.9% in 30 days is 43 minutes. Details: [[KCNA09 - Job Roles in a Cloud Native Environment]].

## See it in a cluster
```bash
kubectl get deployment web -o jsonpath='{.spec.replicas} wanted, {.status.readyReplicas} ready{"\n"}'
kubectl diff -f web.yaml        # what would change if you applied this file
kubectl apply -f web.yaml       # declare the desired state
```
`spec` is what you want. `status` is what exists. Controllers close the gap.

## Common mix-ups
- **Cloud native ≠ public cloud.** Private and hybrid count too.
- **Serverless ≠ no servers.** You just don't manage them.
- **Service ≠ service mesh.** A Service gives a stable address and spreads connections. A mesh adds security, retries and visibility.
- **Serverless ≠ FaaS.** FaaS is one type; serverless containers and databases count too.
- **Scalable ≠ elastic.** Scalable can grow. Elastic grows and shrinks automatically.
- **Immutable ≠ scalable.** Immutable means replaced, not modified. It makes scaling easier, but it isn't the same thing.
- **Portable ≠ any CPU.** An amd64 image fails on an ARM64 node with `exec format error`. Build multi-arch images.
- **Containers ≠ microservices.** A monolith can run in a container.

## Linked Lessons
- [[KCNA01 - Cloud Native Architecture]] · [[KCNA02 - Cloud Native Components]] · [[KCNA03 - Serverless Computing]] · [[KCNA04 - Scalability]] · [[KCNA05 - Microservices]] · [[KCNA06 - The 12-Factor App]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[KCNA08 - The Role of the CNCF]] · [[KCNA09 - Job Roles in a Cloud Native Environment]]
- [[L03 - Network Virtualization & Cloud Technologies]] · [[L08 - Modern Networks]]
