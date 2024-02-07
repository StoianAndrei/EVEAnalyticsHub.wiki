# Foundations of Data Engineering

## Overview
Data Engineering is a crucial field in tech that focuses on practical applications of data collection and data analysis. The discipline involves the design and construction of systems that gather, manage, and convert raw data into usable information for data scientists and business analysts to interpret. The ultimate goal is to support decision-making processes and enable data-driven business strategies.

## EVE Online as a Data Source
EVE Online, a massive multiplayer online game, offers a rich dataset that reflects a complex virtual economy, complete with market transactions, player interactions, and in-game activities. These datasets are analogous to real-world data and can serve as a valuable resource for practicing data engineering techniques.

## Real-Time Data Processing
Real-time data processing involves the continuous input, processing, and output of data, so users can access or deliver updated information almost instantly. In the context of EVE Online, this could mean real-time tracking of market prices, player behavior, and other dynamic game metrics.

## Data Pipeline Visualization
![Data Pipeline](sandbox:/mnt/data/image.png)
*This diagram illustrates the typical stages of a data pipeline, an essential concept in data engineering.*

### Ingestion
The first step in the data pipeline where data is collected from various sources such as:
- Cloud Storage
- Databases
- Internet of Things (IoT) Devices
- Applications
- File Uploads

### Data Engineering
The heart of the process where raw data is transformed into a more usable format through:
- Extraction and Load: Data is extracted from the source, transformed if necessary, and loaded into a system where it can be accessed and analyzed.
- Tools Involved:
  - SQL/dbt: Used for structured query language operations and transformation processes.
  - Spark: An engine for large-scale data processing.
  - Python: A programming language that offers versatility for data manipulation and analysis.

### Analysis
This stage involves deriving insights and making decisions based on the processed data. It includes:
- Analytics & Reporting: Interpreting data to produce actionable insights.
- AI & Machine Learning: Creating models that can predict future trends or uncover patterns.
- Data Science Applications: Developing applications that can further analyze the data or automate certain processes.

### Governance & Automation
Ensuring data quality, security, and compliance throughout the pipeline. It encompasses:
- Catalogs: Keeping an inventory of data assets for ease of discovery and management.
- Source Control: Managing changes to the code, documents, and other project data.
- Orchestration: Automating the workflow of processes.
- APIs: Interfaces that allow interaction with other software or systems.
