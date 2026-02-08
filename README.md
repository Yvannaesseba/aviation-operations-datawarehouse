# Aviation Operations Data Warehouse

Analysis of U.S. flight delays and cancellations using big data processing tools to identify operational inefficiencies and performance patterns.

## Project Overview

Collaborated in team project to build an ETL data pipeline processing 5M+ flight records spanning 10 years (2015-2024) from the U.S. Bureau of Transportation Statistics. Combined flight data with weather information to analyze delay patterns, cancellation trends, and operational performance across major U.S. airports.

**Key Technologies:** Apache Hive, Spark SQL, R, Tableau

## Business Questions Analyzed

1. **Delay Patterns:** What are the primary causes and trends of flight delays across carriers and airports?
2. **Weather Impact:** How do weather conditions affect flight cancellations and delays at major airports (EWR, JFK, LGA)?
3. **Carrier Performance:** Which airlines have the best on-time performance?
4. **Operational Efficiency:** What operational factors contribute most to flight delays?
5. **Temporal Analysis:** How do delays vary by time of day, month, and season?

## Data Sources

**Flight Data:** U.S. Bureau of Transportation Statistics (BTS)
- 5M+ flight records (2015-2024)
- Source: [BTS On-Time Performance](https://www.transtats.bts.gov/)

**Weather Data:** National Centers for Environmental Information (NCEI)
- Daily weather observations for EWR, JFK, LGA airports (2015-2024)
- Source: [NCEI Climate Data](https://www.ncei.noaa.gov/cdo-web/)

## Repository Structure
```
aviation-datawarehouse/
├── README.md
├── .gitignore
├── scripts/
│   └── r/
│       ├── bts_clean.R
│       ├── weather_clean.R
│       └── merged_data.R
├── data/
│   └── README.md
├── images/
│   └── README.md
└── docs/
    ├── Presentation.pptx
    └── Documentation.docx
```

## Technical Skills Demonstrated

- **Big Data Processing:** Apache Hive, Spark SQL
- **Data Cleaning:** R (dplyr, tidyr)
- **ETL Pipelines:** Multi-stage data processing
- **Data Quality:** Validation checks, duplicate detection
- **Data Visualization:** Tableau dashboards

## Contact

Emmanuelle Yvanna Esseba Ayangma  
[LinkedIn](https://www.linkedin.com/in/e-esseba) | [GitHub](https://github.com/Yvannaesseba)
