---
title: Containers
type: concept
tags: [containers, images, registry, container-runtime, namespaces, cgroups, docker, containerd]
updated: 2026-12-26
---

# Containers

**Definition:** a container is an isolated Linux process that brings its own files from an image and shares the host's kernel.

## The parts
| Part | Job | Examples |
|------|-----|----------|
| Image | Read-only package of app and libraries | `nginx:1.29` |
| Registry | Stores images | Docker Hub, quay.io, ECR, Artifact Registry |
| Runtime | Pulls images, starts containers | containerd, CRI-O |
| Kernel | Does the isolation: namespaces and cgroups | Linux |

```mermaid
flowchart LR
    P["A normal process<br/>on the host"] --> N["Namespaces<br/>limit what it can SEE"]
    P --> G["Cgroups<br/>limit what it can USE"]
    P --> F["Image<br/>gives it its own FILES"]
    N --> C["= a container"]
    G --> C
    F --> C
```

## Namespaces and cgroups
| Feature | Question | Main ones |
|---------|----------|-----------|
| Namespaces | What can it see? | pid (processes), net (network), mnt (files), uts (hostname), ipc, user, cgroup, time |
| Cgroups | How much can it use? | CPU: slowed down at the limit. Memory: killed at the limit |

- Every pod has its **own network namespace**, connected through a bridge or CNI plugin.
- Containers **in one pod** share network, IPC and hostname, but not files or processes.
- The **user** namespace is off by default, so root in a container is root on the host. Turn it on with `hostUsers: false`.

Details: [[KCNA11 - Understanding Namespaces and Cgroups]].

## Runtimes: who talks to whom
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
- **Engine** (Docker, Podman) is for people. **High-level runtime** (containerd, CRI-O) manages. **Low-level runtime** (runc, crun) starts the process.
- Podman doesn't use CRI-O. CRI-O is only for Kubernetes.

Details: [[KCNA12 - Container Runtimes]].

## Container or VM
| | VM | Container |
|---|----|-----------|
| Kernel | Own | Shared |
| Isolation | Stronger | Weaker |
| Size and start | Bigger, slower | Smaller, faster |

## Commands
| Goal | Docker | k3s node |
|------|--------|----------|
| Running containers | `docker ps` | `sudo k3s crictl ps` |
| Local images | `docker images` | `sudo k3s crictl images` |
| Logs | `docker logs <name>` | `kubectl logs <pod>` |
| Shell inside | `docker exec -it <name> sh` | `kubectl exec -it <pod> -- sh` |

## Common mix-ups
- **Image ≠ container.** The image is the package, the container is the running copy.
- **Linux namespace ≠ Kubernetes namespace.** The first isolates a process, the second groups objects in a cluster.
- **A container isn't a small VM.** It stops when its main process stops.
- **"Runs anywhere"** still means: a Linux kernel and the right CPU type.

## Exit codes
| Code | Usually means |
|------|---------------|
| 0 | Finished normally |
| 126 | Command can't be run |
| 127 | Command not found |
| 137 | Killed, often because of the memory limit |

## Lessons
- [[KCNA10 - Exploring Containers]]
- [[KCNA11 - Understanding Namespaces and Cgroups]]
- [[KCNA12 - Container Runtimes]]

**Related:** [[cloud-native]] · [[KCNA07 - Standards in Cloud Native Computing]] · [[k3s-lab]] · [[kcna]]
