# 
Here's a grounded tour — PostGIS fundamentals first, then a catalog of every PostGIS function your backend actually uses, with real examples from rtms-server.

### What PostGIS is

PostGIS is an extension to PostgreSQL that adds a geometry column type (points, lines, polygons — optionally with a Z coordinate) plus a few hundred SQL functions to build, convert, measure, and compare those shapes. Once installed, spatial data is just another column: a tree is a row whose location column is a 3D point, and questions like "which trees are within 200 m of this click?" become `WHERE` clauses. The ST_ prefix (from the ISO/OGC "Spatial Type" standard) marks these functions. Spatial queries stay fast through GiST indexes, which index bounding boxes instead of scalar values.

The concept that ties everything together is the SRID — an ID for a coordinate reference system. A geometry's numbers are meaningless without knowing which system they're in. Your stack uses three, constantly:


| SRID | What it is | Role in RTMS |
|------|------------|--------------|
| 3414 | SVY21, Singapore's national grid; units are meters | Storage format (`trees.location`, `managed_areas.aoi`). Distances/areas are real meters, which is why `st_dwithin(..., 200)` means 200 m. |
| 4326 | WGS84 lat/lng (GPS coordinates); units are degrees | Interchange — GeoJSON API responses, the ML pipeline, Maven input |
| 3857 | Web Mercator, what web map tiles use | Frontend display — mapbox-gl vector tiles; also precomputed in `frontend_geom` columns |

The functions your codebase uses, grouped by job

1. Building geometries from raw input

- `ST_MakePoint(x, y)` — build a point from numbers. Note the order: longitude first, then latitude (x, y), the reverse of how humans say "lat/lng".
- `ST_SetSRID(geom, srid)` — label the point with what system those numbers are in (no math happens).
- `ST_GeomFromText('POINT(28983 39557)')` — parse WKT (Well-Known Text), a text serialization of geometry.
- `ST_GeomFromGeoJSON(...)` — same, from GeoJSON.
- `ST_MakeLine(a, b)` — a line segment between two points.

The canonical pattern, from src/routes/maven/updateMavenTrees.js:52:

```
function toGeometry(geoLocation) {
  return `st_transform(st_setsrid(st_makepoint(${geoLocation.Longitude}, ${geoLocation.Latitude}), 4326), 3414)`;
}
```

Read inside-out: make a point from lng/lat numbers → declare "these are 4326 (GPS)" → reproject into 3414 for storage. This build → tag → transform chain appears all over, e.g. src/routes/getCapturePointsV2ByCoordinates.js:69 and src/routes/lasTiles.js:28.

2. Converting between coordinate systems and shapes

- `ST_Transform(geom, srid)` — actually reproject coordinates into another system. The workhorse: `ST_Transform(location, 4326)` before every GeoJSON response, ST_Transform(%I, 3857) before tile output.
- ST_Force2D(geom) — drop the Z coordinate. Your tree points are 3D (LiDAR gives elevation), but GeoJSON for a 2D map doesn't want Z: st_asgeojson(st_transform(st_force2d(t.location), 4326)) at src/routes/temporary-db-match-details.js:34.
- ST_Translate(geom, dx, dy) — shift a geometry by an offset in meters. Used in src/routes/updateMavenTreeStatus.js:85 to generate candidate positions around a point.
- ST_Buffer(geom, distance) — grow (or with a negative distance, shrink) a shape. Neat trick at src/routes/doDbMatchV3Action.js:51-55: st_closestpoint(st_buffer(ma.aoi, -1), mt.geom) computes "the nearest point that is at least 1 m inside the managed area boundary" — shrink the polygon by 1 m, then snap to it. The code does this at -1, -0.5, -0.2, -0.1, and 0 m to find a valid position to pull a misplaced tree into its area.

3. Asking spatial questions (predicates & measurements)

These return booleans or numbers and live in WHERE clauses:

- `ST_DWithin(a, b, dist)` — "are these within dist of each other?" Preferred over ST_Distance(a,b) < dist because it can use the spatial index. Example: find everything near a map click, src/routes/getCapturePointsV2ByCoordinates.js:100:

