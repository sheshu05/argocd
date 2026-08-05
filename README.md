# Argo CD GitOps Repository

This repository is the source of truth for applications deployed via Argo CD on EKS.

## Structure

```
apps/                    - Argo CD Application manifests
environments/
  dev/nginx/             - Dev environment manifests
  prod/nginx/            - Production environment manifests
base/nginx/              - Shared base manifests
```

## Cluster Info

- **Cluster:** Argocd
- **Region:** ap-southeast-2
- **Provider:** AWS EKS
