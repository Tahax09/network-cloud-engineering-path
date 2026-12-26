---
id: KCNA04
aliases: [KCNA04]
title: Scalability
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [scalability, elasticity, autoscaling, hpa, vpa, keda, metrics-server, horizontal-scaling, vertical-scaling]
---

# KCNA04 — Scalability

## Summary
Scalability is the ability to **add capacity when it's needed**. **Horizontal** scaling adds more copies. **Vertical** scaling makes one copy bigger. Automatic scaling needs three things: **metrics**, a **target**, and a **minimum and maximum**.

---

## Core Concepts

### Horizontal vs vertical
```mermaid
flowchart TB
    subgraph HOR["Horizontal: more copies (scale out)"]
        direction LR
        H1["1 pod"] -->|"more requests"| H2["pod"] & H3["pod"] & H4["pod"]
    end
    subgraph VER["Vertical: a bigger copy (scale up)"]
        direction LR
        V1["1 CPU, 1 GB"] -->|"more load"| V2["4 CPU, 8 GB"] -->|"limit"| V3["Largest machine<br/>you can get"]
    end
    HOR ~~~ VER
```
| | Horizontal (out/in) | Vertical (up/down) |
|---|--------------------|--------------------|
| Change | Number of copies | CPU and memory per copy |
| Upper limit | High: add more nodes | The largest machine available |
| If one copy fails | The others keep working | Everything stops |
| App must | Run as several copies, so no state kept inside | Nothing special |
| Good for | Web and API services | Databases, older apps |

Cloud native prefers **horizontal**, because it also gives you spare copies.

### How the Horizontal Pod Autoscaler works
```mermaid
flowchart LR
    P["Pods"] -->|"CPU use"| MS["metrics-server"]
    MS --> HPA{"HPA:<br/>above or below<br/>target?"}
    HPA -->|"above"| UP["Add pods,<br/>up to max"]
    HPA -->|"on target"| OK["No change"]
    HPA -->|"below for a while"| DN["Remove pods,<br/>down to min"]
    UP --> P
    DN --> P
```
Kubernetes checks every **15 seconds** and calculates:

> **pods needed = current pods × (current value ÷ target)**, rounded up

| Current pods | CPU now | Target | Calculation | Result |
|--------------|---------|--------|-------------|--------|
| 3 | 90% | 60% | 3 × 1.5 = 4.5 | **5** |
| 4 | 30% | 60% | 4 × 0.5 = 2 | **2** |

- Scaling **down** waits about **5 minutes**, so a short dip doesn't remove pods you need again.
- The percentage is of the pod's CPU **request**, not of the node. No request means no percentage, and no scaling.

### Two layers: pods and nodes
```mermaid
flowchart LR
    T["More traffic"] --> H["HPA adds pods"] --> R{"Room on<br/>the nodes?"}
    R -->|"yes"| RUN["Pods run"]
    R -->|"no"| PEN["Pods stay<br/>Pending"]
    PEN --> CA["Node autoscaler<br/>adds a node"]
    CA --> RUN
```
The HPA only adds **pods**. If the nodes are full, something else has to add **nodes**.

### Which autoscaler?
```mermaid
flowchart TD
    A{"What is the problem?"} -->|"more requests"| B{"Can several copies<br/>run side by side?"}
    B -->|"yes"| H["Horizontal: HPA"]
    B -->|"no"| V["Vertical: bigger pod"]
    A -->|"pods sized wrong"| VPA["VPA: adjusts<br/>CPU and memory requests"]
    A -->|"events or queue length"| K["KEDA: can go to zero"]
    A -->|"pods Pending"| N["Node autoscaler"]
```

| Tool | Scales | Built into Kubernetes? |
|------|--------|------------------------|
| HPA | Number of pods | Yes, but needs metrics-server |
| VPA | CPU and memory of pods | Add-on |
| KEDA | Pods, from events such as queue length | Add-on (CNCF graduated) |
| Cluster Autoscaler, Karpenter | Nodes | Add-on, needs a cloud or an API that creates machines |

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| Vertical scaling is typical for virtual machines | Kubernetes does it too. Resizing a **running pod** is stable since v1.35 |
| VMs can grow "dynamically" | In public clouds, changing a VM's size normally means **stopping it first** |
| Autoscaling increases resilience | It protects against **load**. Protection from failures comes from running several copies on different nodes |

**Exam pair:** *scalability* is being able to grow. *Elasticity* is growing **and shrinking** automatically with demand ([[cloud-fundamentals]]).

---

