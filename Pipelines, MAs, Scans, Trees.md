# Pipelines, MAs, Scans, Trees

How RTMS managed areas, scans, pipelines and trees relate. Numbers are from the local copy of the prod database, a snapshot from about 14 Sep 2026 (its latest worker stats run), unless stated.

## Terms

| Term | What it is | Where |
|---|---|---|
| Managed area (MA) | An area NParks manages, e.g. a street or park | `managed_areas` |
| Scan | One drive of the car capturing LiDAR and images, on one date | `scans` (`recording_date`) |
| Scanning campaign | A physical scan commissioned by NParks, usually yearly or every 2 years, running over weeks or months and producing many scans | not a table; visible as clusters of scan dates |
| Pipeline | One processing run for one MA, over every scan inside its date window | `pipelines` (`scan_interval`, `timestamp`) |
| Tree | A tree detected by one pipeline | `trees` (`pipeline_id`) |
| Maven tree | NParks' own tree record; linked during DB match | `maven_trees`, `trees.maven_id` |

## Relationships

```
                         ┌───────────────────────────┐
                         │      MANAGED AREA (MA)    │
                         │  e.g. EA081               │
                         └─────────────┬─────────────┘
                                       │ 1
                                       │
                                       │ many (one per processing run)
              ┌────────────────────────┴────────────────────────┐
              │                                                 │
   ┌──────────▼───────────┐                         ┌───────────▼──────────┐
   │ PIPELINE 1871        │                         │ PIPELINE 10138       │
   │ created 2024-02-21   │                         │ created 2026-02-05   │
   │ scan_interval:       │                         │ scan_interval:       │
   │ [2023-07-01,         │                         │ [2023-12-29,         │
   │  2024-12-31)         │                         │  2023-12-31)         │
   └───┬──────────────┬───┘                         └───┬──────────────┬───┘
       │ uses scans   │ produces                        │ uses scans   │ produces
       │ in window    │ trees                           │ in window    │ trees
       ▼              ▼                                 ▼              ▼
  ┌─────────┐   ┌──────────────┐                   ┌─────────┐   ┌──────────────┐
  │ SCAN    │   │ TREE 398472  │◄── same physical ─►│ SCAN    │   │ TREE 2107154 │
  │ (drive) │   │ TREE 398473  │    tree, ~0.15 m   │ (drive) │   │ TREE 2107155 │
  │ SCAN    │   │ ...          │    apart, NEW ID   │ ...     │   │ ...          │
  │ ...     │   │ 423 trees    │                    │         │   │ 397 trees    │
  └─────────┘   └──────┬───────┘                    └─────────┘   └──────┬───────┘
                       │ maven_id (if DB-matched)                         │ maven_id
                       └──────────────────►  MAVEN TREE  ◄────────────────┘
                                      (the only stable link
                                       across pipelines)
```

| Relationship | Type | Link |
|---|---|---|
| MA to pipelines | one-to-many | `pipelines.managed_area_id` |
| Pipeline to trees | one-to-many | `trees.pipeline_id` |
| Pipeline to scans | one-to-many, by date window (no direct key) | scans whose `recording_date` is inside `scan_interval` and that cover the MA |
| Scan to MAs | one scan can cover many MAs | by location |
| Tree to Maven tree | many-to-one, after DB match | `trees.maven_id` |

## How a pipeline comes about

1. NParks commissions a scanning campaign. The car drives for weeks or months, producing many scans.
2. For each MA, a pipeline is created with a date window (`scan_interval`) covering that MA's scans from the campaign. Usually this is just the 1 to 4 days its streets were driven, sometimes a broader window (about 2 months, or a year).
3. TSE stitches the scans in the window into one processing run: some scans cover only part of the MA, some cover the same area twice.
4. The pipeline then moves through its stages:

| # | Stage | Who | Column |
|---|---|---|---|
| 1 | Location proposal (find trees) | TSE, automatic | `location_proposal` |
| 2 | Location validation | Officers in RTMS | `location_validation` |
| 3 | Semantic extraction (height, girth, crown, voxels) | TSE, started by RTMS | `semantic_extraction` |
| 4 | Semantic validation | Officers in RTMS | `semantic_validation` |
| 5 | DB match (link to Maven trees) | Officers in RTMS | `db_match` |
| 6 | VI calculations (clearances, signage, dieback, safety factor) | TSE / RTMS worker | `road_clearing`, `viaduct_clearance`, ... |

Scanning campaigns seen in the scan dates:

| Campaign | Scans | Days with driving |
|---|---|---|
| Oct 2020 to Jan 2021 | 31 | 28 |
| Feb 2023 (small) | 4 | 1 |
| Aug 2023 to Apr 2024 | 283 | 107 |
| Jun 2024 to Jan 2025 | 98 | 66 |

Pipeline window lengths:

| Window | Pipelines |
|---|---|
| 1 to 4 days | 2,851 |
| About 2 months | 459 |
| About 1 year | 355 |

## Re-processing

An MA is sometimes processed again: scans were incorrect, the MA was not fully covered, or the image processing was upgraded (mosaic to Ladybug). A re-run is a new pipeline, so:

- Every tree gets a new tree ID, even the same physical tree. In the 7 MAs with two pipelines, 1,240 tree pairs sit within 1 m of each other (average 0.15 m) and none share an ID.
- Only `maven_id` links the same tree across pipelines, and only for trees that were DB-matched (44 of the 1,240 pairs).
- A newer pipeline does not always mean newer scans. EA081's newer pipeline (created 2026) uses a narrower, older window (Dec 2023) than its first one.

## Pipelines per MA

| | MAs |
|---|---|
| Total managed areas | 4,952 |
| No pipeline (never processed) | 844 |
| 1 pipeline | 4,101 |
| 2 pipelines | 7 (EA081, EA253, EA811, ET060, NA503E, WS004C, WS033B) |

Pipeline IDs run from 293 to 10,167, but only 4,115 pipelines exist: 5,760 IDs are missing. Old pipelines are most likely deleted when an MA is re-processed (or were failed or test runs). So "most MAs have 1 pipeline" describes the current data, not how many times an MA was processed.

## Dates

| Field | Meaning | Notes |
|---|---|---|
| `scans.recording_date` | Date of one drive | |
| `pipelines.scan_interval` | Date window of scans used by the pipeline | Date range `[start, end)`: the end date is not included, so `upper()` is the day after the last scan day |
| `pipelines.timestamp` | When the pipeline row was created | Column default `CURRENT_TIMESTAMP`; never updated by RTMS |
| `pipelines.last_scan_change` | Unclear | Inconsistent with `scan_interval`; do not use |
| VI "Scan Date" | Capture date of that tree's point cloud | Per tree; not `scan_interval` |

## Impact on ePlanner Phase 1

- The export takes the latest pipeline per MA. For a re-processed MA this can be an older scan window (EA081).
- After a re-process, every tree is sent again under a new ID; ePlanner sees new trees. Matching the same tree across scans is by location (per Ravi).
- `last_scanned_date` uses `upper(scan_interval)`, one day late. Fix: `upper(scan_interval) - 1`.
- CSV and voxel file names use `pipelines.timestamp` (creation date of the pipeline).

## Open questions for the TSE team

1. What creates a pipeline row, and who chooses `scan_interval`?
2. When several scans in the window cover the MA, are all merged, or does TSE pick some?
3. Does re-processing delete the old pipeline and its trees?
