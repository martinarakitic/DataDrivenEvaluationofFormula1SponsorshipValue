# Data-Driven Evaluation of Formula 1 Sponsorship Value
Analyzing Formula 1 performance data to help sponsors identify high-value teams and drivers.

Business Objective:
**How can sponsors identify Formula 1 teams and drivers that provide the most consistent marketing value based on performance data?**

### DATASET
The dataset combines historical Formula 1 performance data with custom-built marketing metrics to evaluate sponsorship value. It integrates race results, driver and team information, and external indicators of audience interest and visibility.

Source:
- Kaggle dataset: Formula 1 World Championship (1950–2024)
- Additional marketing data manually collected and engineered from external sources (Instagram and Google Trends)

Structure
- Multiple relational tables joined using driverId, constructorId, and raceId
- Time period: 2023–2024 (performance data), with a focused subset for marketing analysis

Key Variables
- position, points – race performance indicators
- grid – starting position
- fastestLapTime, fastestLapSpeed – performance metrics
- ig_followers_start, ig_followers_end – audience growth
- google_trends_score – public interest over time
- estimated_tier – sponsorship level classification

Data Preparation
Data from multiple tables was joined and transformed into a unified dataset. This included handling missing values, aligning data across sources, and preparing performance and marketing metrics for analysis.
Custom marketing variables were created to approximate audience engagement and visibility.

Data Quality Assessment (ROCCC Framework)
The dataset was evaluated using the ROCCC framework to ensure reliability and relevance for business analysis.
- ubaciti sliku

### PROCESS
Tools
- Excel – data entry and calculation of averages
- SQL – joining historical race data with marketing data
- Power BI – data visualization and dashboard creation

Data Cleaning & Validation
- Removed formatting inconsistencies in follower counts (e.g., commas and “M” suffix)
- Verified data consistency using SELECT DISTINCT driverId to detect duplicates or incorrect entries
- Checked for outliers (e.g., zero followers or zero points) that could indicate data issues
- Validated time range to ensure data includes only 2023 and 2024

### ANALYSIS
Data Modeling
Data was structured into a denormalized table combining race performance and marketing metrics.
Core tables: results and marketing_performance
Data joined and aggregated at driver-year level
Multiple records per driver due to different sponsorship relationships
