# schedules-service rollout

This PR wires `schedules-service` into the cluster and lets the planner read and write schedules for signed-in users. Until now the service was never deployed and the planner kept every schedule in browser localStorage.

## What changed in this PR

- `apps/schedules-service/`: new Helm chart (`schedules-service` Deployment, Service, ConfigMap, `schedules-route`, and `schedules-public-route`).
- `bootstrap/values.yaml`: registers `schedules-service` as an Argo CD application.
- Envoy `jwt-auth.yaml`: adds `schedules-route` to the JWT SecurityPolicy, so `/schedules/**` requires the existing `access_token` cookie and receives `X-User-Id`, `X-User-Name`, `X-User-Email`, `X-User-Gender`.
- `schedules-public-route`: matches `/schedules/api/public` with a longer prefix than `schedules-route` and has no JWT policy, so shared read-only links work without login.
- Envoy CORS: adds `https://planner.kstacks.org` to the production allowlist. Verified before this PR: preflight from that origin returned no `access-control-allow-origin`, so every credentialed browser call would fail without this.
- Envoy rate limit: 300 requests/minute per `X-User-Id` on `schedules-route`.
- `auth-service` values: sets `APP_OAUTH2_ALLOWED_RETURN_ORIGINS` so `/auth/login?return_to=` only accepts configured KStacks origins.

`values-prod.yaml` in the new chart intentionally carries `prod-PLACEHOLDER`. The `schedules-service` publish workflow writes `prod-<sha>` into this file after the first image build, the same way every other service tag is managed. The pod will not start between merging this PR and that first pipeline run; sequence the merges as listed below.

## Cluster tasks before or with the merge

### 1. Create the database

The service runs Flyway on startup and needs an empty `schedules_db`. Reuse the existing Postgres cluster and the shared `db-creds-infisical` secret; no new secret is required.

Read the shared DB user:

```bash
kubectl -n default get secret db-creds-infisical -o jsonpath='{.data.DB_USER}' | base64 -d
```

Create the database on the CNPG primary (substitute `<DB_USER>`):

```bash
kubectl -n default get pods -l cnpg.io/cluster=cnpg-cluster
kubectl -n default exec -it cnpg-cluster-1 -- psql -U postgres -c "CREATE DATABASE schedules_db OWNER \"<DB_USER>\";"
```

The deployment expects `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS` from `db-creds-infisical` and `DB_NAME=schedules_db` from `schedules-config`. If the shared secret uses different key names, add the missing keys to it or map them in the chart. Flyway creates the `schedules` table on first boot. `spring.jpa.hibernate.ddl-auto=validate` will fail fast if the schema does not match the migration.

If the removed `schedules-service/.env` ever pointed at a live database password, rotate that password in Infisical. The file is out of Git now, but the old value remains in history.

### 2. Merge order

1. This `infra` PR. Argo creates the `schedules-service` application and the routes. The pod may sit in `ImagePullBackOff` until step 2 finishes.
2. `schedules-service` PR to `prod`. CI builds the image, then commits the real `prod-<sha>` tag to `values-prod.yaml`; Argo rolls out automatically.
3. `auth-service` PR to `prod`. Adds `return_to` support to `/auth/login` and the success handler.
4. `planner-frontend` PR to `prod`. Turns on sign-in, cloud sync, and public share links.

Merging planner before its backend is live leaves anonymous use working and only the new sign-in button failing, but the order above avoids that window.

### 3. Verification

```bash
# Must be 401 without a cookie: Envoy rejects before the service is reached.
curl -s -o /dev/null -w '%{http_code}\n' https://api.kstacks.org/schedules/api/schedules

# Must return access-control-allow-origin for the planner origin.
curl -s -o /dev/null -D - -X OPTIONS https://api.kstacks.org/schedules/api/schedules \
  -H 'Origin: https://planner.kstacks.org' \
  -H 'Access-Control-Request-Method: GET' | grep -i access-control-allow-origin

# After merging the schedules-service PR, the pod must become Ready and the
# migration must appear once in the logs.
kubectl -n default rollout status deploy/schedules-service
kubectl -n default logs deploy/schedules-service | grep -i flyway
```

Then sign in at https://planner.kstacks.org, create schedules in two browsers, and open a share link in a private window.

## Rollback

Delete the `schedules-service` application from `bootstrap/values.yaml` or revert this PR. The planner falls back to localStorage when the API is unreachable and keeps existing local schedules; no client data is destroyed by removing the backend. The `schedules_db` database can be dropped separately once no rollout is in progress.
