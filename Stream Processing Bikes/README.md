# 🚲 Stream Processing Bikes — Microsoft Fabric

A real-time streaming pipeline that ingests **live London bike-share station data** (bike & empty-dock availability per station, e.g. Santander Cycles) and processes it with **Eventstream** and **Eventhouse (KQL Database)** in Microsoft Fabric, powering a **real-time dashboard** and a **Power BI report**.

![Architecture](Architecture.png)

---

## 🏗️ Architecture & Data Flow

```
Live Bike-Share Data Source
        │
        ▼
Eventstream  →  ingests & routes the streaming events
        │
        ▼
Eventhouse (KQL Database)
        ├── Bikestream   → raw streaming records (as they arrive)
        └── Bike_Table   → materialized table used for point-in-time / historical KQL analysis
        │
        ▼
KQL Queries  →  Real-Time Dashboard  +  Power BI Report
```

Each station record includes fields such as `BikepointID`, `Street`, `Neighbourhood`, `Latitude`, `Longitude`, `No_Bikes`, `No_Empty_Docks`, and event timestamps (`EnqueuedTime` / `current_time`).

---

## 🔧 Fabric Components

| Component | Role |
|---|---|
| **Eventstream** | Ingests the live bike-station feed and streams it into the Eventhouse |
| **Eventhouse / KQL Database** | Stores streaming data in `Bikestream` (live stream) and `Bike_Table` (queryable table) |
| **KQL (Kusto Query Language)** | Powers all real-time analytics — occupancy rates, totals, alerts, trends |
| **Real-Time Dashboard** | Fabric-native live dashboard built directly on top of KQL queries |
| **Power BI** | Additional reporting layer (`Bike Report`) |

---

## 📜 KQL Analysis

All exploration and analytics queries are in [`KQL Queries.txt`](./KQL%20Queries.txt). Highlights include:

- **Data exploration**: sampling records (`take`), row counts (`count`) on both `Bikestream` and `Bike_Table`.
- **Ingestion monitoring**: ingestions per hour using `ingestion_time()`.
- **Per-neighbourhood analysis**: total bikes vs. empty docks, occupancy rate (%) per neighbourhood, ranked with `render columnchart` / `render piechart`.
- **Per-station analysis**: latest bike/dock counts per `BikepointID` using `arg_max`, top 10 stations by occupancy.
- **Time-series trends**: total bikes over time and average bikes per neighbourhood, binned every 5 minutes, rendered as `timechart`.
- **Alerting logic**: flags stations with `No_Bikes <= 2` as 🟡 *Needs Attention* or 🔴 *Empty*, useful for rebalancing decisions.
- **Filtered views**: e.g. bike distribution across specific neighbourhoods (Chelsea, Bankside, Victoria, Olympia).

---

## 📊 Dashboards

**Real-Time Dashboard**

![Real Time Dashboard 1](Dashboards/Real%20time%20dashboard1.png)
![Real Time Dashboard 2](Dashboards/Real%20time%20dashboard2.png)

**Power BI Report**

![Bike Report](Dashboards/Bike%20Report.png)

---

## 🖼️ Pipeline Execution Screenshots

| Step | Screenshot |
|---|---|
| Project / solution overview | `Pipeline execution screenshots/Project Overview.png` |
| Eventstream configuration | `Pipeline execution screenshots/Event Stream.png` |
| Eventhouse | `Pipeline execution screenshots/Event House.png` |
| KQL Database & tables | `Pipeline execution screenshots/KQL Database.png` |
| KQL queries running | `Pipeline execution screenshots/KQL Queries Running.png` |

---

## ⚙️ How to Reproduce

1. Create an **Eventhouse** in your Fabric workspace, and inside it a **KQL Database**.
2. Create an **Eventstream** that connects to the live bike-share data source and routes events into the KQL Database (populating `Bikestream` / `Bike_Table`).
3. Open the KQL Database's query editor and run the queries from [`KQL Queries.txt`](./KQL%20Queries.txt) to explore the data.
4. Build a **Real-Time Dashboard** in Fabric on top of the KQL queries (occupancy rate, totals, alerts, time-series).
5. Optionally, connect **Power BI** to the KQL Database for the `Bike Report`.

---

## 📄 License

This project is for educational/portfolio purposes.
