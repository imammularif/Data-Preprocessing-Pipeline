# Data Preprocessing Pipeline

<p align="center">
  <img src="assets/data-preprocessing-banner.png" width="100%" alt="Data Preprocessing Pipeline">
</p>

A Python-based ETL (Extract, Transform, Load) pipeline designed to process raw datasets into clean, structured, and analysis-ready data.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-black)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue)
![ETL](https://img.shields.io/badge/ETL-Data%20Pipeline-success)
![Data Engineering](https://img.shields.io/badge/Domain-Data%20Engineering-orange)

---

## Project Overview

This project demonstrates the implementation of a modular **ETL (Extract, Transform, Load) pipeline** using Python.

The pipeline focuses on automating common data preprocessing tasks, including data extraction, cleaning, transformation, and loading. It is designed to improve data consistency and prepare datasets for downstream activities such as data analytics, business intelligence, and machine learning.

By organizing the workflow into separate processing stages, the project demonstrates fundamental data engineering concepts and reproducible data preparation practices.

## Project Objectives

- **Workflow Automation:** Reduce repetitive manual data preparation through Python-based processing.
- **Data Quality:** Handle missing values, duplicate records, and inconsistent data formats.
- **Data Transformation:** Standardize data structures, types, and formatting.
- **ETL Implementation:** Apply the Extract, Transform, and Load workflow.
- **Data Readiness:** Prepare structured datasets for further analysis and modeling.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.x |
| Data Processing | Pandas, NumPy |
| Data Storage | SQLite |
| Input & Output Formats | CSV, Excel |
| Cloud Integration | Google Cloud Platform (GCP) APIs |
| Development Environment | Jupyter Notebook, VS Code |

## ETL Workflow Architecture

The pipeline follows three main stages:

```mermaid
graph LR
    subgraph Extract
        A[GCP Cloud Storage] --> D[Raw Data Layer]
        B[Excel / CSV Files] --> D
    end

    subgraph Transform
        D --> E[Data Cleaning]
        E --> F[Missing Value Handling]
        F --> G[Normalization & Type Conversion]
    end

    subgraph Load
        G --> H[(SQLite Database)]
        G --> I[Clean CSV / Excel Files]
    end
```

### 1. Extract

The extraction stage collects raw datasets from supported sources, including:

- Local CSV files.
- Excel spreadsheets.
- Remote cloud storage through Google Cloud APIs.

### 2. Transform

The transformation stage prepares raw data through preprocessing operations, such as:

- Handling missing values.
- Identifying and managing duplicate records.
- Standardizing data types and formats.
- Normalizing data structures.
- Preparing consistent datasets for storage and analysis.

### 3. Load

The loading stage stores the processed datasets in structured output formats:

- SQLite database tables.
- Clean CSV files.
- Processed Excel files.

## Key Features

- **ETL Workflow:** Organizes data processing into extraction, transformation, and loading stages.
- **Automated Data Cleaning:** Supports common preprocessing tasks to improve dataset consistency.
- **Modular Architecture:** Separates pipeline responsibilities into individual processing modules.
- **Multiple Data Formats:** Works with CSV, Excel, and SQLite.
- **Cloud Integration:** Includes an integration approach for accessing data through Google Cloud APIs.

## Project Structure

```text
Data-Preprocessing-Pipeline/
├── config/               # Configuration files
├── data/
│   ├── raw/              # Original datasets
│   └── processed/        # Processed datasets
├── notebooks/            # Jupyter notebooks
├── src/
│   ├── extract.py        # Data extraction module
│   ├── transform.py      # Data transformation module
│   └── load.py           # Data loading module
├── main.py               # Pipeline entry point
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

## Installation & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/imammularif/Data-Preprocessing-Pipeline.git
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

**Note:** Cloud integration may require additional Google Cloud configuration and authentication, depending on the selected data source.

## Practical Applications

The ETL workflow demonstrates concepts that can support several data-related activities:

- **Business Intelligence:** Preparing structured datasets for dashboard development and reporting.
- **Data Analytics:** Improving data consistency before performing exploratory analysis.
- **Machine Learning:** Preparing datasets for feature engineering and model development.
- **Data Integration:** Combining data from different file formats and supported sources.

## Key Learnings

Through this project, I explored:

- Implementing the Extract, Transform, and Load workflow using Python.
- Applying Pandas and NumPy for data manipulation and preprocessing.
- Handling missing values and inconsistent data structures.
- Organizing data processing logic into modular components.
- Working with SQLite and common structured data formats.
- Understanding cloud-based data access through Google Cloud APIs.

## Future Improvements

Potential improvements for this project include:

- Integrating additional relational databases such as PostgreSQL and MySQL.
- Implementing workflow orchestration using Apache Airflow.
- Adding data validation, logging, and error monitoring.
- Introducing scheduled pipeline execution.
- Exploring support for larger datasets and streaming data workflows.

## Author

**Imammul Arif**

Indonesia

- **LinkedIn:** [linkedin.com/in/imammularif](https://www.linkedin.com/in/imammularif/)
- **GitHub:** [github.com/imammularif](https://github.com/imammularif)
- **Portfolio:** [Personal Portfolio](https://imammularif.github.io/)

---

*This project is part of my learning journey in data analytics, data processing, and data engineering.*
