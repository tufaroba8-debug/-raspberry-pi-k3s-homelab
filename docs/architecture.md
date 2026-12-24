# Architecture and design

## Hardware

| Component | Role |
| --- | --- |
| Three Raspberry Pi 4 boards | Low-power Kubernetes compute |
| PoE HATs and UGREEN PoE switch | Power and network connectivity over Ethernet |
| TP-Link networking equipment | Local network access |
| Internet gateway | Upstream network access |
| JetKVM | Remote administration and recovery exploration |

The original notes describe Ethernet-based networking and static IP addresses. Wi-Fi was disabled during setup to reduce ambiguity between network interfaces. Actual addresses, gateway information, device MAC addresses, and DNS configuration are not published.

## Node roles

| Node | K3s role | Historical state |
| --- | --- | --- |
| pi1 | Control plane | Ready |
| pi2 | Worker | Ready |
| pi3 | Worker | Ready |

A captured historical `kubectl get nodes` result showed all three nodes Ready. This was a single-control-plane cluster: having two workers does not make the control plane highly available. The last-known historical state is not a substitute for a fresh health check.

## Application access

The lab used Kubernetes services, Traefik routing and local DNS names for browser-based access to applications. Portainer was also observed running through a NodePort during the build. DNS and ingress are separate steps:

1. A client resolves the service's local hostname.
2. The client reaches the intended ingress or node endpoint over the local network.
3. Traefik matches the hostname and path to a Kubernetes service.
4. The service forwards requests to healthy backing pods.

Example hostname: `grafana.homelab.example` (illustrative; not a published live endpoint).

The exact routes and ports depend on the deployed application. No assumption is made that all applications used the same routing mechanism or were accessible at all times.

## Observability model

Prometheus collects time-series metrics. Grafana queries configured data sources and provides dashboards. Loki and Grafana Alloy represent log aggregation and collection components explored in the lab. Uptime Kuma represents a separate uptime-monitoring approach. These tools cover different operational questions:

- Are nodes and workloads healthy?
- Is resource usage changing?
- What events explain a failure?
- Can users reach a service?

Prometheus and Grafana have stronger historical deployment evidence than the other observability components; see the inventory in the repository README.

## Security boundaries

Management endpoints were intended for internal access. This repository does not establish that firewall segmentation, single sign-on, network policies, or external exposure protections were fully implemented. Those controls are included as future validation and improvement items rather than claims about the original lab.
