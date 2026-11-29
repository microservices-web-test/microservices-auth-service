# auth-service

Independent **authentication microservice**: Node.js / Express, backed by its own
dedicated **PostgreSQL** database. It is built and deployed independently of the other
services.

This repository contains **application source code only**. All Kubernetes manifests
live in the GitOps repo
[`microservices-app-config`](https://github.com/microservices-web-test/microservices-app-config)
under `apps/auth-service/`, and are deployed by Argo CD.

## Endpoints

| Method | Path       | Description                                          |
| ------ | ---------- | ---------------------------------------------------- |
| GET    | `/`        | Queries the DB and returns a success payload         |
| GET    | `/health`  | Liveness/readiness check (no DB dependency)          |
| GET    | `/metrics` | Prometheus metrics (HTTP request counts and latency) |

Example response from `/`:

```json
{ "service": "auth", "status": "success", "message": "Auth API is Live", "db": "connected", "users": 3 }
```

## Configuration (environment variables)

| Variable      | Default    |
| ------------- | ---------- |
| `PORT`        | `3000`     |
| `DB_HOST`     | `auth-db`  |
| `DB_PORT`     | `5432`     |
| `DB_USER`     | `auth`     |
| `DB_PASSWORD` | `authpass` |
| `DB_NAME`     | `authdb`   |

The defaults are for local development only. In the cluster, the DB credentials come
from the `auth-db-credentials` SealedSecret managed in the config repo.

## Run locally

```bash
docker network create microservices-net     # once
docker-compose up -d --build
curl http://localhost:3000/
```

Compose starts Postgres, applies `db/migrations` with Flyway, then starts the app. The
frontend reaches it at `http://auth-service:3000` over `microservices-net`.

## Develop and test

```bash
npm ci
npm test            # node --test
npm start
```

Database changes: add a new Flyway file `db/migrations/V<n>__<description>.sql`.
Never edit an already-applied migration.

## CI/CD

```
git push → Jenkins CI → test → build → scan → push to Docker Hub
                                              → commit new tag + migrations to config repo
                                                         ↓
                                         Argo CD deploys to the cluster
```

**Jenkins (CI only)**, defined in `Jenkinsfile`:

1. Test (`npm ci && npm test`)
2. Build the image
3. Scan with Trivy (skipped if not installed on the agent)
4. Push `nandul2424/microservices-auth-service:<build>-<sha>` (and `latest`) to Docker Hub
5. Commit the new tag and `db/migrations/*.sql` to `apps/auth-service/` in the config repo

Jenkins has **no cluster credentials**. Deployment, the Flyway migration Job and secrets
are handled by Argo CD from the config repo.

## Deployed shape (in the config repo)

- `Deployment` and `ClusterIP` Service `auth-service:3000`
- Dedicated Postgres (`auth-db`) with a PVC
- Flyway migration Job on every sync
- Prometheus `ServiceMonitor` scraping `/metrics`

To change anything about how it runs (replicas, resources, env, secrets), open a pull
request against the config repo, not this one.