where st_dwithin(st_transform(st_setsrid(st_makepoint(%s, %s), 4326), 3414), t.location, 200)
- (click in GPS coords → 3414 meters → trees within 200 m.)
- `ST_Distance(a, b)` — actual distance in meters (because 3414 is metric). src/routes/updateTree.js:73.
- `ST_Intersects(a, b)` — do the shapes overlap at all? Used to find which LAS point-cloud tiles cover a point (src/routes/lasTiles.js:28) and which trees fall in a map tile (src/dao/TreeRepository.js:114).
- `ST_Within(a, b) / ST_Covers(a, b)` — containment: is a fully inside b / does a cover b. st_covers(mt.aoi, c.geom) at src/routes/updateMavenTreeStatus.js:90.
- `ST_ClosestPoint(geom, point)` — the point on a geometry nearest to another point. Paired with ST_Distance to answer "how far outside its managed area is this tree?": src/routes/doDbMatchV3Action.js:30.

4. Combining and measuring sets of geometries

From the scan-coverage calculation (src/routes/coverage.js:25, also src/dao/managedArea.js:57):
```
(ST_Area(ST_Intersection(ST_Union(qq.overlap), (array_agg(qq.aoi))[1]))
  / ST_Area((array_agg(qq.aoi))[1])) as coverage
```

- `ST_Union(...)` — aggregate many geometries, dissolving overlaps into one merged shape.
- `ST_Intersection(a, b)` — the shape where two geometries overlap (returns a geometry, unlike ST_Intersects which returns a boolean).
- `ST_Area(geom)` — area in m². So that query reads: merge all scanned-tile overlaps, clip to the managed area, and divide areas → "what fraction of this area has been scanned?"
- `ST_Collect(...)` — like ST_Union but just groups geometries into a collection without dissolving them (cheaper). src/routes/getTreesByPipeline.js:136 collects closest-vertex points into one MultiPoint for the response.
- `ST_Envelope(geom)` — the bounding box of a geometry.

5. Reading values out of geometries

- ST_X / ST_Y / ST_Z — extract coordinates. Two nice uses:
  - st_x(st_transform(t.location, 4326)) as longitude — src/dao/tree.js:138
  - st_z(t.first_bifurcation_point) - st_z(t.location) as first_bifurcation_height — src/dao/tree.js:134. Because points are 3D, the height where the trunk first forks is just Z-minus-ground-Z.
- ST_SRID(geom) — read which SRID a geometry has. src/dao/TreeRepository.js:112 reads it off a sample row so the query works regardless of the stored SRID.

6. Serializing for output

- `ST_AsGeoJSON(geom)` — geometry → GeoJSON string, used in nearly every read endpoint (always after ST_Transform(..., 4326), since GeoJSON is conventionally lat/lng).
- `ST_AsText(geom)` — geometry → WKT, used when a position round-trips through the API as text (updateTree.js parses it back with ST_GeomFromText).
- `ST_TileEnvelope(z, x, y)` + ST_AsMVTGeom + ST_AsMVT — the vector-tile pipeline. This is how thousands of trees render on the map efficiently. src/dao/TreeRepository.js:101-122 is a textbook example:

```
WITH mvtgeom as (
  SELECT ST_AsMVTGeom(ST_Transform(location, 3857), ST_TileEnvelope(z,x,y)) as geom, ...
  FROM trees
  WHERE ST_Intersects(location, ST_Transform(ST_TileEnvelope(z,x,y), srid))
)
SELECT ST_AsMVT(mvtgeom.*, 'trees', 4096, 'geom', 'id') AS mvt from mvtgeom;
```
- ST_TileEnvelope makes the bounding box for web-map tile (z, x, y); ST_Intersects filters to trees inside it (transforming the envelope into the data's SRID, so the tree column's index can be used); ST_AsMVTGeom clips and quantizes each geometry to tile-local integer coordinates; ST_AsMVT packs the rows into one binary Mapbox Vector Tile blob that mapbox-gl on the frontend consumes directly.

The mental model to take away

Almost every spatial query in this codebase follows the same pipeline: construct (ST_MakePoint/ST_GeomFromText + ST_SetSRID) → align coordinate systems (ST_Transform, everything must be in the same SRID before comparing) → filter/measure (ST_DWithin, ST_Intersects, ST_Distance) → serialize (ST_AsGeoJSON, ST_AsText, ST_AsMVT). When something breaks, the first suspects are always SRID mismatches (comparing 4326 degrees against 3414 meters silently returns garbage) and lng/lat argument order in ST_MakePoint.

If you want to go deeper, the official docs are excellent as a function reference (postgis.net/docs), and since your dev DB is on localhost:6000, you can experiment interactively — e.g. SELECT ST_AsText(ST_Transform(ST_SetSRID(ST_MakePoint(103.8, 1.35), 4326), 3414)); converts a Singapore lat/lng into SVY21 meters right in psql.
