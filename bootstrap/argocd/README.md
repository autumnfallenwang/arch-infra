# Argo CD bootstrap

The only manifests applied by hand. After this, Argo CD takes over and manages everything (including itself) from this repo.

## Files

- `namespace.yaml` — `argocd` namespace
- `install.yaml` — vendored from `https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml` (snapshot for reproducibility)
- `kustomization.yaml` — combines them

## Apply

```sh
kubectl apply -k bootstrap/argocd/ --server-side --force-conflicts
```

`--server-side` is required: Argo CD's CRDs exceed the 262144-byte annotation
limit used by client-side apply.

## Change a setting in `patches/cmd-params.yaml`

Argo CD doesn't manage this folder itself, so apply it by hand as above. Then restart the controller, and
hard-refresh the apps, because it keeps using cached comparisons until then:

```sh
kubectl -n argocd rollout restart statefulset/argocd-application-controller
kubectl -n argocd annotate applications --all argocd.argoproj.io/refresh=hard --overwrite
```

## Every app should show Synced

If an app stays `OutOfSync` for more than a few minutes, look into it. Don't write it off as noise.

## Upgrade Argo CD

```sh
curl -sfL https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml \
  -o bootstrap/argocd/install.yaml
git diff bootstrap/argocd/install.yaml   # review changes
git commit -am "bump argocd to <version>"
git push
# Argo CD self-syncs (once root-app is configured to manage this folder)
```
