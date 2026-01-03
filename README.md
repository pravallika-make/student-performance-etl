# ETL Data Pipeline

## **Project Context**    
The main dataset being used contains academic scores for student athletes on NCAA Division 1 teams. The granularity of the data is at the school, sport, and gender level. The goal for this project is to determine if the academic scores for sports teams are correlated with the physicality of the sport. In other words, is there a correlation between contact sports and poor academic performance.

The data was extracted from different sources (csv, web scraping), cleaned and transformed to uniformity, and then loaded into a PostgreSQL database according to the below star schema.

## **Dimensional Model**  
Dimension Tables: ```date_dim```, ```location_dim```, ```school_dim```, ```sport_dim```  
Fact Table: ```academic_score_snapshot_fact```

The dimensional model is implemented using a star schema.

![alt_text](https://github.com/oiannace/ETL-pipeline/blob/master/star_schema.png?raw=true)  

## **Using the code**  
Create and activate a virtual environment, then install the dependencies. All example code below is using **Powershell**.  
**Note:** venv_name is the name of your virtual environment
```
PS C:\> python -m venv venv_name
PS C:\> venv_name\Scripts\Activate.ps1
PS C:\> pip install -r packages.txt
```

To create PostgreSQL database and dimension and fact tables according to the above star schema, run the **create_star_schema.py** file.  
```
PS C:\> python create_star_schema.py
```

Finally, to execute the ETL (Extract, Transform, Load) pipeline and populate the data warehouse according to the above star schema, run the **loader.py** file.
```
PS C:\> python loader.py
```
## **Testing the code**  
To test the code using pytest, run the following command in **PowerShell**:
```
PS C:\> pytest -q tests.py
```
**Note:** "-q" is used to condense the output of the above command.




# Student Performance ETL Pipeline

## Overview
This project demonstrates an ETL (Extract, Transform, Load) pipeline for student performance data. The pipeline extracts raw data from CSV files, performs data cleaning and transformations using Pandas, and loads the processed data into a PostgreSQL database for analytical querying.

## Tech Stack
- Python
- Pandas
- PostgreSQL
- SQLAlchemy

## ETL Process
1. **Extract**: Load student performance data from CSV files
2. **Transform**: Handle missing values, standardize column names, and validate data types
3. **Load**: Store the cleaned data into PostgreSQL tables

## Modifications & Learnings
- Adapted an open-source ETL structure for student performance use cases
- Customized data cleaning logic using Pandas
- Modified database schema for analytics
- Ran SQL queries for performance analysis

## How to Run
```bash
pip install -r requirements.txt
python etl_pipeline.py

