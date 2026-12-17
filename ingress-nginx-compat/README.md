# ingress-nginx-compat — the nginx IngressClass for Traefik's compatibility provider

One manifest, one purpose: the cluster-scoped `IngressClass` named
`nginx` (controller `k8s.io/ingress-nginx`) that Traefik's built-in NGINX
compatibility provider selects on. The provider itself is switched on in
`cluster-templates/chart/values.yaml` (`extraChartValues.rke2-traefik`),
which is the RKE2-distribution side of the feature; this bundle is the
only Fleet-side piece, and it is deliberately SEPARATE from
`gateway-traefik/` — the two ingress features (Gateway API, nginx-class
compat) actuate independently of each other.

Without this bundle the provider idles (no matching IngressClass object);
with it, Ingresses carrying `ingressClassName: nginx` are served by the
bundled Traefik on its normal entrypoints, annotations translated.

Wire it per cluster with `resources/gitrepos/ingress-nginx-compat.yaml`
(own GitRepo, own `paths:` entry — not a path of the gateway-traefik
GitRepo).

Verify after the bundle goes green:

```bash
kubectl get ingressclass        # nginx appears beside traefik
# functional probe: whoami Deployment+Service plus an Ingress with
# ingressClassName: nginx, then curl an ingress node on the web port.
```

Rollback: delete the GitRepo (class object goes with the bundle). If the
compat provider should also go, null the two `kubernetesIngressNginx*`
keys in values.yaml — a chartValues-only edit; Traefik redeploys, no
machine roll (docs/ingress-nginx-compat-mode.md § Blast radius).
