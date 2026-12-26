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
| Containers | App and dependencies in one image | Almost always |
| Declarative API | State the result, controllers keep it true | Always, with Kubernetes |
| Immutable infrastructure | Replace, never patch in place | Yes |
| Microservices | Small services deployed separately | When teams or scaling needs differ |
| Service mesh | mTLS, retries, traffic splitting, metrics between services | When you have many services |
| Serverless | Provider runs the servers | For event-driven or spiky work |
| Multi-tenancy | Teams share a platform safely | When clusters are shared |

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
- **Containers ≠ microservices.** A monolith can run in a container.

## Linked Lessons
- [[KCNA01 - Cloud Native Architecture]]
- [[L03 - Network Virtualization & Cloud Technologies]] · [[L08 - Modern Networks]]
