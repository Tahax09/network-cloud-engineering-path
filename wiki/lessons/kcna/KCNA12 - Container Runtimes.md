---
id: KCNA12
aliases: [KCNA12]
title: Container Runtimes
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 3 - Using Containers
objective: "Kubernetes Fundamentals (44%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [container-runtime, containerd, cri-o, runc, crun, docker, podman, cri, oci, dockershim]
---

# KCNA12 — Container Runtimes

## Summary
A **container engine** (Docker, Podman) is the tool people use. A **container runtime** does the work underneath. **containerd** and **CRI-O** manage images and containers, and **runc** starts the actual process. Kubernetes talks to containerd or CRI-O through the **CRI**. It doesn't need Docker.

---

## Core Concepts

### How everything fits together
```mermaid
flowchart LR
    K["Kubernetes<br/>(kubelet)"] -->|"CRI"| C["containerd"]
    K -->|"CRI"| O["CRI-O"]
    D["Docker"] --> C
    C -->|"OCI"| R["runc<br/>or crun"]
    O -->|"OCI"| R
    P["Podman"] -->|"OCI"| R
    R --> X["Running<br/>container"]
```
Read it from left to right: who asks, who manages, who starts.

### Three layers, three jobs
```mermaid
flowchart LR
    E["Engine<br/>Docker, Podman<br/><br/>your commands,<br/>builds images"]
    H["High-level runtime<br/>containerd, CRI-O<br/><br/>pulls images,<br/>prepares storage<br/>and network"]
    L["Low-level runtime<br/>runc, crun<br/><br/>sets up namespaces<br/>and cgroups,<br/>starts the process"]
    E --> H --> L
```
| Layer | Examples | Does |
|-------|----------|------|
| **Engine** | Docker, Podman | Commands for people, builds images |
| **High-level runtime** | containerd, CRI-O | Pulls images, manages containers, prepares storage and network |
| **Low-level runtime** | runc, crun | Creates namespaces and cgroups, starts the process, then exits |

### The four engines from the lecture
| Engine | In short |
|--------|----------|
| **Docker** | Made containers popular. Uses containerd |
| **Podman** | Red Hat's alternative. Nearly the same commands, no daemon |
| **LXC** | Older than Docker. Meant to feel like a small Linux system, not one app |
| **systemd-nspawn** | Part of systemd, for simple containers on one Linux machine |

### With or without a daemon
```mermaid
flowchart LR
    subgraph A["Docker: with a daemon"]
        direction LR
        A1["docker<br/>command"] --> A2["dockerd<br/>always running,<br/>normally as root"] --> A3["container"]
    end
    subgraph B["Podman: no daemon"]
        direction LR
        B1["podman<br/>command"] --> B2["container<br/>under your own user"]
    end
    A ~~~ B
```
A **daemon** is a program that's always running in the background. Podman doesn't have one, and it's built to run containers **without root**. Docker can also run without root, but you have to set that up.

### How we got here
```mermaid
flowchart LR
    A["2008<br/>LXC"] --> B["2013<br/>Docker"]
    B --> C["2015<br/>OCI founded,<br/>runc split off"]
    C --> D["2017<br/>containerd<br/>joins the CNCF"]
    D --> E["2022<br/>Kubernetes 1.24<br/>drops dockershim"]
```
**Dockershim** was the piece that let Kubernetes talk to Docker. When it was removed in v1.24, clusters moved to containerd or CRI-O. Images didn't change, because they follow the OCI format.

### Why containers survive a runtime restart
```mermaid
flowchart LR
    C["containerd<br/>can restart or be updated"] -.->|"starts it, then<br/>isn't needed"| S1["shim"]
    C -.-> S2["shim"]
    S1 --> P1["container 1<br/>keeps running"]
    S2 --> P2["container 2<br/>keeps running"]
```
A small helper, the **shim**, stays next to each container. So you can restart or update containerd without stopping your applications.

### Which command do I use?
```mermaid
flowchart TD
    A{"Where are you?"} -->|"on my laptop"| B["docker or podman"]
    A -->|"working with a cluster"| C["kubectl"]
    A -->|"on a node, and<br/>kubectl doesn't help"| D["crictl<br/>k3s: sudo k3s crictl"]
```

### Where the lecture is wrong or loose
| Lecture says | More precisely |
|--------------|----------------|
| Podman talks to **CRI-O** | **Wrong.** Podman starts containers through **runc or crun directly**. CRI-O is made for **Kubernetes** only. They share some libraries, which explains the mix-up |
| CRI is a CNCF standard | It's an interface **of Kubernetes**, and Kubernetes is a CNCF project |
| runc focuses on the container image | containerd or CRI-O handles the **image**. runc gets the unpacked files and **starts the process** |
| OCI invented runc | Docker wrote it and gave it to the OCI in 2015. OCI's standard is the **runtime spec**; runc is one program that follows it, crun is another |
| The container revolution started in 2014-2015 | Docker came out in **2013** |

**For the exam:** Kubernetes → **CRI** → containerd or CRI-O → **OCI** → runc. That chain is correct in the lecture too.

