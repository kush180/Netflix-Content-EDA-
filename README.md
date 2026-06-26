# 🎬 Netflix Content Analysis (Exploratory Data Analysis)

An interactive Exploratory Data Analysis (EDA) on the comprehensive Netflix Movies and TV Shows dataset. This project cleanses raw metadata and uncovers deep insights regarding global content trends, peak release patterns, genre popularity shifts, and runtime distributions using Python, Pandas, Matplotlib, and Seaborn.

---

## 🚀 Key Insights Discovered
Based on the final automated pipeline, the following benchmarks were established from the dataset:
* **Total Library Size:** 8,807 unique titles
* **Content Mix:** Movies dominate the platform making up **69.6%** (6,131 titles) compared to TV Shows at **30.4%** (2,676 titles).
* **Peak Growth Year:** Content additions hit an all-time record max in **2019**.
* **Release Seasonality:** **July** stands out as the absolute peak month for dropping new content globally.
* **Top Contributing Country:** United States
* **Most Popular Genre:** International Movies
* **Predominant Content Rating:** TV-MA (Mature Audiences)
* **Movie Runtime Benchmarks:** Average duration sits exactly at **100 minutes**, while the median is **98 minutes**.
* **TV Show Longevity:** The overwhelming majority of series on the platform are **1-season** wonders.

---

## 🛠️ Data Cleaning Pipeline
Before visualizing trends, a robust data-cleaning workflow was designed to handle structural irregularities and missing records:
1. **Temporal Parsing:** Cast string dates (`date_added`) safely into full datetime objects while extracting chronological year, numeric month, and abbreviated string month components. Cleaned missing dates using native integer casting (`Int64`) to suppress float conversions.
2. **Feature Extraction:** Leveraged regular expression regex engines (`\d+`) to separate the text-heavy `duration` strings into numeric values (`duration_value`) and scale units (`duration_unit`).
3. **Array Flattening & Multi-Categorical Exploding:** Handled compound, comma-separated lists across `country`, `director`, and `listed_in` columns to isolate primary records and cleanly expand relational sub-data for frequency counts.
4. **Missing Value Imputation:** Categorized unrated profiles by filling null ratings explicitly as `"Not Rated"`.

---

## 📊 Core Visualizations
The project generates several analytical charts styled in a custom dark cinematic theme:
* **Content Distribution Pie Chart:** Exploded visual breaking down Movies vs TV Shows.
* **Yearly Timeline Trends:** Clustered line mapping highlighting growth velocity from 2008 through 2021.
* **Monthly Seasonality Matrix:** Reindexed calendar-sorted line charts tracking content addition drops from January to December.
* **Horizontal Categorical Breakdowns:** Top 10 Genres, Top 10 Ratings, and Top 10 Directors plotted horizontally to maximize label scannability and append exact value data labels via axis container mapping.

---

## 💻 Tech Stack Used
* **Language:** Python
* **Environment:** Jupyter Notebooks / Google Colab
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`

---

## 📂 Getting Started

### Prerequisites
Ensure you have the following packages installed in your local python environment:
```bash
pip install pandas numpy matplotlib seaborn