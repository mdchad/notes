# RTMS tree status

Counts from the local prod dump (13 Oct 2026).

| # | Status | Meaning | Local trees | Sent to ePlanner today? |
|---|---|---|---|---|
| 1 | `location_validation_todo` | Detected by TSE; position not checked yet | 462,910 | No |
| 2 | `location_validation_sent_to_field` | Position unclear; sent for a site check | 4 | No |
| 3 | `location_validation_deleted` | Rejected at location check (not a real tree) | 138,972 | No (correct) |
| 4 | `location_validation_done` | Position confirmed | 9,652 | Yes |
| 5 | `semantic_validation_todo` | Waiting for attribute check (height, girth, crown) | 14,885 | No |
| 6 | `semantic_validation_sent_to_field` | Attributes unclear; sent for a site check | 24 | No |
| 7 | `semantic_validation_deleted` | Rejected at attribute check | 25,433 | No (correct) |
| 8 | `semantic_validation_done` | Attributes confirmed | 5,775 | Yes |
| 9 | `db_match_todo` | Passed both checks; waiting to be matched to a Maven tree | 109,190 | **No (gap)** |
| 10 | `db_match_sent_to_field` | Match unclear; sent for a site check | 6 | No |
| 11 | `db_match_deleted` | Removed during DB match | 8,977 | No (correct) |
| 12 | `completed` | Validated and matched | 127,846 | Yes |

## How a tree moves

- Officer confirms the position: 1 to 4.
- MA finishes location validation: TSE runs semantic extraction (height, crown, most likely voxels).
- Officer confirms the attributes: 5 to 8.
- MA finishes semantic validation: every 8 becomes 9 (`startPipeline.js:212`).
- DB match done: 9 to 12.

## ePlanner Phase 1 filter

- Sent today: 4, 8 and 12 (`status in ('location_validation_done', 'semantic_validation_done', 'completed')`).
- Odd part: a tree is sent at 8, drops out at 9, and comes back at 12.
- Filter came from the first Phase 1 commit (`272b7b9`, Bence, 4 Aug). Spec does not mention statuses; no recorded reason.
- Voxels exist before DB match: all 11,529 trees in the Q4 export had a voxel file, including trees at 4, 8 and 9.

## Options for Darld

| Option | Statuses sent | Effect |
|---|---|---|
| A. Today | 4, 8, 12 | Skips 9 (~109k local trees) |
| B. Add `db_match_todo` | 4, 8, 9, 12 | Sends every validated tree; species fills in after DB match (checksum changes, tree re-sent) |
| C. Completed only | 12 | Cleanest data; fewest trees each quarter |
