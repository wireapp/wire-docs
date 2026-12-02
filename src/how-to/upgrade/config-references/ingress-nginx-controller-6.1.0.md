# ingress-nginx-controller `6.1.0` release

For details, see the [release notes](https://github.com/wireapp/helm-charts/releases/tag/ingress-nginx-controller/v6.1.0) on the wireapp/helm-charts repo.

Chart: `ingress-nginx-controller` version `6.1.0`, from `oci://quay.io/wire/charts/stable/ingress-nginx-controller` or `https://s3-eu-west-1.amazonaws.com/public.wire.com/charts`.

## Heads up

The chart moved from the wire-server repo to the wireapp/helm-charts repo. Version `6.0.0` is the first release from the new repo, with no change to the chart.

The wrapped chart stays `ingress-nginx` `4.11.5`. The controller image changes:

| | Image |
|---|---|
| Old | `registry.k8s.io/ingress-nginx/controller:v1.11.5` |
| New | `quay.io/wire/ingress-nginx-chainguard/controller:v1.15.16` |

The new image fixes the NGINX HTTP/2 vulnerabilities of the [security advisory of 2026-11-19](../../../security-responses/2026-11-19_nginx_http2.md).

## What must change

The new controller has stricter defaults. It rejects all Ingresses with snippet annotations (`configuration-snippet`, `server-snippet`). The controller does not route a rejected Ingress, and the admission webhook denies new or changed Ingresses with these annotations.

The `nginx-ingress-services` chart uses snippet annotations for these Ingresses:

- the fake-S3 (assets) Ingress, if `fakeS3.enabled` (default)
- the federator Ingress, if `federator.enabled`
- the main Ingress, if `config.renderCSPInIngress: true`

Before the upgrade, set:

```yaml
ingress-nginx:
  controller:
    allowSnippetAnnotations: true
    config:
      annotations-risk-level: "Critical"
```

If `tls.caNamespace` of `nginx-ingress-services` points to a different namespace than the release, also set `allow-cross-namespace-resources: "true"` in the same `config` block.

If you use a private registry, mirror `quay.io/wire/ingress-nginx-chainguard/controller:v1.15.16@sha256:ceab4e092799cb93beb3dae20bd06c5902022ead7e6c51b3c8fc554332ebecd5`. The `kube-webhook-certgen` image does not change.

If you override `controller.image`, your override replaces the fixed image.

## Other changes

The controller changes from `v1.11` to `v1.15`. These changes from upstream `v1.12` apply:

- Path validation is stricter (`strict-validate-path-type`). This can affect your own Ingresses with regex paths. The wire-server Ingresses are not affected.
- The `global-rate-limit*` annotations and configuration keys are removed.
- Lua plugins (`plugins` key, `/etc/nginx/lua/plugins`) are removed.
- The metric `ingress_upstream_latency_seconds` is removed. Update your dashboards and alerts.

Metrics are now enabled: `controller.metrics.enabled: true` and `controller.extraArgs.enable-metrics: "true"`. The chart adds a metrics Service on port `10254`. If you disable metrics, change both values.

The IngressClass stays `nginx`.

## Rollout

All controller pods restart. With the default Deployment, the new pod starts before the old pod stops. With a DaemonSet, each node has a short gap.

After the upgrade:

- Check the controller logs and the events for `AnnotationParsingFailed`.
- Make sure that the assets host and the federator host respond.

## Replace only the controller image

If you cannot upgrade the chart to `6.1.0` now, you can replace only the controller image of your current `ingress-nginx-controller` release. Wire Server and all other releases stay the same. If your chart is too old for the patched image, step 2 explains how to patch the chart.

### Image

| | |
|---|---|
| Repository | `quay.io/wire/ingress-nginx-chainguard/controller` |
| Tag | `v1.15.16-20261119135009.gb3cf87b` (same image as `v1.15.16`) |
| Digest | `sha256:ceab4e092799cb93beb3dae20bd06c5902022ead7e6c51b3c8fc554332ebecd5` |
| Platforms | `linux/amd64`, `linux/arm64` |
| Source | [Chainguard ingress-nginx fork, release `controller-v1.15.16`](https://github.com/chainguard-forks/ingress-nginx/releases/tag/controller-v1.15.16) |

### Requirements

- Kubernetes 1.29 or later. Upstream tests controller 1.15 on Kubernetes 1.31 to 1.35 only.
- The `ingress-nginx-controller` chart contains the `ingress-nginx` subchart `4.11.5` or later. Older charts: see step 2.
- `helm` and `kubectl` access to the cluster.

In an offline `wire-server-deploy` installation, run `helm` and `kubectl` through the `d` helper (`source bin/offline-env.sh`) and use `./charts/ingress-nginx-controller` as the chart.

### 1. Check the current release

```bash
helm list -A | grep ingress-nginx-controller
helm history ingress-nginx-controller -n <NAMESPACE>
kubectl get deploy,ds -n <NAMESPACE> -l app.kubernetes.io/component=controller \
  -o jsonpath='{range .items[*]}{.metadata.labels.helm\.sh/chart}{"\n"}{end}'
```

- Write down the namespace (`<NAMESPACE>`), the chart version (`<CHART_VERSION>`) and the last `deployed` revision (`<REVISION>`). You need the revision for a rollback.
- The last command shows the `ingress-nginx` subchart version, for example `ingress-nginx-4.11.5`.
  - `4.11.5` or later: go to step 3.
  - Older than `4.11.5` (for example `4.5.2` in Wire Server 5.5): do step 2.

### 2. Patch the chart (subchart older than 4.11.5 only)

The `ingress-nginx-controller` chart is a wrapper around the upstream `ingress-nginx` chart, stored in `charts/ingress-nginx`. Replace this subchart with version `4.13.9`. The wrapper values and the Deployment or DaemonSet selector labels stay the same, so Helm upgrades the release in place.

Get a local copy of the chart. Skip this in an offline `wire-server-deploy` installation: the chart is already in `./charts/ingress-nginx-controller`.

```bash
helm pull ingress-nginx-controller --repo https://s3-eu-west-1.amazonaws.com/public.wire.com/charts \
  --version <CHART_VERSION> --untar --untardir .
```

Download the new subchart. Offline: do this on a machine with internet access and copy `ingress-nginx-4.13.9.tgz` to the admin host.

```bash
helm pull ingress-nginx --repo https://kubernetes.github.io/ingress-nginx --version 4.13.9
```

Replace the subchart:

```bash
CHART=./ingress-nginx-controller   # offline: ./charts/ingress-nginx-controller
cp -a "$CHART" "$CHART.orig"       # backup
rm -rf "$CHART/charts/ingress-nginx" "$CHART/Chart.lock"
tar -xzf ingress-nginx-4.13.9.tgz -C "$CHART/charts"
sed -i -E 's/^(  version: )[0-9.]+$/\14.13.9/' "$CHART/Chart.yaml"
grep -A3 '^dependencies' "$CHART/Chart.yaml"
grep '^version' "$CHART/charts/ingress-nginx/Chart.yaml"
```

Expected: the dependency `ingress-nginx` and the subchart both show version `4.13.9`.

- In the next steps, use `$CHART` as `<CHART>` and leave out `--version <CHART_VERSION>`.
- In step 4, also set `allowSnippetAnnotations: true`. Older wrapper charts do not set it, and the default of the new subchart is `false`.
- In step 4, you can leave out `extraArgs.enable-metrics`. Subchart `4.13.9` sets `--enable-metrics=true` when `metrics.enabled` is `true`.
- The admission webhook image changes to `registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.9`. Offline: import it in step 3 as well.

### 3. Make the images available (offline only)

Skip this step if the cluster can pull from `quay.io` and `registry.k8s.io`.

On a machine with internet access, export the image for the architecture of your Kubernetes nodes (`amd64` or `arm64`):

```bash
skopeo copy --override-arch amd64 \
  docker://quay.io/wire/ingress-nginx-chainguard/controller:v1.15.16-20261119135009.gb3cf87b \
  docker-archive:ingress-nginx-controller.tar:quay.io/wire/ingress-nginx-chainguard/controller:v1.15.16-20261119135009.gb3cf87b
```

Copy `ingress-nginx-controller.tar` to every Kubernetes node and import it:

```bash
sudo ctr -n k8s.io images import ingress-nginx-controller.tar
sudo crictl images | grep ingress-nginx-chainguard
```

Expected: `quay.io/wire/ingress-nginx-chainguard/controller` with tag `v1.15.16-20261119135009.gb3cf87b`.

If you patched the chart in step 2, repeat the export and import for `registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.6.9`.

### 4. Update the values

Add these keys to the values file of the `ingress-nginx-controller` release (in `wire-server-deploy`: `values/ingress-nginx-controller/values.yaml`). Keep all other keys.

```yaml
ingress-nginx:
  controller:
    config:
      annotations-risk-level: Critical
    image:
      repository: quay.io/wire/ingress-nginx-chainguard/controller
      tag: "v1.15.16-20261119135009.gb3cf87b"
      digest: "sha256:ceab4e092799cb93beb3dae20bd06c5902022ead7e6c51b3c8fc554332ebecd5"
      digestChroot: ""
    metrics:
      enabled: true
    extraArgs:
      enable-metrics: "true"
```

- `annotations-risk-level: Critical` is required. Since controller 1.12 the default is `High`. With `High`, the controller rejects the `*-snippet` annotations that Wire ingresses use (nginz, federator, fake S3 / MinIO). The result is that the controller serves its fake default certificate, or `helm upgrade` fails with `admission webhook "validate.nginx.ingress.kubernetes.io" denied the request: annotation group ConfigurationSnippet contains risky annotation`.
- Offline installation (images imported in step 3): set `digest: ""`. An imported archive does not keep the registry digest, so the node would try to pull the image. If you patched the chart in step 2, also set `controller.admissionWebhooks.patch.image.digest: ""`.
- `repository` replaces `registry` and `image`. Remove `controller.image.registry` and `controller.image.image` if you set them.
- Metrics: keep both `metrics.enabled` and `extraArgs.enable-metrics`. Without the extra argument, the controller does not export `nginx_ingress_controller_*` metrics.
- Do not set these keys on the `nginx-ingress-services` release. They have no effect there.

### 5. Check the rendered manifests

```bash
helm template ingress-nginx-controller <CHART> --version <CHART_VERSION> -n <NAMESPACE> \
  -f <VALUES_FILE> \
  | grep -E 'image: |annotations-risk-level|allow-snippet-annotations|enable-metrics'
```

`<CHART>` is `wire/ingress-nginx-controller` (Helm repository) or `./charts/ingress-nginx-controller` (offline). Expected output (the admission webhook image depends on the chart version):

```
  allow-snippet-annotations: "true"
  annotations-risk-level: "Critical"
          image: quay.io/wire/ingress-nginx-chainguard/controller:v1.15.16-20261119135009.gb3cf87b@sha256:ceab4e092799cb93beb3dae20bd06c5902022ead7e6c51b3c8fc554332ebecd5
            - --enable-metrics=true
          image: registry.k8s.io/ingress-nginx/kube-webhook-certgen:...
          image: registry.k8s.io/ingress-nginx/kube-webhook-certgen:...
```

Offline installations do not have the `@sha256:...` suffix.

### 6. Upgrade

Use the same chart version as before (or the patched chart from step 2).

```bash
helm upgrade ingress-nginx-controller <CHART> --version <CHART_VERSION> -n <NAMESPACE> \
  -f <VALUES_FILE> --wait --timeout 15m
```

The controller pods restart one by one. If you patched the chart, the admission webhook jobs also run again. Ingresses, the ingress Service, node ports and DNS do not change.

### 7. Verify

```bash
SEL="app.kubernetes.io/instance=ingress-nginx-controller,app.kubernetes.io/component=controller"
POD=$(kubectl get pod -n <NAMESPACE> -l "$SEL" -o name | head -1)
```

| Check | Command | Expected |
|---|---|---|
| Pods ready | `kubectl get pods -n <NAMESPACE> -l "$SEL"` | All `Running`, `READY` `1/1` |
| Controller version | `kubectl exec -n <NAMESPACE> $POD -- /nginx-ingress-controller --version` | `Release: v1.15.16`, `Repository: https://github.com/chainguard-forks/ingress-nginx.git` |
| No rejected ingresses | `kubectl logs -n <NAMESPACE> -l "$SEL" --tail=-1 \| grep -Ei 'risky\|cannot be used'` | No output |
| TLS certificate | `openssl s_client -connect nginz-https.<DOMAIN>:443 -servername nginz-https.<DOMAIN> </dev/null 2>/dev/null \| openssl x509 -noout -subject -issuer` | Your certificate, not `Kubernetes Ingress Controller Fake Certificate` |
| API | `curl -s https://nginz-https.<DOMAIN>/api-version` | JSON with `supported` versions |
| Metrics (if used) | `kubectl exec -n <NAMESPACE> $POD -- curl -s localhost:10254/metrics \| grep -c nginx_ingress_controller_` | Number greater than 0 |
| Clients | Log in with the webapp, send a message, upload and download a file | Works |

If federation is enabled, repeat the TLS check for the federator host name.

### Rollback

```bash
helm rollback ingress-nginx-controller <REVISION> -n <NAMESPACE> --wait --timeout 15m
```

This restores the previous controller image and settings. Repeat the checks in step 7.

If you patched the chart in step 2, the rollback restores the old subchart too. Keep `$CHART.orig` until the upgrade is complete.
