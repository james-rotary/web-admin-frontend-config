# web-admin-frontend-config

Argo CD configuration repo for the Admin UI frontend.

Pattern:
- `base/` – namespace, deployment, service
- `overlays/dev/` – image tag patch

No database connection; configuration limited to runtime env vars (add ConfigMap/Secret later if needed).