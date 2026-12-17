# Rancher Fleet — Cluster + Component GitOps (example skeleton)

A teaching artifact and starting point: run **one Kubernetes cluster, its node
driver config, AND Longhorn entirely from one git repo** — auditable, branch-
promotable, access-controlled by git + Rancher RBAC.

Why: UI-driven installs drift — no audit trail, no review, and upgrades
happen only when someone remembers. Git is the memory: every change is a
reviewable commit, and promotion is a branch merge.

## The model (4 layers)

1. **Git** — one repo per cluster (or per environment): charts + values + docs
   + verification proofs. The single source of truth.
2. **GitRepo** (`fleet.cattle.io`) — the leash: *which repo, branch, and paths*
   are chart roots. One per environment: `development`, `production`, …
3. **Fleet** — the executor: syncs GitRepos, deploys each path as a Helm chart
   (revisioned `helm install`/`upgrade`), targets by label.
4. **Cluster templates + provisioning (CAPI)** — the cluster template *is* a
   Helm chart that renders **CRs** (a provisioning `Cluster` + the node driver
   `HarvesterConfig`) instead of pods; CAPI turns those into real VMs via the
   hypervisor's API, then rolls machines on config change.

**Upgrade flow:** change a value → commit → push → Fleet `helm upgrade` →
config hash changes → CAPI rolls machines (new nodes join before old are
deleted) → Longhorn rebuilds replicas onto the new nodes → `verify.sh` proves
data continuity. **No UI clicks, no imperative tooling.** Scale changes simply add/remove machines; config/image/version changes roll them — and the roll is scoped to whatever the edit touched: a pool's own `imageName` rolls that pool, so the control plane can hop OS images independently of the workers; once every pool pins one, the top-level value only moves pools that still inherit it. `UPGRADE.md` has the full taxonomy, the verification chain, and the pitfalls.

## Repository layout

```
├── cluster-templates/chart/        # the cluster template (Helm chart) — Harvester flavor
│   ├── Chart.yaml + templates/     # renders the Cluster + HarvesterConfig CRs
│   └── values.yaml                 # <REPLACE_ME> config: image, k8s, pools…
├── cluster-templates-custom/       # BARE-METAL flavor: custom-cluster template
│   ├── chart/                      # ONE Cluster CR, no machinePools (nodes register themselves)
│   └── README.md                   # registration runbook (roles via command flags)
├── fleet/bundles/longhorn/         # Longhorn bundle - ONE fleet.yaml: version pin + values
├── harvester-lb/                   # Harvester L4 LBs (IPPool + ingress LB; apiserver LB optional) — raw YAML
├── gateway-traefik/                # Gateway API on bundled Traefik (Gateway + demo HTTPRoute) — raw YAML
├── ingress-nginx-compat/           # the nginx IngressClass for Traefik's compat provider — raw YAML
├── fleet/bundles/lhcc-rbac/        # OPTIONAL: guest identity for the Longhorn CAPI controller (see UPGRADE.md)
├── resources/gitrepos/             # the GitRepo CRs (cluster + bare-metal + longhorn + LB + gateway + nginx-compat)
├── scripts/                        # data layer + verification (baseline/verify)
├── tests/render/                   # render gate: proves a chart edit moves no render
└── docs/                           # this approach, documented
```

## Quickstart (the checklist)

1. **Replace every `<REPLACE_ME_*>`** in `cluster-templates/chart/values.yaml`
   (cloud credential, VM namespace/network, image present on your Harvester,
   ssh user, cloud-init user data — never commit real keys). The GitRepo CRs
   in `resources/gitrepos/` carry the same placeholders (git host, branch,
   names) — set those when you apply them in step 3.
2. **Ensure the image + storage class exist** on your Harvester (see
   `docs/image-bake.md` for the change-set, and
   `docs/custom-sl-micro-longhorn-image.md` to bake one from scratch).
   Note: the example chart attaches one root disk per node, so the golden
   image's dedicated-data-disk unit skips safely in this shape — see §7 of
   the bake guide for when a dedicated data disk is (and is not) needed.
   A pool may pin its own `imageName` (day-2 hops, `UPGRADE.md` § Per-pool
   image hops): every pinned image must exist too, in that pool's VM
   namespace.
3. **Create the GitRepos** (`resources/gitrepos/*.yaml`, adjusted to your git
   host + branch strategy) and apply against your Rancher's kubeconfig.
4. **Private git? Create the Fleet client secret and reference it.**
   `docs/git-credentials.md` has the GitLab Omnibus recipe (project deploy
   token + HTTP Basic Auth secret per workspace). The cluster pulls; the repo
   never carries a credential.
5. **Deploy**: either let Fleet install the template bundle from the GitRepo,
   or bypass for the first build:
   `helm install <cluster> ./cluster-templates/chart`
