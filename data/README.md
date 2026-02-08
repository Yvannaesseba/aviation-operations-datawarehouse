# Data Directory

Raw data files are **not included** in this repository due to size constraints.

## Data Sources

### 1. BTS Flight Data
**Source:** https://www.transtats.bts.gov/
- Monthly flight data (2015-2024)
- ~5M records total

### 2. Weather Data
**Source:** https://www.ncei.noaa.gov/cdo-web/
- Daily weather for EWR, JFK, LGA airports (2015-2024)

## Usage

Download data from sources above, then run:
```r
source("scripts/r/bts_clean.R")
source("scripts/r/weather_clean.R")
source("scripts/r/merged_data.R")
```