---

## Key Terms
| Term | Definition |
|------|-----------|
| Container engine | Tool for people to build and run containers |
| containerd | High-level runtime, used by Docker, k3s and most managed Kubernetes services |
| CRI-O | High-level runtime made only for Kubernetes, used by Red Hat OpenShift |
| runc | Low-level runtime that starts containers, the most common one |
| crun | A faster, smaller alternative to runc |
| CRI | Interface between Kubernetes and the runtime |
| Daemon | Program that's always running in the background |
| Rootless | Running containers as an ordinary user |
| Dockershim | Old link between Kubernetes and Docker, removed in v1.24 |

---

## Real-World Connections
**k3s lab:** containerd is **built into** k3s, so there's no separate service. Restarting k3s restarts containerd, but your pods keep running, thanks to the shims. To stop them all, k3s has its own script, `k3s-killall.sh`.

| Platform | Runtime |
|----------|---------|
| k3s | containerd |
| AWS EKS | containerd |
| Google GKE | containerd |
| Azure AKS | containerd |
| Red Hat OpenShift | CRI-O |

**Your Mac and your cluster:** you build images with Docker on the Mac and run them with containerd on k3s. That works because both follow OCI ([[KCNA07 - Standards in Cloud Native Computing]]).

**Stronger isolation:** a cluster can offer several runtimes. With a `RuntimeClass`, a pod can ask for gVisor or Kata Containers instead of runc, for example to run code you don't trust.

---

## Troubleshooting Scenario
**Scenario:** a colleague logs in to a k3s node to look at a broken app. `docker ps` says `command not found`. They install Docker, and now `docker ps` shows an empty list. "There are no containers running!"

1. `kubectl get pods -A -o wide` shows pods running on that node.
2. k3s uses **containerd**. Docker is a separate program with its own list, so it can't see them.
3. `sudo k3s crictl ps` shows all containers.

**Fix:** use `crictl` on nodes and remove Docker again. The same trap breaks old monitoring tools that read `/var/run/docker.sock`: after moving to containerd they suddenly report nothing.

**Flowchart for a related problem, a node that is `NotReady`:**
```mermaid
flowchart LR
    S["Node is NotReady"] --> D["kubectl<br/>describe node"]
    D --> Q{"What does the<br/>Ready line say?"}
    Q -->|"container runtime<br/>is down"| R["Restart the runtime,<br/>read its log"]
    Q -->|"network plugin<br/>not ready"| N["CNI plugin missing<br/>or broken"]
    Q -->|"kubelet stopped<br/>posting status"| K["Node off, kubelet stopped,<br/>or no network connection"]
```

On k3s, the runtime, the network plugin and the kubelet are all inside **one service**. Check it with `systemctl status k3s` and `journalctl -u k3s` (on worker nodes: `k3s-agent`).

---

## Hands-On Ideas
**Find every layer in your lab** (read-only, changes nothing):
```bash
kubectl get nodes -o wide                    # CONTAINER-RUNTIME column

# on a k3s node
sudo k3s crictl ps                           # containers, through CRI
sudo k3s crictl images                       # images on this node
sudo k3s crictl pods                         # crictl knows about pods, docker doesn't
ps -ef | grep "[c]ontainerd-shim"            # one shim per pod
```
**On a Mac with Docker:**
```bash
docker info | grep -iE "runtime|containerd|runc"
```
**Question to answer:** why don't you see a running `runc` process on the node? (It exits once the container has started.)

---

## Quiz
1. Which interface does Kubernetes use to talk to a container runtime?
   - A) CNI  B) CRI  C) CSI  D) SMI

2. What is the job of runc?
   - A) Store images  B) Build images  C) Connect pods to the network  D) Set up namespaces and cgroups and start the process

3. Which runtime was made only for Kubernetes?
   - A) CRI-O  B) Docker  C) Podman  D) LXC

4. What is special about Podman compared with Docker?
   - A) It can't run OCI images  B) It only works on Kubernetes  C) It doesn't need a daemon  D) It needs a hypervisor

5. `docker ps` on a k3s node shows nothing, but pods are running. Why?
   - A) The pods are broken  B) k3s uses containerd, which Docker doesn't show  C) The node has no network  D) The images are missing

6. What was removed in Kubernetes 1.24?
   - A) Support for OCI images  B) containerd  C) The CRI  D) Dockershim

**Answers:** 1-B, 2-D, 3-A, 4-C, 5-B, 6-D

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[Podman](https://github.com/containers/podman#readme) (see "Out of scope") · [CRI-O](https://github.com/cri-o/cri-o#readme) · [runc](https://github.com/opencontainers/runc#readme) · [Kubernetes container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/) · [k3s: stopping containers](https://docs.k3s.io/upgrades/killall). Checked 2026-12-26.

## Linked Pages
- [[KCNA11 - Understanding Namespaces and Cgroups]] · [[KCNA10 - Exploring Containers]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[containers]] · [[kcna]]
- [[k3s-lab]]
