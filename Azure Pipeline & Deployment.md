# Azure Pipeline & Deployment (RTMS)

How code goes from GitHub to running in UAT/prod. Written 2026-11-11 after the `ci-2-temp` agent outage. Updated 2026-11-12 with the uat-0037 migration hang, migrations in the cluster, and recommendations.

## The big picture

```mermaid
flowchart TD
    dev([Developer]) -->|git push tag e.g. uat-0037| gh[GitHub repo<br/>rtms-server / rtms-frontend]
    gh -->|trigger| ado[Azure DevOps<br/>reads azure-pipelines.yaml]
    ado -->|queues job in pool| pool[[Agent pool<br/>Azure Developer Pool]]
    pool --> agent[Agent program on a VM]
    agent -->|1. docker login<br/>2. build_push.sh| build[docker build<br/>using Dockerfile]
    build -->|docker push| acr[(ACR<br/>rtmscr.azurecr.io/tsebox/...)]

    subgraph AKS [AKS cluster - GCC 2.0]
        keel[Keel<br/>polls ACR every 1 min]
        pods[Pods<br/>rtms-server x2, rtms-cron, rtms-worker,<br/>rtms-frontend x2, ...]
        keel -->|new image found for same tag<br/>restart pods| pods
    end

    acr -.->|Keel checks| keel
    acr -->|pods pull image| pods
    helm[Helm chart repo<br/>values-uat.yaml: imageTag] -->|helm upgrade<br/>only when tag/secrets/config change| AKS
    users([Users]) -->|rtms-uat.nparks.gov.sg| ingress[ingress-nginx] --> pods
```

Plain-text version:

```
 Developer
    │ git tag uat-0037 && git push --tags
    ▼
 GitHub ──trigger──► Azure DevOps (reads azure-pipelines.yaml from the repo)
                          │ puts the job in a queue for a pool
                          ▼
                     Agent pool "Azure Developer Pool"
                          │ an online agent picks up the job
                          ▼
                     Agent on a VM runs:
                       docker login rtmscr.azurecr.io
                       sh build_push.sh uat-0037
                          ├─ docker build  (follows Dockerfile)
                          └─ docker push   ──────────────► ACR (image registry)
 ════════════════ pipeline ends here; it never touches the cluster ════════════════
                                                             │
 AKS cluster                                                 │
   Keel: "is there a newer image for rtms-server:uat-0037?" ◄┘ (checks every 1 min)
     └─ yes → restarts the rtms-server pods → they pull the new image → new code live

 Helm chart (separate repo) decides WHICH tag the pods run (imageTag in values-uat.yaml)
   → changed only via `helm upgrade` (new tag number, secrets, env vars, replicas)
```

## Glossary

| Term | What it is | In RTMS |
|---|---|---|
| **Pipeline** | A recipe of build steps that Azure DevOps runs when triggered | `azure-pipelines.yaml` in each app repo |
| **Job** | One unit of work in a pipeline, run start to finish by one agent | Each run creates 2 jobs (the 2 stages have no `dependsOn`) |
| **Agent** | A program on a machine that asks Azure DevOps for jobs and runs their steps | Was `ci-2-temp`; now whatever is in `Azure Developer Pool` |
| **Pool** | A named group of agents; the pipeline names a pool, not a machine | `Temp` (old), `Azure Developer Pool` (new) |
| **VM** | The Azure virtual machine the agent runs on. Needs Docker installed | The `ci-2-temp` VM went offline |
| **Docker image** | Sealed package of app + Node + dependencies, built from a `Dockerfile` | `rtms-server:uat-0037` |
| **ACR** | Azure Container Registry, the storage for images | `rtmscr.azurecr.io/tsebox/*` |
| **AKS** | Azure Kubernetes Service, the cluster that runs images as pods | GCC 2.0 UAT and prod clusters |
| **Pod** | One running copy of an image | e.g. 2 rtms-server pods |
| **Helm** | Templating + install tool for Kubernetes config | `rtms-gcc2.0-install-helm-chart` |
| **Keel** | Runs in AKS, watches ACR, restarts deployments when their image is updated | Installed by the helm chart |
| **Reloader** | Runs in AKS, restarts pods when their secrets/configmaps change | Installed by the helm chart |

Two "pools" that are easy to confuse:
- **Azure DevOps agent pool**: the build machines (`Temp`, `Azure Developer Pool`).
- **AKS node pool** (also labelled `agentpool` in Kubernetes): the cluster machines that run pods, e.g. `mgmt` for ingress and a GPU pool for segmentation. These have nothing to do with build agents.

