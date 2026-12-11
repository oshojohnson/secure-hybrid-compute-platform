# Architecture and engineering decisions

**Status:** Proposed; subject to validation during implementation.

![Architecture](architecture.svg)

## Component interactions

A client submits a job to an HTTPS API. PostgreSQL stores authoritative job state; Redis delivers work notifications. The scheduler assigns a bounded lease to an authenticated worker. Workers poll outbound over mTLS, renew leases and return results. Expired leases trigger idempotent retries; a fencing token prevents stale workers from committing results.

## Components

- **GitHub Actions
OIDC + signed builds**
- **Artifact Registry**
- **HTTPS gateway
Client / worker mTLS**
- **GKE Autopilot
API + scheduler**
- **Cloud SQL
Authoritative job state**
- **Redis
Queue notifications**
- **Secret Manager
Workload identity**
- **Prometheus / Grafana**
- **Ubuntu worker A
Restricted agent**
- **Ubuntu worker B
Restricted agent**

## Trust boundaries and controls

| Boundary | Intended control |
|---|---|
| Identity | Use GitHub OIDC federation and GKE Workload Identity Federation; separate deployer, scheduler and worker identities. |
| Network | Private GKE nodes, private Cloud SQL and Redis endpoints, default-deny network policies and restricted egress. Expose only HTTPS gateway. |
| Worker trust | Issue short-lived client certificates per worker, verify mTLS at the worker gateway, support certificate revocation; sign agent releases and verify signatures on install. |
| Data | Use Secret Manager, encrypted storage, database TLS and backups; never put credentials in job payloads or logs. |
| Execution | Allow only predefined jobs; run agents without root, cap resources and validate input. |

## Design decisions and constraints

A single-zone lab database is cheaper but is not HA. Use regional HA for the production configuration. Redis must not be the only durable job store. External workers must not receive unrestricted shell commands.

Use immutable artifact references, environment-scoped credentials and declarative infrastructure. Prefer managed services where practical. Document any lab-only substitutions and their impact on production readiness.

## Verification plan

| Scenario | Expected outcome |
|---|---|
| Worker disconnects during job | Lease expires and another worker completes exactly once at the result-commit boundary. |
| Unknown or revoked certificate | Worker gateway denies access. |
| Duplicate completion | Stale fencing token rejected. |
| Database restart | Service reconnects and preserves job state. |
| Traffic spike | API scales and queue backlog is visible. |

Record queue latency, job completion success, worker recovery time, API p95 and infrastructure cost.

## Evidence to collect

Record commit SHA, environment, deployment timestamp, relevant pipeline runs, sanitised screenshots, failure timeline and measured outcomes. Do not commit secrets, private keys, customer data, Terraform state or unredacted logs.

## Diagram maintenance

With Graphviz installed, run from the repository root:

```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
