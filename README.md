# gitops

ArgoCD app-of-apps repository for the homelab k3s cluster.

## Layout

- `app-of-apps.yaml` — root Application. Watches `apps/` with `recurse: true`.
- `apps/` — **only** ArgoCD `Application` resources, one file per child app.
  Helm-chart apps pin their chart version here; directory-based apps point at
  `manifests/<component>`.
- `manifests/` — raw Kubernetes and vendor CR manifests, one directory per
  component. Each directory is referenced by exactly one child Application.
  - `manifests/elastic/` — ECK custom resources, agent, audit shipper, ingress.
  - `manifests/cert-manager/` — CA bootstrap `ClusterIssuer` + `Certificate`.
  - `manifests/metallb/` — `IPAddressPool` + `L2Advertisement`.
  - `manifests/longhorn/` — single-replica `StorageClass` for Elasticsearch.
- `renovate.json` — version bumps for charts in `apps/`.

## Rules

1. Do not put raw manifests in `apps/`. app-of-apps discovers and validates
   everything there before syncing, which deadlocks on CRDs installed by a
   child chart. Raw CRs belong in `manifests/<component>/` behind a wave-1
   child Application with `SkipDryRunOnMissingResource=true`.
2. One component = one `manifests/<component>/` directory + one Application.
3. Child Applications run with auto-sync on and `prune`/`selfHeal` off; only
   the root app self-heals and prunes. When moving a resource between
   Applications, temporarily disable `prune` on `app-of-apps` so the handoff
   does not delete the live object.
