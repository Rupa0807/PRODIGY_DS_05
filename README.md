# Task-05: US Traffic Accident Data Analysis

Internship project for **ProDigy Infotech** focused on exploratory data analysis (EDA) and visualization of US traffic accident records (`US_Accidents_March23.csv`) to uncover patterns across data sources, severity levels, urban hotspots, and weekly timing.
<br>Dataset : https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents
## Project Overview

This notebook-driven EDA study processes **7,728,394 rows** and **46 columns** (~3.6 GB in memory) from the Kaggle US Accidents dataset to audit data quality, compare reporting feeds, rank high-volume cities for Severity 2 incidents, and measure weekday-versus-weekend accident volume.

## Dataset EDA

| EDA Dimension | What Was Checked / Observed |
| :--- | :--- |
| **Scale & Coverage** | `7,728,394` accident records across `13,679` unique cities, with core timestamps (`Start_Time`, `End_Time`), coordinates (`Start_Lat`, `Start_Lng`), `Source`, and `Severity` (`1`–`4`). |
| **Schema & Sampling** | Inspected column types via `df.info()`, dataset shape, and a 10-row sample to confirm field layout before aggregations. |
| **Missingness Audit** | Ran `df.isna().sum()` and flagged heavy gaps in optional/secondary columns—notably `End_Lat`/`End_Lng`, `Precipitation(in)`, and `Wind_Chill(F)`. |
| **Target & Source Splits** | Quantified reporting volume by `Source` (`Source1`: `4,325,632`; `Source2`: `3,305,373`; `Source3`: `97,389`) and reviewed severity distribution. |

## Workflow Visualization

```text
  [US_Accidents_March23.csv]
       |  (7.73M rows x 46 cols, pandas + datetime parsing)
       v
  [Data Quality & EDA]
       |-- df.info(), shape, head(10)
       |-- df.isna().sum()  --->  Flag sparse cols (End_Lat/Lng, Precipitation, Wind_Chill)
       |-- Unique cities (13,679) & Source/Severity counts
       |
       +--------------------------+--------------------------+
       |                          |                          |
       v                          v                          v
  [Source x Severity]        [Severity 2 Cities]        [Feature Engineering]
  Grouped bar chart          Top 8 metro ranking        date, hour, day (DOW)
  (matplotlib/seaborn)       Bar visualization          Weekly count chart
```

## What Was Done

* **Ingestion & date parsing:** Loaded `US_Accidents_March23.csv` into pandas while parsing `Start_Time` and `End_Time` as datetimes.
* **Data quality audit:** Inspected schema (`df.info()`), shape, a 10-row sample, and missing-value counts (`df.isna().sum()`).
* **Source & severity profiling:** Counted unique cities (`13,679`), broke down records by `Source` and `Severity` (`1`–`4`), and plotted **Accident Severity by Source**.
* **City-level hotspot analysis:** Filtered to **Severity 2** records, ranked the top 8 cities, and plotted **Top Cities with high accident count**.
* **Temporal feature engineering:** Derived `date`, `hour`, and `day` (day of week) from `Start_Time`, aggregated daily totals, and plotted **Accidents by Day of Week**.

## Key Insights

* **Reporting feed concentration:** `Source1` (`4,325,632`) and `Source2` (`3,305,373`) dominate ingestion compared with `Source3` (`97,389`), so cross-source comparisons benefit from weighting or stratification.
* **Metro clustering in Severity 2:** High-count incidents concentrate in major urban hubs—**Miami** (`169,909`), **Houston** (`138,459`), **Charlotte** (`128,228`), **Los Angeles** (`120,368`), **Orlando** (`101,873`), **Dallas** (`95,721`), **Austin** (`87,613`), and **Raleigh** (`76,477`).
* **Weekday-to-weekend rhythm:** Activity peaks on **Friday** (`1,366,499` records) and reaches its trough on **Sunday** (`562,744`), pointing to commuter and freight exposure rather than purely leisure driving.
* **Column readiness gaps:** Core location, source, and start-time fields support baseline EDA, whereas missingness in weather and endpoint fields limits unadjusted modeling.

## Tools & Stack

* **Python (Jupyter Notebook)** for interactive analysis and reproducible cells.
* **pandas & numpy** for large-scale tabular loading, datetime extraction, missingness checks, and group aggregations.
* **matplotlib & seaborn** for categorical, ranked-city, and day-of-week bar visualizations.

