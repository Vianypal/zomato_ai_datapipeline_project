# 🍔 Zomato End-to-End Data Engineering & AI Pipeline

An end-to-end **Data Engineering and Generative AI project** built using **AWS S3, Snowflake, dbt, Apache Airflow, Docker, Google Gemini API, and Streamlit**.

This project transforms raw food delivery data into meaningful business insights using a modern data pipeline and AI-powered applications.

---

## 📌 Project Overview

The project builds a complete data pipeline for a Zomato-like food delivery platform.

It uses **AWS S3** for data storage, **Snowflake** as a cloud data warehouse, **dbt** for data transformation, and **Apache Airflow** for workflow orchestration.

Additionally, **Google Gemini API** powers AI features such as review enrichment, a RAG-based chatbot, and Text-to-SQL.

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **Python** | Data processing and application development |
| **AWS S3** | Raw data storage |
| **Snowflake** | Cloud data warehouse |
| **dbt** | Data transformation and testing |
| **Apache Airflow** | Workflow orchestration |
| **Docker** | Containerization |
| **Google Gemini API** | Generative AI integration |
| **Streamlit** | Interactive AI applications |
| **SQL** | Data querying and transformation |
| **Git & GitHub** | Version control |

---

## 🔄 Project Workflow

### 1. Data Architecture & Dataset
- Explored food delivery datasets and data models.
- Designed the **Medallion Architecture** (Bronze, Silver, Gold).

### 2. AWS S3 & Snowflake
- Uploaded raw CSV files to **Amazon S3**.
- Configured AWS and Snowflake integration.
- Loaded raw data into **Snowflake**.

### 3. Data Transformation Using dbt
- Created staging models and Gold-layer marts.
- Implemented data quality tests.
- Generated documentation and data lineage.

### 4. Workflow Orchestration Using Airflow
- Set up **Apache Airflow using Docker**.
- Created DAGs to orchestrate data workflows.
- Integrated dbt transformations into Airflow.

### 5. AI Review Enrichment
- Integrated **Google Gemini API**.
- Used LLMs to analyze and enrich customer reviews.

### 6. RAG-Based Chatbot
- Built an interactive chatbot using **Streamlit**.
- Implemented **Retrieval-Augmented Generation (RAG)**.
- Enabled natural language interaction with customer reviews using Gemini.

### 7. Text-to-SQL
- Converted natural language questions into SQL queries using **Gemini**.
- Connected the application with **Snowflake**.
- Retrieved warehouse data through conversational queries.

---

## 🏗️ Medallion Architecture

- 🥉 **Bronze Layer:** Raw data ingestion.
- 🥈 **Silver Layer:** Cleaned and transformed data.
- 🥇 **Gold Layer:** Business-ready data marts.

---

## 🔐 Environment Variables

Create a `.env` file to store your credentials.

```env
# AWS
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET_NAME=

# Snowflake
SNOWFLAKE_ACCOUNT=
SNOWFLAKE_USER=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_DATABASE=
SNOWFLAKE_SCHEMA=
SNOWFLAKE_WAREHOUSE=

# Google Gemini
GEMINI_API_KEY=
```

**Note:** Never upload your actual `.env` file or API keys to GitHub. Add `.env` to your `.gitignore` file.

---

## 🎯 Key Learnings

- Building end-to-end **Data Engineering Pipelines**.
- Working with **AWS S3 and Snowflake**.
- Implementing **Medallion Architecture**.
- Data transformation using **dbt**.
- Workflow orchestration using **Airflow**.
- Containerization using **Docker**.
- Building **RAG chatbots and Text-to-SQL applications**.
- Integrating **Google Gemini API** with data applications.

---

## 👨‍💻 Author

Developed as an end-to-end **Data Engineering and Generative AI project**.

**Tech Stack:** Python | SQL | AWS S3 | Snowflake | dbt | Airflow | Docker | Gemini API | Streamlit

⭐ If you find this project useful, don't forget to star the repository!
