---
title: Falco
weight: 1
prev: /docs/security
next: /docs/security/secrets
---

[Falco](https://falco.org/) is a cloud-native runtime security tool that monitors kernel-level
events and fires alerts when something unexpected happens—a process doing something it shouldn't,
a container spawning a shell, a package manager running inside a pod.

## Setup

Falco runs as a HelmRelease, using the `modern_ebpf` driver.
This attaches directly to the kernel via eBPF tracepoints—no kernel module needed,
which fits well with Talos's immutable approach.

One prerequisite on Talos: the kernel sysctl `kernel.perf_event_paranoid` must be set to `1`
(Talos defaults to `3`). This is patched into the node machine config.

## Automated Response: Falco Talon

Monitoring is only half the story. When Falco detects a critical event, [Falco Talon](https://github.com/falcosecurity/falco-talon)
takes action automatically—no manual intervention needed.

Talon receives Falco events via HTTP output and executes a configured response.

### Critical Means Gone

Any `CRITICAL` event terminates the pod that caused it. Kubernetes then starts a clean one from the original image.
The components the node needs to recover are excluded: killing the network or the storage
to stop an intruder would do the intruder's job.

Everything below `CRITICAL` only raises an alert, which goes through Alertmanager.

### Fewer Rules, Better Rules

An automatic kill is only as good as the rules behind it. Three choices keep false alarms away:

- **Allow-list of rules**: only the rules I picked are active, so an update can't switch on a new one by itself
- **Known exceptions**: what is normal in this cluster, like the storage driver mounting disks, is declared explicitly
- **Stricter where it matters**: the apps reachable from the Internet run one known program each, so anything else is suspicious

Before enabling the kill, I ran test attacks against throwaway pods: they were terminated within a couple of seconds.

### Observability

Talon exposes Prometheus metrics scraped automatically via a `ServiceMonitor`.
A bundled Grafana dashboard surfaces termination counts and action success/failure rates.
See the [Monitoring](/docs/infrastructure/monitoring) page for details.
