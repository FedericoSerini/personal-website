---
title: Keycloak
weight: 3
prev: /docs/security/secrets
next: /docs/security/network/
---

[Keycloak](https://www.keycloak.org/) is the identity provider for the homelab.
It handles authentication and authorization for apps that support OIDC,
so I don't have to implement login flows in every service I build.

## Setup

Keycloak runs as a HelmRelease using the [codecentric/keycloakx](https://github.com/codecentric/helm-charts/tree/master/charts/keycloakx)
chart, with a custom login theme.

The login pages are reachable from the Internet, because the public apps need them. The admin console is not.
See [Network](/docs/security/network) for how the two are kept apart.

## Database

Keycloak uses a dedicated **PostgreSQL** cluster provisioned by CloudNativePG. Connection details are injected at runtime from
a SOPS-encrypted secret.

## OIDC Integrations

Adding a new OIDC client is done entirely in the Keycloak admin console—
no cluster changes required unless the app needs a new secret injected.

## Notes

Keycloak runs in production mode, which requires the `KC_HOSTNAME` environment variable
to be set. Without it, the server refuses to start. The value is set to the public hostname
in the HelmRelease values.
