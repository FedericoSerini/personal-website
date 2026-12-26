---
title: Network
weight: 4
prev: /docs/security/keycloak
next: /docs/ai/
---

The first question for every app is not how to expose it, but whether it should be exposed at all.

## Two Ways In

| Who needs it | How it is reached |
|---|---|
| Apps meant for users | Internet, through a [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) |
| Infrastructure and support apps | Private network only, through [Tailscale](https://tailscale.com/) |

With a tunnel, the connection starts from the cluster and goes out to Cloudflare: no inbound port is needed on the home router.

Everything else stays on the private network. Those apps still get HTTPS with a valid certificate, from a small
[Traefik](https://traefik.io/) gateway. Certificates come from Let's Encrypt through the DNS-01 challenge,
which doesn't need the service to be reachable from the Internet.

## Inside the Cluster

By default, every pod in Kubernetes can talk to every other pod. A `NetworkPolicy` for each app changes that:
only the callers it declares can connect. If one app is compromised, the others are not one request away.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-app
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: my-gateway
```

A policy does nothing unless the network plugin enforces it. It's worth testing that a connection that should be
refused actually is.
