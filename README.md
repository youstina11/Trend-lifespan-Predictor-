# Google Trends Lifespan Explorer 📊
### Trend Duration Analysis, Geographic Insights & Machine Learning

<p align="center">
  <strong>Understanding how long trends last, where they emerge, and how their behavior changes over time.</strong>
</p>

---
Project File : 
https://drive.google.com/drive/folders/1xsvl0Jza0oAaDm9OnMqPqv3FfZuqaNNS?usp=sharing

## 🚀 Project Overview

Why do some trends disappear within a few hours while others continue attracting attention for days?

**Google Trends Lifespan Explorer** is a data analytics and machine learning project designed to investigate the lifecycle of Google Trends episodes.

The project transforms large-scale Google Trends data into meaningful insights by analyzing trend duration, geographic variations, temporal patterns, and recurring trends.

It also explores machine learning techniques to estimate trend episode duration using information available at the beginning of an episode.

Our goal is to make trend behavior easier to understand and provide analytical insights that can support data-driven decision-making.

## 🎯 Project Objectives

- Analyze how long Google Trends episodes remain active.
- Identify the most common and longest-lasting trends.
- Explore differences in trend duration across geographic locations.
- Investigate monthly, weekly, and hourly duration patterns.
- Examine recurring trends and their duration behavior.
- Assess data quality, missing values, and estimated durations.
- Explore machine learning approaches for predicting episode duration.
- Present analytical findings through an interactive Power BI dashboard.

## 📂 Dataset