6. **Optional ingress chain**: enable Gateway API on the bundled Traefik
   via `extraChartValues` (cluster-templates/chart/values.yaml) and point
   the `gateway-traefik` GitRepo (`resources/gitrepos/gateway-traefik.yaml`)
   at the workload cluster — see `gateway-traefik/README.md` for the full
   chain (LB VIP -> hostPorts -> Traefik entrypoints -> Gateway ->
   HTTPRoute) and its pitfalls. Separately: the compat provider that serves
   `ingressClassName: nginx` Ingresses is ON by default in
   `extraChartValues`, but inert until the `ingress-nginx-compat` GitRepo
   (`resources/gitrepos/ingress-nginx-compat.yaml`) lands its IngressClass —
   apply it only where app teams still ship nginx-class YAML
   (`docs/ingress-nginx-compat-mode.md`).
7. **Target the cluster** once it is Ready: set the Longhorn GitRepo's
   selector to the auto-populated `management.cattle.io/cluster-name:
   <c-m-clusterid>` (the CLUSTER-NAME column of `kubectl get
   clusters.fleet.cattle.io -n fleet-default`) → Longhorn deploys from
   its bundle.
8. **Data layer + verification**: apply the data layer against the new
   cluster's kubeconfig (`kubectl apply -f scripts/01-pvcs.yaml -f
   scripts/02-data-deployments.yaml`), then capture a baseline with
   `scripts/baseline.sh` before every round and run `scripts/verify.sh`
   after — the audit artifact for every future round.

## Longhorn bundle: one file, one version field

`fleet/bundles/longhorn/fleet.yaml` carries everything: the chart source
(`helm.repo` + `chart`), **the version pin — `helm.version`, the only
version-carrying field in the bundle** — the release name, and the values
(`helm.values`). Upgrading Longhorn = edit that one `version:` line, commit,
push; Fleet adopts the existing release in place (validated on Rancher
2.14.1/2.14.3, no pod churn). Values live in the same file, so version and
values cannot drift apart.

Capacity headroom is pinned explicitly rather than left implicit:
`defaultSettings.storageReservedPercentageForDefaultDisk` (Longhorn's own
default, 30) is the share of each node's filesystem never allocated to the
default disk — the only disk in single-disk deployments. It is evaluated
when a node's default disk is first created, so changing it affects nodes
added afterwards, not existing ones.

(An air-gap vendored variant was retired from this repo: if you ever need
it, vendor the chart into the bundle dir, point `helm.chart` at it, drop
`repo`/`version`, and let the vendored `Chart.yaml` become the pin.)

Longhorn upgrades are always their own commit, separate from cluster
upgrades. The optional `lhcc-rbac` bundle rides the same GitRepo (one extra
path in `resources/gitrepos/longhorn.yaml`) and pairs a cluster with the
Longhorn CAPI controller — see UPGRADE.md before wiring it.

## Rules that make it safe

- One component per commit: cluster change and Longhorn change are separate
  commits, each verified before the next.
- Environment branches are release-only: `production` moves only by PR merge
  from the lower env; hotfixes flow down and up through PRs, never sideways.
- What the UI changes, the repo must reflect (sync values back, commit).
- Batch any golden-image work; test on one cluster before rolling wider.
- Version-upgrade order is declared, not inherited: the chart ships
  `upgradeStrategy` (one node at a time per role). It does not order image hops —
  each pool's MachineDeployment does (`UPGRADE.md`).
- An image hop is scoped per pool, so it is **one pool per commit**: workers
  and control plane are separate rounds, each with its own verification pair
  (`UPGRADE.md` § Per-pool image hops).
- A chart edit that changes the render is a cluster roll in disguise: run
  `tests/render/render-check.sh` before pushing anything under
  `cluster-templates/chart/`.

## Docs

- `UPGRADE.md` — the change-day runbook: what each values edit does
  (scale vs roll one pool vs roll the cluster), per-pool image hops for
  day-2 OS patching, the verification chain, and the field-ownership
  pitfalls (start here before touching a running cluster).
- `docs/longhorn-lifecycle.md` — the Longhorn-with-data contract: settings,
  procedure, and verification rounds for cluster lifecycle with volumes
  aboard.
- `docs/gitrepo-fleet-clustertemplate.md` — layers, GitRepo schema, creation
  process, Fleet behaviors (including the footguns we recorded).
- `docs/ingress-dual-mode.md` — ingress-controller selection in values.yaml:
  single (traefik / ingress-nginx / none) and Dual Mode — both controllers
  side by side (ports split + NGINX-compatibility provider + migration
  class), matching what the Rancher UI writes.
- `docs/ingress-nginx-compat-mode.md` — serving `ingressClassName: nginx`
  with Traefik alone (compat provider + the one-manifest class bundle):
  chart-key case gate, selection semantics, annotation-coverage limits,
  blast radius — and how it differs from Dual Mode.
- `docs/image-bake.md` — what the golden image changes vs upstream, and why
  (immutable `/`, masked autopatch, cloud-final fix).
- `docs/custom-sl-micro-longhorn-image.md` — full step-by-step golden-image bake
  guide (build host setup → bake → verify → import).
- `docs/promotion-model.md` — the branch-per-environment promotion model:
  dev → staging → production by PR merge, verification gates, hotfixes and
  rollback (validated).
