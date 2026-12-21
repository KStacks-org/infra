# schedules-service rollout

This PR wires `schedules-service` into the cluster and lets the planner read and write schedules for signed-in users. Until now the service was never deployed and the planner kept every schedule in browser localStorage.

## What changed in this PR

- `apps/schedules-service/`: new Helm chart (`schedules-service` Deployment, Service, ConfigMap, `schedules-route`, and `schedules-public-route`).
- `bootstrap/values.yaml`: registers `schedules-service` as an Argo CD application.
- Envoy `jwt-auth.yaml`: a new `schedules-jwt-auth` SecurityPolicy targets `schedules-route`, so `/schedules/**` requires the existing `access_token` cookie (`dev_access_token` in dev) and receives `X-User-Id`, `X-User-Name`, `X-User-Email`, `X-User-Gender`. It shares the JWT provider block with `jwt-auth`, which still targets only `groups-route`.
- `schedules-public-route`: matches `/schedules/api/public` with a longer prefix than `schedules-route` and has no JWT policy, so shared read-only links work without login.
- CORS: planner origins (`plannerCorsOrigins` in `infrastructure/envoy-gateway/values.yaml`; `https://planner.kstacks.org` in prod) are allowed only on `schedules-route`, `schedules-public-route`, and `auth-route` (the planner calls `/auth/me`, `/auth/refresh`, and `/auth/logout` cross-origin to maintain its session). Envoy Gateway attaches only one SecurityPolicy per HTTPRoute, and any extra policy is marked `Conflicted`. For that reason, `schedules-route` gets its CORS settings from `schedules-jwt-auth`, `schedules-public-route` gets them from `planner-cors`, and `auth-route` gets them from `auth-cors` in `cors.yaml`, which also retains the existing non-planner web origins. The gateway-wide CORS policy and `devCorsOrigins` are unchanged (no planner origin), so planner scripts cannot read credentialed responses from other APIs. Verified before this PR: preflight from the planner origin returned no `access-control-allow-origin`, so every credentialed browser call would fail without this.
- Routes attach only to the HTTPS listener (`sectionName: https-wildcard` in prod, `https-dev-api` in dev) instead of matching both HTTP and HTTPS listeners.
- Envoy rate limit: 300 requests/minute per `X-User-Id` on `schedules-route`.
- `auth-service` values: sets `APP_OAUTH2_ALLOWED_RETURN_ORIGINS` per environment so `/auth/login?return_to=` only accepts that environment's KStacks origins. Prod accepts `kstacks.org`, `groups.kstacks.org`, and `planner.kstacks.org`. Dev accepts the `dev-*` hosts and `http://localhost:3000`.

`values-prod.yaml` in the new chart intentionally carries `prod-PLACEHOLDER`. The `schedules-service` publish workflow writes `prod-<sha>` into this file after the first image build, the same way every other service tag is managed. The pod will not start between merging this PR and that first pipeline run; sequence the merges as listed below.

## Cluster tasks before or with the merge

### 1. Create the database and a dedicated role

The service runs Flyway on startup and needs an empty `schedules_db`. Do not reuse the shared `db-creds-infisical` credential: it is distributed to several services, and sharing it would extend its blast radius. Create a dedicated login role and grant it only `schedules_db`.

```bash
kubectl -n default exec -it cnpg-cluster-1 -- psql -U postgres <<'SQL'
CREATE ROLE schedules_user LOGIN PASSWORD '<strong-password>';
CREATE DATABASE schedules_db OWNER schedules_user;
SQL
```

Create a Kubernetes secret named `schedules-db-creds` (through the existing Infisical sync flow) with `DB_HOST`, `DB_PORT`, `DB_USER=schedules_user`, `DB_PASS=<strong-password>`. The deployment reads those keys; `DB_NAME=schedules_db` comes from `schedules-config`. Flyway creates the `schedules` table on first boot. `spring.jpa.hibernate.ddl-auto=validate` fails fast if the schema does not match the migration.

The removed `schedules-service/.env` is no longer tracked, but its old DB credentials remain in Git history. Rotate that shared DB password if it was a live one.

### 2. Merge order

1. This `infra` PR. Argo creates the `schedules-service` application and the routes. The pod may sit in `ImagePullBackOff` until step 2 finishes.
2. `schedules-service` PR to `prod`. CI builds the image, then commits the real `prod-<sha>` tag to `values-prod.yaml`; Argo rolls out automatically.
3. `auth-service` PR to `prod`. Adds `return_to` support to `/auth/login` and the success handler.
4. `planner-frontend` PR to `prod`. Turns on sign-in, cloud sync, and public share links.

Merging planner before its backend is live leaves anonymous use working and only the new sign-in button failing, but the order above avoids that window.

### 3. Verification

```bash
# schedules-jwt-auth and planner-cors must be Accepted, not Conflicted.
kubectl -n default get securitypolicy schedules-jwt-auth planner-cors \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.ancestors[*].conditions[*].reason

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

Revert this PR or remove `schedules-service` from `bootstrap/values.yaml`. The planner falls back to localStorage when the API is unreachable and keeps existing local schedules.

Removing the application is the only rollback step and leaves all rows in place. Do not drop `schedules_db` as part of a service rollback. Treat data retirement as a separate change: take a `pg_dump` of `schedules_db`, verify the dump restores into a scratch database, and only then drop the original. A fresh Flyway deployment recreates the schema but not user records.
