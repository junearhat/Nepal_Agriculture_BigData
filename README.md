# Nepal Agriculture Big Data Pipeline

A full end-to-end Big Data pipeline for analysing Nepal's cereal crop statistics (1979–2014) using **Apache Spark (PySpark)**, built as part of the **Big Data Management and Data Visualisation** module (ST7082CEM).

---

## Overview

The dataset covers **75 districts** and **6 cereal crops** (Paddy, Maize, Millet, Wheat, Barley, Buckwheat) across 35 years. The pipeline transforms a wide-format raw CSV (~524 columns) into a structured analytical dataset, applies machine learning models, and exports results ready for Tableau visualisation.

---

## Pipeline Steps

| Step | Description |
|------|-------------|
| 1 | **Environment Setup** — Start Spark Session, verify Java/Hadoop |
| 2 | **Install Libraries** — `matplotlib`, `pandas` |
| 3 | **Load Raw CSV** — Wide-format (75 districts × 524 cols) |
| 4 | **Data Cleaning** — Null checks, deduplication, type casting to `Double` |
| 5 | **Trend Analysis** — National production trends 1979–2014 |
| 6 | **ETL Unpivot** — Wide → Long (~13,050 rows × 12 cols) |
| 7 | **Feature Engineering** — `YIELD_EFFICIENCY_RATIO`, `YIELD_CATEGORY` |
| 8 | **Save Cleaned Data** — Parquet + CSV export |
| 9 | **EDA** — Production distribution, top districts, yield charts |
| 10 | **ML Train/Test Split** — Chronological split: 1979–2006 / 2007–2013 |
| 11 | **Spark ML Feature Pipeline** — `StringIndexer` → `VectorAssembler` → `StandardScaler` |
| 12 | **Clustering** — K-Means vs Bisecting K-Means (k=4), evaluated with Silhouette Score |
| 13 | **Classification** — Logistic Regression vs Random Forest |
| 14 | **Advanced ML** — Gradient Boosted Trees + 5-fold Cross-Validation (40 fits) |
| 15 | **Export** — Tableau-ready flat CSV + Model Comparison Summary |

---

## Technologies Used

- **Apache Spark / PySpark** — distributed data processing and ML (`pyspark.ml`)
- **Python 3** — pandas, NumPy, matplotlib
- **Jupyter Notebook** — interactive development
- **Parquet** — efficient columnar storage
- **Tableau** — downstream visualisation (via exported CSV)

---

## Repository Structure

```
Nepal_Agriculture_BigData/
├── nepal_agri_merged.ipynb          # Main pipeline notebook
├── NepalAgriStats_Cereal.csv        # Raw source data (75 districts × 524 cols)
├── nepal_agri_clean.parquet/        # Cleaned data in Parquet format
├── nepal_agri_long.csv/             # Long-format CSV (Spark partitioned)
├── tableau_ready.csv/               # Tableau export (Spark partitioned)
├── tableau_ready_flat.csv           # Tableau export (single flat file)
├── model_comparison.csv             # Model metrics summary (LR, RF, GBT)
├── all_crops_trend.png              # National production trends chart
├── eda_overview.png                 # EDA overview chart
├── clustering_evaluation.png        # Clustering silhouette & size chart
├── classification_evaluation.png    # LR vs RF metrics & confusion matrix
├── advanced_ml_comparison.png       # GBT vs other models comparison
├── yield_category_dist.png          # Yield category distribution
├── yield_efficiency_dist.png        # Yield efficiency ratio distribution
└── .gitignore
```

---

## Machine Learning Models

### Clustering (Unsupervised)
| Algorithm | Metric | Notes |
|-----------|--------|-------|
| K-Means (k=4) | Silhouette Score | 4 agricultural performance zones |
| Bisecting K-Means (k=4) | Silhouette Score | Hierarchical divisive approach |

### Classification (Supervised)
**Target:** `YIELD_CATEGORY` (High / Low) — chronological train/test split, no data leakage

| Model | Metrics |
|-------|---------|
| Logistic Regression | Accuracy, Weighted Precision, Recall, F1 |
| Random Forest (100 trees, depth 8) | Accuracy, Weighted Precision, Recall, F1 |
| GBT + 5-fold CV (tuned) | Accuracy, Weighted Precision, Recall, F1 |

---

## Feature Engineering

| Feature | Description |
|---------|-------------|
| `YIELD_EFFICIENCY_RATIO` | District yield ÷ mean yield for that crop across all years |
| `YIELD_CATEGORY` | `High` if yield ≥ crop median, else `Low` (fitted on training data only) |
| `LOG_PRODUCTION` | Log-transformed production to reduce skew (used in GBT) |
| `LOG_AREA` | Log-transformed area to reduce skew (used in GBT) |

---

## Getting Started

### Prerequisites

- Python 3.8+
- Java 8 or 11 (required for Spark)
- Apache Spark 3.x
- Set environment variables: `SPARK_HOME`, `HADOOP_HOME`, `JAVA_HOME`

### Install dependencies

```bash
pip install pyspark pandas matplotlib numpy
```

### Run

Open `nepal_agri_merged.ipynb` in Jupyter and run cells sequentially from top to bottom.

> **Note:** Update the `BASE` path variable in Cell 3 to match your local directory.

---

## Dataset

**Source:** Nepal Agricultural Statistics — Cereal Crops  
**File:** `NepalAgriStats_Cereal.csv`  
**Coverage:** 75 districts, 6 crops, years 1979–2014  
**Format:** Wide — one row per district, columns encode `{CROP}_{METRIC}_{YEAR}`
