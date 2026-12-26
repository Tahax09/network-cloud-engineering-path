---
id: KCNA07
aliases: [KCNA07]
title: Standards in Cloud Native Computing
course: Kubernetes and Cloud Native Associate (KCNA) Complete Video Course
cert_track: kcna
module: Module 2 - Cloud Native Technologies and Solutions
objective: "Cloud Native Architecture (12%)"
date: 2026-12-26
status: Complete
quiz_attempted: No
weak_areas: []
tags: [oci, cni, cri, csi, smi, gateway-api, containerd, runc, standards]
---

# KCNA07 — Standards in Cloud Native Computing

## Summary
Standards let tools from different makers **work together and be swapped**. **OCI** covers containers themselves: the image, how it's shared and how it runs. **CRI, CNI and CSI** are the sockets where Kubernetes plugs in a runtime, a network and storage. **SMI**, for service meshes, was **archived in 2023** and replaced by the Gateway API.

---

## Core Concepts

### All the names at once
| Short | Full name | Standard for | Examples |
|-------|-----------|--------------|----------|
| **OCI** | Open Container Initiative | Container images, sharing them, running them | Docker, Buildah, runc |
| **CRI** | Container **Runtime** Interface | How Kubernetes talks to a container runtime | containerd, CRI-O |
| **CNI** | Container **Network** Interface | How containers get connected to a network | Flannel, Calico, Cilium |
| **CSI** | Container **Storage** Interface | How storage is created and attached | AWS EBS, Google Cloud disks, Longhorn |
| **SMI** | Service **Mesh** Interface | Service meshes. **Archived**, use Gateway API | - |

**Memory aid:** the middle letter tells you the job: **R**untime, **N**etwork, **S**torage.

### OCI: from build to running container
```mermaid
flowchart LR
    B["Build tool:<br/>Docker, Buildah"] -->|"Image spec"| I["OCI image"]
    I -->|"Distribution spec:<br/>push"| R[("Registry")]
    R -->|"Distribution spec:<br/>pull"| N["Node"]
    N -->|"Runtime spec"| C["Running<br/>container"]
```
| OCI standard | Answers |
|--------------|---------|
| Image spec | What does an image look like inside? |
| Distribution spec | How do you push it to a registry and pull it again? |
| Runtime spec | How is it started as a container? |

This is why an image built with Docker runs on a cluster that doesn't have Docker.

### The three sockets of Kubernetes
```mermaid
flowchart LR
    K["Kubernetes node"] -->|"CRI<br/>run containers"| A["containerd<br/>or CRI-O"]
    K -->|"CNI<br/>connect pods"| B["Flannel, Calico<br/>or Cilium"]
    K -->|"CSI<br/>attach storage"| C["Longhorn, AWS EBS<br/>or Google Cloud disks"]
```
Kubernetes defines **what** it needs, and the plugin decides **how**. You can replace Flannel with Cilium without changing your applications.

### What happens when a pod starts
```mermaid
sequenceDiagram
    participant K as kubelet
    participant C as containerd
    participant N as CNI plugin
    participant R as runc
    K->>C: CRI: create a pod
    C->>N: CNI: connect it to the network
    N-->>C: here is its IP address
    K->>C: CRI: pull the image, start the container
    C->>R: OCI runtime spec: run it
    R-->>C: running
```
- **containerd** manages images and containers.
- **runc** does the last step: it asks the Linux kernel to start the process.

### Service mesh: SMI is history
```mermaid
flowchart LR
    A["SMI<br/>2019"] -->|"archived 2023"| B["Work moved to<br/>GAMMA"]
    B --> C["Gateway API:<br/>one standard for traffic<br/>into and inside the cluster"]
```
GAMMA is the group that brought service mesh support into the **Gateway API**. It has been part of the API's stable channel since v1.1. For the exam, know what SMI stands for. For real work, learn the Gateway API.

### Where the lecture is loose
| Lecture says | More precisely |
|--------------|----------------|
| SMI is one of the common standards | It was **archived by the CNCF in 2023**. Gateway API took over |
| OCI was started by Docker | By Docker, **CoreOS and others**, in June 2015 |
| The image spec defines how to **build** images | It defines the **format** of the result. How you build it is up to the tool |
| Open source prevents vendor lock-in | It **reduces** it. Cloud-specific permissions, load balancers and databases can still tie you to one provider |

---

## Key Terms
| Term | Definition |
|------|-----------|
| Interoperability | Products from different makers work together |
| Vendor lock-in | Changing provider is too hard or too expensive |
| Container runtime | Software that pulls images and runs containers |
| containerd | Widely used runtime; CNCF graduated; built into k3s |
| runc | Small tool that starts a container according to the OCI runtime spec |
| Gateway API | Kubernetes standard for routing traffic into and inside a cluster |

---

