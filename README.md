![Cloud-Native DevSecOps Lab](assets/hero.svg)

# Cloud-Native DevSecOps Lab

**A local K3s lab that takes a remediation-tracking application through scanning, signing, controlled deployment, runtime detection and recovery.**

![signed images verified locally](https://img.shields.io/badge/signed_images-verified_locally-2ea44f?style=flat-square) ![restore tested](https://img.shields.io/badge/restore-tested-2ea44f?style=flat-square) ![hosted pipeline pending](https://img.shields.io/badge/hosted_pipeline-pending-d29922?style=flat-square)

[Status and roadmap](#status-and-roadmap) · [Portfolio](https://github.com/Hrr-Yassin) · [LinkedIn](https://linkedin.com/in/yassine-elharran)

## Overview

A vulnerable or tampered image should never reach production unnoticed. The lab implements a delivery chain where **only checked and signed software runs, and where incidents are visible and recoverable**.

## Status and roadmap

| Capability | Scope | Status |
| --- | --- | --- |
| **Gate the code** | SAST, secret, dependency and configuration checks (run locally) | Verified |
| **Trust the artifact** | SBOM, signature and deployment by digest | Verified |
| **Harden the cluster** | RBAC, admission, Pod Security, network isolation | Verified |
| **Detect at runtime** | Falco events through to alerts and dashboards | Verified |
| **Recover** | Encrypted backup restored into a fresh workload | Verified |
| **Run it on GitHub** | Hosted validation, keyless signing and promotion | Planned |
| **Extend to AWS** | Deploy the validated AWS security extension | Planned |

**Verified**: measured in the lab. **Partial**: measured in part. **Planned**: not yet built or proven.

## Architecture

```mermaid
flowchart LR
  Host["Fedora workstation"] -->|OpenTofu + libvirt| Guest
  Host -->|Ansible over SSH| Guest
  Browser -->|Loopback HTTPS| Ingress
  subgraph Guest["Dedicated Ubuntu VM and single-node K3s"]
    Ingress["Traefik"] --> Desk["Security Desk"]
    Desk --> DB[("SQLite WAL PVC")]
    API["K3s API"] -->|Metadata audit log| Alloy
    Falco -->|Structured runtime events| Alloy
    Desk -->|Structured application logs| Alloy
    Alloy --> Loki
    Desk -->|Private metrics port| Prometheus
    Workload["Kube state and node metrics"] --> Prometheus
    Alloy -->|Security counters| Prometheus
    Prometheus --> Grafana
    Loki --> Grafana
    Prometheus --> Alertmanager
  end
  Actions["GitHub Actions"] -->|Gates and disposable K3s| Candidate["Tested OCI candidate"]
  Candidate -->|Cosign + SBOM attestation| GHCR
  GHCR -->|Verified immutable digest| Desk
  Actions -.->|Sanitized report import| Prometheus
```

The guest profile assigns 4 vCPUs, 8 GiB of RAM, and a 24 GiB thin-provisioned disk. The public interface is a loopback port-forward. The workload uses native Kubernetes admission, restricted Pod Security Standards, denied-by-default pod networking, and separate application and metrics ports.

## Release pipeline

```mermaid
flowchart LR
  Source["Source and manifests"] --> Gates["Tests and security checks"]
  Gates --> Build["Build and scan OCI image"]
  Build --> Acceptance["Deploy to disposable K3s"]
  Acceptance --> Release["Sign image and attest SBOM"]
  Release --> Registry["GitHub Container Registry"]
  Registry --> Deploy["Verify and promote by digest"]
```

The diagram describes the workflow defined in the repository. The validation table records which steps have been exercised.

## Verified results

| Area | Evidence |
| --- | --- |
| Dedicated K3s lab | Signed image deployment, access and admission controls, trusted HTTPS, and browser checks for Security Desk and Grafana |
| Runtime monitoring | Falco alert observed through Loki and Alertmanager |
| Recovery | Encrypted backup restored into a fresh workload |
| Disposable VM | Full teardown and local execution of the GitHub workflow deployment step on Docker and K3d |
| Pending | GitHub-hosted validation and promotion, and deployment of the optional AWS extension |

[Acceptance report](docs/assessment.md) · [Sanitized evidence](evidence/)

## Grafana dashboard

The live dashboard brings application metrics, Kubernetes audit activity, and Falco runtime events into one view.

[![Grafana overview captured during live lab validation](evidence/live/grafana-overview.png)](evidence/live/grafana-overview.png)

## Reproduce

Run the verified checks from the repository root with Node 22.23.1 or later in the 22.x line, Python with PyYAML, and OpenSSL.

```bash
npm ci --ignore-scripts --no-audit --no-fund
npm run check
npm test
python3 -m unittest discover -s tests -p '*_test.py' -v
scripts/verify-tls.sh
```

For VM creation, the locally signed Podman build, K3s deployment, evidence collection, and teardown, follow the [operator runbook](docs/runbook.md). Start on a host with KVM, writable libvirt access, rootless Podman, and outbound access to the specified upstream sources.

## Repository guide

- Application, REST endpoints, and tests. [app/](app/) · [tests/](tests/)
- OpenTofu VM, Ansible guest bootstrap, and the opt-in AWS security extension. [infra/](infra/) · [AWS mapping](docs/aws.md)
- Workload isolation, admission, and logging and monitoring configuration. [deploy/](deploy/)
- GitHub Actions gates, keyless release signing, and controlled promotion. [workflows](.github/workflows/)
- Operating assumptions, technology choices, and attack-surface review. [Architecture](docs/architecture.md) · [Threat model](docs/threat-model.md)
- Sanitized evidence, limitations, and weighted assessment. [Evidence](evidence/) · [Assessment](docs/assessment.md)
- Milestones and continuity. [Goals](GOALS.md) · [Plans](PLANS.md) · [Progress](PROGRESS.md) · [Handoff](HANDOFF.md)

The code is available under the [MIT License](LICENSE).
