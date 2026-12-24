# Operations and troubleshooting

The following issues were recorded during the original build. The checks below are a repeatable troubleshooting approach, not a claim that each listed issue was permanently resolved. Run commands from an authorized workstation or the relevant lab node.

## Read-only health checks

```sh
kubectl get nodes -o wide
kubectl get pods -A
kubectl get svc -A
kubectl get ingress -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
helm list -A
```

For a failing pod, substitute its actual namespace and name:

```sh
kubectl describe pod <POD> -n <NAMESPACE>
kubectl logs <POD> -n <NAMESPACE> --tail=100
```

These commands may display internal information. Review and redact output before posting screenshots or logs publicly.

## Incident notes

| Observed symptom | Investigation | Verification |
| --- | --- | --- |
| K3s installation failed with a cgroup-related error | Inspect K3s service logs, operating system, and available cgroup controllers. Consult the supported requirements for the node OS and K3s version. | Confirm the server or agent starts; check node Ready status. |
| SSH host-key mismatch | Investigate node rebuilds, DHCP/static-address conflicts, or unexpected host identity changes. Verify the new key through an independently trusted console before updating known hosts. | Confirm fingerprints match the intended node and reconnect. |
| Docker access denied | Inspect permissions, runtime service status and the intended access model; avoid opening the Docker socket broadly. | Confirm authorized administration works without relaxing access unnecessarily. |
| Ingress returned HTTP 404 | Check DNS, ingress controller and host/path rules, service name and target port, and ready service endpoints. | Confirm the hostname reaches the intended application instead of a default route. |
| Portainer returned an internal error or failed to connect | Inspect the Portainer pod, logs, configured endpoint and service connectivity. | Confirm a known endpoint responds and the workload is healthy. |
| File-watch or open-file limit errors | Inspect relevant service logs and process/system limits; determine whether excessive usage or an undersized limit is the root cause. | Confirm the workload runs normally under expected load. |
| Node/network outage or SSH disconnect | Check physical Ethernet/PoE link, unique addressing, gateway reachability, and node service status. | Verify connectivity and node Ready status without relying on a single ping. |

## Before publishing additional evidence

- Remove credentials, tokens, keys, kubeconfigs, service-account secrets and private certificates.
- Generalize internal addresses, MAC addresses, public IPs and management URLs.
- Remove account identifiers, personal data and employer information.
- Date screenshots or terminal evidence and indicate whether they are historical.
- Avoid committing generated dumps of Kubernetes Secrets.
