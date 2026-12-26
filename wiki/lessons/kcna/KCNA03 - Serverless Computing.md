---
id: KCNA03
aliases: [KCNA03]
title: Serverless Computing
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [serverless, faas, knative, cloudevents, cold-start, scale-to-zero, cloud-run, lambda, vpc-access]
---

# KCNA03 — Serverless Computing

## Summary
With serverless you hand over **code or a container**, and the provider runs the servers, scales them and charges for use. The servers still exist; they just aren't your job. Three names to know for the exam: **FaaS** (the most common form), **Knative** (serverless on Kubernetes) and **CloudEvents** (a standard format for events).

---

## Core Concepts

### What happens when a request arrives
```mermaid
flowchart LR
    E["Event:<br/>HTTP, upload, message"] --> Q{"Instance<br/>running?"}
    Q -->|"yes: warm"| R["Run your code"]
    Q -->|"no: cold start"| S["Fetch and start it"]
    S --> R
    R --> I["Idle"]
    I -->|"no more traffic"| Z["Scale to zero"]
```
- **Warm:** an instance is already running, so the answer is fast.
- **Cold start:** nothing is running, so one has to start first. That's the price of scaling to zero.

### Types of serverless
```mermaid
flowchart TB
    SL["Serverless:<br/>provider runs<br/>the servers"] --> F["FaaS<br/>you ship a function"]
    SL --> C["Serverless containers<br/>you ship an image"]
    SL --> M["Managed services<br/>you bring data"]
    F --> F1["AWS Lambda,<br/>Azure Functions"]
    C --> C1["Cloud Run,<br/>AWS Fargate"]
    M --> M1["DynamoDB,<br/>BigQuery"]
```

### Who manages what
| | VM | Kubernetes | Serverless |
|---|----|-----------|------------|
| Code | You | You | You |
| Scaling | You | You set the rules | Provider |
| Operating system patches | You | You, or a managed service | Provider |
| Cost at zero traffic | Full | Nodes still cost money | Little or nothing |
| Limits on run time and size | None | Few | Yes |

### Knative: serverless on Kubernetes
Knative is an add-on with two main parts. **Serving** runs and scales containers, down to zero. **Eventing** delivers events to them. It became a CNCF **graduated** project in September 2025.

```mermaid
flowchart LR
    U["Request"] --> G["Ingress<br/>gateway"]
    G -->|"pods running"| QP
    G -->|"scaled to zero"| A["Activator:<br/>holds the request"]
    A -->|"asks for a pod"| AS["Autoscaler"]
    AS -->|"0 to 1"| QP
    A -->|"forwards when ready"| QP
    subgraph P["Your pod"]
        QP["queue-proxy"] --> APP["your<br/>container"]
    end
```
The **activator** is the clever part. When no pod exists, it holds the request, asks for a pod, then passes the request on. A plain Kubernetes Service can't do that.

### CloudEvents: one format for events
```mermaid
flowchart LR
    S1["Google Eventarc"] --> CE
    S2["Azure Event Grid"] --> CE
    S3["Your own app"] --> CE
    CE["CloudEvents format:<br/>id, source,<br/>specversion, type"] --> H1["Cloud Run"]
    CE --> H2["Azure Functions"]
    CE --> H3["Knative service"]
```
Without a standard, each cloud describes "a file was uploaded" differently. CloudEvents fixes the common fields; four are required:
```json
{
  "specversion": "1.0",
  "id": "a1b2-c3d4",
  "source": "/lab/uploads",
  "type": "com.example.file.uploaded",
  "data": { "name": "report.pdf" }
}
```

### Is serverless a good fit?
```mermaid
flowchart TD
    A{"Traffic spiky,<br/>or often zero?"} -->|"no, steady"| K["Kubernetes or VMs,<br/>often cheaper"]
    A -->|"yes"| B{"Each task ends within<br/>the time limit?"}
    B -->|"no"| J["Kubernetes Job or VM"]
    B -->|"yes"| C{"Keeps state in memory<br/>or on local disk?"}
    C -->|"yes"| K2["Move the state to a<br/>database first"]
    C -->|"no"| SV["Serverless fits"]
    K2 --> SV
```

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| FaaS is how serverless is offered | FaaS is **one type**. Serverless containers and databases count too |
| Developers "don't worry about anything" in infrastructure | You still set memory, timeouts, permissions and **network access** |
| CloudEvents standardizes FaaS | It standardizes the **event data**, not functions or how they're packaged |
| Container images are the common format | Common, but not the only one. AWS Lambda takes a `.zip` **or** an image |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Serverless | The provider runs and scales the servers; you pay for use |
| FaaS | Function as a Service: short pieces of code started by events |
| Cold start | Extra delay while the first instance starts |
| Scale to zero | No instances run when there's no traffic |
| Knative | Kubernetes add-on for serverless: Serving and Eventing |
| CloudEvents | CNCF specification for describing events the same way everywhere |

