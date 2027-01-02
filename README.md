# gitops

What runs in my k3s cluster: Argo CD apps, manifests and Helm values.

Argo CD watches this repo and keeps the cluster matching `main`.
**Merged = deployed.** Changes made by hand in the cluster are reverted (self-heal).

The cluster itself (VMs, k3s) is built by [pragat-lab/infra](https://github.com/pragat-lab/infra).
The why behind all of this: [infra/docs/learnings/argocd.md](https://github.com/pragat-lab/infra/blob/main/docs/learnings/argocd.md)
[ADR 0004](https://github.com/pragat-lab/infra/blob/main/docs/decisions/0004-argocd-bootstrap-and-layout.md)
and [ADR 0005](https://github.com/pragat-lab/infra/blob/main/docs/decisions/0005-argocd-appprojects.md) (projects).

## Layout

```
bootstrap/
  root.yaml           the only Application applied by hand; reads clusters/lab/
clusters/
  lab/                one folder per cluster (environment): Application cards + project rules
    project-platform.yaml   AppProject for cluster infrastructure
    project-apps.yaml       AppProject for my applications
    argocd.yaml             Argo CD manages itself (project: platform)
argocd/
  values.yaml         Argo CD settings: only overrides of the chart defaults
```

- `clusters/<env>/` says **what** runs in that cluster. Environments are folders on `main`, not branches.
- Each app's config lives in its own folder (`<app>/values.yaml` for a Helm chart, plain manifests for my own apps).

## Projects: which rules an app runs under

Every card sets `spec.project`. Argo CD checks it before every sync; a card that breaks
its project's rules gets `InvalidSpecError` and nothing is deployed.

| Project | Use for | Allowed sources | Allowed namespaces | Cluster-wide objects |
|---|---|---|---|---|
| `platform` | infrastructure (Argo CD, MetalLB, cert-manager...) | this repo, argo-helm | any | all |
| `apps` | my applications | this repo only | `apps-*` | none |
| `default` | only `root` (bootstrap); never for new cards | | | |

- A platform chart from a new Helm repo: add the repo to `project-platform.yaml` `sourceRepos` first.
- An app can't create its own namespace: create `apps-<name>` on the platform side first.
- The projects have `sync-wave: "-1"`, so they are created before the apps that use them.

## Bootstrap a new cluster (once)

Needs `kubectl` and `helm` pointed at the cluster (in the lab, direnv sets `KUBECONFIG`).

```
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd --version 10.20.14 \
  --namespace argocd --create-namespace \
  -f argocd/values.yaml --wait --timeout 10m
kubectl apply -f bootstrap/root.yaml
```

The chart version must match `targetRevision` in `clusters/lab/argocd.yaml`.
After this, Argo CD adopts itself; `root` and `argocd` become Synced and Healthy.

## Add an app

1. Branch.
2. For a Helm chart: `<app>/values.yaml` with only the overrides you need.
3. A card `clusters/lab/<app>.yaml`: `project: platform` or `project: apps` (never `default`), chart repo + pinned version + `$values/<app>/values.yaml`, destination namespace, automated sync. Copy `clusters/lab/argocd.yaml` as a starting point.
4. Check it: `kubectl apply --dry-run=server -f clusters/lab/<app>.yaml`
5. PR → merge. Within ~2-3 minutes Argo CD creates the app (or click Refresh on `root` in the UI).

Remove an app: delete its card in a PR (prune removes it from the cluster).

## Rules

- **No changes by hand** in the cluster (`kubectl edit`, `helm upgrade`): self-heal reverts them. Change git instead.
- **No `helm upgrade` on Argo CD.** Upgrade by changing `targetRevision` in `clusters/lab/argocd.yaml`.
- **Pin every chart version.** Never `latest` or a range.
- **No plain secrets.** Secret values only as SealedSecrets (encrypted), once Sealed Secrets is installed.
- Every change through a PR (`main` is protected).

## Reach the UI (until the gateway exists)

```
kubectl port-forward service/argocd-server -n argocd 8080:443
```

Open https://localhost:8080 (self-signed certificate), user `admin`.

## Useful commands

```
kubectl get applications -n argocd        # sync and health of every app
kubectl get applications -n argocd -w     # watch live
kubectl get appprojects -n argocd         # default, platform, apps
kubectl explain application.spec          # field docs from the cluster
kubectl explain appproject.spec           # project fields
# fetch git now instead of waiting for the next poll
kubectl annotate application root -n argocd argocd.argoproj.io/refresh=normal --overwrite
```
