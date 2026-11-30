# formsflow.ai EE — Disaster Recovery Handbook (dev)

**Purpose:** rebuild the `a60371-dev` formsflow.ai EE deployment from nothing, step by step. No narrative, no history — just what to run. If you want the story of *why* each step is the way it is, see `formsflow-ai-silver-runbook.md` in this repo.

**Scope:** `a60371-dev` only. Repeat the same steps against `a60371-test`/`a60371-prod` with their own namespace, hostnames, and secrets once dev is validated.

**Values convention:** every Helm chart below is installed with `-f values-local/<env>/<chart>.yaml`, not long inline `--set` chains. That directory is gitignored (real secrets live in it) — see `values-local/README.md`. **`values-local/dev/` already exists and reflects live `a60371-dev` today** (all 9 releases verified identical to `helm get values` on 2026-10-14, real values already substituted) — for a dev rebuild, just use those files as-is, skip the YAML templates shown in each step below.

**Helm rules (apply to every step):**
- Upgrade with `helm upgrade <release> charts/<release> -f values-local/<env>/<release>.yaml` — **no `--reuse-values`**. `-f` alone makes the file the release's complete value set, so the file *is* the source of truth and nothing silently reverts.
- Never `oc set image`/`oc set env`/`oc set resources` on a Helm-managed workload — change the values file and `helm upgrade` instead. If someone already did, Helm 4 refuses the next upgrade with `conflict with "kubectl-set"`; re-run once with `--force-conflicts` to hand the field back to Helm.
- Charts whose nginx sidecar config lives in `templates/proxy-config.yaml` (`forms-flow-forms`, `forms-flow-analytics`, `forms-flow-api`) do **not** restart pods when only that file changes — follow the upgrade with `oc rollout restart deploy/<name>`.
- Before upgrading, `diff <(helm get manifest <release> -n $NS) <(helm template <release> charts/<release> -f values-local/<env>/<release>.yaml -n $NS)` shows exactly what will change.

**For a new environment (`test`/`prod`):** the YAML shown in each step is a *template*, not a file you can save verbatim — `${GATEWAY}`/`${NS}`/`${DOMAIN}`/etc. inside a YAML block are **not** shell-expanded just because they look like it (that only happens inside actual bash strings, never inside file content). Either hand-substitute each placeholder before saving, or generate the real file with `envsubst` once the env vars from Step 0 are exported:
```bash
envsubst < template.yaml > values-local/${ENV}/forms-flow-ai.yaml   # repeat per chart
```

**Before you start, have these in hand** — this handbook tells you where each one gets *used*, not how to obtain it:

| Secret | Source | Can it be freshly generated instead? |
|---|---|---|
| CHES email API `clientSecret` | BC Gov CHES team / your CHES integration owner | No — registered externally, must match |
| S3 `accessKeyId` / `secretAccessKey` | Object storage bucket owner (`ag-pssg-sharedservices`) | No — must match the bucket's actual credentials |
| IDIR broker `clientSecret` (client `serve-legal-documents-4299`) | BC Gov CSS/SSO Requests portal (`bcgov.github.io/sso-requests`) | No — registered externally, must match |
| Everything else below (DB passwords, JWT secrets, Keycloak admin password, BPM client secret, formio root password, Redis password) | — | **Yes** — generate fresh with `openssl rand`, nothing external depends on the old value |

---

## 0. Prerequisites

