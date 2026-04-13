# Data-Driven Evaluation of Formula 1 Sponsorship Value
Analyzing Formula 1 performance data to identify high-value teams and drivers for sponsorship decisions.

## Business Objective:
**How can sponsors identify Formula 1 teams and drivers that provide the most consistent marketing value based on performance data?**


## DATASET
The dataset combines historical Formula 1 performance data with custom-built marketing metrics to evaluate sponsorship value. It integrates race results, driver and team information, and external indicators of audience interest and visibility.

### Source:
- Kaggle dataset: Formula 1 World Championship (1950–2024)
- Additional marketing data manually collected and engineered from external sources (Instagram and Google Trends)

### Structure
- Multiple relational tables joined using driverId, constructorId, and raceId
- Time period: 2023–2024 (performance data), with a focused subset for marketing analysis

### Key Variables
<img src="https://github.com/user-attachments/assets/e7099c9d-2771-4652-a0c5-002928a67a4e" alt="Key Variables" width="600">


### Data Preparation
Data from multiple tables was joined and transformed into a unified dataset. This included handling missing values, aligning data across sources, and preparing performance and marketing metrics for analysis.
Custom marketing variables were created to approximate audience engagement and visibility.

### Data Quality Assessment (ROCCC Framework)
The dataset was evaluated using the ROCCC framework to ensure reliability and relevance for business analysis.
<img src="https://github.com/user-attachments/assets/e7099c9d-2771-4652-a0c5-002928a67a4e](https://github.com/user-attachments/assets/d7dd89a8-5ad8-4388-a0fe-551b4d02b022" alt="Key Variables" width="600">

## PROCESS
### Tools
- Excel – data entry and calculation of averages
- SQL – joining historical race data with marketing data
- Power BI – data visualization and dashboard creation

### Data Cleaning & Validation
- Removed formatting inconsistencies in follower counts (e.g., commas and “M” suffix)
- Verified data consistency using SELECT DISTINCT driverId to detect duplicates or incorrect entries
- Checked for outliers (e.g., zero followers or zero points) that could indicate data issues
- Validated time range to ensure data includes only 2023 and 2024

### ANALYSIS
### Data Modeling
Data was structured into a denormalized table combining race performance and marketing metrics.
Core tables: results and marketing_performance
Data joined and aggregated at driver-year level
Multiple records per driver due to different sponsorship relationships

### Key Insights
![Key_Insights_ _Business_Implications](https://github.com/user-attachments/assets/afe14712-8993-496b-ac7a-257e6e1fe625)


### Key insights are visualized in the Power BI dashboard below.
<img src="images/powerBI_dashboard.png" alt="Power BI Dashboard" width="700">

## CONSLUSION
These insights reveal that sponsorship value in Formula 1 is driven not only by performance, but also by audience growth dynamics, driver lifecycle stage, and industry alignment.
Performance alone does not define sponsorship value in Formula 1. The analysis shows that audience growth, consistency, and timing play a critical role in determining a driver’s true marketing potential.
For sponsors, the opportunity lies not only in established champions, but in identifying emerging drivers before they reach peak visibility, where the return on investment is highest.
Performance alone does not define sponsorship value in Formula 1.
The analysis shows that audience growth, consistency, and timing play a critical role in determining a driver’s true marketing potential.
For sponsors, the opportunity lies not only in established champions, but in identifying emerging drivers before they reach peak visibility, where the return on investment is highest.

## Appendix: 
View the full work log [here](appendix/F1_project_log.pdf) (PDF attached in the repository).
