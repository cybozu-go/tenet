# Tenet Helm Chart

## How to get the chart

The chart is published to `oci://ghcr.io/cybozu-go/charts/tenet`.
The Helm repository at `https://cybozu-go.github.io/tenet/` is no longer updated; its last chart is 0.13.1.

Each chart is signed with cosign (keyless) by its release workflow, which you can check with:

```console
$ cosign verify ghcr.io/cybozu-go/charts/tenet:<version> \
    --certificate-identity https://github.com/cybozu-go/tenet/.github/workflows/release-chart.yml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Quick start

### Installing cert-manager

```console
$ curl -fsL https://github.com/jetstack/cert-manager/releases/latest/download/cert-manager.yaml | kubectl apply -f -
```

### Installing the Chart

> NOTE:
>
> This installation method requires cert-manager to be installed beforehand.

To install the chart with the release name `tenet` using a dedicated namespace(recommended):

```console
$ helm install --create-namespace --namespace tenet tenet oci://ghcr.io/cybozu-go/charts/tenet --version <version>
```

Specify parameters using `--set key=value[,key=value]` argument to `helm install`.

Alternatively a YAML file that specifies the values for the parameters can be provided like this:

```console
$ helm install --create-namespace --namespace tenet tenet -f values.yaml oci://ghcr.io/cybozu-go/charts/tenet --version <version>
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| controller.extraArgs | list | `[]` | Optional additional arguments. |
| controller.replicas | int | `2` | Specify the number of replicas of the controller Pod. |
| controller.resources | object | `{"requests":{"cpu":"100m","memory":"20Mi"}}` | Specify resources. |
| controller.terminationGracePeriodSeconds | int | `10` | Specify terminationGracePeriodSeconds. |
| image.pullPolicy | string | `nil` | Tenet image pullPolicy. |
| image.repository | string | `"ghcr.io/cybozu-go/tenet"` | Tenet image repository to use. |
| image.tag | string | `{{ .Chart.AppVersion }}` | Tenet image tag to use. |

## Generate Manifests

You can use the `helm template` command to render manifests.

```console
$ helm template --namespace tenet tenet oci://ghcr.io/cybozu-go/charts/tenet --version <version>
```

## Upgrade CRDs

There is no support at this time for upgrading or deleting CRDs using Helm.
Users must manually upgrade the CRD if there is a change in the CRD used by Tenet.

https://helm.sh/docs/chart_best_practices/custom_resource_definitions/#install-a-crd-declaration-before-using-the-resource

## Release Chart

Tenet Helm Chart is versioned independently of Tenet, so that a change to the chart alone does not
need a new Tenet version.

You must change the version of `Chart.yaml` when making changes to the Helm Chart.
Chart versions are expected to follow [Semantic Versioning](https://semver.org/).

The chart is pushed to `oci://ghcr.io/cybozu-go/charts/tenet` by GitHub Actions
([release-chart.yml](/.github/workflows/release-chart.yml)) when a change to `Chart.yaml` is merged into
`main`, alone or together with a Tenet release. `Chart.yaml` has no `appVersion`: the chart is released with the
Tenet version in `TAG`, so set `image.tag` when installing the chart from this directory.
See [docs/release.md](/docs/release.md) for details.