## Real-World Connections
**You know this idea from networking.** Ethernet cards from different makers work together because of IEEE 802.3, and any browser can talk to any web server because HTTP is an RFC. CNI and OCI do the same for containers ([[osi-model]]).

**k3s lab:**
| Socket | What k3s uses by default |
|--------|--------------------------|
| CRI | containerd |
| CNI | Flannel |
| Storage | Local Path Provisioner. This is **not** a CSI driver: it makes folders on the node's own disk. Longhorn is a common CSI choice |

**ARM64:** an OCI image can hold versions for several CPU types under one name, and the node picks the right one. If ARM64 is missing, the pod fails.

**Docker and Kubernetes:** version 1.24 removed the built-in support for Docker as a **runtime**. Images built with Docker still work, because they follow the OCI format.

| | AWS (EKS) | Google Cloud (GKE) |
|---|-----------|--------------------|
| CNI | Amazon VPC CNI: pods get VPC addresses | Dataplane V2, based on Cilium |
| CSI | EBS CSI driver | Persistent Disk CSI driver |
| Registry | ECR | Artifact Registry |

---

## Troubleshooting Scenario
**Scenario:** you build a new cluster with `kubeadm`. The node stays `NotReady` and the CoreDNS pods stay `Pending`.

1. `kubectl describe node` says `cni plugin not initialized`.
2. The kubelet and containerd are running, so CRI is fine.
3. `kubeadm` doesn't install a network plugin. The CNI socket is **empty**.

**Fix:** install one CNI plugin, such as Flannel, Calico or Cilium. The node becomes `Ready` and CoreDNS starts. You don't see this on k3s, because it includes Flannel.

**Flowchart for a pod that won't start:**
```mermaid
flowchart LR
    P["Pod won't start"] --> D["kubectl<br/>describe pod"]
    D --> Q{"What do the<br/>events say?"}
    Q -->|"ImagePullBackOff"| I["Image or registry (OCI):<br/>name, tag, login"]
    Q -->|"failed to set up<br/>sandbox network"| N["CNI plugin:<br/>is it running on this node?"]
    Q -->|"FailedMount or<br/>FailedAttachVolume"| V["CSI driver:<br/>volume and driver pods"]
    Q -->|"exec format error<br/>in the logs"| X["Image built for<br/>another CPU type"]
```

---

## Hands-On Ideas
**Find each standard in your own cluster** (read-only, changes nothing):
```bash
# CRI: which runtime, and which CPU type?
kubectl get nodes -o custom-columns=NAME:.metadata.name,RUNTIME:.status.nodeInfo.containerRuntimeVersion,CPU:.status.nodeInfo.architecture

# CNI: the network configuration (on the k3s node)
sudo ls /var/lib/rancher/k3s/agent/etc/cni/net.d/

# CSI: installed drivers, and the default storage
kubectl get csidrivers
kubectl get storageclass

# Containers as containerd sees them, without Docker
sudo k3s crictl ps

# OCI: CPU types inside one image (on a computer with Docker)
docker buildx imagetools inspect nginx:1.29
```
**Question to answer:** is the list of CSI drivers empty? What does that say about where your volumes are stored?

---

## Quiz
1. Which standard connects pods to a network?
   - A) CRI  B) CSI  C) OCI  D) CNI

2. Which three specifications does OCI have?
   - A) Network, storage, runtime  B) Image, runtime, distribution  C) Build, release, run  D) Pod, Service, Ingress

3. How does the kubelet talk to containerd?
   - A) Through CRI  B) Through SMI  C) Through CSI  D) Through SSH

4. Why do images built with Docker still run on Kubernetes 1.24 and later?
   - A) Docker is installed on every node  B) Kubernetes converts them  C) They follow the OCI image format  D) They don't

5. What is the status of SMI?
   - A) Newest CNCF standard  B) Archived, replaced by Gateway API  C) Part of OCI  D) Required for every cluster

6. A new cluster is `NotReady` with `cni plugin not initialized`. What do you do?
   - A) Install a CNI plugin  B) Install Docker  C) Add a CSI driver  D) Rebuild the image

**Answers:** 1-D, 2-B, 3-A, 4-C, 5-B, 6-A

---

## Weak Areas to Revisit
*(none flagged yet)*

---

## Sources
[OCI overview](https://opencontainers.org/about/overview/) · [CNCF archives SMI](https://www.cncf.io/blog/2023/10/03/cncf-archives-the-service-mesh-interface-smi-project/) · [Kubernetes CRI](https://kubernetes.io/docs/concepts/containers/cri/) · [Network plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/) · [Gateway API for service mesh](https://gateway-api.sigs.k8s.io/docs/mesh/). Checked 2026-12-26.

## Linked Pages
- [[KCNA06 - The 12-Factor App]] · [[KCNA08 - The Role of the CNCF]] · [[KCNA02 - Cloud Native Components]] · [[cloud-native]] · [[kcna]]
- [[osi-model]] · [[k3s-lab]]
