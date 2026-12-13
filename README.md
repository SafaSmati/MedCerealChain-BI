# MedCerealChain – Business Intelligence Project

## Project Overview

MedCerealChain is a Business Intelligence project developed as part of my internship at **SQLI Services**.

The project focuses on monitoring and analyzing the Mediterranean cereal sector through data integration, data warehousing, and interactive data visualization.

It aims to organize and analyze data related to cereal production, international trade, prices, regional information, and sustainability indicators.

The solution combines ETL processes, an Oracle Data Warehouse, and Power BI dashboards to transform raw data into meaningful insights and support data-driven analysis.

## Project Objectives

- Collect and integrate data from different sources.
- Extract, transform, and load data using Talend Open Studio.
- Design and implement an Oracle Data Warehouse.
- Organize data using dimensional modeling.
- Analyze cereal production, trade, prices, and sustainability indicators.
- Develop interactive dashboards using Power BI.

## Technologies Used

| Technology | Role |
|---|---|
| Talend Open Studio | ETL processes and data integration |
| Oracle Database | Data storage and Data Warehouse |
| Oracle SQL Developer | Database management and SQL scripts |
| Microsoft Power BI | Data visualization and reporting |

## Data Sources

The project uses data from FAOSTAT and simulated blockchain-related data.

These sources support the analysis of cereal production, trade, prices, and traceability-related information.

## Data Warehouse Architecture

The Data Warehouse is organized around several dimension and fact tables.

### Dimension Tables

- DIM_PAYS
- DIM_CEREALE
- DIM_DATE
- DIM_REGION
- DIM_ACTEUR

### Fact Tables

The fact tables cover the following analytical areas:

- Cereal production
- International trade
- Cereal prices
- Sustainability indicators
- Blockchain-related information

## ETL Process with Talend

Talend Open Studio is used to implement the ETL workflow:

1. Extract data from the available sources.
2. Transform and prepare the data.
3. Load the processed data into the Oracle Data Warehouse.

The exported Talend Jobs are available in the `Talend` directory.

## Oracle Database

Oracle is used to implement the Data Warehouse.

The `Oracle` directory contains the available SQL scripts used to define the database structures and related objects.

## Power BI Dashboards

Power BI is used to explore and visualize the integrated data through interactive dashboards.

The `PowerBI` directory contains the Power BI report and available visual documentation.

## Repository Structure

```text
MedCerealChain-BI/
│
├── Talend/
│   └── Exported_ETL_Jobs.zip
│     └── Screenshots/

├── Oracle/
│   └── SQL_Scripts/
    
│
├── PowerBI/
│   ├── MedCerealChain.pbix
│   └── Screenshots/
│
└── README.md
```

## Internship Context

**Organization:** SQLI Services  
**Project:** MedCerealChain – Business Intelligence  
**Context:** Internship project  
**Academic Background:** Business Intelligence – ESEN

This project provided practical experience in ETL development, database design, data warehousing, SQL, and business intelligence reporting.

## Author

**Safa Smati**  
Business Intelligence Student – ESEN

GitHub: [SafaSmati](https://github.com/SafaSmati)
