# Secure Hybrid Cloud Compute Platform

> Private GKE control plane with authenticated external Linux compute workers

**Status: Design blueprint — implementation, deployment and test evidence pending.** This repository documents intended architecture and engineering acceptance criteria. No running infrastructure or validated results are claimed.

## Problem and objectives

Build a job orchestration service that schedules predefined workloads across Linux workers outside Kubernetes. Simulate GPU jobs with CPU workloads; do not claim GPU performance.

## Architecture

![Proposed architecture](docs/architecture.svg)

A client submits a job to an HTTPS API. PostgreSQL stores authoritative job state; Redis delivers work notifications. The scheduler assigns a bounded lease to an authenticated worker. Workers poll outbound over mTLS, renew leases and return results. Expired leases trigger idempotent retries; a fencing token prevents stale workers from committing results.

See [architecture notes](docs/architecture.md) and [editable Graphviz source](docs/architecture.dot).

## Technology stack

GCP, Terraform, GKE Autopilot, FastAPI, Cloud SQL PostgreSQL, Redis, Secret Manager, Artifact Registry, GitHub Actions, Argo CD, Prometheus, Grafana, Ubuntu and systemd.

## Security controls

| Control | Planned implementation |
|---|---|
| Identity | Use GitHub OIDC federation and GKE Workload Identity Federation; separate deployer, scheduler and worker identities. |
| Network | Private GKE nodes, private Cloud SQL and Redis endpoints, default-deny network policies and restricted egress. Expose only HTTPS gateway. |
| Worker trust | Issue short-lived client certificates per worker, verify mTLS at the worker gateway, support certificate revocation; sign agent releases and verify signatures on install. |
| Data | Use Secret Manager, encrypted storage, database TLS and backups; never put credentials in job payloads or logs. |
| Execution | Allow only predefined jobs; run agents without root, cap resources and validate input. |

## Delivery roadmap

1. [ ] Bootstrap Terraform remote state and GCP projects; create private networking, NAT, GKE, Artifact Registry, SQL and Redis.
2. [ ] Build API, scheduler and worker agent with heartbeat, lease expiry, retry and idempotency tests.
3. [ ] Build and sign container/agent artifacts; deploy via Helm and Argo CD with staged promotion.
4. [ ] Provision two Ubuntu workers, enroll certificates and run a test workload.
5. [ ] Add dashboards, alerts, audit trails, backup restore and teardown procedures.

## Validation and acceptance criteria

All scenarios below are planned tests, not completed results.

| Scenario | Expected outcome |
|---|---|
| Worker disconnects during job | Lease expires and another worker completes exactly once at the result-commit boundary. |
| Unknown or revoked certificate | Worker gateway denies access. |
| Duplicate completion | Stale fencing token rejected. |
| Database restart | Service reconnects and preserves job state. |
| Traffic spike | API scales and queue backlog is visible. |

### Operational targets

Record queue latency, job completion success, worker recovery time, API p95 and infrastructure cost.

## Planned repository layout

```text
.github/workflows/      CI, security checks, releases
applications/           Application or demo service
infrastructure/         Terraform modules and environment configuration
kubernetes/              Helm charts and manifests
gitops/                  Desired-state delivery configuration
security/                Threat model and policies
observability/           Dashboards, SLOs and alerts
tests/                   Integration, security and failure tests
scripts/                 Bootstrap, validation and teardown
docs/                    Architecture, ADRs and runbooks
evidence/                Redacted deployment and test results
```

Only documentation and diagrams are included at this stage. Add implementation directories as work progresses.

## Deployment plan

Use a dedicated sandbox cloud project and billing budget; configure a remote Terraform state backend, short-lived deployment identity and separate staging/production configuration. Validate Terraform plans, apply only to approved environments, then bootstrap GitOps and verify application health. Record actual deployment commands and outputs after implementation. Run destructive tests only on isolated resources; tear down billable resources when the demo ends.

## Trade-offs and limitations

A single-zone lab database is cheaper but is not HA. Use regional HA for the production configuration. Redis must not be the only durable job store. External workers must not receive unrestricted shell commands.

## Definition of done

- [ ] Repeatable provisioning and working cloud endpoint
- [ ] Automated CI/CD and security controls with negative tests
- [ ] Observability, actionable alerts and operational runbooks
- [ ] Measured failure recovery and redacted evidence
- [ ] Cost estimate, teardown procedure and documented trade-offs
- [ ] Recorded demo with reproducible setup instructions

## References for implementation

- https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity
- https://cloud.google.com/sql/docs/postgres/backup-recovery/pitr
