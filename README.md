# memory-chart

Helm chart for the **memory UI** (`monochrome-memory-ui`), the browser front end for browsing and
managing the assistant's durable memories. The companion `memory-api-chart` deploys the API it talks
to.

The bare `-chart` name marks the UI chart, not a legacy one: it serves the memory UI and FluxCD
reconciles it continuously.

## What it deploys

A single stateless Deployment serving the static build, plus a ClusterIP Service. No database, no
cache, and no subchart dependencies.

| Object | Name |
|---|---|
| Deployment | `memory-chart` |
| Service | `memory-chart-service` (port 80 to container port `service.targetPort`) |
| PodDisruptionBudget | `memory-chart-pdb` (when `pdb.create`) |
| HorizontalPodAutoscaler | `memory-chart` (when `autoscaling.enabled`) |
| Ingress | `memory-chart` (when `ingress.enabled`) |

Names assume FluxCD's `releaseName: memory-chart`; any other release name `<release>` gives
`<release>-memory-chart`. The container is named `memory-chart` either way, so use `-c memory-chart`
with `kubectl exec`.

`serviceAccount.create` is `false`, so pods run under the namespace's default ServiceAccount
unless you set a name. The PodDisruptionBudget allows one unavailable pod by default, so a node
drain can always evict a single-replica pod.

## Values

Values live in three files. There is no plain `values.yaml`, so always pass `base` plus exactly
one environment file, `helm lint` included.

| File | Purpose |
|---|---|
| `base.values.yaml` | Defaults shared by every environment |
| `lcl.values.yaml` | Local cluster overrides |
| `snbx.values.yaml` | Sandbox cluster overrides |

> In the cluster, FluxCD supplies values from generated ConfigMaps via `valuesFrom:`, not from these
> files directly. They are the source the ConfigMaps are generated from.

### Image

`image.registry` and `image.repository` are separate values, joined by the `memory-chart.image`
helper, so a relocating operator overrides only the registry half, per release or through
`global.imageRegistry`. A `repository` whose first path segment already looks like a host is used
verbatim. An empty `image.tag` falls back to the chart's `appVersion`. In the cluster, FluxCD image
automation sets the tag on the HelmRelease in `fluxcdboucio`, so the tag in these files only matters
for a manual install.

The repository ends in `memory-mirror-ui` rather than `monochrome-memory-ui`. The published artifact
name differs from the source directory on purpose, so do not "correct" it.

### Front-end configuration

This is a Vite single-page app: its configuration arrives as `VITE_*` variables in the `environment`
block of the values files, read at container start. What each one means is in
`monochrome-memory-ui/.env.example`. The `${CLUSTER_DOMAIN}` placeholders are substituted by FluxCD
at the Kustomization step, not by Helm.

The values files also carry an `auth` block that **no template reads**. Token validation happens
at the edge, so changing it has no effect on the rendered manifests.

## Probes

`livenessProbe` and `readinessProbe` come from values, and the shipped values set none, so pods
count as ready as soon as the container starts. Set them per environment for real health gating.

## Local usage

```bash
helm lint . -f base.values.yaml -f lcl.values.yaml
helm template memory-chart . -f base.values.yaml -f lcl.values.yaml
helm install memory-chart . -f base.values.yaml -f lcl.values.yaml
```

Swap `lcl.values.yaml` for `snbx.values.yaml` on the sandbox cluster. A bare `helm lint .` fails,
because there is no `values.yaml` to fall back on.

> The chart must be published to the chart registry by CI before FluxCD can reconcile it. Pushing
> chart source to git is not enough.

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