## Step by step

### 1. Trigger: what starts a pipeline

Defined at the top of `azure-pipelines.yaml`. `pr: none` means PRs never trigger a build.

| Repo | Triggers on |
|---|---|
| rtms-server | branches `development`, `prod`, `itm-*`, `uat-*`, and **any tag** |
| rtms-frontend | branch `production`, and **any tag** |

**Merging a PR into `uat` builds nothing.** The `uat` branch isn't in either trigger list, so a **git tag** is what starts a UAT/prod release.

### 2. Queue: pool and agent

Azure DevOps puts the job in the queue of the pool named in the YAML (`pool: name: ...`). An **online** agent in that pool picks it up. If no agent is online, the job waits forever. That's what happened on 10 Nov (see the incident section below).

Where to look: Azure DevOps → RTMS Singapore → Project Settings → Agent pools → pick the pool.
- **Agents** tab: Online/Offline. "Idle" only means "not running a job right now".
- **Jobs** tab: queued, running, finished and cancelled jobs, with wait time.

### 3. Build: what the agent actually runs

The agent runs the `script:` steps from the YAML as shell commands on its VM:

```bash
docker login rtmscr.azurecr.io -u rtmscr -p $(gh-rtmscr-password)   # password from variable group ACR_Secret
export TAG=<git tag or branch name, "/" replaced by "-">
sh build_push.sh $TAG <commit sha>
```

`build_push.sh` (repo root):

```bash
IMG="rtmscr.azurecr.io/tsebox/rtms-server:$TAG"
docker build --build-arg COMMIT="$COMMIT" -t $IMG .   # follow ./Dockerfile
docker push $IMG                                       # upload to ACR
```

`Dockerfile` (server): start from `node:22` → `yarn install --production` → copy code → start with `./start.sh`.

- **rtms-server** has 2 stages:
  - `build_docker_release_tag` only builds when the trigger was a **tag**.
  - `build_docker_for_ci` only builds for branches like `development`/`main`.
  - A `redeploy` stage (development only) calls an old TSE endpoint. It's legacy and irrelevant for GCC.
- **rtms-frontend** has 1 stage, which always builds.

### 4. Registry: ACR

The image now sits in ACR as `rtmscr.azurecr.io/tsebox/rtms-server:<tag>`. **The pipeline is finished here. It never deploys.**

### 5. Deploy: AKS, Helm and Keel

**Helm decides *what* runs.** `environments/values-uat.yaml` in the helm chart repo:

```yaml
apps:
  rtmsServer:
    image: rtmscr.azurecr.io/tsebox/rtms-server
    imageTag: uat-0037
    replicas: 2
```

The templates in `templates/deployments/*.yaml` turn this into Kubernetes Deployments. Running `helm upgrade` applies them to the cluster. Pods pull the image from ACR using the `rtms-reg-secret` pull secret, with `imagePullPolicy: Always`.

**Keel decides *when* to refresh.** Every app deployment has:

```yaml
keel.sh/policy: "force"
keel.sh/trigger: "poll"
keel.sh/pollSchedule: "@every 1m"
keel.sh/approvals: "0"
```

Every minute Keel asks ACR whether the image behind the tag the deployment uses has changed. If it has, Keel rolls the pods onto it with no approval needed.

**What this means:**

| You did | What deploys it |
|---|---|
| Rebuilt the **same tag** (e.g. re-pushed `uat-0037`) | Keel, automatically within ~1 min |
| Built a **new tag** (e.g. `uat-0038`) | Nothing until `imageTag` is bumped in `values-uat.yaml` and `helm upgrade` is run (the "chore: uat bump" commits) |
| Changed a secret, env var or replica count | `helm upgrade`; Reloader then restarts the affected pods |

`rtms-server`, `rtms-cron` and `rtms-worker` all use the **same rtms-server image**. They differ only in how they're started: `index.js`, `index.js` with `CRON_ENABLED=true`, and `worker.js`. One server build updates all three.

### 6. Database migrations in the cluster

```
new rtms-server pod
  ├─ init container "patch-migrations": node scripts/patch-migration.js   ← must EXIT 0
  └─ then main container "webapp":     node index.js
```

- **Only `scripts/patch-migration.js` runs in UAT/prod.** The pod starts `node index.js` directly (not `start.sh`), so `migrations.js` / `migrate:latest` **never run in the cluster**.
- **Only rtms-server pods have the init container.** `rtms-cron` and `rtms-worker` start new code immediately, even if the migration hasn't run.
- **The main container only starts after the migration finishes.** If the init container fails or hangs, the new pod never becomes ready. Kubernetes then keeps the **old** pods serving, so UAT looks fine while running old code.
- **Local testing misses part of the script.** Locally, `migrate:latest` records the same timestamps first, so the versioned-patch part of `patch-migration.js` is always skipped. Test it against a schema whose `migrations` table doesn't have those timestamps yet.

