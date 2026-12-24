# Roadmap

These are **planned improvements**, not completed implementations.

## Phase 1 — Confirm and document

- [ ] Capture a fresh sanitized node, namespace, workload and service inventory.
- [ ] Review current K3s versions and reconcile any version skew.
- [ ] Verify local DNS, Traefik ingress, Grafana and Prometheus access.
- [ ] Confirm the current status of Portainer, logging, uptime and GitOps components.
- [ ] Add redacted photographs and screenshots as evidence.

## Phase 2 — GitOps and reliability

- [ ] Export reviewed, secret-free application manifests and Helm values.
- [ ] Organize applications by namespace and environment.
- [ ] Establish GitOps reconciliation and documented rollback procedures.
- [ ] Test backups, recovery steps and loss of a worker node.
- [ ] Establish alerting and document how service availability is validated.

## Phase 3 — Identity and access management

- [ ] Document human users, service identities and trust boundaries.
- [ ] Create a least-privilege RBAC lab: viewer, application operator and cluster administrator.
- [ ] Test positive and negative authorization cases using `kubectl auth can-i`.
- [ ] Explore short-lived credentials and OIDC-based authentication in a test environment.
- [ ] Review audit logging and secrets-management practices.
- [ ] Document identity lifecycle and access review procedures.

This phase extends the project toward an IAM portfolio without representing unimplemented controls as existing features.
