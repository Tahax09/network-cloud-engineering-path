---
id: KCNA08
aliases: [KCNA08]
title: The Role of the CNCF
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [cncf, linux-foundation, toc, sandbox, incubating, graduated, governance, open-source]
---

# KCNA08 — The Role of the CNCF

## Summary
The **Cloud Native Computing Foundation (CNCF)** is the neutral home of Kubernetes and many related projects. It's part of the **Linux Foundation**. Projects move through three stages, **Sandbox → Incubating → Graduated**, which tell you how mature they are. The **Technical Oversight Committee (TOC)** decides about stages, but the projects run themselves.

---

## Core Concepts

### How it's organized
```mermaid
flowchart TD
    LF["Linux Foundation"] --> C["CNCF<br/>since 2015"]
    C --> G["Governing Board<br/>money, marketing"]
    C --> T["TOC<br/>technical vision,<br/>approves projects"]
    C --> E["End users<br/>companies that use<br/>the projects"]
    T -.->|"guides, doesn't manage"| P["Projects<br/>govern themselves"]
```
| Group | Does | Doesn't |
|-------|------|---------|
| **Governing Board** | Budget, marketing, business matters | Make technical decisions |
| **TOC** (11 members) | Technical vision, accepts and promotes projects | Run the projects |
| **Projects** | Write the code, choose their own maintainers | - |

### The three stages
```mermaid
flowchart LR
    S["Sandbox<br/>experiment"] -->|"3 independent adopters,<br/>TOC vote"| I["Incubating<br/>growing"]
    I -->|"used in production,<br/>well governed, TOC vote"| G["Graduated<br/>proven"]
    G ~~~ A["Archived<br/>possible from any stage"]
```
| Stage | What it tells you | Examples |
|-------|-------------------|----------|
| **Sandbox** | Early and experimental. Big changes are normal, and it may fail | **k3s**, since August 2020 |
| **Incubating** | Stable core, growing number of users | CNI, gRPC, Longhorn |
| **Graduated** | Proven in production, clear governance, security checked | Kubernetes, Prometheus, Helm, containerd |
| **Archived** | No longer supported or recommended | Service Mesh Interface |

**Kubernetes was the first to graduate**, in March 2018. On 26 December 2026 the CNCF list had 41 graduated, 37 incubating and about 160 sandbox projects.

### What the stage means for you
A rule of thumb, not a CNCF rule. The stage describes the **project's** maturity in the CNCF process, not the quality of the code. k3s is a sandbox project, and many companies still run it in production.

```mermaid
flowchart LR
    S["Sandbox"] --> I["Incubating"]
    I --> G["Graduated"]
    S -.- R1["Test it in a lab"]
    I -.- R2["Production, with<br/>your own testing"]
    G -.- R3["Safe default"]
```

### Minimal viable governance
The CNCF sets **as few rules as possible**. A project needs a code of conduct, a documented way of making decisions, and an open way to become a maintainer. The TOC doesn't overrule a project's own technical choices.

**Why it matters:** no single company can take over a project, so it's safer to build on.

### Where the lecture is loose
| Lecture says | Rules today |
|--------------|-------------|
| Incubating projects are used in production by at least 3 companies | At least **3 independent adopters**. Test use can be enough here; **production** use is expected for graduation |
| Sandbox projects can be removed every 12 months | Sandbox projects used to have a yearly review. The current rules have no fixed 12 months. A project can be reviewed and archived **at any time, at any stage** |
| Sandbox projects show significant code maturity | They're described as **experimental**, with breaking changes expected |
| Projects aren't CNCF property | The **community** runs them, but the **name and logo** are transferred to the Linux Foundation |

**For the exam:** older questions may still expect "3 companies in production" for incubating and "committers from 2 organizations" for graduated.

---

## Key Terms
| Term | Definition |
|------|-----------|
| CNCF | Cloud Native Computing Foundation, started in 2015, part of the Linux Foundation |
| TOC | Technical Oversight Committee: technical vision and project approval |
| Vendor-neutral | Not controlled by one company |
| Maintainer / committer | Person allowed to approve changes to a project |
| Minimal viable governance | Only the rules that are really needed |
| CNCF Landscape | Map of cloud native projects and products. Being on it does **not** make something a CNCF project |

---