**Source:** [GoogleTrendArchive – Hugging Face](https://huggingface.co/datasets/aurman/GoogleTrendArchive)

The project uses the `trending_queries` configuration from the dataset's `train` split.

### Dataset Overview

| Description | Value |
|---|---:|
| Sample Size | 900,000 rows |
| Original Columns | 20 |
| Selected Working Columns | 17 |
| Distinct Topics | Approximately 44K |
| Storage Format | Parquet |

### Important Data Attributes

| Feature | Description |
|---|---|
| `trends` | Trend or search topic name |
| `location` | Geographic location |
| `episode_id` | Episode identifier |
| `start_time` | Episode start timestamp |
| `end_time` | Recorded episode end timestamp |
| `duration_minutes` | Episode duration in minutes |
| `duration_hours` | Episode duration in hours |
| `duration_is_estimate` | Indicates whether duration is estimated |
| `total_occurrences` | Recorded occurrence count |
| `search_volume_lower` | Lower-bound search volume |
| `n_queries` | Number of related queries |

Additional temporal attributes and dataset metadata are also used throughout the analysis.

## 🛠️ Project Workflow

### 1. Data Collection & Sampling
- Loaded the GoogleTrendArchive dataset using Hugging Face Datasets.
- Used streaming to handle large-scale data efficiently.
- Created a reproducible sample of 900,000 records.
- Stored sampled data in Parquet format.

### 2. Data Cleaning & Quality Assessment
- Inspected dataset structure and data types.
- Handled missing and invalid values.
- Checked duplicate records.
- Validated duration values.
- Investigated estimated versus non-estimated durations.

### 3. Exploratory Data Analysis (EDA)
- Analyzed trend duration distributions.
- Compared average and median episode durations.
- Investigated geographic differences.
- Explored monthly and weekly patterns.
- Identified duration outliers.
- Analyzed trend names and text characteristics.
- Examined correlations between numerical attributes.

### 4. Feature Engineering
Created additional features from episode start timestamps, including:
- Start hour.
- Day of the week.
- Month.
- Year.
- Cyclical time features.

Also explored text-based features extracted from trend names.

### 5. Machine Learning
Explored regression-based approaches to estimate trend episode duration.

Models and techniques include:
- Median Baseline Regression.
- Random Forest Regressor.
- Extra Trees Regressor.
- TF-IDF with Ridge Regression.

Evaluation metrics:
- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R-squared (R²).

The workflow includes chronological data splitting, validation, model comparison, and prediction diagnostics.

**Note:** Model performance is evaluated against a baseline, and the improved modeling workflow requires execution and validation before its results can be considered final.

### 6. Interactive Power BI Dashboard
Developed a multi-page dashboard to transform analytical results into interactive visual insights.

## 📊 Dashboard Features

The Google Trends Lifespan Explorer dashboard includes five analytical sections:

| Dashboard Page | Main Focus |
|---|---|
| Welcome | Overall project KPIs and summary |
| Executive & Longevity | Trend duration and longevity analysis |
| Geographic & Cross-Location | Geographic differences in trend behavior |
| Seasonality & Calendar | Temporal and seasonal patterns |
| Recurrence & Duration | Recurring trends and duration relationships |

### Key Dashboard Indicators

- Distinct Trend Episodes.
- Distinct Topics.
- Average Duration.
- Median Duration.
- Episodes Lasting More Than 24 Hours.
- Estimated vs. Non-Estimated Duration Distribution.
- Monthly Duration Trends.
- Top 10 Longest-Lasting Trends.

The dashboard also provides interactive filtering to explore individual trends.

## 📈 Key Analytical Findings

Based on the sampled dataset and the initial dashboard:

| Metric | Result |
|---|---:|
| Trend Episodes | 900K |
| Distinct Topics | Approximately 44K |
| Average Duration | 8.88 hours |
| Median Duration | 4.17 hours |
| Episodes Longer Than 24 Hours | 10.77% |
| Estimated Durations | 22.13% |

These findings highlight the difference between average and typical episode duration and demonstrate why data quality must be considered when interpreting trend behavior.

## 💻 Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Data Processing | DuckDB, PyArrow |
| Dataset Management | Hugging Face Datasets |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Business Intelligence | Microsoft Power BI |
| Data Storage | Parquet, CSV |
| Development Environment | Jupyter Notebook / Google Colab |

## 📁 Project Structure

```text
Google-Trends-Lifespan-Explorer/
│
├── notebooks/
│   └── Trend_Lifespan_Analysis_Prediction.ipynb
│
├── data/
│   ├── sample/
│   └── processed/
│
├── models/
│   └── saved_models/
│
├── outputs/
│   ├── data_summary.csv
│   ├── location_summary.csv
│   └── monthly_summary.csv
│
├── dashboard/
│   ├── screenshots/
│   └── Google_Trends_Dashboard.pbix
│
├── README.md
└── requirements.txt
```

*The structure above is a suggested repository organization; adjust filenames and folders to match the files actually uploaded.*

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd YOUR_REPOSITORY
```

### 3. Install Dependencies

```bash
pip install datasets pandas numpy matplotlib seaborn pyarrow duckdb scikit-learn joblib
```

### 4. Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially to reproduce the data sampling, preprocessing, analysis, and machine learning experiments.

## 🎯 Potential Applications

The insights generated by this project can support:

- **Digital Marketing:** Understanding trend longevity when planning campaigns.
- **Content Creation:** Exploring how long topics maintain attention.
- **Business Intelligence:** Supporting data-driven trend analysis.
- **Market Research:** Studying geographic and temporal search patterns.
- **Trend Research:** Investigating recurring topics and their behavior.

These are potential applications of the analytical insights, not guaranteed predictions of future popularity or commercial success.

## ⚠️ Limitations

- The analysis is based on a 900,000-row sample rather than the entire original dataset.
- Some episode durations are estimated.
- Observed correlations do not establish causal relationships.
- Recorded episode duration does not necessarily represent the complete real-world lifespan of public interest in a topic.
- Machine learning predictions depend on available features and should be interpreted alongside evaluation metrics.
- Trend duration alone cannot determine whether a trend is commercially profitable.

## 👩‍💻 Contributors

**Graduation Project – AI & Data Science Team**

Developed as an academic project exploring large-scale data analytics, machine learning, and business intelligence.

---

⭐ If you find this project interesting, feel free to explore the notebook and dashboard!

**Google Trends Lifespan Explorer — Turning Search Trends into Meaningful Insights.**
