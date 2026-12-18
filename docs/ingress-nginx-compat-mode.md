# NGINX compatibility mode — Traefik alone serving `ingressClassName: nginx`

Traefik (>= v3.6.2, shipped inside the RKE2-bundled `rke2-traefik` chart
on any current patch line) contains a second Ingress provider —
`kubernetesIngressNGINX` — that makes Traefik itself act as the controller
for the ingress-nginx class. It reads `Ingress` resources with
`ingressClassName: nginx`, translates their `nginx.ingress.kubernetes.io/*`
annotations into Traefik routers/middlewares, and serves them on Traefik's
normal entrypoints. App-team YAML keeps working unmodified: no second
controller, no port moves, no class renames.

*Provenance: validated on a provisioned RKE2 v1.33-line cluster built from
this chart — chartValues patch -> HelmChartConfig sync -> provider args on
the DaemonSet -> a `nginx`-class Ingress (with a `proxy-body-size`
annotation) answering 200 on the web hostPort of every worker; fully
reverted afterwards, including the ingress and class.*

## Do not confuse the two "NGINX + Traefik" features

| | NGINX compatibility mode (this doc) | Dual Mode (`docs/ingress-dual-mode.md`) |
|---|---|---|
| controllers running | **one** (Traefik) | two (Traefik + ingress-nginx) |
| who serves `nginx` class | Traefik's compat provider | the real ingress-nginx controller |
| Traefik's ports | unchanged (80/443) | moved (8000/8443) |
| classes Traefik answers | `traefik` + `nginx` | `traefik` + the `rke2-ingress-nginx-migration` bridge class |
| when to use | ingress-nginx is already gone / never deployed; app teams still emit nginx-class YAML | live migration: both stacks serving side by side, per-Ingress opt-in to Traefik via duplicated Ingresses |

The RKE2 migration guide enables the compat provider *inside* Dual Mode but
points it at the bridge class (`rke2-ingress-nginx-migration`, controller
`rke2.cattle.io/ingress-nginx-migration`) — deliberately NOT `nginx`, so the
two controllers never race on the same Ingress status and so the bridge
survives the `nginx` class being garbage-collected when ingress-nginx is
uninstalled. That bridge-class wiring is what makes the two features look
like one thing. On a single-controller `ingress-controller: traefik` cluster
(the standard here) there is nothing to race with: point the provider at the
real `nginx` class — which is its chart default (`ingressClass: nginx`,
`controllerClass: k8s.io/ingress-nginx`).

## The knobs (both pieces)

**1. Provider enable — RKE2 side, already shipped in this example.**
`extraChartValues.rke2-traefik.providers` carries `enabled: true` under BOTH
key spellings (see next section). Rancher drops the merged values into the
downstream `HelmChartConfig` named `rke2-traefik`; the chart then renders
exactly these container args:

```
--providers.kubernetesingressnginx
--providers.kubernetesingressnginx.controllerclass=k8s.io/ingress-nginx
--providers.kubernetesingressnginx.ingressclass=nginx
```

plus the provider's RBAC rules, and creates the (unused here, harmless)
`rke2-ingress-nginx-migration` bridge IngressClass from its
`migrationClass.yaml` template. No `--experimental.*` flag exists for this
provider on >= v3.6.2 — it stabilized there, and the chart enforces it:
enabling the values key on an older image fails the install
(`ERROR: Kubernetes Ingress NGINX provider is only available for traefik >= v3.6.2`).

**2. The `nginx` IngressClass object — Fleet side, its own bundle.**
Provider selection is **class-object-based**: the provider lists
`IngressClass` objects whose `spec.controller` matches `controllerClass`
and serves every Ingress referencing them. A single-controller cluster has
no `nginx` class object (the real one is created by the ingress-nginx
chart and removed with it), and the traefik chart does not create one
either — so an Ingress with `ingressClassName: nginx` and no class object
is simply ignored, not "classless". The `ingress-nginx-compat/` bundle
ships that one manifest; apply it via its own GitRepo
(`resources/gitrepos/ingress-nginx-compat.yaml`).

The two pieces are independently inert: provider on without the class =
provider idles; class without provider = class binds to nothing.

## Chart-key case gate (the one silent trap)

The provider's chart values key was renamed in the June 2026 chart line:

| RKE2 line | key the chart reads |
|---|---|
| v1.33.x < v1.33.13 | `kubernetesIngressNginx` |
| v1.33.13+ / v1.34.9+ / v1.35.6+ / v1.36.2+ | `kubernetesIngressNGINX` |

A wrong-case key is **silently ignored** by both chart generations — the
provider stays off with no error anywhere. The chart ships no
`values.schema.json`, so an extra unknown key is inert rather than fatal:
this example therefore sets BOTH spellings in one block, which is
version-portable (each chart generation reads its own key and ignores the
other; verified: the pre-rename chart renders the provider args with both
keys present and does not fail).

## What does NOT change

- **Default class.** The `traefik` IngressClass keeps
  `isDefaultClass`, so class-less Ingresses are still admitted with
  `ingressClassName: traefik` and land in the standard provider, as before.
