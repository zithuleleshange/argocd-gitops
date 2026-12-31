# argocd-gitops

Argo CD deployment definitions for the Uzalwano service.

## Uzalwano

The `applications/uzalwano.yaml` Argo CD Application syncs the Kustomize
manifests in `apps/uzalwano` from this repository's `main` branch. It has
automated sync and self-heal enabled. Argo CD creates the application namespace.

For a new installation, create the database credentials before syncing:

```sh
kubectl create namespace uzalwano
kubectl -n uzalwano create secret generic uzalwano-db \
  --from-literal=username='<database-user>' \
  --from-literal=password='<database-password>'
kubectl apply -f applications/uzalwano.yaml
```

The secret is intentionally not stored in Git.

## Deploying a new version

1. In the Uzalwano source repository, set `quarkus.application.version` to a
   new immutable version, run the Maven tests, and publish the Jib image to
   Docker Hub. Keep the image tag aligned with the application version.
2. Update the image tag in `apps/uzalwano/deployment.yaml`, then commit and
   push the change to `main`.
3. Argo CD detects the GitOps commit and deploys the new image. Check status
   with `kubectl get application uzalwano -n argocd` and
   `kubectl rollout status deployment/uzalwano -n uzalwano --timeout=180s`.
   Confirm the Application is `Synced` and `Healthy` and the pod is ready.
4. To roll back, revert the GitOps image change and push the revert; Argo CD
   restores the previous desired version.

Do not store registry or database credentials in this repository, and do not
edit the live Deployment directly. See the source repository's `DEPLOYMENT.md`
for full build, verification, and rollback commands.