**Inside AKS:** ingress-nginx (on an internal Azure load balancer) receives `rtms-uat.nparks.gov.sg` traffic and routes it to the frontend and server pods. Kubernetes restarts crashed pods and keeps the replica count.

## Incident: 6–11 Nov 2026, agent offline

**What happened**
- **Pool:** `Temp` had one agent, `ci-2-temp`. Its last successful job was Sat 7 Nov 08:57 (frontend, 18s).
- **Outage:** after that the VM / agent went **Offline**.
- **Stuck jobs:** all jobs queued on 10 Nov (builds `20261110.1`–`.3`, 12:12–17:43) waited 18h–24h with no agent and were cancelled. **No images were built from them.**

**Fix: PRs `feat/migrate-docker-pool`** (rtms-server #277, rtms-frontend #444, merged to `uat` 11 Nov):

```diff
 pool:
-  name: Temp
+  name: Azure Developer Pool
+variables:
+  - group: ACR_Secret                 # secret variable group in Azure DevOps Library
 ...
+  docker login rtmscr.azurecr.io -u rtmscr -p $(gh-rtmscr-password)
```

- **New pool:** builds now go to a pool with an online agent.
- **`docker login`:** the old VM was most likely logged into ACR by hand once and remembered it. The new machines start without a saved login, so the pipeline now logs in itself using the password from the `ACR_Secret` variable group.
- **Frontend history:** switched 6 Nov → reverted to `Temp` 10 Nov → switched again with the login on 11 Nov.

**Follow-ups**
- [ ] Any tag pushed around 10 Nov must be **re-run** on the new pool (Pipelines → run → pick the tag), or that image doesn't exist in ACR.
- [ ] Confirm `Azure Developer Pool` → Agents shows at least one **Online** agent, and how many. A single VM means a single point of failure, the same as `Temp`.
- [ ] Optional: find out why `ci-2-temp` died. Azure portal → Virtual machines → status, Auto-shutdown, Activity log.
- [ ] Optional cleanup: remove or disable the `Temp` pool so nothing queues there by accident.

## Incident: 11–12 Nov 2026, uat-0037 migration hung for 18h

**Symptom:** `uat-0037` was re-released (same tag number: deleted and recreated on GitHub). The pipeline was green, but the new code never went live.

```
rtms-server-54b9d479bc-* x2   Running   5d19h   ← old pods, still serving
rtms-server-85874bf95-52t49   Init:0/1  18h     ← new pod, migration stuck, 0 restarts
rtms-cron-68cf789f8c-pnv9x    Running   18h, 19 restarts  ← new code on old schema
rtms-worker-...               Running   18h     ← new code on old schema
```

**Root cause (two bugs in `scripts/patch-migration.js`):**
1. **`logMigration` SQL error.** It used `$1` both as a value (`SELECT $1`) and in a comparison with a `varchar` column. Postgres refused it: `42P08 inconsistent types deduced for parameter $1 (text versus character varying)`. It failed right after patch `202610280900`.
2. **The error made the script hang instead of crash.** `.catch` only set `process.exitCode = 1`. The open DB connection kept Node alive, so the pod showed `Init:0/1` with 0 restarts forever and looked like a migration still running.

Neither bug showed up locally because the versioned-patch path is always skipped there (see step 6).

**Fix** (uncommitted in `rtms-server`): `$1::varchar` in `logMigration`, `process.exit(1)` in the catch, `fastify.close()` on success. Verified locally: the old version hung until killed, the fixed version exits 1 immediately, and the cast query works.

**UAT state:** the unversioned part (ePlanner tables, `simulated_wind_*`) is applied. `202610281000`, `1300` and `1500` have **not run**, so no tree statuses have changed yet.

**Rollout of the fix:** patch `202610281300` will then run on real `trees` data for the first time:
- enum values;
- status backfills;
- `tree_change_log` rows;
- `DROP COLUMN db_match_status` / `vi_status`.

It uses an 8s lock timeout, so stop the other pods that use `trees` while it runs:
```bash
kubectl scale deploy rtms-cron rtms-worker --replicas=0
kubectl delete pod <stuck rtms-server pod>                 # if Keel hasn't replaced it
kubectl logs -f -l app=rtms-server -c patch-migrations      # expect "logged 202610281500"
kubectl scale deploy rtms-cron rtms-worker --replicas=1
```
Prod will run the same patches for the first time, so the fix must be in the prod release too.

### Why the pipeline stayed green

```
Azure DevOps pipeline      ✅ "docker build + push OK?"  yes → green. It never sees AKS.
──────── nothing connects these ────────
Keel                       ✅ "Deployment updated to new image?" yes → done. Doesn't wait for pods.
Kubernetes rolling update  ⏳ new pod not ready → keep old pods → site still up (hides the failure)
patch-migrations init      ⏳ hanging, 0 restarts → looks like "still migrating"
```

- **The pipeline only builds and pushes.** Deployment happens later, inside the cluster, and the pipeline never sees it.
- **The rolling update keeps old pods alive**, so users never saw an outage.
- **A hang looks like progress.** A crash would at least have shown `Init:Error` and a rising restart count.
- **Kubernetes did notice.** After 10 minutes the Deployment marked itself `ProgressDeadlineExceeded`, but nothing alerts on it:
  ```bash
  kubectl rollout status deploy/rtms-server --timeout=5s
  kubectl get deploy rtms-server -o jsonpath='{.status.conditions}'
  ```

## How to check a release end to end

1. **Pipeline:** Azure DevOps → Pipelines → the run for your tag. It should have an agent name, a short wait, and a green tick. In the log, look for `Login Succeeded`, then `docker push` finishing with a `digest: sha256:...` line.
2. **ACR:** Azure portal → Container registry `rtmscr` → Repositories → `tsebox/rtms-server` → your tag with a fresh "last updated" time.
3. **Cluster** (from the Azure VM with kubectl):
   ```bash
   kubectl get pods -l app=rtms-server              # AGE should be minutes, not days
   kubectl describe deploy rtms-server | grep Image  # expected tag
   kubectl get pods -l app=rtms-server -o jsonpath='{..imageID}'   # digest should match ACR
   ```
   ```bash
   kubectl rollout status deploy/rtms-server --timeout=10m     # must say "successfully rolled out"
   kubectl logs -l app=rtms-server -c patch-migrations --tail=20
   kubectl get pods                                           # no Init:*, no rising RESTARTS on cron/worker
   ```
4. **App:** the server bakes the commit into the image (`COMMIT` env from `--build-arg`), but **no endpoint exposes it yet**. A `GET /version` route would let anyone confirm the running commit from a browser.

**Re-releasing the same tag number** (delete the tag + release on GitHub, then publish again with target `uat`) does trigger a fresh build. Confirm that the release target is the right branch and that the new pods come up.

## Where everything lives

| What | Where |
|---|---|
| Pipeline definition | `rtms-server/azure-pipelines.yaml`, `rtms-frontend/azure-pipelines.yaml` |
| Build script | `build_push.sh` in each app repo |
| Image recipe | `Dockerfile` in each app repo |
| ACR password for builds | Azure DevOps → Pipelines → Library → variable group `ACR_Secret` |
| Agent pools | Azure DevOps → Project Settings → Agent pools |
| Which image tag runs in UAT/prod | `rtms-gcc2.0-install-helm-chart/environments/values-uat.yaml` / `values-prod.yaml` |
| Deployment templates (incl. Keel annotations) | `rtms-gcc2.0-install-helm-chart/templates/deployments/` |
| Pull secret for AKS → ACR | `rtms-reg-secret` (`scripts/update-k8s-docker-secret.sh`) |

## Recommendations

Constraints: prod is run by a third-party vendor. Every prod deploy is a service request, and the vendor runs helm on a bastion VM (about 1 week). There's no real CI/CD.

### 1. Keep the Keel emergency path, but make it safe

Overwriting the live prod image tag in ACR, so that Keel rolls it out without an SR, is a **deliberate** option for urgent fixes. Current risks:
- **Accidental trigger:** any push or tag build with that tag name changes prod within about a minute.
- **No way back:** the old image is overwritten.
- **Untested image:** the prod image is rebuilt rather than copied from UAT.
- **No record:** the vendor and the helm repo still think the old build is live.

Emergency runbook:
```bash
# 1. back up the live image
az acr import --name rtmscr --source rtmscr.azurecr.io/tsebox/rtms-server:prod-0026-wl \
  --image tsebox/rtms-server:prod-0026-wl-backup-YYYYMMDD
# 2. unlock (deliberate step; keep the live tag locked otherwise)
az acr repository update --name rtmscr --image tsebox/rtms-server:prod-0026-wl --write-enabled true
# 3. promote the exact UAT-tested image (no rebuild)
az acr import --name rtmscr --force --source rtmscr.azurecr.io/tsebox/rtms-server:uat-00XX \
  --image tsebox/rtms-server:prod-0026-wl
# 4. lock again
az acr repository update --name rtmscr --image tsebox/rtms-server:prod-0026-wl --write-enabled false
# rollback = step 3 with the backup tag as --source
```
- **Record it:** log every use (date, who, UAT tag → prod tag, old/new digest, reason), e.g. in `HOTFIX-LOG.md` in the helm repo.
- **Catch up later:** the next normal SR moves prod's `imageTag` to a clean tag.
- **Limits:** this path only swaps the image. New env vars, secrets or config still need an SR. Migrations **do** run (rtms-server init container), so a hotfix with migrations needs the same care as a normal release.

### 2. Build once, promote the same image

Today: feature → `uat` (build UAT image) → merge `uat` → `prod` (build a separate prod image). Each rebuild can pick up different OS packages and a different `node:22` / `node:24-alpine` base, and frontend `RUN yarn` has no `--frozen-lockfile`. `uat` may also contain features that weren't tested, or prod-only commits.

Both images can be promoted. They contain no environment-specific settings: server config comes from env/secrets at runtime, and frontend config from the `frontend-app-config` configmap.

- **Keep the branches.** For the image: `git diff uat-00XX origin/prod --stat` should be empty, then `az acr import` the UAT image to the prod tag instead of rebuilding.
- **If prod has extra commits**, build the image, test it in UAT, then promote.
- **Cheap improvements:** pin the base images (`node:22.x.y-bookworm-slim`, `node:24.x.y-alpine`), and change the frontend to `yarn install --frozen-lockfile`.

### 3. Make each SR a reproducible package

- **Exact version:** a git tag in the helm repo, so the values going out are fixed.
- **One fixed command** for the vendor: `helm upgrade ... -f values.yaml -f environments/values-prod.yaml`.
- **Diff first:** `helm diff upgrade` output pasted into the SR before applying.
- **Expected results:** image digests, `kubectl rollout status` success, a smoke check.
- **Rollback:** `helm rollback <release> <rev>`, which is reliable only when tags aren't overwritten.
- **Long term:** propose GitOps (Argo CD / Flux) to the vendor. The vendor would approve PRs instead of running scripts.

### 4. See when a deploy fails

- **Scripts that can block startup must crash rather than hang.** Done for `patch-migration.js`. Also consider a `statement_timeout`.
- **`GET /version` route** returning `COMMIT`, to confirm what's running without kubectl.
- **Check every rollout:** `kubectl rollout status deploy/rtms-server --timeout=10m` plus `kubectl get pods` after every release.
- **Pipeline waits for the new version:** after the push, poll `/version` until it shows the new commit, and fail after about 15 minutes. This only works if the build agent can reach UAT, which sits behind an internal load balancer.
- **Cluster alerts:** Keel notifications (webhook / Teams / email) on updates. Alerts on `ProgressDeadlineExceeded` and pods stuck in Init or CrashLoop (Azure Monitor / Container Insights, run by the vendor).

### 5. Add CI checks

- **PR validation:** `pr: none` means nothing checks PRs. Add a PR pipeline that runs `yarn lint` (blocking) and `yarn test` (non-blocking until the 16 failing server suites are fixed). GitHub Actions or Microsoft-hosted agents mean no VM to maintain.
- **Image vulnerability scan:** Trivy in the build, or Defender on ACR. This ties into the OWASP remediation.

### 6. Build pipeline hygiene

- **Agent resilience:** a single self-hosted agent caused the 6–11 Nov outage. Run 2+ agents, or Microsoft-hosted `ubuntu-latest` if ACR is reachable publicly.
- **ACR login:** use a Docker Registry service connection (`Docker@2`) or at least `--password-stdin`, not `-p` on the command line.
- **Dead config to remove:**
  - the `redeploy` stage calling `singapore.greehill.services`;
  - the `itm-*` branch lists;
  - inconsistent triggers (`prod` in the server pipeline vs `production` in the frontend).
- **Committed secret:** `environments/values-uat.yaml` has `GH_CFT_WEBHOOK_PASSWORD` in plain text. Rotate it and move it into the secrets file.

## Not verified

- What machines sit behind `Azure Developer Pool` (self-hosted VM, VM scale set, or managed pool) and how many agents it has.
- Whether your team normally reuses a tag (deployed by Keel alone) or bumps `imageTag` + `helm upgrade` for each release. Check recent "uat bump" commits in the helm repo.
