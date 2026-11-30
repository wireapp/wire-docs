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
