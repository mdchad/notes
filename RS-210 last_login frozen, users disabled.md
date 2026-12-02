# RS-210: `last_login` frozen → active users disabled/deleted

Date: 2026-11-27
Related: RS-210 (Matilda_TAN, lastLogin stuck at 2026-08-27), Darld_LWI and PentestF_deloitte login reports (26 Nov 2026), recurring "user can no longer access RTMS" tickets.

## TL;DR

- `users.last_login` is written from a **per-pod in-memory cache of the user's first Azure token since the pod started**, not from the current login. It freezes until the pod restarts.
- CAM reads `last_login` through the RTMS CAM API. It sees users as inactive for 90 days and disables them (`status = 'inactive'`) or deletes them (hard delete). This hits people who log in regularly.
- The bug is on `uat` (branch and `uat-0038`) and `prod-0030`. **`spike/upgrade-fastify-5` already fixes it**, because it replaces `passport-azure-ad` with `src/auth/azureBearer.js`. That branch hasn't been deployed anywhere.
- Short-term fix: a one-line hotfix in `src/auth/ad.js` on `uat` → prod, and restore the users who were removed wrongly.

## Root cause

### Where `last_login` is written

`rtms-server/src/routes/getUser.js` (`GET /v1/user`, called by the frontend on every app load):

```js
const lastLoginDateTime = new Date(0);
lastLoginDateTime.setUTCSeconds(request.user.iat);          // token "issued at"
await client.query(updateLoginTime(getExternalId(request.user), lastLoginDateTime.toISOString()));
```

This is the only place in the app that writes `last_login`.

### Why `request.user.iat` is stale

`rtms-server/src/auth/ad.js` (passport-azure-ad `BearerStrategy` verify callback):

```js
const authenticatedUserTokens = [];   // module-level, lives for the life of the pod

module.exports = new azureAD.BearerStrategy(opts, function adBearer(token, done) {
  const userToken = authenticatedUserTokens.find(user => user.oid === token.oid);
  if (!userToken) {
    authenticatedUserTokens.push(token);
    return done(null, token);
  }
  return done(null, userToken, token);   // <- request.user = FIRST token ever seen for this oid
});
```

- Passport validates the **new** token correctly, so authentication itself works.
- `request.user` becomes the claims of the **first token that pod saw for that user**. The array is never refreshed or pruned.
- Result: `last_login` = the `iat` of the user's first login on that pod since the pod started. Every later login rewrites the same old timestamp.
- With 2 `rtms-server` replicas, whichever pod serves `GET /v1/user` writes its own cached value, so the value can also jump between two stale timestamps.
- A pod restart (deploy, eviction) resets the cache, so the next login after a deploy records a correct time once.
- Side effects: the array grows by one token per distinct user (an unbounded memory leak), and any other claim read from `request.user` is also stale.

### How it matches RS-210

Matilda's `lastLogin` = `2026-08-27T07:35:21Z`. If the pod that served her October logins had been up since before 27 Aug, it would keep returning her 27 Aug token, which is exactly the frozen value. 27 Aug + 90 days ≈ 25 Nov, so she reached the 90-day threshold this week.

### UAT evidence (26 Nov 2026)

Data from `gh_singapore_uat`, read through `kubectl exec deploy/rtms-server`:

- `POST /login` stores the fresh token in `users.auth`, which gives an independent timestamp for the real last login (decode `auth->>'token'`, read `iat`).
- Users with an `auth` token from today should also have `last_login` from today. Any with `last_login` older than their `auth` token are evidence of the bug (query in the appendix).

## Who disables and deletes users

### Not the RTMS CronJob (as deployed)

`rtms-gcc2.0-install-helm-chart/templates/cronjobs/remove-inactive-users.yaml` has `suspend: true`. If it ran, it would call `scripts/deactivate_inactive_users.js`, which:
- hard-deletes users with `last_login` older than 90 days (`deleteUsersAfter90InactiveDays`, `src/dao/user.js`)
- sends reminder emails at 70, 80, and 85 days

Confirm the live cluster matches the chart: `kubectl get cronjob remove-inactive-users-cron-job -o jsonpath='{.spec.suspend}'`.

### CAM (most likely)

CAM integration routes are in `src/routes/cam/`:

| CAM call | RTMS effect | Audit record |
|---|---|---|
| `getUsers` / `getUser` | exposes `users.last_login`, the field shown in the ticket screenshot | none |
| `updateUser` PATCH `active=false` | `status = 'inactive'` | `audit_logs_system`, type `cam`, `deactivate_user` |
| `POST /users/remove` (`cam/deleteUser.js`) | **hard delete** via `deleteUsersByIds`, plus a row in `deleted_users` | `audit_logs_system`, type `cam`, `soft_delete_user` |

So CAM reads the frozen `last_login`, decides the user has been inactive for over 90 days, and disables or removes them.

### What the user sees

