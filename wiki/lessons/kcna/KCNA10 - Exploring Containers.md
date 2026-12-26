---
id: KCNA10
aliases: [KCNA10]
title: Exploring Containers
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 3 - Using Containers
objective: "Kubernetes Fundamentals (44%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [containers, images, registry, container-runtime, kernel, namespaces, cgroups, virtual-machines]
---

# KCNA10 — Exploring Containers

## Summary
A container is a **normal Linux process that is kept separate from the rest of the system** and brings its own files. Those files come from an **image**, which is stored in a **registry** and started by a **container runtime**. The big difference from a virtual machine: containers **share the host's kernel**, while every VM has its own.

---

## Core Concepts

### From image to container
```mermaid
flowchart LR
    D["Developer<br/>builds an image"] -->|"push"| R[("Registry<br/>Docker Hub, quay.io")]
    R -->|"pull"| H["Server with a<br/>container runtime"]
    H -->|"run"| C1["Container 1"]
    H -->|"run"| C2["Container 2"]
```
| Part | What it is | Compare with |
|------|-----------|--------------|
| **Image** | Read-only package: app, libraries, files | A recipe |
| **Container** | A running copy of an image | The meal. One recipe, many meals |
| **Registry** | Storage for images | An app store |
| **Container runtime** | Program that pulls images and starts containers | The kitchen |

Nothing is installed on the server. You pull the image, run it, and remove it without leaving anything behind.

### Reading an image name
```
quay.io / prometheus / prometheus : v3.0.0
registry    owner        image       tag
```
Leave parts out and defaults are filled in: `nginx` means **`docker.io/library/nginx:latest`**. Avoid `latest` in production, because it can point to a different image tomorrow.

### Containers vs virtual machines
```mermaid
flowchart TB
    subgraph V["Virtual machines"]
        direction TB
        HV["Hardware + hypervisor"] --> V1["VM 1<br/>own kernel<br/>libraries, app A"]
        HV --> V2["VM 2<br/>own kernel<br/>libraries, app B"]
    end
    subgraph C["Containers"]
        direction TB
        HK["Hardware + one Linux kernel"] --> C1["Container 1<br/>libraries, app A"]
        HK --> C2["Container 2<br/>libraries, app B"]
    end
    V ~~~ C
```
| | Virtual machine | Container |
|---|-----------------|-----------|
| What is virtualized | The hardware | The operating system's view |
| Kernel | One per VM | **Shared** with the host |
| Size | Hundreds of MB to many GB | A few MB to hundreds of MB |
| Start time | Seconds to minutes | Usually under a second |
| Isolation | Stronger | Weaker, because the kernel is shared |
| Can run another operating system | Yes | No, it must match the kernel |

**Real sizes, ARM64 download:** Alpine image 4 MB, Ubuntu image 29 MB, nginx image 61 MB. A *minimal* Ubuntu VM image is 200 MB.

They work well together: in the cloud, your containers normally run **inside VMs**.

### What makes it a container
```mermaid
flowchart LR
    P["A normal process<br/>on the host"] --> N["Namespaces<br/>limit what it can SEE"]
    P --> G["Cgroups<br/>limit what it can USE"]
    P --> F["Image<br/>gives it its own FILES"]
    N --> C["= a container"]
    G --> C
    F --> C
```
- **Namespaces** hide the rest: the container sees only its own processes, network and files.
- **Cgroups** set limits on CPU and memory.
- Both are features of the **Linux kernel**. That's what "containers are Linux" means.

### And on a Mac?
```mermaid
flowchart LR
    subgraph L["Linux server, k3s node"]
        direction TB
        K1["Linux kernel"] --> A1["Containers"]
    end
    subgraph M["Mac or Windows laptop"]
        direction TB
        K2["macOS or Windows"] --> VM["Small hidden Linux VM"] --> A2["Linux containers"]
    end
    L ~~~ M
```
macOS has no Linux kernel, so Docker Desktop runs a small Linux VM in the background.

### Container or VM?
```mermaid
flowchart TD
    A{"Needs its own kernel or<br/>another operating system?"} -->|"yes"| V["Virtual machine"]
    A -->|"no"| B{"Running code you<br/>don't trust?"}
    B -->|"yes"| S["VM, or a sandbox such as<br/>gVisor or Kata Containers"]
    B -->|"no"| C["Container"]
```

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| A kernel is 4 GB in size | Ubuntu's kernel with its drivers is about **100 MB**. Several GB is closer to a **whole operating system**. The argument still holds: 100 VMs carry 100 operating systems |
| Containers are operating system independent | Linux containers need a **Linux kernel**. The image must also match the **CPU type**, such as ARM64 or x86 |
| Containers run on top of the runtime | The runtime **starts** the container. After that, the process runs directly on the host's kernel |
| An image contains everything the app needs | Everything except the **kernel**, the **settings** and the **data** |
| All containers use the same operating system | The same **kernel**. The files can differ: an Alpine container runs fine on Ubuntu. Windows containers exist too, but need Windows servers |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Image | Read-only package an application is started from |
| Container | Isolated process started from an image |
| Registry | Server that stores and hands out images, such as Docker Hub or quay.io |
| Container runtime | Software that runs containers, such as containerd or CRI-O |
| Kernel | Core of the operating system, talks to the hardware |
| Hypervisor | Software that runs virtual machines |
| Namespace (Linux) | Limits what a process can see. **Not** the same as a Kubernetes namespace |
| Cgroup | Limits how much CPU and memory a process can use |

