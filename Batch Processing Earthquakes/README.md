# 🌍 Batch Processing Earthquakes — Microsoft Fabric

A batch data engineering pipeline that ingests **worldwide earthquake event data** from the public **USGS Earthquake API**, processes it through a **Bronze → Silver → Gold** medallion architecture in a Fabric **Lakehouse**, and visualizes the results in **Power BI**.

![Architecture](Architecture.png)

---

## 🏗️ Architecture & Data Flow

```
Data Factory Pipeline (start_date / end_date parameters)
        │
        ▼
🥉 Bronze Notebook  →  Calls USGS Earthquake API → saves raw GeoJSON to Lakehouse Files
        │
        ▼
🥈 Silver Notebook  →  Reads raw JSON → flattens & cleans fields → writes to `earthquake_events_silver` table
        │
        ▼
🥇 Gold Notebook    →  Reads silver table → enriches with country code (reverse geocoding)
                        + significance classification → writes to `earthquake_events_gold` table
        │
        ▼
SQL Analytics Endpoint  →  Power BI Dashboard
```

The whole pipeline is orchestrated by a **Data Factory pipeline** in Fabric that passes a date range (`start_date`, `end_date`) into each notebook, allowing incremental daily/periodic runs.

---

## 🥉 Bronze Layer — Raw Ingestion
**Notebook:** `01 Worldwide Earthquake Events API - Bronze Layer Processing.ipynb`

- Calls the USGS Earthquake API (`/fdsnws/event/1/query`) for the given `start_date` → `end_date` window, requesting GeoJSON format.
- Saves the raw API response (the `features` array) as a JSON file directly into the Lakehouse `Files/` area: `{start_date}_earthquake_data.json`.

## 🥈 Silver Layer — Cleaning & Structuring
**Notebook:** `02 Worldwide Earthquake Events API - Silver Layer Processing.ipynb`

- Reads the raw JSON file from the Lakehouse into a Spark DataFrame.
- Flattens nested `geometry`/`properties` fields into clean, typed columns:
  `id`, `longitude`, `latitude`, `elevation`, `title`, `place_description`, `sig`, `mag`, `magType`, `time`, `updated`.
- Converts `time` and `updated` from epoch milliseconds into proper `Timestamp` types.
- Appends the cleaned records to the **`earthquake_events_silver`** Lakehouse table.

## 🥇 Gold Layer — Enrichment & Business Logic
**Notebook:** `03 Worldwide Earthquake Events API - Gold Layer Processing.ipynb`

- Reads new records from `earthquake_events_silver` (filtered by `start_date`).
- Uses **reverse geocoding** (`reverse_geocoder` library) to derive the **`country_code`** from each event's latitude/longitude.
- Adds a **`sig_class`** (significance classification) column:
  - `sig < 100` → **Low**
  - `100 ≤ sig < 500` → **Moderate**
  - `sig ≥ 500` → **High**
- Appends the enriched records to the **`earthquake_events_gold`** Lakehouse table.

> ℹ️ The `reverse_geocoder` Python library must be installed in the Fabric Spark environment for the Gold notebook to run.

---

## 📊 Reporting

The Gold table is exposed through the Lakehouse's **SQL Analytics Endpoint**, which Power BI connects to directly for reporting.

**Dashboard:** `Dashboard/Earthquakes.pbix`

![Earthquakes Dashboard](Dashboard/Earthquakes.png)

---

## 🖼️ Pipeline Execution Screenshots

| Step | Screenshot |
|---|---|
| Data Factory pipeline run | `Pipeline execution screenshots/Pipline Running.png` |
| Lakehouse tables (bronze/silver/gold) | `Pipeline execution screenshots/Lakehouse.png` |
| SQL Analytics Endpoint | `Pipeline execution screenshots/SQL Endpoint.png` |

---

## ⚙️ How to Reproduce

1. Create a **Lakehouse** in a Fabric workspace.
2. Import the three notebooks and attach them to the Lakehouse.
3. Create a **Data Factory pipeline** that runs the notebooks in order (Bronze → Silver → Gold), passing `start_date` and `end_date` parameters into the Bronze notebook (and onward as needed).
4. Install `reverse_geocoder` in the Fabric environment used by the Gold notebook.
5. Trigger the pipeline (on demand or on a schedule) to backfill/ingest earthquake events.
6. Connect Power BI to the Lakehouse's **SQL Analytics Endpoint** and build/refresh the report, or open `Dashboard/Earthquakes.pbix` directly.

---

## 📄 License

This project is for educational/portfolio purposes.
