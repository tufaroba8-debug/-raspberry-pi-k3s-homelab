# Raspberry Pi K3s Homelab

A three-node, bare-metal Kubernetes homelab built to develop hands-on skills in Linux administration, infrastructure operations, networking, observability, container orchestration, and security.

> **Project status:** Built and operated in a home lab in 2026. This repository documents the project from historical lab notes and includes sanitized reference examples. It is not a live status page or a backup of the original cluster configuration.

## Overview

The project brings together three Raspberry Pi 4 computers, wired Power over Ethernet (PoE), static network addressing, and K3s, a lightweight Kubernetes distribution. One node hosts the control plane and two nodes serve as workers. The cluster is a practical environment for deploying applications, diagnosing failures, and learning how infrastructure services interact.

| Area | Technology |
| --- | --- |
| Compute | 3 × Raspberry Pi 4, PoE HATs |
| Networking | UGREEN PoE switch, TP-Link networking, wired Ethernet, static IPs, local DNS |
| Remote administration | Linux, SSH, JetKVM |
| Orchestration | K3s, Kubernetes, Helm |
| Service routing | Traefik Ingress, Kubernetes services |
| Observability | Prometheus, Grafana; logging and uptime monitoring experiments |
| Management | Portainer; GitOps exploration with Argo CD |
| DNS | Pi-hole (historically running as a Docker container on the control-plane host) |

## Architecture

```mermaid
flowchart TB
  Admin["Admin workstation / SSH"] --> LAN["Local network"]
  Internet["Internet gateway"] --> LAN
  LAN --> Switch["PoE Ethernet switch"]
  Switch --> CP["pi1 · K3s control plane"]
  Switch --> W1["pi2 · K3s worker"]
  Switch --> W2["pi3 · K3s worker"]

  subgraph Cluster["Three-node Kubernetes cluster"]
    CP --- W1
    CP --- W2
    T["Traefik ingress"]
    P["Prometheus"]
    G["Grafana"]
    M["Portainer"]
    T --> G
    T --> P
    G --> P
  end
  LAN --> T
  LAN --> M
  CP -. "host-level DNS experiment" .-> DNS["Pi-hole / Docker"]
```

*Logical view, not a current physical inventory or network exposure map. Internal addresses, credentials, and exact ingress settings are intentionally omitted.*

## Implementation and milestones

- Configured a three-node Raspberry Pi environment with wired PoE networking, static addressing, and SSH-based administration.
- Built a K3s cluster with `pi1` as the control plane and `pi2` and `pi3` as workers. Historical cluster output showed all three nodes in the `Ready` state.
- Used Helm to manage Kubernetes applications and deployed Prometheus and Grafana in a monitoring environment.
- Deployed Portainer and confirmed a running NodePort deployment during the build.
- Worked on Traefik routing, local DNS hostnames, centralized logging, uptime checks, container management, and GitOps tooling.
- Diagnosed network connectivity, misconfigured ingress, service errors, SSH host-key changes, file-watch limits, and container permissions.

## Service inventory

| Service | Purpose | Historical status |
| --- | --- | --- |
| K3s | Kubernetes orchestration | Three nodes observed Ready |
| Prometheus | Metrics collection | Observed healthy in `monitoring` |
| Grafana | Metrics dashboards | Deployment recorded; ingress troubleshooting also recorded |
| Portainer | Container and Kubernetes management | Running NodePort deployment recorded |
| Traefik | Internal application routing | Configuration work and ingress troubleshooting recorded |
| Pi-hole | Local DNS and filtering | Healthy host-level Docker container observed |
| Loki / Grafana Alloy | Log storage and collection | Documented as part of the observability work; live status not verified |
| Uptime Kuma | Service health and uptime checks | Deployment attempted; final health not verified |
| Argo CD | GitOps continuous delivery | Documented in project scope; deployment health not verified |
| Homepage | Central dashboard | Explored; final health not verified |

Historical results are described as such; no current uptime, endpoint availability, or successful deployment is implied.

## What I learned

- **Linux and networking:** SSH trust, static addressing, interface state, DNS resolution, TCP/IP troubleshooting, and the benefits of stable wired links.
- **Kubernetes operations:** Control plane versus worker nodes, namespaces, services, pods, Helm releases, and ingress routing.
- **Observability:** How node and application metrics support troubleshooting and how dashboards differ from log aggregation and uptime checks.
- **Security and reliability:** Least-privilege access, cautious handling of SSH host keys, protecting configuration secrets, diagnosing resource limits, and verifying changes instead of relying on assumptions.

## Repository guide

| Path | Contents |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Hardware, logical design, and service access model |
| [docs/operations.md](docs/operations.md) | Troubleshooting runbook and read-only validation checklist |
| [docs/roadmap.md](docs/roadmap.md) | Reliability, IAM, and GitOps improvements |
| [examples/README.md](examples/README.md) | How to use the reference Kubernetes manifest |
| [examples/namespace.example.yaml](examples/namespace.example.yaml) | Illustrative namespace manifest, not exported from the live lab |

## Next steps

- Reconcile node versions and capture a fresh inventory of cluster health.
- Store reviewed, sanitized manifests and Helm values in version control.
- Add least-privilege Kubernetes RBAC, authentication hardening, and audit logging.
- Establish reproducible GitOps deployments, backups, and restore testing.

This lab is an independent learning project. No employer infrastructure, account credentials, production data, or private network addressing is included.
