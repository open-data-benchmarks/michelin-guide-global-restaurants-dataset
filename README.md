# Michelin Guide Global Restaurants & Awards Dataset

> Global Michelin-starred and Bib Gourmand restaurants with locations, cuisines, price tiers, and coordinates — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-19,807-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`19,807` total rows, `6.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/michelin-guide-global-restaurants-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `michelin_my_maps.parquet` | 19,807 | 6.31 MB | [Download Parquet](https://github.com/open-data-benchmarks/michelin-guide-global-restauran |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `michelin_my_maps.parquet` | 19,807 | 6.31 MB | Name, Address, Location, Price, Cuisine |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/michelin-guide-global-restaurants-dataset/releases/download/v2026.12/michelin_my_maps.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("michelin_my_maps.parquet")
```

## Schema Preview (`michelin_my_maps.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Name` | `VARCHAR` |
| `Address` | `VARCHAR` |
| `Location` | `VARCHAR` |
| `Price` | `VARCHAR` |
| `Cuisine` | `VARCHAR` |
| `Longitude` | `VARCHAR` |
| `Latitude` | `VARCHAR` |
| `PhoneNumber` | `VARCHAR` |
| `Url` | `VARCHAR` |
| `WebsiteUrl` | `VARCHAR` |
| `Award` | `VARCHAR` |
| `GreenStar` | `VARCHAR` |
| `FacilitiesAndServices` | `VARCHAR` |
| `Description` | `VARCHAR` |
| `column14` | `VARCHAR` |
| `column15` | `VARCHAR` |
| `column16` | `VARCHAR` |
| `column17` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-micheln-d&utm_source=github&utm_medium=dataset&utm_campaign=michelin-guide-global-restaurants-dataset) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset ngshiheng/michelin-guide-restaurants-2021 and original public platform records) and enriched with reproducible refresh tooling._
