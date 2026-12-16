# Automated IT Infrastructure Platform

**Design, Consolidation, and Extension of an Automated IT Infrastructure Platform for a Small Organization**

## Overview

The IT department of a small organization lacks a centralized, automated, and monitored platform for deploying and managing internal services. Manual deployment is time-consuming, difficult to reproduce, and hard to maintain.

This project builds an automated infrastructure capable of deploying, securing, monitoring, and managing a small organization's IT services using Infrastructure as Code and containerization — consolidating nine standalone lab projects into a single documented platform and extending it with identity management and real internal services.

## Foundation — Prior Projects

This platform builds on nine sequential lab projects, kept in six repositories (`monitoring-stack` holds projects 5, 6 and 9, and `ansible-lab` holds projects 7 and 8):

| # | Project | Repo |
|---|---|---|
| 1 | Linux networking lab (static IPs, SSH keys, UFW) | [`linux-networking-lab`](https://github.com/Landry5545/linux-networking-lab) |
| 2 | Dockerized web infrastructure | [`dockerized-web-infrastructure`](https://github.com/Landry5545/dockerized-web-infrastructure) |
| 3 | Nginx reverse proxy | [`nginx-reverse-proxy`](https://github.com/Landry5545/nginx-reverse-proxy) |
| 4 | Custom DNS server (BIND9) | [`custom-dns-server`](https://github.com/Landry5545/custom-dns-server) |
| 5 | Monitoring stack (Prometheus, Grafana, cAdvisor, node_exporter) | [`monitoring-stack`](https://github.com/Landry5545/monitoring-stack) |
| 6 | GitHub Actions CI/CD with self-hosted runner | [`monitoring-stack`](https://github.com/Landry5545/monitoring-stack) |
| 7 | Ansible automation | [`ansible-lab`](https://github.com/Landry5545/ansible-lab) |
| 8 | Docker + UFW hardening (`DOCKER-USER` chain) | [`ansible-lab`](https://github.com/Landry5545/ansible-lab) |
| 9 | Loki + Promtail centralized logging | [`monitoring-stack`](https://github.com/Landry5545/monitoring-stack) |

All nine were re-verified from a fresh state as part of this capstone's Day 1 audit — see [`audit/day1-findings.md`](./audit/day1-findings.md).

## Infrastructure

| Host | Role | IP |
|---|---|---|
| `server-vm` | Reverse proxy, DNS, monitoring, CI/CD runner | 10.10.10.10 |
| `client-vm` | Node exporter, log shipping, test workloads | 10.10.10.20 |
| `freeipa-vm` | Identity management (FreeIPA) | 10.10.10.30 |
| Internal network | `labnet` | — |

## Architecture

![Platform topology](./docs/capstone_platform_topology.png)
![server-vm internals](./docs/server_vm_internal_architecture.png)
![Network topology](./docs/capstone_network_topology.png)

## New Additions (Capstone Scope)

- **FreeIPA** — centralized identity management
- **Wiki.js** — internal documentation
- **Snipe-IT** — IT asset management
- **Uptime Kuma** — external service monitoring

All three services are deployed behind the existing Nginx reverse proxy, resolvable through internal BIND9 DNS entries, integrated into the Prometheus/Grafana/Loki monitoring stack, provisioned with Ansible and deployed through a GitHub Actions CI/CD pipeline.

The Ansible playbook (`capstone-services.yml`), the Nginx and BIND9 files and the deployment workflow live in [`ansible-lab`](https://github.com/Landry5545/ansible-lab). The service definitions (`docker-compose.yml`) live in this repository.

## Technology Stack

| Layer | Technology |
|---|---|
| OS / networking | Ubuntu Server, static IP, SSH, UFW |
| DNS | BIND9 |
| Containers | Docker, Docker Compose |
| Reverse proxy | Nginx |
| Metrics | Prometheus, Grafana, node_exporter, cAdvisor |
| Logging | Loki, Promtail |
| Identity | FreeIPA (AlmaLinux 9.8) |
| Automation | Ansible |
| CI/CD | GitHub Actions |

## Repository Structure

```
Capstone-infrastructure-platform/
├── audit/                          # Daily findings, incident write-ups and decision records
├── docs/                           # Reports, guides and architecture diagrams
│   ├── installation-guide.md
│   ├── administrator-guide.md
│   ├── troubleshooting-guide.md
│   ├── capstone-report.pdf
│   ├── capstone-presentation.pdf
│   └── *.png / *.svg               # Network, platform and server-vm diagrams
├── docker-compose.yml              # Wiki.js, Snipe-IT and Uptime Kuma
├── .env.example                    # Variable names only; real values are never committed
├── freeipa-vm-provisioning.md      # FreeIPA VM build notes
├── identity-management-decision.md # Why FreeIPA was chosen
└── LICENSE
```

Automation lives in [`ansible-lab`](https://github.com/Landry5545/ansible-lab) (playbooks, CI/CD workflow) and monitoring in [`monitoring-stack`](https://github.com/Landry5545/monitoring-stack).

## Documentation

- [Installation guide](./docs/installation-guide.md)
- [Administrator guide](./docs/administrator-guide.md)
- [Troubleshooting guide](./docs/troubleshooting-guide.md)
- [Final report (PDF)](./docs/capstone-report.pdf) and [presentation (PDF)](./docs/capstone-presentation.pdf)

## Scope

**Included:** Ubuntu Server, Docker/Compose, Nginx, BIND9, Prometheus/Grafana/Loki, Ansible, GitHub Actions, FreeIPA, three internal services, full documentation.

**Not included:** Kubernetes, multi-node clustering, cloud deployment, high availability, production-grade CA (self-signed/internal CA is acceptable for this lab). SSL/TLS, WireGuard VPN, and Windows Active Directory are treated as separate follow-on projects.

## Status

| Phase | Status | Delivered | Evidence |
|---|---|---|---|
| Day 1 | 🟢 | Infrastructure audit; secrets moved to `.env`; resource allocation fixed (Days 2-3 hardening folded in) | [`audit/day1-findings.md`](./audit/day1-findings.md) |
| Days 4-6 | 🟢 | FreeIPA identity management (realm `LAB.LOCAL`) | [`audit/freeipa-installation-saga.md`](./audit/freeipa-installation-saga.md) |
| Days 7-9 | 🟢 | Service deployment: Wiki.js, Snipe-IT, Uptime Kuma | [`audit/service-deployment-saga.md`](./audit/service-deployment-saga.md) |
| Day 10 | 🟢 | Unified monitoring and logging (Prometheus, Grafana, Loki) | [`audit/day10-monitoring-integration.md`](./audit/day10-monitoring-integration.md), [`audit/day10-incident-memory-pressure.md`](./audit/day10-incident-memory-pressure.md) |
| Day 11 | 🟢 | Ansible consolidation | [`audit/day11-incident-disk-corruption-recovery.md`](./audit/day11-incident-disk-corruption-recovery.md) |
| Day 12 | 🟢 | CI/CD extension (self-hosted GitHub Actions runner) | [`audit/day12-incident-disk-corruption-and-cicd-recovery.md`](./audit/day12-incident-disk-corruption-and-cicd-recovery.md) |
| Day 13 | 🟢 | Backup/restore validation: Wiki.js PostgreSQL drill | [`audit/day13-backup-restore-validation.md`](./audit/day13-backup-restore-validation.md) |
| Days 13-14 | 🟢 | Architecture documentation | [`docs/`](./docs/) |
| Days 15-16 | 🟢 | Final report and presentation | [`docs/capstone-report.pdf`](./docs/capstone-report.pdf), [`docs/capstone-presentation.pdf`](./docs/capstone-presentation.pdf) |

**Not yet drilled:** Snipe-IT MariaDB restore and VirtualBox snapshot restore.

## License

MIT — see [`LICENSE`](./LICENSE)
