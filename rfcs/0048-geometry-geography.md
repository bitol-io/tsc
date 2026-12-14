# Geometry and Geography Data Types

Champion: Andy Petrella

Authors: 
* [Sander Bylemans](https://github.com/SBylemans)
* [Andy Petrella](https://github.com/andypetrella)
* [Jean-Georges Perrin](https://github.com/jgperrin)

Slack: https://data-mesh-learning.slack.com/archives/C0BD76DBZC6

GitHub issue: [244](https://github.com/bitol-io/open-data-contract-standard/issues/244)

Applies to:
* [x] ODCS - Open Data Contract Standard
* [ ] ODPS - Open Data Product Standard
* [ ] OORS - Open Observability Results Standard
* [ ] OOCS - Open Orchestration and Control Standard
* [ ] OMMS - Open Maturity Model Standard
* [ ] OMDS - Open Metadata Difference Standard

Target release: ODCS v3.3.0.

## Summary

This RFC introduces two new values for `logicalType` in ODCS — `geometry` and `geography` — together with a dedicated set of `logicalTypeOptions` (`subType`, `crs`, `dimensions`, `algorithm`, `encoding`, `bbox`, `orientation`, and `epoch`) and an optional schema-level `spatialExtent` property for dataset-level discovery and spatial validation. `geometry` represents shapes in a flat-earth (planar/Euclidean) coordinate system; `geography` represents coordinates on a round-earth (spherical/ellipsoidal) model. Both align with ISO 19125-1 (Simple Features for SQL), Apache Iceberg v3, GeoArrow, GeoParquet 2.0, and the Apache Parquet native `GEOMETRY` / `GEOGRAPHY` logical types. `physicalType` carries the target system's native column type, while `encoding` in `logicalTypeOptions` acts as an optional serialisation hint when geospatial values are stored in generic physical types such as `STRING`, `BINARY`, or `JSON`.

## Motivation

### Why are we doing this?

Geospatial data is a first-class data shape in modern analytics, logistics, real estate, infrastructure, and scientific datasets. Virtually every major database and data lakehouse ships a native geometric or geographic type — PostGIS, BigQuery `GEOGRAPHY`, Snowflake `GEOGRAPHY`, Databricks (Delta Lake + Iceberg v3), DuckDB, Apache Sedona, Hive, Presto/Trino, and others. Formats like GeoParquet 2.0 and GeoArrow have standardized the columnar representation of geospatial data, and Apache Parquet now ships native `GEOMETRY` and `GEOGRAPHY` logical types.

ODCS today has no standard way to describe a geospatial column. Authors are forced to use `logicalType: string` (for WKT) or leave the column type opaque, which:

- masks whether the data is a point, polygon, or line,
- gives no hint about the coordinate reference system (CRS) a consumer needs to interpret the values, and
- defeats the interoperability goal of the standard.

Adding `geometry` and `geography` as first-class logical types matches the precedent set by Apache Iceberg v3, which added exactly these two types, and makes ODCS contracts machine-readable for geospatial tooling.

### Use cases

1. **Parcel and land-registry data**: A data contract declares a `parcel_boundary` column as `logicalType: geometry` with `subType: Polygon` and `crs: EPSG:28992`, letting GIS tools load the correct projection without manual configuration.
2. **Ride-sharing and logistics**: A `pickup_location` column is declared as `logicalType: geography` (round-earth), ensuring that distance calculations account for Earth's curvature.
3. **Sensor and IoT data**: A `gps_track` column is typed `logicalType: geography`, `subType: LineString`, `dimensions: XYZ` (3D with altitude), enabling spatial analytics over device trajectories.
4. **Data lakehouse migration**: Teams migrating geospatial tables from PostGIS to Snowflake or from Hive to Iceberg v3 use the contract to generate correct DDL without hand-editing.
5. **Multi-system interoperability**: GeoParquet and GeoArrow consumers discover from the contract which CRS and geometry type to expect, removing the need to inspect file-level metadata separately.

### Alignment with guiding values

- **Small standard over large**: This RFC adds two `logicalType` values, eight `logicalTypeOptions`, and one optional schema-level `spatialExtent` property.
- **Interoperability over readability**: The shape maps onto PostGIS, BigQuery, Snowflake, Databricks, DuckDB, Apache Sedona, GeoParquet, GeoArrow, and Apache Iceberg v3.
- **Non-breaking**: `geometry` and `geography` are new optional `logicalType` values. Existing contracts are unaffected.

## Design and examples

### Core concept

Geospatial data comes in two flavours:

- **`geometry`** — uses a flat-earth (Euclidean/planar) coordinate system. Coordinates are interpreted as points on a plane using straight-line arithmetic. Fast and suitable for local or projected coordinate systems (e.g., engineering drawings, city-scale maps).
- **`geography`** — uses a round-earth (geodetic/spherical or ellipsoidal) model. Coordinates are longitude/latitude on Earth's surface. Distance and area calculations account for the Earth's curvature. Preferred for global or cross-regional data.

When geospatial values are stored inside a generic physical column (`STRING`, `BINARY`, `JSON`) or exchanged between systems, the serialisation format can be declared via the optional `encoding` hint in `logicalTypeOptions`. Native spatial column types (such as PostGIS `geometry`, BigQuery `GEOGRAPHY`, Snowflake `GEOGRAPHY`, or Apache Iceberg v3 `geometry`/`geography`) manage wire and storage serialisation through drivers and SQL functions (`ST_AsText`, `ST_AsBinary`), and typically omit `encoding`:

| `encoding` value | Description                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| `wkb`            | Well-Known Binary — compact binary encoding defined by OGC. **Canonical** for GeoParquet 2.0 and Parquet native `GEOMETRY` / `GEOGRAPHY` (the only encoding they accept). |
| `wkt`            | Well-Known Text — human-readable string, e.g. `POINT (4.9 52.4)`                                             |
| `geojson`        | GeoJSON encoding (JSON object with `type` and `coordinates`)                                                   |
| `ewkt`           | Extended WKT — PostGIS extension that embeds the SRID in the string                                            |
| `ewkb`           | Extended WKB — PostGIS extension that embeds the SRID in binary form                                           |

`physicalType` carries the target system's native column type (e.g. `geometry` in PostGIS, `GEOGRAPHY` in BigQuery, `STRING` or `BINARY` when stored as text/bytes in Databricks). See the [Physical type mapping](#physical-type-mapping) section below.

### New `logicalType` values

| Value        | Description                                                                                          |
| ------------ | ---------------------------------------------------------------------------------------------------- |
| `geometry`   | A geometric shape in a flat-earth (planar/Euclidean) coordinate system, per ISO 19125-1.            |
| `geography`  | A geographic shape on a round-earth (geodetic) model, using longitude/latitude coordinates.          |

### `logicalTypeOptions` for `geometry` and `geography`

| Option       | Applies to            | Required | Type    | Description                                                                                                                                                                                                                                        |
| ------------ | --------------------- | -------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `subType`    | geometry, geography   | No       | string or array | The geometry subtype(s) per ISO 19125-1. Accepts a single string or an array of strings (e.g. `[Polygon, MultiPolygon]`) from `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`, `GeometryCollection`. Values are case-sensitive and written exactly as spelled in ISO 19125-1. When omitted, any subtype is accepted. |
| `crs`         | geometry, geography   | No       | string  | The Coordinate Reference System. Accepted forms: authority codes (e.g. `OGC:CRS84`, `EPSG:4326`) — **recommended**; OGC URN identifiers (e.g. `urn:ogc:def:crs:OGC::CRS84`); or an inline PROJJSON document (as a JSON string). No default: when omitted, the CRS is unspecified. Linters SHOULD warn when omitted, unless `encoding` is `ewkt` or `ewkb`, which embed it. `geography` MUST use a geographic CRS. When declared, it MUST agree with any CRS embedded in the data. `OGC:CRS84` is recommended for `(longitude, latitude)` data. |
| `dimensions` | geometry, geography   | No       | string  | Coordinate axes present: `XY`, `XYZ` (3D with elevation/altitude), `XYM` (2D with linear measure), or `XYZM`. No default: when omitted, dimensionality is unspecified (mixed or unknown). |
| `algorithm`   | geography only        | No       | string  | Optional hint for edge interpolation between vertices. One of `spherical` (great-circle arcs on a sphere), `vincenty`, `thomas`, `andoyer`, or `karney`. No default: when omitted, the interpolation is unspecified. MUST NOT be set on `geometry` (edges are always planar). |
| `encoding`    | geometry, geography   | No       | string  | Optional serialisation hint indicating how the geometry value is encoded when stored in a generic `physicalType` (`STRING`, `BINARY`, `JSON`) or during file interchange. One of `wkb` (canonical for GeoParquet 2.0 and Parquet native geospatial), `wkt`, `geojson`, `ewkt`, `ewkb`. When `physicalType` is a generic container, omitting `encoding` is permitted but validators SHOULD warn; `encoding` is never required for native spatial column types. |
| `bbox`        | geometry, geography   | No       | array   | Expected contractual spatial bounds in the column's own `crs`. Length MUST be 4, 6 or 8: `[xmin, ymin, xmax, ymax]` (XY); `[xmin, ymin, zmin, xmax, ymax, zmax]` (XYZ); `[xmin, ymin, zmin, mmin, xmax, ymax, zmax, mmax]` (XYZM). A 4-value box is valid for any `dimensions`; a box MUST NOT declare an axis absent from `dimensions`. Measure-only (XYM) bounds are not expressible. |
| `orientation` | geometry, geography   | No       | string  | Optional interoperability hint for polygon ring winding order (matching GeoParquet 2.0 and RFC 7946). Currently only `counterclockwise` is defined (exterior rings counterclockwise, interior rings clockwise). Recommended for `geography` with non-planar edges to avoid ambiguity around which side of a ring is "inside". |
| `epoch`       | geometry, geography   | No       | number  | Decimal year (e.g. `2021.47`) indicating the coordinate epoch for dynamic CRSs whose reference frames evolve over time. Optional; only meaningful when the `crs` is dynamic. |

Option values are case-sensitive and written exactly as shown in the table: `subType` uses ISO 19125-1 CamelCase (`Point`, `LineString`, …), `dimensions` is uppercase (`XY`, `XYZ`, `XYM`, `XYZM`), and `algorithm` and `encoding` are lowercase. Validators MUST match them exactly.

### Example 1: Minimal — a GPS coordinate column

```yaml
apiVersion: v3.3.0
kind: DataContract
id: vehicle-locations
name: Vehicle Locations

schema:
  - name: locations
    physicalName: vehicle_locations
    properties:
      - name: vehicle_id
        logicalType: string
        primaryKey: true
        required: true
      - name: location
        logicalType: geography
        physicalType: GEOGRAPHY
        required: true
        logicalTypeOptions:
          crs: OGC:CRS84
```

### Example 2: Structured — a cadastral parcel table with polygons

```yaml
apiVersion: v3.3.0
kind: DataContract
id: cadastral-parcels
name: Cadastral Parcels

schema:
  - name: parcels
    physicalName: cadastral_parcels
    description: "Land parcel boundaries in the Dutch national projection."
    properties:
      - name: parcel_id
        logicalType: string
        primaryKey: true
        required: true
      - name: municipality
        logicalType: string
        required: true
      - name: boundary
        logicalType: geometry
        physicalType: BINARY
        required: true
        description: "Parcel boundary polygon in the Dutch RD New projection."
        logicalTypeOptions:
          subType: [Polygon, MultiPolygon]
          crs: EPSG:28992
          dimensions: XY
          encoding: wkb
      - name: centroid
        logicalType: geometry
        physicalType: GEOMETRY
        logicalTypeOptions:
          subType: Point
          crs: EPSG:28992
          dimensions: XY
```

### Example 3: 3D trajectory with geography

```yaml
schema:
  - name: flights
    physicalName: flight_trajectories
    properties:
      - name: flight_id
        logicalType: string
        primaryKey: true
        required: true
      - name: trajectory
        logicalType: geography
        physicalType: BINARY
        required: true
        description: "Full 3D flight path (longitude, latitude, altitude in metres)."
        logicalTypeOptions:
          subType: LineString
          crs: OGC:CRS84
          dimensions: XYZ
          algorithm: vincenty
          encoding: wkb
```

### Physical type mapping

The `physicalType` field carries the target system's native column type, while `logicalType` declares the shape and semantics.

| Target system             | Typical `physicalType` value       |
| ------------------------- | ---------------------------------- |
| PostGIS (PostgreSQL)      | `geometry` / `geography`           |
| BigQuery                  | `GEOGRAPHY`                        |
| Snowflake                 | `GEOGRAPHY` / `GEOMETRY`           |
| Databricks / Delta Lake   | `GEOMETRY` / `GEOGRAPHY` (native / Iceberg v3), or `STRING` (WKT) / `BINARY` (WKB) |
| Apache Iceberg v3         | `geometry` / `geography`           |
| DuckDB (spatial ext.)     | `GEOMETRY`                         |
| Apache Sedona             | `geometry`                         |
| GeoParquet 2.0            | `GEOMETRY` / `GEOGRAPHY` (native Parquet logical types over `BYTE_ARRAY`, WKB) |
| Oracle Spatial            | `SDO_GEOMETRY`                     |
| SQL Server                | `geometry` / `geography`           |

### Coordinate Reference Systems

The `crs` option accepts several forms:

- **Authority codes** — e.g. `EPSG:4326`, `OGC:CRS84`. **Recommended.**
- **OGC URN identifiers** — e.g. `urn:ogc:def:crs:EPSG::4326`, `urn:ogc:def:crs:OGC::CRS84`.
- **Inline PROJJSON** — a full PROJJSON document as a JSON string, for CRSs that cannot be referenced by an authority code.

Parquet's `srid:<id>` and `projjson:<key>` CRS forms are **not** accepted in ODCS. A tool importing from Parquet MUST resolve them to an authority code, an OGC URN, or an inline PROJJSON document (see [Tool implementation](#tool-implementation)).

Common values:

| CRS name                                                 | Authority code (recommended) | OGC URN                        |
| -------------------------------------------------------- | ---------------------------- | ------------------------------ |
| WGS 84 (longitude/latitude, explicit lon/lat axis order) | `OGC:CRS84`                  | `urn:ogc:def:crs:OGC::CRS84`   |
| WGS 84 (latitude/longitude)                              | `EPSG:4326`                  | `urn:ogc:def:crs:EPSG::4326`   |
| WGS 84 / Pseudo-Mercator                                 | `EPSG:3857`                  | `urn:ogc:def:crs:EPSG::3857`   |
| Dutch RD New                                             | `EPSG:28992`                 | `urn:ogc:def:crs:EPSG::28992`  |
| UTM Zone 32N                                             | `EPSG:32632`                 | `urn:ogc:def:crs:EPSG::32632`  |

`EPSG:4326` and `OGC:CRS84` refer to the same datum (WGS 84); they differ in the conventional axis order (`EPSG:4326` is officially latitude/longitude, whereas `OGC:CRS84` is longitude/latitude). GeoJSON, GeoParquet 2.0, Apache Parquet native geospatial, and Apache Iceberg v3 use `OGC:CRS84` to make `(longitude, latitude)` axis order unambiguous.

`crs` is **optional** and has no default. Self-describing encodings (`ewkt`, `ewkb`, GML) carry their own CRS, and a column may mix CRSs. When `crs` is omitted, the CRS is unspecified; ODCS never assumes one.

Rules when `crs` is declared:

- `geography` MUST use a geographic CRS. This needs a CRS registry, so it is checked by CRS-aware validators, not by JSON Schema.
- It MUST agree with any CRS embedded in the data (`ewkt`/`ewkb` SRID, `geojson` which mandates `OGC:CRS84`). A mismatch is rejected.
- Axis order follows the CRS definition, unless the encoding or format mandates otherwise: GeoJSON, Parquet, GeoParquet and Iceberg always use `(x, y)`; GML follows the CRS axis order. Use `OGC:CRS84` whenever `(longitude, latitude)` is intended.

### Geometry subtypes (ISO 19125-1)

The `subType` option maps directly to the ISO 19125-1 Simple Features geometry hierarchy and accepts either a single subtype string or an array of allowed subtypes (e.g. `[Polygon, MultiPolygon]`):

| `subType` value      | Description                                         |
| -------------------- | --------------------------------------------------- |
| `Point`              | A single coordinate pair (or triplet for 3D)        |
| `LineString`         | An ordered sequence of points connected by lines    |
| `Polygon`            | A closed ring with optional interior rings (holes)  |
| `MultiPoint`         | A collection of points                              |
| `MultiLineString`    | A collection of line strings                        |
| `MultiPolygon`       | A collection of polygons                            |
| `GeometryCollection` | A heterogeneous collection of any geometry subtypes |

#### Mapping to GeoParquet 2.0 `geometry_types`

GeoParquet 2.0 expresses the set of subtypes present in a column as an array of strings under `geometry_types`, with dimension suffixes baked into each string (` Z`, ` M`, ` ZM`). ODCS keeps `subType` and `dimensions` as separate, orthogonal options: 3D data can be declared without enumerating every subtype, and `bbox` validation stays simple. ODCS keeps its own option names; tools map them to GeoParquet's (see [Tool implementation](#tool-implementation)). The structural mapping is:

| ODCS `subType` + `dimensions`               | GeoParquet 2.0 `geometry_types` entry |
| ------------------------------------------- | ------------------------------------- |
| `Point`, `dimensions: XY`                   | `Point`                               |
| `Point`, `dimensions: XYZ`                  | `Point Z`                             |
| `LineString`, `dimensions: XYM`             | `LineString M`                        |
| `Polygon`, `dimensions: XYZM`               | `Polygon ZM`                          |
| `[Polygon, MultiPolygon]`, `dimensions: XY` | `["Polygon", "MultiPolygon"]`         |

When `subType` or `dimensions` is omitted, the corresponding GeoParquet 2.0 form is an empty `geometry_types` array (unknown).

#### Mapping to GeoParquet 2.0 `edges`

ODCS calls the edge-interpolation hint `algorithm`; GeoParquet calls the corresponding field `edges`. ODCS keeps its name, and tools map the values:

| ODCS `algorithm` (geography) | GeoParquet `edges` |
| ---------------------------- | ------------------ |
| `spherical`                  | `spherical`        |
| `vincenty`                   | `vincenty`         |
| `thomas`                     | `thomas`           |
| `andoyer`                    | `andoyer`          |
| `karney`                     | `karney`           |

ODCS `algorithm` has no default. When it is omitted, a producer omits `edges` and the target applies its own default. For `geometry`, a producer writes `edges: planar` or omits the key.

### Spatial extent (bounding box)

A bounding box can be declared at two levels to document the **expected contractual spatial scope** and validate geospatial data — distinct from mutable observed file statistics (such as GeoParquet row-group `bbox` values updated on every write).

#### Column-level `bbox`

The `bbox` option in `logicalTypeOptions` records the expected spatial bounds of one column, in the column's own `crs`. Length is 4 (XY), 6 (XYZ) or 8 (XYZM), laid out as in the options table. Values outside the box indicate data quality issues.

```yaml
logicalTypeOptions:
  subType: Polygon
  crs: EPSG:28992
  bbox: [12621, 306846, 278026, 619256]   # Netherlands in RD New (EPSG:28992)
```

When a dataset contains multiple spatial columns, each column carries its own `bbox`, which makes the per-column extent precise and unambiguous.

#### Table-level `spatialExtent`

A `spatialExtent` block at the schema (table) level captures the combined geographic footprint of the entire dataset for catalog discovery and cross-projection validation, aligned with ISO 19115 (`EX_GeographicBoundingBox`). To enable uniform indexing across datasets and catch misprojected data or swapped latitude/longitude coordinates, `spatialExtent` SHOULD be expressed in a normalized geographic CRS (`OGC:CRS84`, which is the default when `spatialExtent.crs` is omitted):

```yaml
schema:
  - name: parcels
    physicalName: cadastral_parcels
    spatialExtent:
      crs: OGC:CRS84
      bbox: [3.31, 50.75, 7.23, 53.55]          # Netherlands in WGS 84 (lon, lat)
    properties:
      - name: boundary
        logicalType: geometry
        logicalTypeOptions:
          subType: Polygon
          crs: EPSG:28992
          bbox: [12621, 306846, 278026, 619256] # Expected bounds in column's own CRS
```

### Relationship to existing types

`geometry` and `geography` are not modelled as `string` or `binary` because:

- A string column gives no hint that the value encodes spatial data, its subtype, or its CRS.
- The binary / WKB encoding carries no standard metadata channel for CRS or subtype.
- Native geospatial types in target systems (PostGIS, BigQuery, Snowflake, Iceberg) are distinct from generic strings and binaries; the logical type should reflect that.

`physicalType` continues to carry the target-system column syntax, keeping the logical/physical separation consistent with the rest of ODCS. The serialisation format (WKT, WKB, etc.) is expressed via `logicalTypeOptions.encoding` because it describes how the geometry value is encoded, not which storage system holds it.

## Tool implementation

ODCS is the lingua franca: a contract states geospatial types in ODCS terms, and tools convert between ODCS and the target format on import and export. The rules below are the tools' responsibility, not additional ODCS fields.

### Import: Parquet, GeoParquet or Iceberg → ODCS

- **CRS**: Parquet also accepts `srid:<id>` and `projjson:<key>`. ODCS does not; an importer MUST resolve either form to an authority code, an OGC URN, or an inline PROJJSON document.
- **CRS default**: when the source omits `crs`, Parquet and GeoParquet define it as `OGC:CRS84`; the importer SHOULD write that explicitly.
- **`geometry_types`**: split each entry into `subType` and `dimensions` — `Point Z` becomes `subType: Point` and `dimensions: XYZ`. An empty `geometry_types` becomes an omitted `subType` and `dimensions`.
- **`edges`**: map to `algorithm` for `geography`. `planar` has no ODCS equivalent; omit `algorithm`, or import the column as `geometry`.
- **`encoding`**: WKB becomes `encoding: wkb`.
- **`bbox`**: copy XY, XYZ and XYZM boxes. Drop M-only bounds.
- **`orientation`**: copy `counterclockwise`.

### Export: ODCS → Parquet, GeoParquet or Iceberg

- **CRS**: GeoParquet metadata accepts inline PROJJSON or `null`, never an authority code. A tool MUST expand authority codes and OGC URNs to PROJJSON for that metadata; the Parquet logical type may keep an authority code.
- **`subType` → `geometry_types`**: write the set actually present in the data, which may be a subset of the allowed `subType`, and append ` Z`, ` M` or ` ZM` from `dimensions`. When `dimensions` is omitted, write an empty array (unknown).
- **`algorithm` → `edges`**: the lowercase ODCS values map one-to-one; when omitted, omit `edges`; for `geometry`, write `planar` or omit the key.
- **`encoding`**: only `wkb` maps to GeoParquet's required `encoding`; every other ODCS value MUST be transcoded to WKB for a native Parquet or GeoParquet column.
- **`bbox`**: write the 4, 6 or 8 value box as is.
- **`epoch`**: carry it in the target's metadata where the target supports a coordinate epoch; otherwise document it outside the format.
- **Defaults**: when ODCS `crs` is omitted, write `null` (unknown) in GeoParquet metadata; never rely on the target's `OGC:CRS84` default.

### Validation tiers

| Tier | Checks |
| ---- | ------ |
| ODCS JSON Schema (v3.3.0) | Option casing and enums; `algorithm` rejected on `geometry`; `srid:` and `projjson:` rejected in `crs`; `bbox` length 4/6/8 and compatible with `dimensions`; `encoding: geojson` with a `crs` other than `OGC:CRS84`. |
| Contract linters and semantic validators (CI, catalogs, datacontract-cli) | Warning when `crs` is omitted (unless `ewkt`/`ewkb`); warning when `encoding` is omitted on a generic physical type; `geography` uses a geographic CRS (CRS registry lookup). |
| Runtime data and DQ validators (OORS, pipelines) | `ewkt`/`ewkb` SRID matches `crs`; WKB dimensionality matches `dimensions` and `subType`; values within `bbox` and `spatialExtent`. |

### Open tool issues

- Resolve Parquet `srid:` and `projjson:` CRS forms to an ODCS-accepted form.
- Split `geometry_types` into `subType` plus `dimensions`.
- Map `edges` to `algorithm`, including the `planar` case.
- Expand authority codes and OGC URNs to PROJJSON for GeoParquet metadata.
- Convert casing: ODCS uses lowercase `algorithm` and `encoding`, Parquet uses uppercase algorithm values, GeoParquet uses lowercase `edges`.
- Transcode non-WKB `encoding` values to WKB.

## Alternatives

### Alternative A: `logicalType: binary` for WKB columns (rejected)

The original issue request was to add `logicalType: binary` so that WKB-encoded geospatial data could be distinguished from plain strings.

**Rejected because**: a bare binary type does not communicate that the data is geospatial, what geometry subtype it contains, or which CRS applies. Consumers would still need out-of-band documentation to interpret the column. A dedicated `geometry` / `geography` pair is more expressive and directly interoperable with target system types.

### Alternative B: Single `geometry` type with a `model` option (rejected)

Collapse `geometry` and `geography` into one type, using a `model: flat | spherical` option to distinguish them.

**Rejected because**: `geometry` and `geography` are separate, named types in every major system surveyed (PostGIS, BigQuery, Snowflake, Iceberg v3). Merging them into one logical type would require contract readers to inspect `logicalTypeOptions` to understand a fundamental semantic difference. Keeping them separate mirrors the ecosystem and avoids ambiguity.

### Alternative C: Rely on `customProperties` (rejected)

Keep ODCS silent about geospatial types and let tools namespace CRS and subtype information under `customProperties`.

**Rejected because**: geospatial columns are a common and stable feature of the data landscape. Leaving them outside the standard forces every tool to invent its own conventions, which defeats the interoperability goal ODCS exists to serve.

### Alternative D: Proliferate per-subtype logical types (rejected)

Add dedicated logical types for each geometry variant: `logicalType: point`, `logicalType: polygon`, etc.

**Rejected because**: Apache Iceberg v3, GeoArrow, and GeoParquet all settled on two top-level types (`geometry` / `geography`) with the subtype as a secondary property. Following this precedent avoids type proliferation and keeps the standard small.

## Decision

> The decision made by the TSC.

TBD.

## Consequences

- **Non-breaking**: `geometry` and `geography` are new optional `logicalType` values; no existing contract is affected.
- **Interoperable**: Maps cleanly onto PostGIS, BigQuery, Snowflake, Databricks/Iceberg v3, DuckDB, GeoParquet, and GeoArrow.
- **Composable with other RFCs**: Works with [RFC-0034](0034-measures-and-dimensions.md) (geospatial columns can coexist with measures and dimensions) and [RFC-0041](0041-synonyms.md) (synonyms on geospatial columns aid discovery).
- **Validator impact**: see [Validation tiers](#validation-tiers). `crs` and `encoding` are never required by the schema; their absence is a linter warning. Validators MUST NOT require `encoding` for native spatial column types.
- **Silent on physical layout**: ODCS does not restrict nested or repeated geometry columns, or primary-key and unique use. Those constraints belong to target-format tools.
- **Binary support**: The original issue request for a binary logical type is addressed by combining `logicalType: geometry` (or `geography`) with `logicalTypeOptions.encoding: wkb`.

## Appendix A: Resolved open questions

| # | Question | Outcome |
| - | -------- | ------- |
| 1 | `crs` enforcement | Optional, no default; linter warning when omitted. |
| 2 | Geography CRS | Geographic CRS required; CRS-aware validators check it. |
| 3 | `algorithm` | Optional, no default; rejected on `geometry`. |
| 4 | `dimensions` | Kept separate from `subType`; no default. |
| 5 | `bbox` | Length 4, 6 or 8; XYM dropped; compatible with `dimensions`. |
| 6 | Embedded CRS | Must agree with declared `crs`. |
| 7 | Physical constraints | ODCS stays silent. |
| 8 | Axis order | Follows the CRS, unless the encoding or format mandates `(x, y)`. |

Raised by Sander Bylemans' GIS colleague and still open: measures exist only in OGC Simple Features and not in every format (e.g. GML), so `dimensions` and `subType` can disagree. Tier 3 covers WKB; other formats are left to their tools.

## Changelog

**2026-12-14**

- Open questions resolved after review by Sander Bylemans and Andy Petrella (Appendix A).
- `crs` optional with no default; `geography` requires a geographic CRS; declared `crs` must agree with embedded CRS.
- `algorithm` and `dimensions` have no default; `algorithm` rejected on `geometry`.
- `bbox` length 4, 6 or 8; XYM bounds dropped.
- Axis-order rule added; ODCS silent on Parquet and Iceberg physical constraints.
- Validation tiers added; tool import/export rules updated.

**2026-12-09**

- Champion: Andy Petrella.
- Authors: Andy Petrella and Jean-Georges Perrin added.
- Working-group Slack channel linked.
- Target release set to ODCS v3.3.0; examples updated from v3.2.0.
- Option values declared case-sensitive: ISO 19125-1 CamelCase `subType`, uppercase `dimensions`, lowercase `algorithm` and `encoding`.
- `encoding` for generic physical containers documented as a warning, not a requirement.
- ODCS keeps `subType` and `algorithm`; the GeoParquet `geometry_types` and `edges` mappings are documented.
- CRS accepts authority codes, OGC URNs and inline PROJJSON only; Parquet `srid:` and `projjson:` forms are delegated to tools.
- New “Tool implementation” section covering import/export conversion and open tool issues.

## References

- [ISO 19125-1: Geographic information — Simple feature access — Part 1: Common architecture](https://www.iso.org/standard/40114.html)
- [OGC 07-092r3: Definition identifier URNs in OGC namespace](https://docs.ogc.org/is/07-092r3/07-092r3.html) — specifies the `urn:ogc:def:crs:EPSG::*` URN format
- [Apache Iceberg v3 spec — geometry and geography types](https://iceberg.apache.org/spec/#primitive-types)
- [GeoParquet 2.0 specification (v2.0.0-rc.1)](https://geoparquet.org/releases/v2.0.0-rc.1/)
- [Apache Parquet native geospatial logical types (`GEOMETRY`, `GEOGRAPHY`)](https://github.com/apache/parquet-format/blob/master/Geospatial.md)
- [GeoArrow specification](https://geoarrow.org/)
- [PostGIS geometry/geography reference](https://postgis.net/docs/manual-3.5/using_postgis_dbmanagement.html#PostGIS_GeographyVSGeometry)
- [Snowflake GEOGRAPHY data type](https://docs.snowflake.com/en/sql-reference/data-types-geospatial)
- [BigQuery GEOGRAPHY type](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-types#geography_type)
- [RFC-0002 Data Types](approved/odcs-v3.0.0/0002-types.md) — ODCS logical/physical types foundation
- [RFC-0017 New Date Types](approved/odcs-v3.1.0/0017-new-date-types.md) — precedent for adding new logical types with `logicalTypeOptions`
- [RFC-0042 Vector Type](0042-vector-type.md) — precedent for a rich `logicalTypeOptions` structure alongside a new `logicalType`
