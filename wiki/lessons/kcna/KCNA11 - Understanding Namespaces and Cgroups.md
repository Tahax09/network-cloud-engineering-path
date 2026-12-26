---
id: KCNA11
aliases: [KCNA11]
title: Understanding Namespaces and Cgroups
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 3 - Using Containers
objective: "Kubernetes Fundamentals (44%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [namespaces, cgroups, chroot, network-namespace, user-namespace, oomkilled, cpu-throttling, linux]
---

# KCNA11 — Understanding Namespaces and Cgroups

## Summary
Two Linux kernel features make containers possible. **Namespaces** decide what a process can **see**. **Cgroups** decide how much it can **use**. A container that uses too much CPU is slowed down. One that uses too much memory is killed.

---

## Core Concepts

### Two questions, two features
```mermaid
flowchart LR
    P["Process in<br/>a container"] --> N["Namespaces<br/>what can it SEE?"]
    P --> C["Cgroups<br/>how much can it USE?"]
    N --> N1["own processes, network,<br/>files, hostname"]
    C --> C1["CPU, memory,<br/>number of processes"]
```

### How it developed
```mermaid
flowchart LR
    A["chroot<br/>1979<br/>hides files only"] --> B["Namespaces<br/>from 2002<br/>hide everything else"]
    B --> C["Cgroups<br/>2008<br/>set limits"]
    C --> D["Docker<br/>2013<br/>makes it easy to use"]
```
**chroot** gives a process a different root directory (`/`), so it sees only part of the files. It hides nothing else: not the processes, not the network. This is often called a *chroot jail*.

### The eight namespaces
| Namespace | Isolates | What you notice |
|-----------|----------|-----------------|
| **pid** | Process numbers | The app is process 1 and sees only its own processes |
| **net** | Network cards, IP addresses, ports, routes | The container has its own IP address |
| **mnt** | Mounted file systems | It sees the image's files, not the host's |
| **uts** | Hostname | It has its own hostname |
| **ipc** | Shared memory and message queues | Others can't read its shared memory |
| **user** | User and group IDs | root inside can be an ordinary user outside |
| **cgroup** | The view of the cgroup tree | It can't see where it sits on the host |
| **time** | Clocks that count since startup | It can have its own uptime. Date and time are **not** isolated |

**Memory aid:** the ones you meet daily are **pid, net, mnt**: processes, network, files.

### Network namespace: the one to know well
```mermaid
flowchart TB
    subgraph H["One Kubernetes node"]
        direction TB
        subgraph P1["Network namespace of pod A"]
            A["10.42.0.5<br/>port 80"]
        end
        subgraph P2["Network namespace of pod B"]
            B["10.42.0.6<br/>port 80"]
        end
        A <-->|"virtual cable"| BR["Bridge<br/>(virtual switch)"]
        B <-->|"virtual cable"| BR
        BR <--> E["The node's<br/>network card"]
    end
```
Each pod has its own network card, IP address, routing table and ports. A virtual cable (**veth pair**) connects it to a bridge on the node. That's why two pods can both use port 80 **and** still reach each other.

### What containers in one pod share
```mermaid
flowchart LR
    subgraph POD["One pod"]
        direction LR
        S["Shared<br/>network: one IP address<br/>IPC, hostname"]
        S --- C1["Container 1<br/>own files<br/>own processes"]
        S --- C2["Container 2<br/>own files<br/>own processes"]
    end
```
This is what makes a pod more than one container: the containers share a network, so they talk over `localhost`, and they can't both use the same port.

### User namespace: who is root?
```mermaid
flowchart LR
    subgraph X["Without a user namespace (default)"]
        direction LR
        R1["root in the container<br/>UID 0"] --> H1["root on the host<br/>UID 0"]
    end
    subgraph Y["With a user namespace"]
        direction LR
        R2["root in the container<br/>UID 0"] --> H2["ordinary user on the host<br/>e.g. UID 100000"]
    end
    X ~~~ Y
```
Without it, a process that breaks out of the container as root is **root on the host**. In Kubernetes you turn it on per pod with `hostUsers: false` (stable since v1.36).

