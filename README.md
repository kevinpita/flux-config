# Flux configuration

GitOps configuration for the `fium` Kubernetes cluster. Flux reads this repository and reconciles the cluster with the manifests under `clusters/fium`.

## How it works

The configuration contains two Flux resources:

- A `GitRepository` checks the public `main` branch every minute over HTTPS, without credentials.
- A `Kustomization` builds and applies `clusters/fium` when the Git revision changes. It also reconciles every ten minutes to correct drift.

The cluster directory includes the Flux controllers and these two resources, so Flux manages its own installation.

Pruning is enabled. Removing a managed resource from this configuration also removes it from the cluster.

## Applications

Each file in `clusters/fium/apps` defines one application. Most use an `OCIRepository` for the application's Helm chart in GHCR and a `HelmRelease` that installs it.

The application's CI publishes an image and a chart with the same version on every push to its `main` branch. The `OCIRepository` follows the highest chart version, and the chart deploys the image of its own version. A new build therefore deploys without a change in this repository. To roll back, replace `semver: "*"` in the `OCIRepository` with an earlier version, for example `semver: "0.1.3"`.

`nec850` is different in two points. Its packages are private, so its `OCIRepository` reads the Secret `nec850-ghcr`, which is created by hand and is not in Git. It publishes Kustomize manifests and not a chart, so a Flux `Kustomization` applies them.

`fastcine` uses private GHCR packages. Before the first reconciliation, create the `fastcine` namespace and two registry Secrets with read access: `fastcine-ghcr` in `flux-system` for the chart and `ghcr` in `fastcine` for the image. No cinema API keys are required. Keep one replica because SQLite uses a persistent volume.

For public HTTPS, add `cine.kevinpita.com` to the existing `nec850` Cloudflare tunnel. Set the origin to `http://fastcine.fastcine.svc.cluster.local:80`. Cloudflare handles DNS and TLS outside Flux. Removing the tunnel takes both sites offline.

The packages of `leon1pbot` are also private. Its `OCIRepository` reads the Secret `leon1pbot-ghcr`. Its chart reads the Telegram token from the Secret `leon1pbot` and pulls the image with the Secret `ghcr`, both in the `leon1pbot` namespace. These Secrets are created by hand and are not in Git.

The packages of `tasmota-bot` are public, so its `OCIRepository` needs no credentials. Its chart reads the Telegram token from the Secret `tasmota-bot` in the `tasmota-bot` namespace. This Secret is created by hand and is not in Git.

`opengym` installs the upstream Helm chart from a pinned Git tag. It is available on the tailnet at `https://gym.kevinpita.com`. The chart keeps the `opengym-data` claim on uninstall. Back up the entire claim because it contains accounts, passkeys, workouts, uploads, and the session secret.

The openGym release reads `ADMIN_UIDS` from the `opengym-admin` Secret in `flux-system`. Create this Secret outside Git before the release reconciles.

Drift detection is enabled. Flux reverts manual changes to the resources of a chart on the next reconciliation.

Removing an application file that defines a `HelmRelease` uninstalls that release.

Application credentials are managed through OpenBao and External Secrets. Git contains configuration and Secret references, while credential values remain outside the repository.

## Repository layout

All cluster configuration lives under `clusters/fium`:

| File | Purpose |
| --- | --- |
| `kustomization.yaml` | Cluster entry point. Includes the `flux-system` and `apps` directories. |
| `flux-system/kustomization.yaml` | Lists the Flux manifests to apply. |
| `flux-system/flux-components.yaml` | Generated Flux v2.10.0 controllers, CRDs, RBAC, and network policies. |
| `flux-system/repo.yaml` | Git source URL, branch, and polling interval. |
| `flux-system/reconciliation.yaml` | Reconciliation path, interval, and pruning settings. |
| `apps/kustomization.yaml` | Lists the application files to apply. |
| `apps/<name>.yaml` | Source and installation configuration for one application. |
| `matrix-notifier.yaml` | Read-only pod access for the Matrix notifier on the host. |

## Check the deployment

Use the Flux v2.10.0 CLI from the NixOS Kubernetes client tools. Run these commands inside the cluster's kubie session:

```sh
flux check
flux get sources git
flux get kustomizations
```

The source and Kustomization report `READY=True` when Flux has fetched and applied the Git revision. Their `REVISION` fields identify the commit.

To render the configuration locally without changing the cluster, run this from the repository root:

```sh
kubectl kustomize clusters/fium
```

## Update the Flux installation

The installation manifest is generated with the matching Flux CLI version. From the repository root:

```sh
flux install --version=v2.10.0 --export > clusters/fium/flux-system/flux-components.yaml
```

Flux applies the updated controllers and CRDs after the manifest is published to `main`.

## Bootstrap

The initial installation requires cluster-admin access and a published `main` branch. Run these commands from the repository root inside the target cluster's kubie session.

Confirm the active cluster:

```sh
kubectl config current-context
```

Install the Flux components, wait for the source and reconciliation APIs, then configure Git sync:

```sh
kubectl apply --server-side --field-manager=flux-client-side-apply -f clusters/fium/flux-system/flux-components.yaml
kubectl wait --for=condition=Established --timeout=120s crd/gitrepositories.source.toolkit.fluxcd.io crd/kustomizations.kustomize.toolkit.fluxcd.io
kubectl apply --server-side --field-manager=flux-client-side-apply -f clusters/fium/flux-system/repo.yaml -f clusters/fium/flux-system/reconciliation.yaml
```

After bootstrap, changes published to `main` are reconciled automatically.