## Real-World Connections
### CNCF projects around a k3s cluster
```mermaid
flowchart TB
    subgraph L["Inside a k3s cluster"]
        direction LR
        K["Kubernetes<br/>graduated"] ~~~ C["containerd<br/>graduated"] ~~~ D["CoreDNS<br/>graduated"] ~~~ N["CNI<br/>incubating"]
    end
    subgraph X["Often added"]
        direction LR
        H["Helm<br/>graduated"] ~~~ P["Prometheus<br/>graduated"] ~~~ A["Argo<br/>graduated"] ~~~ O["Longhorn<br/>incubating"]
    end
    L ~~~ X
```
k3s itself is a CNCF **sandbox** project. Kibana and Elasticsearch aren't: they belong to the company Elastic.

**Compared with networking:** the IETF writes internet standards (RFCs) and the IEEE writes Ethernet and Wi-Fi standards. The CNCF mostly looks after **software** instead of documents, although some projects, such as CNI and CloudEvents, are specifications ([[KCNA07 - Standards in Cloud Native Computing]]).

**Cloud providers:** EKS, GKE and AKS all run the same Kubernetes. Neutral ownership is one reason you can move your knowledge, and most of your YAML, between them.

---

## Troubleshooting Scenario
**Scenario:** your team chose a service mesh in 2021 because it supported SMI. After a cluster upgrade its traffic rules stop working, and nobody answers the bug reports.

1. Check the project's page and its GitHub repository. The CNCF status is **archived**, and the last release is years old.
2. The cluster isn't broken. The tool simply stopped keeping up with Kubernetes.
3. **Fix:** move the rules to the successor, the Gateway API, with a mesh that supports it.
4. **Prevention:** check status and release dates of your tools once or twice a year.

**Flowchart for choosing a project:**
```mermaid
flowchart TD
    A["You want to use<br/>a CNCF project"] --> B{"Archived?"}
    B -->|"yes"| X["Don't start with it.<br/>Look for its successor"]
    B -->|"no"| C{"Graduated?"}
    C -->|"yes"| G["Good default.<br/>Still check that it fits"]
    C -->|"no"| D{"Recent releases, and<br/>maintainers from<br/>several companies?"}
    D -->|"yes"| T["Test it, and plan<br/>how to replace it"]
    D -->|"no"| W["Lab use only"]
```

---

## Hands-On Ideas
1. **List what your cluster runs** (read-only):
```bash
kubectl get pods -A -o jsonpath='{range .items[*].spec.containers[*]}{.image}{"\n"}{end}' | sort -u
```
2. Look up each one on [cncf.io/projects](https://www.cncf.io/projects/) and note: graduated, incubating, sandbox, or not CNCF.
3. Pick one that isn't graduated. When was its last release, and do its maintainers work for more than one company?

---

## Quiz
1. What is the correct order of the stages?
   - A) Incubating, Sandbox, Graduated  B) Sandbox, Graduated, Incubating  C) Sandbox, Incubating, Graduated  D) Graduated, Incubating, Sandbox

2. Who votes on moving a project to the next stage?
   - A) The TOC  B) The Governing Board  C) Google  D) The project's users

3. Which organization is the CNCF part of?
   - A) IEEE  B) Apache Software Foundation  C) IETF  D) Linux Foundation

4. What does "minimal viable governance" mean?
   - A) Projects have no rules  B) Projects govern themselves with only the necessary rules  C) The CNCF manages daily work  D) Each project needs a paid manager

5. Which was the first project to graduate?
   - A) Kubernetes  B) Helm  C) Docker  D) Istio

6. A tool you rely on is archived by the CNCF. What's the best response?
   - A) Nothing changes  B) Delete the cluster  C) Plan a move to a supported alternative  D) Wait for it to graduate

**Answers:** 1-C, 2-A, 3-D, 4-B, 5-A, 6-C

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[Project stages](https://github.com/cncf/toc/blob/main/process/README.md) · [Incubation criteria](https://github.com/cncf/incubation/blob/main/.github/ISSUE_TEMPLATE/template-incubation-application.md) · [Graduation criteria](https://github.com/cncf/toc/blob/main/.github/ISSUE_TEMPLATE/template-graduation-application.md) · [Archiving](https://github.com/cncf/toc/blob/main/process/archiving.md) · [CNCF charter](https://github.com/cncf/foundation/blob/main/charter.md). Checked 2026-12-26.

## Linked Pages
- [[KCNA07 - Standards in Cloud Native Computing]] · [[KCNA09 - Job Roles in a Cloud Native Environment]] · [[KCNA01 - Cloud Native Architecture]] · [[cloud-native]] · [[kcna]]
- [[k3s-lab]]
