🍔 Zomato End-to-End Data Engineering & AI Pipeline

An end-to-end Data Engineering and AI project built using AWS S3, Snowflake, dbt, Apache Airflow, Docker, Google Gemini API, and Streamlit.

This project demonstrates how raw food delivery data can be transformed into meaningful business insights using a modern data engineering pipeline, cloud data warehouse, data transformation tools, workflow orchestration, and AI-powered applications.

📌 Project Overview

The goal of this project is to build a complete data pipeline for a Zomato-like food delivery platform.

The pipeline takes raw food delivery datasets, stores them in Amazon S3, loads them into Snowflake, transforms the data using dbt, and orchestrates the entire workflow using Apache Airflow.

On top of the processed data, Google Gemini API is integrated to build AI-powered features such as review enrichment, a RAG-based review chatbot, and Text-to-SQL capabilities.

The project follows the Medallion Architecture (Bronze, Silver, and Gold layers) to organize and process data efficiently.

🏗️ Architecture

The project follows an end-to-end data engineering architecture:

Data Source → AWS S3 → Snowflake → dbt → Apache Airflow → AI Applications → Streamlit

Medallion Architecture
Bronze Layer: Stores raw data loaded from source CSV files.
Silver Layer: Cleans, standardizes, and transforms raw data using dbt staging models.
Gold Layer: Contains business-ready data marts designed for analytics and reporting.
🛠️ Tech Stack
Technology	Purpose
Python	Data processing and application development
AWS S3	Cloud storage for raw datasets
Snowflake	Cloud data warehouse
dbt	Data transformation, testing, and documentation
Apache Airflow	Workflow orchestration and scheduling
Docker	Containerization and environment management
Google Gemini API	LLM-powered AI features
Streamlit	Interactive web application and chatbot
SQL	Data querying and transformation
Git & GitHub	Version control and project management
🔄 Project Workflow
1. Data Architecture & Dataset
Understand the business requirements of a food delivery platform.
Explore the dataset and its different tables.
Design the data model.
Understand the Medallion Architecture.
Plan the data warehouse structure.
2. AWS S3 & Snowflake Integration
Set up an Amazon S3 bucket.
Upload raw CSV datasets to S3.
Configure Snowflake integration with AWS.
Create the required databases, schemas, and tables in Snowflake.
Load raw CSV data from S3 into Snowflake.
Verify the raw data ingestion process.
3. Data Transformation Using dbt
Configure the dbt project with Snowflake.
Build staging models to clean and standardize raw data.
Create intermediate transformations where required.
Develop Gold-layer business marts.
Implement data quality tests.
Generate dbt documentation.
Understand model dependencies and data lineage.
4. Workflow Orchestration Using Apache Airflow
Set up Apache Airflow using Docker.
Configure DAGs for pipeline orchestration.
Integrate dbt transformations into Airflow workflows.
Manage task dependencies and execution.
Automate the end-to-end data pipeline.
5. AI-Powered Review Enrichment Using Google Gemini
Integrate the Google Gemini API.
Process customer reviews using Large Language Models.
Enrich review data with AI-generated insights.
Make unstructured customer feedback more useful for analysis.
6. RAG-Based Review Chatbot Using Streamlit
Build an interactive chatbot using Streamlit.
Implement Retrieval-Augmented Generation (RAG).
Retrieve relevant customer reviews based on user queries.
Use Google Gemini to generate contextual responses.
Allow users to interact with customer review data using natural language.
7. Text-to-SQL Implementation
Build an AI-powered Text-to-SQL application.
Allow users to ask questions about warehouse data in natural language.
Use Google Gemini to generate SQL queries.
Query Snowflake to retrieve relevant information.
Present the results in an interactive interface.
8. Cleanup & Project Finalization
Review the complete pipeline.
Validate the different components.
Clean up AWS and Snowflake resources.
Organize the project for future development.
🤖 AI Features

This project includes three major AI-powered features:

1. AI Review Enrichment
Uses Google Gemini to analyze and enrich customer reviews.
Helps extract meaningful information from unstructured text.
2. RAG-Based Review Chatbot
Allows users to ask questions about customer reviews.
Retrieves relevant review information.
Generates answers using Google Gemini.
3. Text-to-SQL
Converts natural language questions into SQL queries.
Connects AI capabilities with Snowflake data.
Makes warehouse data accessible through conversational queries.
📂 Project Structure
text
zomato-data-ai-pipeline/
│
├── airflow/
│   └── dags/
│
├── dbt/
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   ├── tests/
│   └── dbt_project.yml
│
├── ai/
│   ├── review_enrichment/
│   ├── rag_chatbot/
│   └── text_to_sql/
│
├── streamlit/
│   └── app.py
│
├── data/
│
├── docker/
│
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md


Note: This is a suggested structure. Adjust the folder names according to your actual implementation.

⚙️ Environment Variables

Create a .env file in the appropriate project directory and configure your credentials.

Example:

env
# Snowflake
SNOWFLAKE_ACCOUNT=
SNOWFLAKE_USER=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_DATABASE=
SNOWFLAKE_SCHEMA=
SNOWFLAKE_WAREHOUSE=

# AWS
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET_NAME=

# Google Gemini
GEMINI_API_KEY=


Important: Never commit your actual .env file or API keys to GitHub.

Use .env.example to share the required environment variable names without exposing sensitive credentials.

🚀 Key Learning Outcomes

Through this project, I gained practical experience with:

Building an end-to-end data engineering pipeline.
Working with cloud object storage using AWS S3.
Loading and managing data in Snowflake.
Implementing Medallion Architecture.
Building data transformation pipelines using dbt.
Writing SQL transformations and data quality tests.
Orchestrating workflows using Apache Airflow.
Containerizing applications using Docker.
Integrating Google Gemini API into data applications.
Building RAG-based applications.
Implementing Text-to-SQL functionality.
Developing interactive applications using Streamlit.
🎯 Project Objective

The main objective is to demonstrate how modern data engineering and Generative AI technologies can work together to build a complete data platform.

The project combines:

Data Engineering: Data ingestion, transformation, and orchestration.
Cloud Data Warehousing: Centralized data storage and analytics.
Generative AI: Intelligent review analysis and natural language interaction using Google Gemini.
Application Development: Interactive AI-powered applications using Streamlit.
👨‍💻 Author

Developed as an end-to-end Data Engineering and Generative AI learning project.

Technologies: Python | SQL | AWS S3 | Snowflake | dbt | Apache Airflow | Docker | Google Gemini API | Streamlit

⭐ If you find this project useful, feel free to star the repository!
