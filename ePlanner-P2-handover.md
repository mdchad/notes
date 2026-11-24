# ePlanner Phase 2 (SR 2) – Handover

Spec: *(attached)*

## What P2 does

URA ePlanner runs a wind simulation and places a CSV on CFT. CFT notifies RTMS by webhook, RTMS fetches the CSV, stores the highest wind result per tree, and shows it in Virtual Inspection.

## What P2 consists of

| Part | Where | What it does |
|---|---|---|
| Webhook | `rtms-server/src/routes/webhooks/cft.js` | `POST /v1/webhooks/cft`. Checks the `x-cft-signature` (HMAC-SHA256, base64, header starts with `sha256=`), then queues a sync job |
| Sync + parse | `rtms-server/src/libs/wind-results/` | Worker job `sync-wind-results`. Lists CFT files from the last 7 days, downloads new ones, parses the CSV, updates trees by tree ID + MA code |
| CFT client | `rtms-server/src/helpers/cft-client/` | Sign-in, list and download from the CFT API |
| Database | `scripts/patch-migration.js` | Table `wind_results_files` (one row per file). Columns on `trees`: `simulated_wind_speed`, `_bearing`, `_direction`, `_speed_input`, `_at`, `_file_id` |
| VI dashboard | `rtms-frontend` | TSM panel "Highest wind speed" (km/h, "i" tooltip). Map: red dot with yellow outline when simulated speed > critical wind speed. Dashboard shown with km/h but database is stored with m/s |

Rules worth knowing:
- File name must be `ePlanner_<YYYYMMDDHHMMSS>_<jobId>.csv`, otherwise it is ignored.
- One result per tree: the direction with the highest wind speed. All directions failed (-1 or blank) = null.
- Newer simulation time (from the file name) wins; older files never overwrite.
- Unknown tree ID / MA code: skipped, stored in `unknown_tree_ids`. Unreadable rows: skipped, stored in `invalid_rows`. Missing column: whole file fails.
- Wind speed in the CSV is m/s; screens show km/h (× 3.6).

## CSV to database mapping

Only the highest-speed row per tree is stored, on table `trees`.

| CSV column | Database (`trees`) | Note |
|---|---|---|
| `tree_id` | `id` | Key (with MA code) |
| `managed_area_code` | `managed_area` | Key only, not written (must match the tree's MA) |
| `wind_direction` | `simulated_wind_direction` | Text, stored as received |
| `wind_speed_input` | `simulated_wind_speed_input` | m/s |
| `wind_speed_output` (or `wind_speed`) | `simulated_wind_speed` | m/s; blank or -1 = failed direction |
| `wind_bearing_output` (or `wind_bearing`) | `simulated_wind_bearing` | Degrees; -1 = failed direction |
| *(file name timestamp)* | `simulated_wind_at` | Simulation time, used for "newer wins" |
| *(file)* | `simulated_wind_file_id` | Links to `wind_results_files.id` |

## Branches

- Server: `feature/e-planner-integration-p2`
- Frontend: `feature/e-planner-integration-p2`
- Helm (prod secrets): `feature/e-planner-p2-prod` (merged to uat, prod havent yet)

Config (secret `gh-cft`): `GH_CFT_BASE_URL`, `GH_CFT_CLIENT_ID`, `GH_CFT_CLIENT_SECRET`, `GH_CFT_WORKFLOW_ID`, `GH_CFT_WEBHOOK_PASSWORD`. UAT and prod use the same CFT workflow but **different webhook passwords**.

## Status (30 Oct 2026)

- UAT working end to end. Real CFT webhook accepted on 30 Oct; backend test cases TC-01 to TC-10 run.
- Evidence on the Azure VM: `~/SR2-evidence/run2` (real CFT webhook) and `run3` (re-run with `wind_speed_input`).
- Finished all the test cases with Shruthi

## Left to do

1. **Prod deployment**: merge p2 (server + frontend) to production, deploy, add the `gh-cft` secret for prod (helm branch `feature/e-planner-p2-prod`).
2. **Prod webhook**: confirm with the ePlanner team / Lee (GovTech CFT) that the prod webhook is registered in the CFT portal:
   - URL: `https://rtms.nparks.gov.sg/v1/webhooks/cft`
   - Password: the **prod** webhook password (not the UAT one)
   - Event: `FileReadyForDownload`
3. **Known issue, already raised with Ravi**: the map outline uses the stored critical wind speed, the TSM panel calculates its own. For some trees they differ (e.g. AEA012-2024-00023: map 58.8 km/h, panel 79 km/h), so the outline may not match the panel.

## Useful checks (on the VM)

```bash
kubectl logs -l app=rtms-server -c webapp --since=1h --tail=-1 | grep -o 'CFT webhook: [^"]*'
kubectl logs -l app=rtms-worker -c webapp --since=1h --tail=-1 | grep 'Wind results'
```

- `CFT webhook: event=FileReadyForDownload … password=primary` = webhook accepted.
- `invalid or missing x-cft-signature` = rejected (wrong password or format).
- `Wind results: applied …` / `failed to apply …` / `ignored …` = what the worker did with each file.

## Testing

- To test e2e, you need the ePlanner team to upload a file on CFT to trigger the webhook
- Which then would download files from the CFT and insert it into the database
- Contact Lee Chuan CHIAM_Lee_Chuan@tech.gov.sg to ask him to upload the file

## Contacts

- Lee Chuan (GovTech) – CHIAM_Lee_Chuan@tech.gov.sg
- Darld (URA)