### Cgroups: what happens at the limit
```mermaid
flowchart TD
    L{"Container reaches<br/>its limit"} -->|"CPU"| T["Slowed down<br/>(throttled)"]
    L -->|"memory"| K["Killed<br/>OOMKilled, exit code 137"]
    T --> T1["Keeps running,<br/>but responds slowly"]
    K --> K1["Kubernetes restarts it"]
```
| | CPU | Memory |
|---|-----|--------|
| At the limit | Slowed down | Killed |
| Why | CPU time can be given later | Memory in use can't be taken back |
| You see | Slow answers, no error | `OOMKilled`, exit code 137 |

In Kubernetes you set these with `resources.limits`. The kernel does the enforcing.

### Where the lecture is wrong or loose
| Lecture says | More precisely |
|--------------|----------------|
| By default there's **no net namespace** in use, so all containers can communicate | **Wrong.** Docker and Kubernetes give every container or pod its own. They can communicate because a **bridge or CNI plugin connects them**. Only `--network host` or `hostNetwork: true` skips it |
| The user namespace gives a container its own `/etc/passwd` | That file comes from the **image** (mnt namespace). The user namespace **translates user IDs**, and it's **off by default** in Docker and Kubernetes |
| With chroot it's impossible to wander around on the host | A root process can **escape**. The Linux manual says chroot isn't meant for security |
| The cgroup namespace makes the limits possible | **Cgroups** set the limits. The cgroup *namespace* only hides the tree |
| Every container runs its own clock | Only clocks that count **since startup**. Date and time are the same as on the host |
| It receives an out-of-memory signal | It's **killed at once** (SIGKILL). The app can't catch it or clean up first |

**For the exam:** learn what each namespace isolates. If a question follows the lecture's words on *net*, remember that isolated networking is what the namespace provides.

---

## Key Terms
| Term | Definition |
|------|-----------|
| Namespace (Linux) | Kernel feature that limits what a process can see |
| Cgroup (control group) | Kernel feature that limits and counts resource use |
| chroot | Changes the root directory a process sees; from 1979 |
| veth pair | Virtual network cable with two ends |
| OOMKilled | Killed for using more memory than allowed |
| Throttling | Being slowed down after using up the CPU limit |
| PID 1 | First process in a container. When it stops, the container stops |

---

## Real-World Connections
**Networking:** a network namespace is like a separate small host. The bridge on the node works like a **switch** ([[L10 - Switching Technologies]]), and the node routes traffic to other nodes. On k3s, Flannel builds this, with pod addresses from `10.42.0.0/16` by default.

**k3s lab:** Kubeshark can show traffic between pods because all pod traffic passes through the node's kernel. Elasticsearch is a typical `OOMKilled` case, since it wants a lot of memory.

**ARM64 boards:** Raspberry Pi OS starts with memory cgroups off, and k3s needs them. You add `cgroup_memory=1 cgroup_enable=memory` to the boot settings. That's the "tweaking" the lecture mentions. Ubuntu servers normally don't need it.

**Cloud:** AWS Fargate and Google's GKE Sandbox add another layer around containers, because namespaces share one kernel. That matters when customers who don't trust each other run on the same hardware.

---

## Troubleshooting Scenario
**Scenario:** Elasticsearch in the lab restarts every few minutes. The logs stop in the middle of a line, without an error.

1. `kubectl describe pod` shows `Reason: OOMKilled`, `Exit Code: 137`.
2. The log ends suddenly because the kernel killed the process. It had no chance to write anything.
3. The limit is `1Gi`, but Java was allowed to use 1 GB for its heap alone, and it needs more memory besides that.

