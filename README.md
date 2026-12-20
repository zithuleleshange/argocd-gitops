# argocd-gitops

Argo CD deployment definitions for the Uzalwano service.

## Uzalwano

The `applications/uzalwano.yaml` Argo CD Application syncs the Kustomize
manifests in `apps/uzalwano` from this repository's `main` branch. Before
syncing, create the application namespace and its database credentials:

```sh
kubectl create namespace uzalwano
kubectl -n uzalwano create secret generic uzalwano-db \
  --from-literal=username='<database-user>' \
  --from-literal=password='<database-password>'
kubectl apply -f applications/uzalwano.yaml
```

The secret is intentionally not stored in Git. Argo CD creates the namespace
as well if it does not already exist. The app deployment expects the image
`docker.io/zeeshange/uzalwano-service:1.0.1`; build and publish that image
separately and update `apps/uzalwano/deployment.yaml` when deploying a new tag.
