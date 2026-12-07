---
language:
- en
- license: cc0-1.0

tags:
- 1dglg
- globe-coords
- geospatial
- alignment
- location-data
- hilbert-curve
- parquet
- ai-ready
- globe-grid
- global
- elevation
pretty_name: 1D Globe Location Grid (1D-GLG)
---

# 1D Globe Location Grid (1D-GLG)


**1D Globe Location Grid (1D-GLG)** is an open, AI-ready spatial foundation grid designed to replace legacy map projections, zoom levels, and heavy GIS APIs with one canonical 1-dimensional integer index per physical location point on a globe.

Built for modern data pipelines (DuckDB, Polars) and autonomous AI agents, 1D-GLG turns the entire globe into a uniform, distortion-free point grid stored in cloud-native **Parquet** files. Anyone can download the reference grid and join their own datasets.

---

## Why 1D-GLG?

* **No Map Projections or Zoom Levels:** 1D-GLG uses an equidistant point distribution anchored at the equator and scaled consistently toward the poles.
* **1D Hilbert-Curve Indexing:** Every point on Earth is mapped onto a 1D space-filling Hilbert curve. 
* **Zero Floating-Point Drift:** Calculating spatial indexes across different machines introduces rounding errors on boundaries. 1D-GLG provides **pre-computed, canonical Parquet reference grids** so every dataset joins 100% deterministically on the exact same 1D ID.
* **Binary Resolution Scaling :** Grid resolutions double cleanly (`1e3`, `2e3`, `4e3`, ...).
* **Spatial Alignment :** Super fast and easy.  

---

## Available Resolutions & Files
Each basegrid has it's own dataset : 1,2,4, .....

Each set is named after the number of equidistant anchor points along the equator (N), resulting in ≈ N²/π total points across the globe:

| Set | Equator Points (N) | Approx. Spacing | Total Globe Points | 
| :--- | :--- | :--- | :--- | 
| `1e3` | 1 000 | ~40 km | ~318k  |
| `2e3` | 2 000 | ~20 km | ~1.27M |
| `4e3` | 4 000 | ~10 km | ~5.09M |

** Files **

ele1e3 : ele is the average from 30 metres grid in **DECIMETRES**

nom1e3 : district, city, county, state, country, cc=countrycode  

---

## Quickstart

Query the Parquet files directly from Hugging Face using **DuckDB** or **Python**:

### 1. Query directly with DuckDB (SQL)
```sql
INSTALL httpfs;
LOAD httpfs;

-- Find id :

SELECT id
FROM 'hf://datasets/rsvb/1/1e3.parquet'
ORDER BY
    POW(lat - <search_lat>, 2) +
    POW(
        (180.0 - ABS(ABS(lon - <search_lon>) - 180.0)) * COS(RADIANS(<search_lat>)),
        2
    ) ASC
LIMIT 1;


-- Find elevation :
SELECT
  ele
  , city
FROM
  'hf://datasets/rsvb/1/ele1e3.parquet' e
JOIN
  'hf://datasets/rsvb/1/nom1e3.parquet' n
ON
  e.id = n.id
WHERE
  state = 'Emilia-Romagna';
```

### 2. Load and Join in Python (Polars / Pandas)
```python
import polars as pl

# Load the canonical reference grid
grid = pl.read_parquet("datasets/rsvb/1/1e3.parquet")

# Example: Join your own dataset using the canonical 1D Hilbert ID
# combined = grid.join(my_sensor_data, on="id", how="inner")
print(grid.head())
```

---

## Schema Specification

* `id` (`int64`): Unique, deterministic 1D Hilbert-curve identifier for the anchor point. 
* `tat` (`uint32`): Canonical tatitude of the anchor point .
* `ton` (`uint32`): Canonical tongitude of the anchor point.
* `lat` (`decimal`): Canonical latitude of the anchor point (WGS84).
* `lon` (`decimal`): Canonical longitude of the anchor point (WGS84).

---

## Contributing & Extending

1D-GLG is designed as an open, decentralized backbone for physical-world data. To publish your own layer (weather, demographics, infrastructure, sensors):
1. Snap your coordinates to the nearest canonical `id` from the official reference Parquet.
2. Publish your dataset as a Parquet file keyed by `id`.
3. Anyone can now join your data with the global 1D-GLG ecosystem in a single SQL `JOIN`.
