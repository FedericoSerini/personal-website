---
next: /docs/infrastructure/monitoring/
prev: /docs/infrastructure
title: Operators
weight: 1
---

## What's Running Behind the Scenes

Everything here is managed via FluxCD, mostly as HelmReleases—declarative, versioned, and reproducible.
Here's the current stack:

| Component | Purpose |
|---|---|
| [CloudNativePG](https://cloudnative-pg.io/) | PostgreSQL clusters |
| [ExternalDNS](https://github.com/kubernetes-sigs/external-dns) | Automatic DNS record management |
| [Falco](https://falco.org/) | Kernel-level runtime security monitoring |
| [Falco Talon](https://github.com/falcosecurity/falco-talon) | Automated response to Falco events |
| [Keycloak](https://www.keycloak.org/) | Centralized identity and access management (OIDC) |
| [Synology CSI Driver](https://github.com/SynologyOpenSource/synology-csi) | Dynamic iSCSI volume provisioning from the NAS |
| [Intel GPU plugin](https://github.com/intel/intel-device-plugins-for-kubernetes) | Exposes the integrated GPU to the pods that need it |
| [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) | Prometheus, Grafana, and alerting rules |

This stack is constantly evolving, but it gives a solid baseline for running
production-grade workloads at home—observability, security, storage, and identity all covered.