- `oc` logged in with edit access to `a60371-dev`, `a60371-tools`
- `helm` v3, `git`, `jq`, `yq`, `openssl`, `curl`, `gettext` (for `envsubst`)
- This repo cloned: `git clone https://github.com/bcgov/jag-servebc-forms-flow-ai-charts.git`
- EE app source cloned: `git clone https://github.com/bcgov-c/jag-servebc-forms-flow-ai-ee.git` (private — needs `bcgov-c` org access)
- `jag-servebc` cloned (for `servebc-api`): `git clone https://github.com/bcgov/jag-servebc.git`, branch `release/2026.9.1` (or whatever's current — check with the team)

```bash
export ENV=dev
export NS=a60371-dev
export TOOLS_NS=a60371-tools
export DOMAIN=apps.silver.devops.gov.bc.ca
export GATEWAY="forms-flow-web-${NS}.${DOMAIN}"   # the one public hostname everything routes through
export EE_VERSION=v8.2.6
cd /path/to/jag-servebc-forms-flow-ai-charts
```

`oc get namespace "$NS" || oc new-project "$NS"` if it doesn't exist yet. Check storage/compute quota isn't already exhausted (`oc get resourcequota -n "$NS"`) before starting — dev has historically run tight on the default storage class.

---

## 1. Shared databases

Formsflow uses the existing shared Patroni Postgres cluster and a dedicated Mongo instance — it does **not** get its own Postgres via Helm (`postgresql-ha.enabled=false` everywhere below).

```bash
DB_SUFFIX=_82          # Postgres database-name tag only — bump if this env already has an "_82" generation
DB_SECRET=formsflow-db-82   # Kubernetes names can't contain "_" — the secret is NOT "formsflow-db${DB_SUFFIX}"

# Patroni must be healthy first: one Leader + every Replica "running" on the same timeline, lag ~0.
oc exec patroni-1 -n "$NS" -- patronictl list
```

**Postgres databases + users.** Generate each password once into a shell variable and reuse it for both the `CREATE USER` and the secret below — a password generated separately in each place won't match. Database names carry `${DB_SUFFIX}`, user names don't; `servebcdb` gets **no** suffix (ServeLegal's own data, not tied to a formsflow generation).
```bash
PATRONI_SUPERUSER=$(oc get secret patroni-creds -n "$NS" -o jsonpath='{.data.superuser-username}' | base64 -d)
PATRONI_SUPERPASS=$(oc get secret patroni-creds -n "$NS" -o jsonpath='{.data.superuser-password}' | base64 -d)
BPM_DB_PASS=$(openssl rand -hex 24); WEBAPI_DB_PASS=$(openssl rand -hex 24); KEYCLOAK_DB_PASS=$(openssl rand -hex 24)
ANALYTICS_DB_PASS=$(openssl rand -hex 24); SERVEBC_DB_PASS=$(openssl rand -hex 24)

oc run psql-client --rm -i --restart=Never -n "$NS" --image=postgres:16-alpine -- \
  env PGPASSWORD="$PATRONI_SUPERPASS" psql -U "$PATRONI_SUPERUSER" -h patroni-master <<SQL
CREATE USER bpmuser WITH PASSWORD '${BPM_DB_PASS}';           CREATE DATABASE bpmdb${DB_SUFFIX} OWNER bpmuser;
CREATE USER webapiuser WITH PASSWORD '${WEBAPI_DB_PASS}';     CREATE DATABASE webapidb${DB_SUFFIX} OWNER webapiuser;
CREATE USER keycloakuser WITH PASSWORD '${KEYCLOAK_DB_PASS}'; CREATE DATABASE keycloakdb${DB_SUFFIX} OWNER keycloakuser;
CREATE USER analyticsuser WITH PASSWORD '${ANALYTICS_DB_PASS}'; CREATE DATABASE analyticsdb${DB_SUFFIX} OWNER analyticsuser;
CREATE USER servebcuser WITH PASSWORD '${SERVEBC_DB_PASS}';   CREATE DATABASE servebcdb OWNER servebcuser;
SQL
```
(If a user already exists — e.g. `dev`, where these roles predate this stack — skip its `CREATE USER` and read its existing password instead; see runbook Phase 1.1.)

**Mongo (formio)** — dedicated `formio-mongodb-dev` instance (MongoDB 3.6 — use the `mongo:4.4` client image, `mongosh` refuses to connect). Its root user is `admin` with the password in secret key `admin-password`. **A plain `apps/v1` `Deployment`, not a `DeploymentConfig`** (migrated 2026-11-18 — the original DC was created 2022-01-24 and never meaningfully touched since, which is almost certainly why OCIO's platform-level "no manifest change in >1 year" cleanup policy kept silently scaling it to 0 every few weeks; a `Deployment` gets real `managedFields` history instead of looking permanently stale).

If it doesn't exist yet (true from-scratch rebuild — on a running `a60371-dev`-style env this already exists, skip to the `oc scale` line):
```bash
oc create secret generic formio-mongodb-dev-secret -n "$NS" \
  --from-literal=database-user=formiouser \
  --from-literal=database-password="<mongo app-user password>" \
  --from-literal=admin-password="<mongo admin password>"
oc apply -n "$NS" -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: formio-mongodb-dev
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 1Gi } }
  storageClassName: netapp-file-standard
---
apiVersion: v1
kind: Service
metadata:
  name: formio-mongodb-dev
spec:
  selector: { name: formio-mongodb-dev }
  ports: [{ name: mongodb, port: 27017, targetPort: 27017, protocol: TCP }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: formio-mongodb-dev
  labels: { app: formio-dev, name: formio-mongodb-dev, role: db, template: formio-mongodb-dev }
spec:
  replicas: 1
  strategy: { type: Recreate }
  selector: { matchLabels: { name: formio-mongodb-dev } }
  template:
    metadata:
      labels: { app: formio-dev, name: formio-mongodb-dev, role: db, template: formio-mongodb-dev }
    spec:
      containers:
      - name: formio-mongodb-dev
        image: registry.access.redhat.com/rhscl/mongodb-36-rhel7
        imagePullPolicy: IfNotPresent
        ports: [{ containerPort: 27017, protocol: TCP }]
        env:
        - { name: MONGODB_USER, valueFrom: { secretKeyRef: { name: formio-mongodb-dev-secret, key: database-user } } }
        - { name: MONGODB_PASSWORD, valueFrom: { secretKeyRef: { name: formio-mongodb-dev-secret, key: database-password } } }
        - { name: MONGODB_ADMIN_PASSWORD, valueFrom: { secretKeyRef: { name: formio-mongodb-dev-secret, key: admin-password } } }
        - { name: MONGODB_DATABASE, value: formio }
        livenessProbe: { tcpSocket: { port: 27017 }, initialDelaySeconds: 30, periodSeconds: 10, timeoutSeconds: 1, failureThreshold: 3 }
        readinessProbe:
          exec: { command: ["/bin/sh", "-i", "-c", "timeout 1 mongo 127.0.0.1:27017/$MONGODB_DATABASE -u $MONGODB_USER -p $MONGODB_PASSWORD --eval='quit();'"] }
          initialDelaySeconds: 5
          periodSeconds: 10
          timeoutSeconds: 1
          failureThreshold: 3
        resources: { limits: { cpu: 750m, memory: 256Mi }, requests: { cpu: 100m, memory: 100Mi } }
        volumeMounts: [{ name: formio-mongodb-dev-data, mountPath: /var/lib/mongodb/data }]
      volumes: [{ name: formio-mongodb-dev-data, persistentVolumeClaim: { claimName: formio-mongodb-dev } }]
EOF
```

```bash
oc scale deploy/formio-mongodb-dev -n "$NS" --replicas=1   # leave at 1 from here on — formio depends on it
oc wait --for=condition=ready pod -l name=formio-mongodb-dev -n "$NS" --timeout=180s
MONGO_ADMIN_PASS=$(oc get secret formio-mongodb-dev-secret -n "$NS" -o jsonpath='{.data.admin-password}' | base64 -d)
FORMIO_DB_PASS=$(openssl rand -hex 24)
oc run mongo-client --rm -i --restart=Never -n "$NS" --image=mongo:4.4 -- \
  mongo "mongodb://admin:${MONGO_ADMIN_PASS}@formio-mongodb-dev:27017/admin" --eval "
    db.getSiblingDB('formio_82').createUser({user:'formiouser', pwd:'${FORMIO_DB_PASS}', roles:[{role:'readWrite', db:'formio_82'}]})"
```

**One consolidated secret** holding every DB connection field the charts read via `secretKeyRef`:
```bash
oc create secret generic "$DB_SECRET" -n "$NS" \
  --from-literal=FORMSFLOW_API_HOSTNAME=patroni-master \
  --from-literal=FORMSFLOW_API_DB_NAME=webapidb${DB_SUFFIX} \
  --from-literal=FORMSFLOW_API_DB_USER=webapiuser \
  --from-literal=FORMSFLOW_API_DB_PASSWORD="$WEBAPI_DB_PASS" \
  --from-literal=BPM_DB_HOST=patroni-master \
  --from-literal=BPM_DB_NAME=bpmdb${DB_SUFFIX} \
  --from-literal=BPM_DB_USER=bpmuser \
  --from-literal=BPM_DB_PASSWORD="$BPM_DB_PASS" \
  --from-literal=KEYCLOAK_DB_HOST=patroni-master \
  --from-literal=KEYCLOAK_DB_PORT=5432 \
  --from-literal=KEYCLOAK_DB_NAME=keycloakdb${DB_SUFFIX} \
  --from-literal=KEYCLOAK_DB_USER=keycloakuser \
  --from-literal=KEYCLOAK_DB_PASSWORD="$KEYCLOAK_DB_PASS" \
  --from-literal=ANALYTICS_DB_CONNECTION_STRING="postgresql://analyticsuser:${ANALYTICS_DB_PASS}@patroni-master:5432/analyticsdb${DB_SUFFIX}" \
  --from-literal=SERVEBC_DB_HOST=patroni-master \
  --from-literal=SERVEBC_DB_NAME=servebcdb \
  --from-literal=SERVEBC_DB_USER=servebcuser \
  --from-literal=SERVEBC_DB_PASSWORD="$SERVEBC_DB_PASS" \
  --from-literal=FORMIO_DB_HOST=formio-mongodb-dev \
  --from-literal=FORMIO_DB_PORT=27017 \
  --from-literal=FORMIO_DB_NAME=formio_82 \
  --from-literal=FORMIO_DB_USER=formiouser \
  --from-literal=FORMIO_DB_PASSWORD="$FORMIO_DB_PASS"
```
`openssl rand -hex` (not `-base64`) avoids `+`/`/`/`=` characters that break connection strings and `curl -d`. Step 2 needs the Mongo user/password/db name (`mongodb.auth.*`); Step 3 needs the `SERVEBC_DB_*` values (that chart can't read this secret).

**PodDisruptionBudget for Patroni** (lets platform node drains proceed one pod at a time; blocks them only if a member is unhealthy — fix Patroni rather than deleting the PDB):
```bash
oc apply -n "$NS" -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: patroni
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: patroni
EOF
```

---

## 2. `forms-flow-ai` (shared config + Redis)

`values-local/dev/forms-flow-ai.yaml` (template for a new environment — dev's copy already has real values):
```yaml
Domain: apps.silver.devops.gov.bc.ca   # ⚠️ bare, never namespace-prefixed — chart templates prepend it themselves
forms-flow-forms:
  admin:
    email: "<real formio root email — decide this now, also used in Step 5>"
    password: "<openssl rand -base64 20 | tr -d '+/=' — strip +/=, see curl gotcha note in Step 4>"
mongodb:
  enabled: false
  auth:
    usernames: ["formiouser"]
    passwords: ["<mongo password from Step 1>"]
    databases: ["formio_82"]
  service:
    nameOverride: formio-mongodb-dev
    ports:
      mongodb: 27017
postgresql-ha:
  enabled: false
redisExporter:
  persistence:
    storageClass: netapp-block-standard
```

```bash
helm upgrade --install forms-flow-ai charts/forms-flow-ai -f values-local/${ENV:-dev}/forms-flow-ai.yaml --namespace "$NS"
oc wait --namespace "$NS" --for=condition=ready pod \
  --selector=app.kubernetes.io/name=redis-exporter --timeout=120s
```

---

## 3. `forms-flow-servebc-config`

`values-local/dev/forms-flow-servebc-config.yaml` (template — `ches.clientSecret`/`s3.accessKeyId`/`s3.secretAccessKey` are external, see the table at the top):
```yaml
bpm:
  timezone: America/Vancouver
ches:
  clientId: "<from CHES team>"
  clientSecret: "<from CHES team>"
  keycloakUrl: https://dev.loginproxy.gov.bc.ca/auth/realms/comsvcauth/protocol/openid-connect/token
  serviceUrl: https://ches-dev.api.gov.bc.ca/api/v1/email
database:
  host: patroni-master
  port: 5432
  dbName: "servebcdb"   # never suffixed — see Step 1
  username: servebcuser
  password: "<same $SERVEBC_DB_PASS as Step 1>"
s3:
  host: ag-pssg-sharedservices.objectstore.gov.bc.ca
  bucketName: "<this env's bucket>"
  accessKeyId: "<from bucket owner>"
  secretAccessKey: "<from bucket owner>"
  useSsl: true
servebc:
  externalUrl: "https://servebc-api-${NS}.${DOMAIN}"   # substitute your actual NS/DOMAIN
  internalUrl: http://servebc-api:3003
```

```bash
helm upgrade --install forms-flow-servebc-config charts/forms-flow-servebc-config \
  -f values-local/${ENV:-dev}/forms-flow-servebc-config.yaml --namespace "$NS"
```

---

## 4. `forms-flow-idm` (Keycloak)

`values-local/dev/forms-flow-idm.yaml` (template):
```yaml
keycloak:
  auth:
    adminUser: admin
    adminPassword: "<openssl rand -base64 24 | tr -d '+/='>"
  ingress:
    hostname: "forms-flow-idm-${NS}.${DOMAIN}"   # substitute your actual NS/DOMAIN
    tls: true
  externalDatabase:
    existingSecret: "formsflow-db-82"   # $DB_SECRET from Step 1 (hyphen, not underscore)
    existingSecretHostKey: KEYCLOAK_DB_HOST
    existingSecretPortKey: KEYCLOAK_DB_PORT
    existingSecretUserKey: KEYCLOAK_DB_USER
    existingSecretDatabaseKey: KEYCLOAK_DB_NAME
    existingSecretPasswordKey: KEYCLOAK_DB_PASSWORD
postgresql-ha:
  enabled: false
```

```bash
KEYCLOAK_ADMIN_PASS="<same value as keycloak.auth.adminPassword above>"   # needed below for the realm setup

helm upgrade --install forms-flow-idm charts/forms-flow-idm -f values-local/${ENV:-dev}/forms-flow-idm.yaml --namespace "$NS"
oc wait --namespace "$NS" --for=condition=ready pod \
  --selector=app.kubernetes.io/name=keycloak --timeout=300s
```

**⚠️ Before merging any future upstream chart sync:** check `charts/forms-flow-idm/values.yaml`'s `keycloak.initContainers` (`formsflow-themes`) doesn't have a hardcoded `securityContext.runAsUser` — OpenShift's restricted SCC rejects it. Already stripped in this fork; a straight upstream merge could reintroduce it.

### Realm setup

**If you have a saved realm export** (`openshift-export/old-keycloak-realm-export-*.json` or similar), import it directly via the Admin Console (Realm settings → Import) or `POST /admin/realms/forms-flow-ai/partial-import`. That's the fast path — skip to "Verify" below.

**Otherwise, build it from scratch:**

```bash
KC_HOST="https://forms-flow-idm-${NS}.${DOMAIN}/auth"
TOKEN=$(curl -sk -X POST "${KC_HOST}/realms/master/protocol/openid-connect/token" \
  --data-urlencode "client_id=admin-cli" --data-urlencode "username=admin" \
  --data-urlencode "password=${KEYCLOAK_ADMIN_PASS}" --data-urlencode "grant_type=password" \
  | jq -r .access_token)
# ⚠️ always --data-urlencode for password fields — plain -d silently mangles a "+" as a space

curl -sk -X POST "${KC_HOST}/admin/realms" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"realm":"forms-flow-ai","enabled":true,"registrationAllowed":true,"loginWithEmailAllowed":true,"bruteForceProtected":true}'
```

**Client `forms-flow-web`** (public, direct-access-grants enabled, wildcard redirect for dev flexibility — tighten before prod):
```bash
curl -sk -X POST "${KC_HOST}/admin/realms/forms-flow-ai/clients" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "clientId":"forms-flow-web","publicClient":true,"standardFlowEnabled":true,"directAccessGrantsEnabled":true,
  "redirectUris":["*"],"webOrigins":["*"],
  "protocolMappers":[
    {"name":"formsflow-web-mapper","protocol":"openid-connect","protocolMapper":"oidc-audience-mapper",
     "config":{"included.client.audience":"forms-flow-web","access.token.claim":"true"}},
    {"name":"camunda-rest-api","protocol":"openid-connect","protocolMapper":"oidc-audience-mapper",
     "config":{"included.custom.audience":"camunda-rest-api","access.token.claim":"true"}},
    {"name":"groups","protocol":"openid-connect","protocolMapper":"oidc-group-membership-mapper",
     "config":{"full.path":"true","claim.name":"groups","access.token.claim":"true","id.token.claim":"true","userinfo.token.claim":"true","multivalued":"true"}},
    {"name":"dashboard-mapper","protocol":"openid-connect","protocolMapper":"oidc-usermodel-attribute-mapper",
     "config":{"user.attribute":"dashboards","claim.name":"dashboards","access.token.claim":"true","id.token.claim":"true","userinfo.token.claim":"true","multivalued":"true","aggregate.attrs":"true"}}
  ]
}'
```
Then create the 26 client roles on this client (see `formsflow-ai-silver-runbook.md`'s Keycloak Exhibit A list, or the running realm's `GET .../clients/{id}/roles`, for the full names — grouped: design, submissions, tasks, filters, dashboards/metrics, administration).

**Client `forms-flow-bpm`** (confidential, service account):
```bash
BPM_CLIENT_SECRET="$(openssl rand -hex 16)"
curl -sk -X POST "${KC_HOST}/admin/realms/forms-flow-ai/clients" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "{\"clientId\":\"forms-flow-bpm\",\"publicClient\":false,\"secret\":\"${BPM_CLIENT_SECRET}\",\"serviceAccountsEnabled\":true}"
```

**Group tree** (create top-level via `POST .../groups`, subgroups via `POST .../groups/{parentId}/children`), then assign the client roles listed above to each group per the runbook's Exhibit A/B mapping:
```
/camunda-admin
/formsflow
  /formsflow-admin        (+ realm-management client roles: manage-users, manage-clients, create-client,
                             query-users, query-clients, query-groups, view-clients, view-users, view-authorization)
  /formsflow-client
  /formsflow-designer
  /formsflow-reviewer
    /management
    /access-allow-submissions
    /staff
/formsflow-analytics
  /staff-reports
```

**Test users** (`formsflow-admin`, `formsflow-client`, `formsflow-designer`, `formsflow-reviewer`) — `POST .../users`, `PUT .../users/{id}/reset-password`, `PUT .../users/{id}/groups/{groupId}` into the matching group (put `formsflow-reviewer` in `/formsflow/formsflow-reviewer/staff` specifically).

**IDIR identity provider** (optional — only if federated staff login is needed):
```bash
curl -sk -X POST "${KC_HOST}/admin/realms/forms-flow-ai/identity-provider/instances" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "alias":"keycloak-oidc-gold","displayName":"IDIR","providerId":"keycloak-oidc","enabled":true,
  "trustEmail":true,"storeToken":true,"firstBrokerLoginFlowAlias":"first broker login",
  "config":{
    "clientId":"serve-legal-documents-4299",
    "clientSecret":"<GET FROM BC GOV CSS/SSO PORTAL — see table at top>",
    "clientAuthMethod":"client_secret_basic",
    "authorizationUrl":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/auth",
    "tokenUrl":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/token",
    "userInfoUrl":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/userinfo",
    "jwksUrl":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/certs",
    "issuer":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard",
    "logoutUrl":"https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/ext/legacy/logout",
    "useJwksUrl":"true","validateSignature":"true","syncMode":"IMPORT"
  }
}'
```
**⚠️ Before this actually works:** the BC Gov CSS/SSO client registration for `serve-legal-documents-4299` must have this instance's broker callback URL registered as a valid redirect URI: `https://forms-flow-idm-${NS}.${DOMAIN}/auth/realms/forms-flow-ai/broker/keycloak-oidc-gold/endpoint`. This is external — only whoever owns that SSO integration can add it. Cannot be worked around from our side.

---

## 5. `forms-flow-forms` (Form.io)

`values-local/dev/forms-flow-forms.yaml` (template — `admin.email`/`password` must match Step 2's `forms-flow-forms.admin.*` exactly):
```yaml
admin:
  email: "<same FORMIO_ROOT_EMAIL as Step 2>"
  password: "<same FORMIO_ROOT_PASS as Step 2>"
jwt:
  secret: "<openssl rand -hex 32>"
ingress:
  hostname: "${GATEWAY}"   # substitute this env's actual gateway host
  tls: false
  selfSigned: false
  extraTls: [{}]
```
`ingress.tls=false` + `extraTls: [{}]` is required exactly as shown — `ingress.tls=true` alone, or `selfSigned=true`, produces a broken/untrusted cert.

```bash
oc scale deploy/formio-mongodb-dev -n "$NS" --replicas=1   # leave running from here on, don't scale back to 0
helm upgrade --install forms-flow-forms charts/forms-flow-forms -f values-local/${ENV:-dev}/forms-flow-forms.yaml --namespace "$NS"
```
See Verify step for confirming the root credential actually works (not just that the pod is reachable).

- `formio-mongodb-dev` and `forms-flow-forms` must both stay at 1 replica — if either is scaled to 0, the form builder/renderer breaks while every other health check still passes. Restore Mongo first, then forms. This recurred 5 times between 2026-10-14 and 2026-11-18 while Mongo was still a `DeploymentConfig` created back in 2022 and never substantively changed since — root-caused to OCIO's platform-level "no manifest change in >1 year" auto-scale-down policy, not a code/config bug. Fixed 2026-11-18 by migrating it to a real `Deployment` (Step 1 above); shouldn't recur now that the object has genuine change history again.
- The chart's nginx sidecar has `absolute_redirect off;` (`templates/proxy-config.yaml`) — without it, `/formio` (no trailing slash) redirects the browser to an unreachable `http://<host>:8080/formio/`.
- `admin.password` in this chart's values is not read by any template — the pod takes `ROOT_EMAIL`/`ROOT_PASSWORD` from the `forms-flow-ai` secret. Keep it equal to Step 2's anyway so there's a single value everywhere.

---

## 6. `forms-flow-api` (webapi)

`values-local/dev/forms-flow-api.yaml` (template):
```yaml
image:
  registry: image-registry.openshift-image-registry.svc:5000
  repository: "${TOOLS_NS}/forms-flow-api"
  tag: "dev-${EE_VERSION}"
  pullSecrets: ["default-dockercfg-ng9fs"]   # confirm this pull-secret name exists in your namespace
ingress:
  hostname: "${GATEWAY}"
  tls: false
  selfSigned: false
  extraTls: [{}]
ExternalDatabase:
  ExistingSecretName: "formsflow-db-82"   # $DB_SECRET from Step 1 (hyphen, not underscore)
  ExistingDatabaseHostKey: FORMSFLOW_API_HOSTNAME
  ExistingDatabaseNameKey: FORMSFLOW_API_DB_NAME
  ExistingDatabaseUserNameKey: FORMSFLOW_API_DB_USER
  ExistingDatabasePasswordKey: FORMSFLOW_API_DB_PASSWORD
FormioJWTExpire: 240
# ⚠️ Chart default (1Gi/512Mi) OOM-kills gunicorn's default 5 workers × 10 threads —
# always override, don't rely on the chart default.
resources:
  limits:
    memory: 1536Mi
  requests:
    memory: 768Mi
```

```bash
helm upgrade --install forms-flow-api charts/forms-flow-api -f values-local/${ENV:-dev}/forms-flow-api.yaml --namespace "$NS"
```

The shared `forms-flow-ai` secret (created in Step 2) must carry `FORMIO_ROOT_EMAIL`/`FORMIO_ROOT_PASSWORD` matching what you set in Step 2/5 — this is how `forms-flow-api` authenticates to formio as root. If it ever drifts from what formio's database actually has seeded (check by logging in directly: `POST /formio/user/login`), role/user-resource fetching fails with `Expecting value: line 1 column 1` in the logs, not an obvious error.

---

## 7. `forms-flow-analytics` (Redash)

`values-local/dev/forms-flow-analytics.yaml` (template — note `ingress.tls: [{}]`, a different shape than the `extraTls` pattern other charts use; this chart's own ingress template doesn't have a `selfSigned`/`extraTls` knob):
```yaml
ingress:
  hosts:
    - host: "${GATEWAY}"
      paths: ["/redash", "/setup"]
  tls: [{}]
externalPostgreSQLSecret:
  name: "formsflow-db-82"   # $DB_SECRET from Step 1 (hyphen, not underscore)
  key: ANALYTICS_DB_CONNECTION_STRING
server:
  env:
    REDASH_HOST: "https://${GATEWAY}/redash"
    REDASH_PROXIES_COUNT: 1
```

```bash
helm upgrade --install forms-flow-analytics charts/forms-flow-analytics -f values-local/${ENV:-dev}/forms-flow-analytics.yaml --namespace "$NS"
```
- `REDASH_HOST` must be the gateway URL (Redash builds absolute links in emails/redirects from it). If it's ever wrong on the running pod, re-run the upgrade from the values file — `--reuse-values` won't fix it.
- The chart's nginx sidecar has `absolute_redirect off;` (`templates/proxy-config.yaml`) so `/redash` and `/setup` don't redirect to `http://<host>:8080/...`. After changing that file: `oc rollout restart deploy/forms-flow-analytics-server`.
- **First run:** a fresh Redash has no organization — open `https://${GATEWAY}/redash/setup` directly to create the admin user + org, then import dashboards.

---

## 8. `forms-flow-bpm` (Camunda)

`values-local/dev/forms-flow-bpm.yaml` (template — `forms-flow-bpm.clientsecret` must match the Keycloak client secret from Step 4's realm setup):
```yaml
image:
  registry: image-registry.openshift-image-registry.svc:5000
  repository: "${TOOLS_NS}/forms-flow-bpm-ee"
  tag: "dev-${EE_VERSION}"
  pullSecrets: ["default-dockercfg-ng9fs"]
ingress:
  hostname: "${GATEWAY}"
  tls: false
  selfSigned: false
  extraTls: [{}]
forms-flow-bpm:
  clientsecret: "<same BPM_CLIENT_SECRET as Step 4's forms-flow-bpm Keycloak client>"
camunda:
  database:
    port: 5432
  ExternalDatabase:
    ExistingSecretName: "formsflow-db-82"   # $DB_SECRET from Step 1 (hyphen, not underscore)
    ExistingDatabaseHostKey: BPM_DB_HOST
    ExistingDatabaseNameKey: BPM_DB_NAME
    ExistingDatabaseUsernameKey: BPM_DB_USER
    ExistingDatabasePasswordKey: BPM_DB_PASSWORD
  websocket:
    securityOrigin: "https://${GATEWAY}"
```

```bash
helm upgrade --install forms-flow-bpm charts/forms-flow-bpm -f values-local/${ENV:-dev}/forms-flow-bpm.yaml --namespace "$NS"
```
Vanilla EE `forms-flow-bpm` — no custom Java extensions ported (real-time task-list push, custom Keycloak service-account token class). Users see stock poll/refresh behavior for task updates.

---

## 9. `servebc-api` (this org's own `/api`)

Build the image first (from `jag-servebc`, `api/` subdirectory — Dockerfile lives there, not repo root):
```bash
cd /path/to/jag-servebc/api
SHA=$(git rev-parse --short HEAD)
oc start-build servebc-api --from-dir=. -n "$TOOLS_NS" --follow
oc tag "${TOOLS_NS}/servebc-api:latest" "${TOOLS_NS}/servebc-api:dev-${SHA}"
```
`values-local/dev/servebc-api.yaml` (template — update `image.tag` to the `$SHA` just built):
```yaml
image:
  registry: image-registry.openshift-image-registry.svc:5000
  repository: "${TOOLS_NS}/servebc-api"
  tag: "dev-<SHA from build step above>"
  pullPolicy: Always
  pullSecrets: ["default-dockercfg-ng9fs"]
ingress:
  hostname: "servebc-api-${NS}.${DOMAIN}"
  tls: false
  selfSigned: false
  extraTls: [{}]
formsflow:
  servebcConfigmap: forms-flow-servebc
  servebcSecret: forms-flow-servebc
database:
  initJob:
    enabled: false
```

```bash
helm upgrade --install servebc-api charts/servebc-api -f values-local/${ENV:-dev}/servebc-api.yaml --namespace "$NS"
```

---

## 10. Frontend — `forms-flow-web`, `forms-flow-web-root-config`, microfrontends

Three images, two repos:

| Image (`a60371-tools`) | Source | Deployed as |
|---|---|---|
| `forms-flow-web-ee` | `bcgov-c/jag-servebc-forms-flow-ai-ee` → `forms-flow-web/` | Helm release `forms-flow-web` |
| `forms-flow-web-root-config` | same repo → `forms-flow-web-root-config/` | plain Deployment (not Helm) — **the page users log in at** |
| `forms-flow-microfrontend` | `bcgov/jag-servebc-forms-flow-ai-micro-front-ends` (repo root, `openshift/Dockerfile`) | plain Deployment (not Helm) |

**Tag every image with its source commit** (`dev-v8.2.6-<sha>`), never reuse a tag — the previous tag stays available for rollback.

### 10.1 Stage clean build contexts (committed `HEAD` only — no local `node_modules`)
```bash
EE=/path/to/jag-servebc-forms-flow-ai-ee            # branch release/8.2.6
MFE_REPO=/path/to/jag-servebc-forms-flow-ai-micro-front-ends   # branch main
BUILD=$(mktemp -d)
EE_SHA=$(git -C $EE rev-parse --short=7 HEAD); MFE_SHA=$(git -C $MFE_REPO rev-parse --short=7 HEAD)
MF_VERSION=$(cat $MFE_REPO/VERSION | tr -d '[:space:]')   # e.g. v8.2.6-rc — read, never hardcoded; must match root-config's REACT_APP_MF_FORMSFLOW_*_URL

mkdir -p $BUILD/web $BUILD/rootcfg
git -C $EE archive HEAD forms-flow-web             | tar -x -C $BUILD/web     --strip-components=1
git -C $EE archive HEAD forms-flow-web-root-config | tar -x -C $BUILD/rootcfg --strip-components=1
# forms-flow-microfrontend builds straight from $MFE_REPO's own repo root (its own committed
# Dockerfile/nginx.conf/VERSION) — no staging needed, see 10.2.
```

### 10.2 Build (one-time `oc new-build --name=<bc> --binary --strategy=docker -n $TOOLS_NS` if the BuildConfig doesn't exist yet)
```bash
oc start-build forms-flow-web-ee          --from-dir=$BUILD/web     -n "$TOOLS_NS" --follow   # ~4 min
oc start-build forms-flow-web-root-config --from-dir=$BUILD/rootcfg -n "$TOOLS_NS" --follow   # ~1 min
oc start-build forms-flow-microfrontend   --from-dir=$MFE_REPO      -n "$TOOLS_NS" --follow   # ~15 min, builds all 8 packages from the repo's own root Dockerfile
oc tag ${TOOLS_NS}/forms-flow-web-ee:latest          ${TOOLS_NS}/forms-flow-web-ee:dev-v8.2.6-${EE_SHA}
oc tag ${TOOLS_NS}/forms-flow-web-root-config:latest ${TOOLS_NS}/forms-flow-web-root-config:dev-v8.2.6-${EE_SHA}
oc tag ${TOOLS_NS}/forms-flow-microfrontend:latest   ${TOOLS_NS}/forms-flow-microfrontend:dev-${MFE_SHA}
```
- `oc start-build --build-arg` **silently does nothing** for binary builds — anything build-time goes in the Dockerfile itself or a committed file (this is exactly why `forms-flow-microfrontend`'s version now comes from a committed `VERSION` file rather than a build arg).
- **`forms-flow-microfrontend` builds from this repo's own committed root `Dockerfile` (added 2026-08-24, commit `da7c3bab` — predates and supersedes an earlier hand-reconstructed `openshift/Dockerfile`, which was untracked, never committed, and deleted 2026-11-30 once this was discovered).** It stages each package's monorepo-root cross-imports (`../webpack.formio.js`, `forms-flow-nav`'s `../../../forms-flow-theme/scss`) into each package's own isolated build stage — unlike the old reconstruction, you don't need to think about build-context layout at all; `--from-dir=$MFE_REPO` (the plain repo root) just works.
- **The version string baked into every asset path comes from the repo's committed `VERSION` file, not a build arg** — read it (`10.1` above), don't hardcode it, and don't let it drift from root-config's `REACT_APP_MF_FORMSFLOW_*_URL` env vars (currently `v8.2.6-rc`). **After every microfrontend rebuild, verify `curl https://forms-flow-microfrontend-${NS}.${DOMAIN}/version` matches those env vars exactly** before considering the deploy done — `oc rollout status` alone doesn't catch a mismatch, and a wrong version here means every microfrontend silently 404s with no build-time error. (2026-11-30: a same-day incident shipped exactly this mismatch after running `--from-dir=.` straight from a live checkout without reading `VERSION` first; first misdiagnosed as Docker layer caching, which a `noCache: true` rebuild disproved before the real cause was found.)
- The combined image also serves plain `/version` (just the file, via `nginx.conf`'s own `location = /version` block) — same content as the `VERSION` file, useful for a quick check without `oc exec`.

### 10.3 Deploy

**`forms-flow-web`** — set `image.tag: dev-v8.2.6-<EE_SHA>` in `values-local/<env>/forms-flow-web.yaml`. Template:
```yaml
image:
  registry: image-registry.openshift-image-registry.svc:5000
  repository: "${TOOLS_NS}/forms-flow-web-ee"
  tag: "dev-v8.2.6-<EE_SHA>"
  pullSecrets: ["default-dockercfg-ng9fs"]
ingress:
  hostname: "${GATEWAY}"
  tls: false
  selfSigned: false
  extraTls: [{}]
IsEnterPrise: "true"
web:
  base_custom_url: "https://servebc-api-${NS}.${DOMAIN}"
  custom_theme_url: ""
  enable_applications_module: "true"
  enable_forms_module: "true"
  enable_processes_module: "true"
  enable_tasks_module: "true"
  enable_dashboards_module: "false"
```
```bash
helm upgrade --install forms-flow-web charts/forms-flow-web -f values-local/${ENV:-dev}/forms-flow-web.yaml --namespace "$NS"
```

**`forms-flow-microfrontend`** (Deployment + Service on 8080 + edge Route `forms-flow-microfrontend-${NS}.${DOMAIN}`, `imagePullSecrets: default-dockercfg-ng9fs`):
```bash
oc set image deploy/forms-flow-microfrontend -n "$NS" \
  "*=image-registry.openshift-image-registry.svc:5000/${TOOLS_NS}/forms-flow-microfrontend:dev-v8.2.6-${MFE_SHA}"
```

**`forms-flow-web-root-config`** (Deployment + Service on 8080 + edge Route `forms-flow-web-root-config-${NS}.${DOMAIN}`). The container **must** run `env.sh` before nginx (it renders `config/config.js` from env vars) — the image's default CMD skips it:
```yaml
command: ["/bin/bash", "-c", "/usr/share/nginx/html/config/env.sh && nginx -g 'daemon off;'"]
```
Image + full runtime env, in one rollout. **Every `REACT_APP_MF_*` URL and `REACT_APP_CUSTOM_THEME_URL` is required** — since EE `release/8.2.6` @ `3ade410` the import map is built at runtime from these (an unset one = that module silently fails to load), and the BC Gov theme (`/themeConfig/customTheme.json`) is only applied when `REACT_APP_CUSTOM_THEME_URL` is set:
```bash
MF=https://forms-flow-microfrontend-${NS}.${DOMAIN}
oc rollout pause deploy/forms-flow-web-root-config -n "$NS"
oc set image deploy/forms-flow-web-root-config -n "$NS" \
  "*=image-registry.openshift-image-registry.svc:5000/${TOOLS_NS}/forms-flow-web-root-config:dev-v8.2.6-${EE_SHA}"
oc set env deploy/forms-flow-web-root-config -n "$NS" \
  NODE_ENV=production \
  REACT_APP_API_SERVER_URL="https://${GATEWAY}/formio" \
  REACT_APP_API_PROJECT_URL="https://${GATEWAY}/formio" \
  REACT_APP_WEB_BASE_URL="https://${GATEWAY}/webapi" \
  REACT_APP_BPM_URL="https://${GATEWAY}/camunda" \
  REACT_APP_KEYCLOAK_URL="https://forms-flow-idm-${NS}.${DOMAIN}" \
  REACT_APP_KEYCLOAK_URL_HTTP_RELATIVE_PATH=/auth \
  REACT_APP_KEYCLOAK_URL_REALM=forms-flow-ai \
  REACT_APP_KEYCLOAK_CLIENT=forms-flow-web \
  REACT_APP_APPLICATION_NAME="ServeLegal" \
  REACT_APP_MULTI_TENANCY_ENABLED=false \
  REACT_APP_ENABLE_FORMS_MODULE=true REACT_APP_ENABLE_TASKS_MODULE=true \
  REACT_APP_ENABLE_PROCESSES_MODULE=true REACT_APP_ENABLE_APPLICATIONS_MODULE=true \
  REACT_APP_ENABLE_DASHBOARDS_MODULE=false \
  REACT_APP_CUSTOM_THEME_URL=/themeConfig/customTheme.json \
  REACT_APP_MF_FORMSFLOW_WEB_URL="https://${GATEWAY}/forms-flow-web.js" \
  REACT_APP_MF_FORMSFLOW_NAV_URL="$MF/forms-flow-nav@${MF_VERSION}/forms-flow-nav.js" \
  REACT_APP_MF_FORMSFLOW_SERVICE_URL="$MF/forms-flow-service@${MF_VERSION}/forms-flow-service.js" \
  REACT_APP_MF_FORMSFLOW_COMPONENTS_URL="$MF/forms-flow-components@${MF_VERSION}/forms-flow-components.js" \
  REACT_APP_MF_FORMSFLOW_ADMIN_URL="$MF/forms-flow-admin@${MF_VERSION}/forms-flow-admin.js" \
  REACT_APP_MF_FORMSFLOW_INTEGRATION_URL="$MF/forms-flow-integration@${MF_VERSION}/forms-flow-integration.js" \
  REACT_APP_MF_FORMSFLOW_REVIEW_URL="$MF/forms-flow-review@${MF_VERSION}/forms-flow-review.js" \
  REACT_APP_MF_FORMSFLOW_SUBMISSIONS_URL="$MF/forms-flow-submissions@${MF_VERSION}/forms-flow-submissions.js"
oc rollout resume deploy/forms-flow-web-root-config -n "$NS"
for d in forms-flow-web forms-flow-microfrontend forms-flow-web-root-config; do oc rollout status deploy/$d -n "$NS" --timeout=240s; done
```
A routine rebuild with no URL changes only needs the `oc set image` lines. Browsers may keep an old `config/config.js` — test changes in a private window.

**Do not consider this deploy done once rollout status is `successfully rolled out`.** Run the frontend block of 10.4's verification (the `/version` curl + the per-module CORS/200 loop) immediately after every `forms-flow-microfrontend` rebuild — `oc rollout status` only confirms pods are Ready, it says nothing about whether the version baked into the image (from its committed `VERSION` file, see 10.2) actually matches what root-config's env vars are asking for. A 2026-11-30 deploy skipped this and shipped a silent 404 on every microfrontend that only surfaced when a human opened DevTools.

**Rollback:** `forms-flow-web` → previous `image.tag` in values + `helm upgrade`; root-config/microfrontend → `oc set image` to the previous tag. Roll **root-config and microfrontend back together** if the version baked into the microfrontend image changed between them — the root-config URLs must point at paths the running microfrontend image actually serves. (Pre-2026-10-14 images: `forms-flow-web-ee:dev-v8.2.6`, `forms-flow-web-root-config:dev-v8.2.6`, `forms-flow-microfrontend:dev-v8.3.0-alpha-20260824`, that root-config bakes its `@v8.3.0-alpha` URLs in at build time and ignores `REACT_APP_MF_*`; from 2026-11-30, `forms-flow-microfrontend` versions track its repo's own committed `VERSION` file rather than anything we control at build time — check `VERSION` at the commit being rolled back to, not just the image tag's SHA.)

---

## 11. Verify

```bash
# Keycloak
curl -sf "https://forms-flow-idm-${NS}.${DOMAIN}/auth/realms/forms-flow-ai/.well-known/openid-configuration" | jq .issuer

# Everything behind the gateway hostname
curl -sk -o /dev/null -w "root -> %{http_code}\n" "https://${GATEWAY}/"
curl -sk -o /dev/null -w "webapi -> %{http_code} (expect 401)\n" "https://${GATEWAY}/webapi/formio/roles"
curl -sk -o /dev/null -w "camunda -> %{http_code} (expect 302)\n" "https://${GATEWAY}/camunda/"
curl -sk -o /dev/null -w "formio -> %{http_code}\n" "https://${GATEWAY}/formio/"
curl -sk -o /dev/null -w "redash -> %{http_code}\n" "https://${GATEWAY}/redash"

# formio root credential actually works, not just reachable — read straight from the
# values file rather than a shell var, since nothing above exports one anymore
FORMIO_ROOT_EMAIL=$(yq '.["forms-flow-forms"].admin.email' values-local/${ENV:-dev}/forms-flow-ai.yaml)
FORMIO_ROOT_PASS=$(yq '.["forms-flow-forms"].admin.password' values-local/${ENV:-dev}/forms-flow-ai.yaml)
curl -sk -o /dev/null -w "formio login -> %{http_code} (expect 200)\n" -X POST "https://${GATEWAY}/formio/user/login" \
  -H "Content-Type: application/json" -d "{\"data\":{\"email\":\"${FORMIO_ROOT_EMAIL}\",\"password\":\"${FORMIO_ROOT_PASS}\"}}"

# servebc-api
curl -sk -o /dev/null -w "servebc-api -> %{http_code}\n" "https://servebc-api-${NS}.${DOMAIN}/api/v1/healthcheck"

# no :8080 redirects (expect https://${GATEWAY}/formio/ and .../redash/)
curl -s -o /dev/null -w "/formio -> %{redirect_url}\n" "https://${GATEWAY}/formio"
curl -s -o /dev/null -w "/redash -> %{redirect_url}\n" "https://${GATEWAY}/redash"

# frontend: root-config up, runtime config has every MF URL + theme URL, every module loads with CORS
RC="https://forms-flow-web-root-config-${NS}.${DOMAIN}"
curl -s -o /dev/null -w "root-config -> %{http_code}\n" "$RC/"
curl -s "$RC/config/config.js" | grep -oE 'REACT_APP_CUSTOM_THEME_URL:"[^"]*"'          # must not be ""
curl -s "https://forms-flow-microfrontend-${NS}.${DOMAIN}/version"; echo                     # = MF_VERSION
curl -s "$RC/config/config.js" | grep -oE 'REACT_APP_MF_[A-Z_]+_URL:"[^"]+"' | grep -oE 'https://[^"]+' | sort -u |
  while read u; do curl -s -o /dev/null -H "Origin: $RC" -D - "$u" | tr -d '\r' |
    awk -v u="${u##*/}" '/^HTTP/{c=$2} tolower($1)=="access-control-allow-origin:"{a=$2} END{print u, c, "cors=" a}'; done   # expect 200 cors=*

# Patroni: Leader + Replica both "running", same TL, lag 0; PDB "ALLOWED DISRUPTIONS" = 1
oc exec patroni-0 -n "$NS" -- patronictl list
oc get pdb patroni -n "$NS"

# Helm releases match the values files exactly (no drift)
for r in forms-flow-ai forms-flow-servebc-config forms-flow-idm forms-flow-forms forms-flow-api forms-flow-analytics forms-flow-bpm servebc-api forms-flow-web; do
  diff -q <(helm get values $r -n "$NS" -o yaml | yq -P 'sort_keys(..)') <(yq -P 'sort_keys(..)' values-local/${ENV:-dev}/$r.yaml) >/dev/null && echo "$r in sync" || echo "$r DRIFT"
done

# the actual entry point — do this one in a real browser (private window), not curl
echo "$RC/"
echo "$RC/public/home/ncq"   # public NCQ landing page (no login)
```

**Real browser smoke test, not optional:** log in as `formsflow-client`, submit a form, confirm a Camunda process + webapi application record is created; log in as `formsflow-reviewer`, confirm the task appears (manual refresh, not real-time — known gap); log in as `formsflow-designer`, confirm the form builder loads and a new form can be created and saved.

---

## Known permanent gaps (don't try to fix these during a rebuild — they're accepted, documented limitations)

- No real-time task-list push (custom Java extension not ported)
- No custom `ServiceFlow` public NCQ document-serving flow (a public landing page exists at `<root-config>/public/home/ncq`; the legacy `ncq-${NS}` Route still targets the `forms-flow-web` Service, not root-config, so that hostname doesn't show it)
- IDIR login requires an external BC Gov CSS/SSO portal update (redirect URI) that only the SSO integration owner can make
- Bitnami `keycloak`/`postgresql-ha`/`mongodb` images are on the frozen `bitnamilegacy` catalog — fine for dev, revisit before prod
- **Pending decision (2026-10-14): Keycloak moving to the OCIO-provisioned custom realm `serve-legal-documents` on `dev.loginproxy.gov.bc.ca`** (IDIR already configured there). Until formsflow is repointed, Step 4's self-hosted `forms-flow-idm` is still what's live. Realm-local admins for that realm need `realm-management` → `realm-admin`, which master-realm admins can't grant (403) — request it from the OCIO SSO team.
- **root-config's `index.ejs` loads 31 render-blocking assets from 8 public CDNs** (jsdelivr, unpkg, cdn.form.io, cdnjs, Google Fonts, AOT's `forms-flow-microfrontends.aot-technologies.com` for the theme CSS). A slow/failed CDN stalls the first page load after login (jsdelivr's unversioned `@bpmn-io/properties-panel` CSS hung ~30s then 503'd on 2026-10-14). Plan: self-host them in the root-config image.
