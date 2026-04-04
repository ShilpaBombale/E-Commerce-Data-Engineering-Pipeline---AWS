# E-Commerce Data Engineering Pipeline - AWS
**Author:** Shilpa B

---

## Project Overview
This project implements a **scalable and automated data engineering pipeline** for an e-commerce platform using **AWS services**.  
The pipeline handles **data ingestion, transformation, incremental loading, and storage** in a data warehouse, enabling analytics and visualization.

The system leverages AWS tools such as **RDS, S3, Lambda, Glue, Redshift Serverless, and Step Functions** to build a robust end-to-end pipeline.

---

## Goal
The main objectives of this project are:

- Enable **efficient ingestion** of data from multiple sources, including MySQL databases and event streams.  
- Implement **ETL/ELT processes** for cleaning, transforming, and aggregating data.  
- Support **incremental loading** for continuous updates without reprocessing all data.  
- Store processed data in a **centralized data warehouse** (Redshift Serverless) for analytics.  
- Provide **visual insights** using Amazon QuickSight.  
- Automate workflows using **AWS Lambda and Step Functions** to minimize manual intervention.

---

## Architecture
The pipeline consists of the following components:

1. **Account Setup:**  
   - AWS account creation, region and budget configuration, IAM user setup.  

2. **Storage:**  
   - **Source:** Amazon RDS MySQL database.  
   - **Target:** Amazon S3 buckets for raw and processed data.  
   - Change Data Capture (CDC) configured on source tables.  

3. **Data Ingestion:**  
   - Replication instance for moving data from RDS to S3.  
   - Endpoints and database migration tasks setup.  

4. **Data Generation & Processing:**  
   - Lambda functions for triggering ETL processes.  
   - AWS Glue notebooks for data transformations.  
   - Apache Spark DataFrames and dynamic frames for processing product, customer, orders, and orderdetails tables.  
   - Glue crawlers to populate the data catalog.  

5. **Incremental Loading:**  
   - Job bookmarks enabled to process only new data.  
   - Transformation jobs for Customer, Orders, OrderDetails, and Product tables.  

6. **Data Warehousing:**  
   - Amazon Redshift Serverless cluster for analytics.  
   - Target tables created for dimensions and facts.  
   - Stored procedures and materialized views for optimized queries.  

7. **Data Loading:**  
   - VPC connections for secure access.  
   - Load jobs executed for production dimension, customer dimension, and fact tables.  

8. **Orchestration:**  
   - AWS Step Functions (State Machine) orchestrates ETL and load processes.  
   - Parallel transformations and loads to optimize performance.  

9. **Visualization:**  
   - Connect processed data to **Amazon QuickSight** for dashboards and insights.

---

## Architecture Diagram

![Architecture Diagram](Architecture/ETL_Pipeline.png)  
*Figure: End-to-End AWS E-Commerce Data Pipeline*

---

## Directory Structure

E-Commerce Data Engineering Pipeline - AWS/
│
├── Resources/
│ ├── ETL_Scripts/ # Python scripts for data ingestion and transformation
│ ├── Lambda_Function/ # AWS Lambda function code for triggers and automation
└── Architecture/ # Architecture diagram and documentation
│
├── README.md # Project overview and instructions
└── .gitignore # Git ignore configuration


---

## Conclusion
This pipeline provides a **fully automated, scalable, and maintainable data engineering solution** for e-commerce platforms.  
It ensures **timely, accurate, and analytics-ready data** while leveraging the power of AWS services for storage, transformation, orchestration, and visualization.  

The project is designed for **easy expansion** and can handle additional data sources, transformation logic, and analytics requirements with minimal configuration changes.