## Key Terms
| Term | Definition |
|------|-----------|
| Horizontal scaling | Adding or removing copies (scale out, scale in) |
| Vertical scaling | Giving a copy more or less CPU and memory (scale up, scale down) |
| HPA | Horizontal Pod Autoscaler, changes the replica count |
| VPA | Vertical Pod Autoscaler, changes requests |
| metrics-server | Collects CPU and memory use for `kubectl top` and the HPA |
| Resource request | CPU and memory reserved for a container; the HPA's 100% mark |

---

## Real-World Connections
**k3s lab:** k3s ships with **metrics-server**, so the HPA works out of the box. There's no node autoscaler, because nothing can create new machines for you. When the nodes are full, new pods stay `Pending`.

| | AWS | Google Cloud |
|---|-----|--------------|
| Horizontal, VMs | Auto Scaling group | Managed instance group autoscaler |
| Vertical, VMs | Change the instance type | Change the machine type |
| Pods | HPA on EKS | HPA on GKE |
| Nodes | Karpenter | Cluster autoscaler |

**Networking:** horizontal scaling only helps if something spreads the traffic, which is the load balancer or Service in front ([[GCP39 - Load Balancing - Course Introduction]]). It also uses addresses: every pod needs an IP, so a small pod range limits how far you can scale.

---

## Troubleshooting Scenario
**Scenario:** you create an HPA. The app is overloaded but stays at 1 pod, and `kubectl get hpa` shows `cpu: <unknown>/50%`.

1. `<unknown>` means the HPA has **no number to work with**, so it does nothing.
2. `kubectl top pods` returns values, so metrics-server is fine.
3. `kubectl describe hpa web` reports a missing CPU request.

**Fix:** `kubectl set resources deployment web --requests=cpu=100m`. Within a minute or so the HPA shows a percentage and starts scaling.

**Flowchart:**
```mermaid
flowchart LR
    S["App is slow,<br/>HPA doesn't help"] --> T{"kubectl get hpa:<br/>TARGETS?"}
    T -->|"unknown"| M{"kubectl top pods<br/>works?"}
    M -->|"no"| M1["Fix metrics-server"]
    M -->|"yes"| M2["Add CPU requests<br/>to the pods"]
    T -->|"above target"| R{"REPLICAS = MAXPODS?"}
    R -->|"yes"| R1["Raise the maximum"]
    R -->|"no"| R2["Pods Pending:<br/>add node capacity"]
    T -->|"below target"| D["CPU isn't the limit:<br/>check database, locks,<br/>other services"]
```

---

## Hands-On Ideas
Watch the HPA scale on k3s:
```bash
kubectl create namespace cn-demo
kubectl create deployment web --image=nginx --port=80 -n cn-demo
kubectl set resources deployment web --requests=cpu=10m -n cn-demo
kubectl expose deployment web --port=80 -n cn-demo
kubectl apply -n cn-demo -f - <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
EOF
# create load, then watch (Ctrl+C to stop watching)
kubectl run load --image=busybox --restart=Never -n cn-demo -- /bin/sh -c 'while true; do wget -q -O- http://web >/dev/null; done'
kubectl get hpa web -n cn-demo -w
kubectl delete pod load -n cn-demo        # pods drop again after about 5 minutes
kubectl delete namespace cn-demo          # clean up
```
The tiny `10m` request is deliberate: it makes the target easy to pass.

---

## Quiz
1. Traffic doubles and you go from 3 pods to 6. What is this?
   - A) Vertical scaling  B) Horizontal scaling  C) A rolling update  D) Load shedding

2. An HPA has 4 pods at 75% CPU with a 50% target. How many pods does it want?
   - A) 4  B) 5  C) 8  D) 6

3. `kubectl get hpa` shows `<unknown>` but `kubectl top pods` works. What's missing?
   - A) CPU requests on the pods  B) A service mesh  C) An Ingress  D) A second node

4. The HPA added pods, but they stay `Pending`. What's needed?
   - A) A lower CPU target  B) A new Service  C) More node capacity  D) A larger image

5. What is a drawback of vertical scaling?
   - A) It needs a load balancer  B) It stops at the size of the largest machine  C) It works only for web servers  D) It needs several copies

6. Why does the HPA wait before scaling down?
   - A) To save metrics  B) To back up the pods  C) To restart the nodes  D) To avoid removing pods during a short dip

**Answers:** 1-B, 2-D, 3-A, 4-C, 5-B, 6-D

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) · [Resize container resources](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/) · [k3s packaged components](https://docs.k3s.io/installation/packaged-components). Checked 2026-12-26.

**Newer than the course:** from v1.37 an HPA can go to **zero** by default, but only with object or external metrics. CPU can't be measured when no pods exist.

## Linked Pages
- [[KCNA03 - Serverless Computing]] · [[KCNA05 - Microservices]] · [[KCNA01 - Cloud Native Architecture]] · [[cloud-native]] · [[kcna]]
- [[cloud-fundamentals]] · [[k3s-lab]]