- **Router overlap.** Structurally impossible: the standard Ingress provider
  (v3) skips any Ingress whose class resolves to a non-Traefik controller,
  and the NGINX provider skips everything that is not
  `k8s.io/ingress-nginx`. One process serves both providers on the same
  `web`/`websecure` entrypoints.
- **Load-balancing topology.** Same DaemonSet, same hostPorts/service,
  same `harvester-lb` path (if used) as any other rke2-traefik deploy.

## Limitations to review BEFORE pointing app teams at this

- **Annotation coverage is the real migration item, not the class name.**
  Traefik translates a large documented subset of ingress-nginx annotations;
  unsupported ones are silently no-ops (not errors). Matrix:
  <https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress-nginx/#annotations-support>.
  Inventory a live cluster with Traefik's annotations discovery tool
  (<https://github.com/traefik/ingress-nginx-migration>) — the official RKE2
  migration guide lists it as a prerequisite for exactly this reason.
- **Snippet annotations** (`configuration-snippet`, `server-snippet`) are
  not honored (and stay off for security). Apps relying on raw nginx
  directives are the true blockers.
- **Ingress status.** The chart ships the provider with
  `publishService.enabled: false`, so `kubectl get ingress` shows no
  ADDRESS for nginx-class Ingresses even when traffic flows (the standard
  provider's publishedService only covers traefik-class Ingresses). If
  anything reads the ADDRESS column, add under the provider block:
  `publishService: {enabled: true}` (copies the `rke2-traefik` Service's
  LB address onto nginx-class Ingresses; verify against your LB flavor).

## Blast radius and rollback

Toggling the provider is a `spec.rkeConfig.chartValues` edit — it lands in
the HelmChartConfig, not in machine config: downstream effect is a
`rke2-traefik` pod redeploy only. No pool re-clone, no VM replacement, no
drain (verified: patch + revert on a live cluster left every node untouched;
only the DaemonSet rolled). `tests/render/render-check.sh` still pins the
cluster-template render, so chart-level drift stays visible.

Rollback: null the two values keys (provider args disappear on next sync)
and/or delete the compat GitRepo (the `nginx` class goes with the bundle).
Unserved `nginx`-class Ingresses simply stop answering — they cannot
misroute to the traefik provider.

## "Looks like nginx" — reading the post-enable state

After both pieces land, `kubectl get ingressclass` shows THREE classes and
reads like ingress-nginx came back. It did not:

| Class | Controller | Served by | Status |
|---|---|---|---|
| `traefik` | `traefik.io/ingress-controller` | Traefik standard provider | default class, unchanged |
| `nginx` | `k8s.io/ingress-nginx` | Traefik compat provider (SAME pods) | the working switch |
| `rke2-ingress-nginx-migration` | `rke2.cattle.io/ingress-nginx-migration` | nothing here | chart side effect, inert |

The migration class comes from the chart's `migrationClass.yaml`, gated
only on the provider being enabled — it exists for the official Dual-Mode
flow (where the provider's class args are repointed at it instead of
`nginx`, docs/ingress-dual-mode.md). With the shipped configuration the
provider selects classes by `spec.controller == k8s.io/ingress-nginx`
(name-matching, `ingressClassByName`, is off), so the migration class is
never matched: it is NOT required for the `nginx` class to work, Ingresses
assigned to it get no controller at all, and deleting it just makes it
reappear on the next helm sync. Its presence is a harmless tell that the
compat provider is enabled.

Prove who serves the `nginx` class (no nginx control plane exists):

```bash
kubectl -n kube-system get pods,ds | grep -i ingress-nginx     # empty
kubectl -n kube-system get ds rke2-traefik \
  -o jsonpath='{.spec.template.spec.containers[0].args}' | tr , '\n' | grep nginx
curl -s -o /dev/null -w '%{http_code}\n' http://<ingress-node>/ping      # 200
curl -s -o /dev/null -w '%{http_code}\n' http://<ingress-node>/healthz   # 404
```

Secondary tells: nginx-class Ingresses show no ADDRESS column (the
provider's `publishService` ships disabled), and the web port answers
`/ping` (Traefik) but 404s `/healthz` (the ingress-nginx health route).
The `rke2-traefik` pods cannot be `exec`'d for this — the hardened image
is shellless; probe the node's web hostPort (container :8000 is mapped to
node :80 in the stock chart).

Two traps this optics creates: do NOT delete the `nginx` class as
leftover-cleanup (it is the live switch for app-team YAML), and do NOT
retarget YAML at the migration class expecting a second Traefik lane.

## Verify

```bash
# mgmt side: values landed
kubectl -n kube-system get helmchartconfig rke2-traefik \
  -o jsonpath='{.spec.valuesContent}' | grep -o kubernetesIngressNGIN[Xx]
# downstream: args + class + pod rolled
kubectl -n kube-system get ds rke2-traefik \
  -o jsonpath='{.spec.template.spec.containers[0].args}' | tr , '\n' | grep nginx
kubectl get ingressclass   # traefik (default), nginx, rke2-ingress-nginx-migration
# functional: whoami + Ingress (ingressClassName: nginx) answering on a node web port
```
