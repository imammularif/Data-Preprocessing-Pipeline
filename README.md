# ⚙️ Data Preprocessing Pipeline

A lightweight, automated ETL (Extract, Transform, Load) pipeline built in Python to transform raw, unstructured data into clean, analysis-ready datasets.

![Python](https://img.shields.io/badge/Python-Data%20Processing-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black)
![ETL Pipeline](https://img.shields.io/badge/ETL-Pipeline-success)
![Data Engineering](https://img.shields.io/badge/Data-Preprocessing-orange)

---

## 📌 Project Overview

This project implements a modular **ETL Pipeline** engineered to handle automated data cleaning and structural transformation workflows. 

By automating the preprocessing layer, this pipeline bridges the gap between raw data collection and downstream analytics or machine learning modeling—ensuring data consistency, integrity, and high quality.

---

## 🎯 Objectives

- **Automate Workflows:** Eliminate manual spreadsheet cleaning through reproducible Python scripts.
- **Data Quality Assurance:** Systematically handle missing values, anomalies, and formatting errors.
- **Practice DE Fundamentals:** Apply industry-standard ETL practices using modular programming.
- **Downstream Readiness:** Structuralize data formatting to make it instantly compatible with BI tools and ML pipelines.

---

## 🛠️ Tech Stack

- **Core Language:** Python 3.x
- **Data Manipulation:** Pandas, NumPy
- **Storage Layer:** SQLite, Excel / CSV Spreadsheets
- **Cloud Infrastructure:** Google Cloud Platform (GCP) API Integration
- **Environment:** Jupyter Notebook / VS Code

---

## 🔄 ETL Workflow Arsitektur

```mermaid
graph LR
    subgraph Extract
        A[GCP Cloud Storage] --> D[Raw Data Layer]
        B[Excel / CSV Files] --> D
    end

    subgraph Transform
        D --> E[Data Cleaning]
        E --> F[Handling Missing Values]
        F --> G[Normalization & Type Casting]
    end

    subgraph Load
        G --> H[(SQLite DB)]
        G --> I[Clean Excel / CSV]
    end
```

### 1. Extract
- Pulls operational raw data from local file storage or remote cloud services via Google Cloud APIs.

### 2. Transform
- Executes automated cleaning sequences using Pandas.
- Resolves missing data points through programmatic imputation or filtering.
- Normalizes data types, schemas, and string formatting for system uniformity.

### 3. Load
- Loads processed tables securely into a structured local SQLite database or exports them as optimized flat files.

---

## 🚀 Key Features

- ⚙️ **Automated Pipelines:** End-to-end automated processing from data ingestion to final storage.
- 🧩 **Modular Design:** Highly reusable pipeline logic that can adapt to various tabular schemas.
- ☁️ **Cloud-Ready:** Scalable structure ready to interface with Google Cloud services.
- 🧹 **Robust Cleansing:** Automated handling of null variables, structural duplicates, and data type corrections.

---

## 📂 Project Structure

```bash
Data-Preprocessing-Pipeline/
├── config/           # Configuration files & API credentials
├── data/
│   ├── raw/          # Unprocessed source datasets
│   └── processed/    # Output destination for clean datasets
├── notebooks/        # Experimental Jupyter Notebooks
├── src/              # Production-ready source code
│   ├── extract.py    # Ingestion module
│   ├── transform.py  # Cleaning & processing business logic
│   └── load.py       # Database & file storage loader
├── main.py           # Pipeline orchestrator execution script
├── requirements.txt  # Project library dependencies
└── README.md         # Technical documentation
```

---

## ⚙️ Installation & Execution

### 1. Clone the Repository
```bash
git clone https://github.com
cd Data-Preprocessing-Pipeline
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Pipeline
```bash
python main.py
```

---

## 💡 Practical Use Cases

This engine serves as the foundational data ingestion layer for:
- **Business Intelligence (BI):** Supplying clean data arrays for Tableau or Power BI dashboards.
- **Machine Learning Pipelines:** Preventing data leakage and preparing clean feature matrices for Scikit-Learn modeling.
- **Automated Reporting:** Standardizing daily or weekly scheduled company data dumps.

---

## 🧠 Key Learnings

- Designing end-to-end automated data workflows from scratch.
- Leveraging advanced Pandas masking and vectorization methods for optimized cleaning speed.
- Structuring configuration environments securely for external cloud API connections.
- Documenting operational data pipelines for standard software development teams.

---

## 🚀 Future Improvements

- Integrate enterprise relational databases like **PostgreSQL** or **MySQL**.
- Implement workflow orchestration and cron-scheduling using **Apache Airflow**.
- Embed a monitoring layer featuring real-time data validation and error logging alerts.
- Scale architecture to handle streaming streaming data payloads.

---

## 👨‍💻 Author

**Imammul Arif**  
📍 Indonesia  
- **LinkedIn:** [linkedin.com](https://www.linkedin.com/in/imammularif/) 
- **GitHub Portfolio:** [github.com/imammularif](https://github.com/imammularif)