**Fix:** raise the limit, or give Java less. A common rule is to keep the heap at about half of the container's memory limit.

**Flowchart:**
```mermaid
flowchart LR
    S["Container<br/>misbehaves"] --> Q{"What do<br/>you see?"}
    Q -->|"OOMKilled, 137"| M["Memory limit too low,<br/>or a memory leak"]
    Q -->|"slow, no errors"| C["CPU limit reached:<br/>raise it or add pods"]
    Q -->|"address already in use"| N["Port taken in the same<br/>network namespace:<br/>same pod or hostNetwork"]
    Q -->|"permission denied<br/>on a volume"| U["User ID doesn't match<br/>the file's owner"]
```

---

## Hands-On Ideas
**1. See the namespaces of a pod**
```bash
kubectl create namespace cn-demo
kubectl run box --image=alpine:3.22 -n cn-demo -- sleep 600
kubectl wait --for=condition=Ready pod/box -n cn-demo --timeout=60s

kubectl exec box -n cn-demo -- ls -l /proc/1/ns       # one number per namespace
kubectl exec box -n cn-demo -- cat /proc/1/uid_map    # "0 0 4294967295" = no user namespace
kubectl exec box -n cn-demo -- ip addr                # its own network card and address

sudo ls -l /proc/1/ns                                 # on the node: which numbers are the same?
```
The same number means the same namespace. `user` should match the node, and `net`, `pid` and `mnt` should differ.

**2. Break the memory limit on purpose**
```bash
kubectl apply -n cn-demo -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: hungry
spec:
  restartPolicy: Never
  containers:
  - name: hungry
    image: alpine:3.22
    command: ["sh", "-c", "x=a; while true; do x=$x$x; done"]
    resources:
      limits:
        memory: 32Mi
EOF
sleep 10; kubectl get pod hungry -n cn-demo           # STATUS: OOMKilled
kubectl delete namespace cn-demo                      # clean up
```
**With Docker** (tested on Docker 29, prints 137):
```bash
docker run --rm --memory 32m --memory-swap 32m alpine:3.22 sh -c 'x=a; while true; do x=$x$x; done'; echo $?
```

---

## Quiz
1. What do namespaces do?
   - A) Limit CPU use  B) Store images  C) Limit what a process can see  D) Restart containers

2. A container goes over its memory limit. What happens?
   - A) It's killed  B) It's slowed down  C) It gets more memory  D) It moves to another node

3. Why can two pods on one node both listen on port 80?
   - A) They use different protocols  B) Kubernetes changes the port  C) Port 80 is special  D) Each has its own network namespace

4. A container is slow, but shows no errors and no restarts. Which limit is it probably hitting?
   - A) Memory  B) CPU  C) Disk  D) Number of namespaces

5. What does a user namespace make possible?
   - A) root in the container is an ordinary user on the host  B) Each user gets a container  C) Users can log in to pods  D) More memory per user

6. Two containers in the same pod both want port 8080. What happens?
   - A) Both work  B) Kubernetes assigns a new port  C) The second one fails, because they share a network namespace  D) They take turns

**Answers:** 1-C, 2-A, 3-D, 4-B, 5-A, 6-C

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
Linux manual: [namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html), [chroot](https://man7.org/linux/man-pages/man2/chroot.2.html), [time namespaces](https://man7.org/linux/man-pages/man7/time_namespaces.7.html), [cgroups](https://man7.org/linux/man-pages/man7/cgroups.7.html) · Kubernetes: [user namespaces](https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/), [resource limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Docker networking](https://docs.docker.com/engine/network/) · [k3s requirements](https://docs.k3s.io/installation/requirements). Checked 2026-12-26. The default namespaces and both limits were also tested with Docker 29.

## Linked Pages
- [[KCNA10 - Exploring Containers]] · [[KCNA12 - Container Runtimes]] · [[containers]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[kcna]]
- [[L10 - Switching Technologies]] · [[k3s-lab]]
