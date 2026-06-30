# Amazon_Prime_Video_Analysis
An end-to-end Amazon Prime Video analytics project using Databricks, PySpark, and the Medallion Architecture (Bronze, Silver, Gold). Built scalable ETL pipelines, cleaned and transformed data, created analytics-ready datasets, and developed an interactive Power BI dashboard to generate actionable business insights.


# 🎬 Amazon Prime Video Analytics using Databricks, PySpark & Power BI

## 📌 Project Overview

This project analyzes the Amazon Prime Video dataset using a modern data engineering and analytics pipeline. The data is processed through the **Medallion Architecture (Bronze → Silver → Gold)** in **Databricks** with **PySpark**, followed by interactive dashboard creation in **Power BI**.

The objective is to transform raw streaming platform data into clean, analytics-ready datasets and generate meaningful business insights about content distribution, ratings, genres, countries, release trends, and audience preferences.

---

## 🚀 Project Workflow

### 🥉 Bronze Layer

* Loaded raw Amazon Prime Video dataset into Databricks.
* Performed initial data ingestion.
* Preserved raw data without transformations.
* Stored data in Delta format.

### 🥈 Silver Layer

* Cleaned missing and duplicate values.
* Standardized column names and data formats.
* Converted date fields.
* Handled null values.
* Performed feature engineering.
* Improved data quality for analytics.

### 🥇 Gold Layer

* Created analytics-ready tables.
* Generated business KPIs.
* Aggregated data for reporting.
* Optimized datasets for Power BI visualization.

---

## 📊 Dashboard Insights

The Power BI dashboard provides insights including:

* Total Movies and TV Shows
* Content Distribution by Type
* Ratings Distribution
* Top Genres
* Country-wise Content Production
* Release Year Trends
* Content Added Over Time
* Duration Analysis
* Popular Directors
* Genre Popularity
* Interactive Filters and Slicers

---

## 🛠️ Technologies Used

* Python
* PySpark
* Apache Spark
* Databricks Community Edition
* Delta Lake
* SQL
* Power BI
* Git & GitHub

---

## 📁 Project Structure

```text
Amazon-Prime-Video-Analysis/
│
├── Bronze/
│   └── Raw Data Ingestion Notebook
│
├── Silver/
│   └── Data Cleaning & Transformation Notebook
│
├── Gold/
│   └── Analytics & Feature Engineering Notebook
│
├── Dataset/
│   └── Amazon Prime Video Dataset
│
├── PowerBI/
│   └── Dashboard.pbix
│
├── Output/
│   ├── Cleaned CSV
│   └── Analytics CSV
│
└── README.md
```

---

## 📈 Key Skills Demonstrated

* Data Engineering Pipeline
* ETL Process
* Data Cleaning
* Data Transformation
* Feature Engineering
* Big Data Processing with PySpark
* Delta Lake
* Data Analytics
* Dashboard Development
* Business Intelligence
* Data Visualization

---

## 🎯 Project Outcome

Built a complete end-to-end data analytics solution that transforms raw Amazon Prime Video data into actionable business insights. The project demonstrates practical experience with data engineering, big data processing, and business intelligence by implementing an industry-standard Medallion Architecture and delivering an interactive Power BI dashboard for decision-making.

---

### ⭐ If you found this project useful, consider giving it a star!
