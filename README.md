# 🧩 Microsoft Fabric Projects

A collection of end-to-end data engineering projects built on **Microsoft Fabric**, covering both **batch** and **real-time streaming** data pipelines — from raw ingestion all the way to interactive dashboards.

| Project | Type | Data Source | Fabric Components | Dashboard |
|---|---|---|---|---|
| [🌍 Batch Processing Earthquakes](./Batch%20Processing%20Earthquakes) | Batch (Medallion Architecture) | USGS Earthquake API | Data Factory, Notebooks (PySpark), Lakehouse, SQL Analytics Endpoint | Power BI |
| [🚲 Stream Processing Bikes](./Stream%20Processing%20Bikes) | Real-Time Streaming | London Bike-Share (Santander Cycles) feed | Eventstream, Eventhouse, KQL Database | Real-Time Dashboard + Power BI |

---

## 📌 Projects Overview

### 🌍 Batch Processing Earthquakes
Ingests worldwide earthquake event data from the USGS public API and processes it through a **Bronze → Silver → Gold** medallion architecture using Fabric Notebooks and Lakehouse, enriching each event with country code and a significance classification, then visualizing it in Power BI.

📄 [Read the full project README](./Batch%20Processing%20Earthquakes/README.md)

### 🚲 Stream Processing Bikes
Streams live London bike-share station data (bike/dock availability per station) through **Eventstream** into an **Eventhouse (KQL Database)**, where it's queried in near real-time with **KQL** to power a live monitoring dashboard and a Power BI report.

📄 [Read the full project README](./Stream%20Processing%20Bikes/README.md)

---

## 🧰 Tech Stack

- **Microsoft Fabric**: Data Factory pipelines, Notebooks (PySpark), Lakehouse, Eventstream, Eventhouse
- **Languages**: Python (PySpark), KQL (Kusto Query Language)
- **Visualization**: Power BI, Fabric Real-Time Dashboards

---

## 📁 Repository Structure

```
.
├── Batch Processing Earthquakes/
│   ├── README.md
│   ├── 01 Worldwide Earthquake Events API - Bronze Layer Processing.ipynb
│   ├── 02 Worldwide Earthquake Events API - Silver Layer Processing.ipynb
│   ├── 03 Worldwide Earthquake Events API - Gold Layer Processing.ipynb
│   ├── Architecture.png
│   ├── Dashboard/
│   │   ├── Earthquakes.pbix
│   │   └── Earthquakes.png
│   └── Pipeline execution screenshots/
│       ├── Lakehouse.png
│       ├── Pipline Running.png
│       └── SQL Endpoint.png
│
└── Stream Processing Bikes/
    ├── README.md
    ├── KQL Queries.txt
    ├── Architecture.png
    ├── Dashboards/
    │   ├── Bike Report.png
    │   ├── Real time dashboard1.png
    │   └── Real time dashboard2.png
    └── Pipeline execution screenshots/
        ├── Event House.png
        ├── Event Stream.png
        ├── KQL Database.png
        ├── KQL Queries Running.png
        └── Project Overview.png
```

---

## 📄 License

These projects are for educational/portfolio purposes.