---

## Real-World Connections
**k3s lab:** your nodes run Ubuntu on ARM64, with **containerd** as the runtime. Every pod on a node uses that node's kernel. A kernel update therefore needs a node restart, and it affects all pods on it.

**Networking:** each container gets its own **network namespace**, with its own IP address and its own ports. That's why ten containers can all listen on port 80. In Kubernetes, containers in the **same pod** share one, so they can reach each other on `localhost`, but can't use the same port.

**Cloud:**
| | AWS | Google Cloud |
|---|-----|--------------|
| Registry | ECR | Artifact Registry |
| Containers without managing servers | Fargate | Cloud Run |
| Virtual machines | EC2 | Compute Engine |

**Docker Hub limits:** without logging in you get **100 downloads per 6 hours per IP address**. A whole office or cluster behind one NAT address shares that number.

---

## Troubleshooting Scenario
**Scenario:** you start an Ubuntu container to look around: `kubectl run box --image=ubuntu`. It never stays up, and the status becomes `CrashLoopBackOff`.

1. `kubectl logs box` is empty, so there's no error message.
2. `kubectl describe pod box` shows `Exit Code: 0`. The program ended **normally**.
3. A container lives only as long as its **main process**. Ubuntu's is a shell, and with nobody typing it exits right away. Kubernetes restarts it, again and again.

**Fix:** give it something to do: `kubectl run box --image=ubuntu -- sleep 3600`. This is the classic mistake of treating a container like a VM.

**Flowchart:**
```mermaid
flowchart LR
    S["Container<br/>doesn't run"] --> Q{"What do<br/>you see?"}
    Q -->|"image can't be pulled"| P["Check name, tag, login<br/>and pull limit"]
    Q -->|"exec format error"| X["Image is for another<br/>CPU type: ARM64 or x86"]
    Q -->|"exit code 0"| Z["Main process finished:<br/>nothing left to run"]
    Q -->|"exit code 127"| N["Command not found<br/>in the image"]
    Q -->|"exit code 137"| O["Killed, often because<br/>of the memory limit"]
```

---

## Hands-On Ideas
**Prove that a container is just a process on a shared kernel:**
```bash
kubectl create namespace cn-demo
kubectl run box --image=alpine:3.22 -n cn-demo -- sleep 600
kubectl wait --for=condition=Ready pod/box -n cn-demo --timeout=60s
kubectl get pod box -n cn-demo -o wide               # note the node it runs on

kubectl exec box -n cn-demo -- cat /etc/os-release   # files: Alpine
kubectl exec box -n cn-demo -- ps                    # sees only its own processes
kubectl exec box -n cn-demo -- uname -r              # kernel version

# now on that node
uname -r                                             # the same kernel version
ps aux | grep "[s]leep 600"                          # the container's process, visible on the host

kubectl delete namespace cn-demo                     # clean up
```
**On a Mac with Docker:** compare `uname -r` with `docker run --rm alpine:3.22 uname -r`. They differ, because the container uses the kernel of the hidden Linux VM.

---

## Quiz
1. What do all containers on one host share?
   - A) Their files  B) Their IP address  C) The host's kernel  D) Their main process

2. Where do container images come from?
   - A) A registry  B) A hypervisor  C) A kernel  D) A namespace

3. Which part starts and manages containers on a server?
   - A) The registry  B) The image  C) The load balancer  D) The container runtime

4. Which statement about virtual machines is correct?
   - A) They share one kernel  B) Each one has its own kernel  C) They're always smaller than containers  D) They can't run in the cloud

5. A container stops immediately with exit code 0. What happened?
   - A) Its main process finished  B) It ran out of memory  C) The image wasn't found  D) The CPU type is wrong

6. Which Linux feature limits how much memory a container can use?
   - A) Namespaces  B) Images  C) Registries  D) Cgroups

**Answers:** 1-C, 2-A, 3-D, 4-B, 5-A, 6-D

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) · [Docker Hub pull limits](https://docs.docker.com/docker-hub/usage/) · [Kubernetes images](https://kubernetes.io/docs/concepts/containers/images/) · [Exit codes](https://docs.docker.com/engine/containers/run/). Checked 2026-12-26.

## Linked Pages
- [[containers]] · [[KCNA11 - Understanding Namespaces and Cgroups]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[KCNA01 - Cloud Native Architecture]] · [[kcna]]
- [[L03 - Network Virtualization & Cloud Technologies]] · [[k3s-lab]]
