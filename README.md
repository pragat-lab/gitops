# gitops

What runs in my k3s cluster: Argo CD apps, manifests and Helm values.

Argo CD watches this repo and keeps the cluster matching `main`.
**Merged = deployed.** Changes made by hand in the cluster are reverted (self-heal).

The cluster itself (VMs, k3s) is built by [pragat-lab/infra](https://github.com/pragat-lab/infra).
The why behind all of this: [infra/docs/learnings/argocd.md](https://github.com/pragat-lab/infra/blob/main/docs/learnings/argocd.md)
and [ADR 0004](https://github.com/pragat-lab/infra/blob/main/docs/decisions/0004-argocd-bootstrap-and-layout.md).

## Layout

```
bootstrap/
  root.yaml           the only Application applied by hand; reads clusters/lab/
clusters/
  lab/                one folder per cluster (environment): Application cards only
    argocd.yaml       Argo CD manages itself
argocd/
  values.yaml         Argo CD settings: only overrides of the chart defaults
```

- `clusters/<env>/` says **what** runs in that cluster. Environments are folders on `main`, not branches.
- Each app's config lives in its own folder (`<app>/values.yaml` for a Helm chart, plain manifests for my own apps).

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
3. A card `clusters/lab/<app>.yaml`: chart repo + pinned version + `$values/<app>/values.yaml`, destination namespace, automated sync. Copy `clusters/lab/argocd.yaml` as a starting point.
4. Check it: `kubectl apply --dry-run=server -f clusters/lab/<app>.yaml`
5. PR → merge. Within ~2-3 minutes Argo CD creates the app.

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
kubectl explain application.spec          # field docs from the cluster
```
