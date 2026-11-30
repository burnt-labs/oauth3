---
title: Phala compose separates attested configuration from runtime secrets
type: module
scope: "{docker-compose.phala.yml,.github/phala-policy.jsonc,.github/workflows/phala-deploy.yml}"
confidence: 0.98
sources: [19]
updated: 2026-11-30
---
The Phala compose text is an attestation boundary: literal configuration is covered, while host-supplied environment values are not.
`docker-compose.phala.yml` deliberately fixes Google issuer, scopes, API base URL, provider mode, and type as literals; credentials are interpolated separately.
`${APP_IMAGE}` is a deployment-time placeholder, not a runtime image selector: policy `image.composeVariable` directs the shared flow to render `ghcr.io/burnt-labs/oauth3@<image-digest>` before dstack attests the compose.
The local Phala workflow delegates to the pinned organization flow; preserve this rendering contract when changing the caller or policy.
Policy `runtimeSecrets` declares the exact six configuration names sourced from the target's 1Password Environment; its documented update/reseal contract replaces the sealed environment with that set.
A sealed value must also appear in the receiving service's `environment` mapping to reach that container; review policy and compose together when adding a runtime value.
Do not move provider endpoints into runtime configuration merely to simplify secret loading: endpoint changes belong in compose and require an update with a new attested hash.
