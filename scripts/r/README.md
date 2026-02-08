# R Data Cleaning Scripts

## Scripts

### bts_clean.R
Cleans BTS flight data - handles missing values, validates dates, removes duplicates

### weather_clean.R
Cleans weather station data - standardizes measurements, fills missing values

### merged_data.R
Combines flight and weather datasets by airport and date

## Usage
```r
source("scripts/r/bts_clean.R")
source("scripts/r/weather_clean.R")
source("scripts/r/merged_data.R")
```
