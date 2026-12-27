# KubernetesProjectConfig

The Kubernetes configuration of the project of the course DevOps with Kubernetes. The code of the project is in another repository, [KubernetesSubmissions](https://github.com/Villeh8/KubernetesSubmissions) (the folders `todo_app`, `todo_backend` and `todo_cronjob`). Argo CD deploys this repository, nobody runs `kubectl apply` for the project.

## Layout

- `base/` is what the environments have in common: the app, the backend, the database, the cronjob and the gateway. Every folder of manifests has a small `kustomization.yaml`, because a kustomization cannot reach files outside its own folder.
- `overlays/staging/` is the base in the namespace `staging`.
- `overlays/production/` is the base in the namespace `production`, and it adds `todo_backup/manifests`, the backup of the database to Cloud Storage. Staging has no backup.
- `argocd/` has the two Argo CD applications, `project-staging` and `project-production`. Both follow the branch main of this repository.

## How it changes

- A commit to the main branch of the code repository builds the images and commits their tags to `overlays/staging/kustomization.yaml` here. Argo CD deploys it to staging.
- A tag in the code repository does the same for `overlays/production/kustomization.yaml`, and Argo CD deploys it to production.
- The commits are made by the workflows of the code repository with a deploy key that can write only to this repository. A change of the configuration itself (replicas, resources, environment variables) is a commit to this repository, and nothing needs to be built for it.
- The secret `todo-db-secret` is not in git, it is created once in each namespace.