---

## Real-World Connections
| | k3s lab | AWS | Google Cloud | Azure |
|---|---------|-----|--------------|-------|
| Functions | Knative Functions | Lambda | Cloud Run functions | Functions |
| Containers | Knative Serving | Fargate | Cloud Run | Container Apps |

**Networking:** serverless apps run **outside your VPC** by default, so they can't reach a private database until you connect them. On Google Cloud that's Serverless VPC Access or Direct VPC egress ([[GCP07 - Private Connection Options - Overview]], [[gcp-private-access]]). On AWS you attach the Lambda function to your subnets.

**Full-stack work:** a Next.js site with little traffic suits Cloud Run. Watch the database: many instances starting at once can use up PostgreSQL's connections, so put a connection pooler such as PgBouncer in between.

---

## Troubleshooting Scenario
**Scenario:** an internal tool runs on Cloud Run. The first person each morning waits 6 seconds; everyone after that gets an answer in 80 ms.

1. Only the **first** request after a quiet period is slow, so it's a cold start, not slow code.
2. Check the image size and what the app does at startup.
3. **Fix:** use a smaller image, do less at startup, or keep one instance running (`min-instances=1`). The last one costs money while idle, so decide whether 6 seconds once a day matters.

**Flowchart:**
```mermaid
flowchart LR
    S["Serverless app<br/>slow or failing"] --> T{"When does<br/>it happen?"}
    T -->|"first request after idle"| C["Cold start: smaller image,<br/>or keep one instance warm"]
    T -->|"only at peak"| L["Concurrency limit, or no<br/>free database connections"]
    T -->|"only long tasks"| TO["Time limit: split the work<br/>or use a Job"]
    T -->|"every request"| D{"Calls something<br/>private?"}
    D -->|"yes"| V["Connect it to the VPC,<br/>check firewall rules"]
    D -->|"no"| P["Slow code or query:<br/>check logs and traces"]
```

---

## Hands-On Ideas
**Scale to zero by hand** and see why Knative needs an activator:
```bash
kubectl create namespace cn-demo
kubectl create deployment web --image=nginx --port=80 -n cn-demo
kubectl expose deployment web --port=80 -n cn-demo
kubectl scale deployment web --replicas=0 -n cn-demo
kubectl run test --rm -i --restart=Never --image=curlimages/curl -n cn-demo -- curl -m 5 http://web   # fails: nobody is home
kubectl scale deployment web --replicas=1 -n cn-demo
time kubectl rollout status deployment/web -n cn-demo      # roughly your cold start
kubectl delete namespace cn-demo
```
The request failed because a normal Service doesn't wait for a pod or start one.

---

## Quiz
1. What is a cold start?
   - A) Starting a server in a new data center  B) A failed deployment  C) The first request of a new user  D) The delay while a new instance starts because none was running

2. Which project adds serverless to Kubernetes?
   - A) Helm  B) Knative  C) Prometheus  D) Flannel

3. What does CloudEvents standardize?
   - A) How event data is described  B) Container image formats  C) Function prices  D) Network policies

4. Which workload fits serverless **least**?
   - A) Resizing images after upload  B) A webhook called a few times a day  C) A steady, busy service that keeps state in memory  D) A form with traffic spikes

5. A Lambda function can't reach a database on a private IP. What's the likely cause?
   - A) A cold start  B) The function isn't connected to the VPC  C) The image is too big  D) CloudEvents is missing

6. In Knative, what holds a request while a service is scaled to zero?
   - A) The activator  B) CoreDNS  C) The kubelet  D) etcd

**Answers:** 1-D, 2-B, 3-A, 4-C, 5-B, 6-A

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[Knative](https://www.cncf.io/projects/knative/) · [CloudEvents specification](https://github.com/cloudevents/spec) · [AWS Lambda limits](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) (time limit is now 30 minutes; older guides say 15). Checked 2026-12-26.

## Linked Pages
- [[KCNA02 - Cloud Native Components]] · [[KCNA04 - Scalability]] · [[cloud-native]] · [[kcna]]
- [[gcp-private-access]] · [[k3s-lab]]
