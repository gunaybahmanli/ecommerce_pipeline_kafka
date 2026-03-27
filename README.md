# Real-Time E-Commerce Data Engineering Pipeline

<!-- PROJECT ARCHITECTURE IMAGE -->
<img width="1301" height="662" alt="Untitled Diagram drawio (10)" src="https://github.com/user-attachments/assets/6060a259-3822-4a56-86b8-bb5bb8c38c49" />


## Overview
This project demonstrates a real-time data pipeline built using modern data engineering tools and design patterns. It simulates an e-commerce system where user activity is continuously generated, processed, validated, and stored for analytical purposes.

The implementation focuses on building a realistic streaming architecture, separating data ingestion, processing, and analytics into distinct layers.

Additionally, two analytical views were created in Snowflake, and a basic dashboard was developed within Snowflake to visualize the processed data.

<!-- DASHBOARD SCREENSHOT -->
<img width="1781" height="847" alt="Screenshot 2026-03-27 121441" src="https://github.com/user-attachments/assets/ecd0a68d-ffde-43cd-b310-7992217af669" />


---

## Architecture Design

The pipeline is structured using a layered approach:

- **Bronze Layer** → Raw event ingestion from Kafka  
- **Silver Layer** → Data validation and transformation using Python  
- **Gold Layer** → Analytical modeling using Snowflake SQL  

Each layer is designed to handle a specific responsibility, ensuring clarity and scalability.

---

## Project Goal

The purpose of this project is to show how real-time systems are implemented in practice. It emphasizes:

- Proper usage of streaming platforms  
- Clear separation between streaming and analytics  
- Building a pipeline aligned with production-level thinking  

---

## Key Features

- Continuous real-time event generation  
- Kafka topic design with message keys and partitions  
- Stream validation and filtering logic  
- Offset management to ensure data consistency  
- Data loading into Snowflake  
- SQL-based transformation layer  
- Creation of Snowflake views for reporting  
- Dashboard built directly in Snowflake  

---

## Data Flow

1. Python generates continuous event data  
2. Events are sent to Kafka topics  
3. Consumers process and validate incoming data  
4. Clean records are forwarded downstream  
5. Data is loaded into Snowflake tables  
6. Transformations are applied using SQL  
7. Analytical views are created  
8. Dashboard is built on top of Snowflake data  

---

## Tech Stack

- Apache Kafka  
- Python  
- Snowflake  
- Docker & Docker Compose  
- SQL  

---

## What This Project Shows

- Real-time data pipeline design  
- Stream processing with validation  
- Scalable architecture design  
- Event-driven system handling  
- Analytical modeling in Snowflake  
- Building reporting-ready datasets  

---

## Use Case

This pipeline represents an e-commerce scenario where user actions (such as page views and purchases) are streamed and processed in real time.

Only validated and structured data is passed to the analytics layer, ensuring reliable insights.

---

## Notes

- No static datasets are used  
- Data is generated continuously  
- Streaming and analytics responsibilities are clearly separated  

