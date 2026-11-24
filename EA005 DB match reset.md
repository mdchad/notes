# EA005 DB match reset

The rtms-worker resets EA005's DB match every time it starts (every deploy or restart). This has been wiping officers' DB match work on EA005 in prod. Evidence below is from the 13 Oct 2026 prod dump.

## The cause

`worker.js` on `origin/production` (and on `hotfix/phase-1-enhancement` before the fix) runs this at startup:

```sql
update trees
set maven_id               = null,
    manual_scientific_name = null,
    status                 = 'db_match_todo'
where managed_area = 'EA005';

update maven_trees
set status = null
where loc_cd = 'EA005';
```

It was a one-off data fix left inside `runPatchMigration()`, which the worker awaits on every start.

## Impact on EA005 (13 Oct 2026 prod data)

| | Value |
|---|---|
| EA005 trees | 263 |
| Trees now `db_match_todo` with no `maven_id` | 263 (all) |
| Pipeline 5827 | `db_match = 'todo'`, `current_manual_step = 'db_match'` |
| Officer `create_db_match` actions | 368 on 185 trees, by 3 officers, 28 Aug to 14 Nov 2025 |
| Officer `delete_db_match` actions | 3 on 3 trees |
| Last DB match action | 14 Nov 2025 |

368 match actions on only 185 trees means many trees were matched more than once, consistent with officers redoing work after earlier resets.

## Other startup patches on branches headed for prod

| Branch | Runs on every worker start | Risk |
|---|---|---|
| `origin/production` (live) | EA005 DB match reset | wipes EA005 DB match work |
| `hotfix/phase-1-enhancement` | removed (uncommitted, 23 Oct) | none after the fix |
| `origin/uat`, `feature/e-planner-integration-p2` | `update users set status = 'active' where email = 'kevtan@deloitte.com'` | re-activates a user on every start, overriding any deactivation |
| `feature/e-planner-integration-p2` | `seedUatDummyWindResults()` | only runs when the schema is `gh_singapore_uat`; test code, remove before prod |

Rule going forward: worker startup must not change data. One-off data fixes go in a script under `scripts/` that is run by hand.

## Recovery

The audit log keeps the Maven tree each EA005 tree was matched to:

```
created_at                   | object_id | object_previous_value | object_current_value
2025-11-14 08:09:40.884906+00 | 1174792   | {"value": null}       | {"value": 7808446}
```

Restore each tree from its latest DB match action in `audit_logs` (`object_type = 'tree'`):

| Latest action | Restore to |
|---|---|
| `create_db_match` with a Maven ID | `maven_id = <id>`, `status = 'completed'` |
| `create_db_match` with `null` (matched as no Maven tree) | `status = 'completed'`, `maven_id` null |
| `delete_db_match` | `status = 'db_match_deleted'` |
| no DB match action | stays `db_match_todo` |

Cannot be restored from the audit log:

- `manual_scientific_name` (cleared by the reset; the audit entry only stores the Maven ID)
- `maven_trees.status` for EA005 (derive from the restored links)
- the pipeline's `db_match` stage (officers click Finish themselves)

## Steps

1. Deploy the worker fix to prod first (hotfix removes `runPatchMigration`). Otherwise a restore is wiped at the next restart.
2. Write the restore as a one-off SQL script: a dry run listing the result per tree, then the update in one transaction. Test it on the local 13 Oct data.
3. Hand the script to the vendor to run on prod (prod is vendor-managed).
4. Tell NParks: EA005's DB match was being reset since about Aug 2025, what was restored, and that manually entered species names need re-entering.
5. Remove the `kevtan@deloitte.com` re-activation and the UAT wind seed from `feature/e-planner-integration-p2` (and `uat`) before they go to prod.