- **`status = 'inactive'`:** `POST /login` returns 200 (it doesn't check status). Then `GET /v1/user` returns **400** and the user can't get into the app.
- **Deleted:** `POST /login` returns **401**, because no row matches the token's `oid`.

### What a hard delete also does (`deleteUsersByIds`)

- sets `managed_areas.officer_in_charge` and `inspection_officer` to NULL for that user, so **their MAs lose their OIC/IO**
- deletes their `notifications` and role links (`user_roles_users`)
- inserts `(email, user_id)` into `deleted_users`

Re-creating the user gives them a **new id**. Their MA assignments and roles have to be restored by hand.

This likely explains the recurring "can't access RTMS anymore" tickets. Confirm with the audit query in the appendix.

## Individual cases (UAT, 26 Nov 2026)

### PentestF_deloitte@nprks.gov.sg

- No row in `users`. A full-row search (every column except `auth`) for `%pentest%` and `%deloitte%` finds only id 458 (`pentest1_pulsesecure`) and id 465 (`pentestA_deloitte`, email `kevtan@deloitte.com`).
- `deleted_users` matching `%pentest%` or `%deloitte%` contains only `Pentest2@` and `Pentest3@pulsesecure.com` (Jun and Jul 2026). There is no PentestF entry.
- **Conclusion: not removed through RTMS.** A CAM disable leaves an `inactive` row, and a CAM remove (`POST /users/remove`) always writes to `deleted_users`. Neither trace exists. So PentestF was either never provisioned in RTMS UAT, or was removed only on CAM's side without calling RTMS. **Not related to the `last_login` bug.**
- `POST /login` returns 401 (no row matches the token's `oid`) until the account is provisioned with `external_id` = its Entra object id and `azure` = `pentestF_deloitte@nprks.gov.sg`.
- Side note: RTMS's CAM remove does not require the user to be `inactive` first. `cam/deleteUser.js` only checks that the id exists. Whether CAM disables before removing is CAM's own policy; the order of `deactivate_user` and `soft_delete_user` rows in `audit_logs_system` shows which happened.

### Darld_LWI@nparks.gov.sg (id 428)

- Row present, `status = 'active'`, role Viewer, `external_id = b704080e-3b5f-4b2e-b396-22451f126b15`.
- Last successful `/login` (from `users.auth`) was 20 Oct 2026, 7:45 pm SGT. The oid matched then, and the token had the same `tid` and `aud` as every other user.
- On 26 Nov, `/login` returned 401 repeatedly (15:17–16:08 SGT across both pods) while other users logged in fine. There were no 411s, so the case-sensitive `azure` / UPN mismatch is ruled out.
- **Not caused by the `last_login` bug**, because the row is active and present. The most likely cause is that the Entra object id changed (account recreated) and no longer matches `external_id`. Check with `az ad user show --id darld_lwi@nparks.gov.sg --query id`, or with the browser's `/login` response body (JSON 401 = no matching oid; plain-text `Unauthorized` = token rejected).

## Fix

### Long-term (already done)

`spike/upgrade-fastify-5` (`6fdb9c0`, 24 Nov) removes `src/auth/ad.js` and `passport-azure-ad`. The new `src/auth/azureBearer.js` verifies each token through JWKS and sets `request.user = payload` from the current token. Its only caches are the Azure OpenID metadata (30 min) and the signing keys (10 min); there's no per-user cache. `getUser.js` is unchanged and now records the current token's `iat` (at most about one token lifetime behind the actual login).

| Ref | Date | Auth | Bug |
|---|---|---|---|
| `prod-0030` | 2026-11-13 | `ad.js` | yes |
| `uat-0038` | 2026-11-24 | `ad.js` | yes |
| `uat` branch | 2026-11-25 | `ad.js` | yes |
| `deploy/uat-p2-fastify` | 2026-10-29 | `azureBearer.js` | no |
| `spike/upgrade-fastify-5` | 2026-11-24 | `azureBearer.js` | no |

### Short-term hotfix (prod can't wait for Fastify 5)

In `src/auth/ad.js` on `uat`, drop the cache:

```js
module.exports = new azureAD.BearerStrategy(opts, function adBearer(token, done) {
  return done(null, token);
});
```

Optional: write `now()` in `updateLoginTime` instead of the token's `iat`.

After deploying, existing users' `last_login` corrects itself on their next app load.

### Corrective actions (answer to RS-210)

1. **Stop further wrong removals** until the hotfix is on prod. Ask CAM (or whoever owns the CAM 90-day inactivity job) to pause RTMS inactivity actions, or have the vendor bump `last_login` for users whose `users.auth` token is newer than their `last_login` (one-off update via `scripts/patch-migration.js`, since we have no prod DB access).
2. **List the affected users.** Pull the CAM deactivations and deletions from `audit_logs_system` (appendix), and compare each user's real last login (the `auth` token's `iat`; for deleted users, the `object_previous_value` in the audit row).
3. **Restore them:**
   - `inactive`: CAM PATCH `active=true`, or `UPDATE users SET status='active'`.
   - deleted: re-provision, then re-assign roles and managed areas (OIC/IO). The old assignments can be read from the audit `object_previous_value` and the MA history.
4. **Ship the hotfix.** Matilda is the first user to check.

## Open questions

- Is the live `remove-inactive-users-cron-job` really suspended on prod?
- What is CAM's exact inactivity rule and schedule, and does it disable or delete?
- How long had the prod pods been running before `prod-0030` (13 Nov)? Uptime sets how far `last_login` can lag.

## Appendix: queries

All run on the VM with `kubectl exec -it deploy/rtms-server -c webapp -- node -e '...'`, using `require("pg").native`. Pure `pg` fails with "no pg_hba.conf entry … no encryption" because it doesn't use SSL by default. Then `SET search_path = ${process.env.GH_PG_SCHEMA}, public`.

`deploy/rtms-server` picks any one pod, which is fine for DB queries. For logs, loop over the pods or use `kubectl logs -l <label> --prefix`.

### Stale `last_login` vs real last login

```bash
kubectl exec -it deploy/rtms-server -c webapp -- node -e '
const {Client}=require("pg").native;const {getDbUrl}=require("./src/dao/getDbUrl");
const c=new Client({connectionString:getDbUrl()});
(async()=>{await c.connect();await c.query(`SET search_path = ${process.env.GH_PG_SCHEMA}, public`);
const r=await c.query(`SELECT id,azure,last_login->>$1 AS last_login,auth->>$2 AS t FROM users WHERE auth->>$2 IS NOT NULL`,["lastLogin","token"]);
const f=d=>new Date(d).toLocaleString("en-SG",{timeZone:"Asia/Singapore"});
console.table(r.rows.map(u=>{const p=JSON.parse(Buffer.from(u.t.split(".")[1],"base64url"));
 return {id:u.id,azure:u.azure,last_rtms_login:f(p.iat*1000),last_login_col:u.last_login?f(u.last_login):null,
 stale:u.last_login?new Date(u.last_login)<new Date(p.iat*1000-3600e3):null}}).filter(x=>x.stale));
await c.end()})().catch(e=>{console.error(e.message);process.exit(1)})'
```

### CAM / system deactivations and deletions

```bash
kubectl exec -it deploy/rtms-server -c webapp -- node -e '
const {Client}=require("pg").native;const {getDbUrl}=require("./src/dao/getDbUrl");
const c=new Client({connectionString:getDbUrl()});
(async()=>{await c.connect();await c.query(`SET search_path = ${process.env.GH_PG_SCHEMA}, public`);
const r=await c.query(`SELECT a.created_at, t.type AS by_system, a.user_action, a.object_id AS user_id,
 a.object_previous_value->$3->0->>$4 AS email, a.object_previous_value->$3->0->>$5 AS status_before
 FROM audit_logs_system a JOIN audit_logs_system_type t ON t.id=a.user_id
 WHERE a.user_action = ANY($1) AND a.object_type=$2 ORDER BY a.created_at DESC LIMIT 100`,
 [["deactivate_user","soft_delete_user"],"user","value","email","status"]);
console.table(r.rows);await c.end()})().catch(e=>{console.error(e.message);process.exit(1)})'
```

The JSON path into `object_previous_value` (`{value: [...]}`) is assumed from `storeAuditLog` in `src/dao/auditLog.js`. If `email` comes back null, print the raw `object_previous_value` instead.

### Full-row search for an account (e.g. PentestF)

```bash
kubectl exec -it deploy/rtms-server -c webapp -- node -e '
const {Client}=require("pg").native;const {getDbUrl}=require("./src/dao/getDbUrl");
const c=new Client({connectionString:getDbUrl()});
(async()=>{await c.connect();await c.query(`SET search_path = ${process.env.GH_PG_SCHEMA}, public`);
let r=await c.query(`SELECT id,user_name,email,azure,external_id,first_name,last_name,status,created_at
 FROM users u WHERE (to_jsonb(u) - $2)::text ILIKE ANY($1)`,[["%pentest%","%deloitte%"],"auth"]);
console.table(r.rows);
r=await c.query(`SELECT * FROM deleted_users WHERE email ILIKE ANY($1)`,[["%pentest%","%deloitte%"]]);
console.table(r.rows);await c.end()})().catch(e=>{console.error(e.message);process.exit(1)})'
```

### `/login` outcomes from API logs (per pod)

```bash
for p in $(kubectl get pods -o name | grep rtms-server); do
  echo "=== $p"
  kubectl logs $p -c webapp --since=24h > /tmp/$(basename $p).log
  ids=$(grep -E '"statusCode":(401|411)[,}]|"url":"/login"' /tmp/$(basename $p).log \
        | grep -oE '"reqId":"[^"]+"' | sort -u)
  for id in $ids; do grep -F "$id" /tmp/$(basename $p).log | grep -oE '"time":[0-9]+|"msg":"[^"]*"|"url":"[^"]*"|"statusCode":[0-9]+' | paste -sd' '; done
done
```

`reqId` is unique only within a pod. The logs don't record the user's identity, so match by time.
