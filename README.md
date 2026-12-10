# Mega Supermart – Workforce Performance & Absenteeism Analysis

## Project Overview
This project analyses Mega Supermart's 2025 workforce data to understand employee composition, demographics, length of service and absenteeism patterns.

The project was completed as part of the RDAMP data analytics programme using a supplied, anonymised dataset.

## Objectives
- Examine workforce distribution across departments, stores and employment types.
- Analyse employee age and length of service.
- Investigate absenteeism patterns across departments, stores and employee groups.
- Identify data quality issues and operational risks.
- Provide evidence-based recommendations.

## Tools Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Key Findings
- The dataset contained 1,200 employee records across 11 stores.
- The overall weighted absence rate was 2.52%.
- Customer Service recorded the highest departmental absence rate at 3.38%.
- Store ST10 recorded the highest store-level absence rate at 5.09%, based on 30 employees.
- Employees with less than one year of service recorded a 3.35% weighted absence rate.

## Data Quality Checks
- Identified missing gender and absence records.
- Found two repeated EmployeeIDs across four records.
- Standardised inconsistent department labels.
- Reviewed unusually high absence values without automatically removing them.

## Recommendations
- Review workload and shift coverage in Customer Service and Sales.
- Investigate absence patterns in smaller stores before making staffing decisions.
- Strengthen onboarding and support for employees in their first year.
- Improve employee record validation and absence data quality.

## Limitations
The analysis uses a single-year dataset and cannot establish the causes of absenteeism, predict individual employee behaviour or determine whether a store is understaffed.

## Project Files
- `workforce.ipynb` – Python analysis notebook.
- `workforce & absenteeism exploratory data analysis.pdf` – Final analysis report.

## Author
Franklyn Chigozirim Ngurukwem

RDAMP Data Analytics Portfolio – Educational Case Study
