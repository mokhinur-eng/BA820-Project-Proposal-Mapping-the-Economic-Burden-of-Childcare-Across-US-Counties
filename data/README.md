# Data

The notebook reads the raw data directly from the web, so nothing here is needed to run it.

| File | Description |
|---|---|
| `county_burden_latest_year.csv` | One row per county (2,885 counties), latest year with complete data. Built from the National Database of Childcare Prices; drives figures 1 to 3 in the main README. |

## Data dictionary: `county_burden_latest_year.csv`

| Column | Meaning | Unit |
|---|---|---|
| `county_fips_code` | 5-digit county FIPS code | code |
| `county_name` | County name | text |
| `state_abbreviation` | Two-letter state code | text |
| `study_year` | Latest year with complete price data | year |
| `annual_infant` | Median price of full-time infant care in a center, annualized (weekly price × 52) | US dollars, nominal |
| `mhi_2018` | Median household income | 2018 US dollars |
| `burden` | `annual_infant` ÷ `mhi_2018` × 100 | % of income |
| `high_cost` | 1 if the county is in the high-cost cluster, 0 otherwise | flag |
| `flfpr_20to64_under6` | Labor-force participation of women aged 20 to 64 with children under 6 | % |
| `total_pop` | County population | people |

## Raw sources

- National Database of Childcare Prices, US Department of Labor, Women's Bureau, 2008 to 2018, as packaged by [TidyTuesday, 9 May 2023](https://github.com/rfordatascience/tidytuesday/tree/master/data/2023/2023-05-09).
- County boundaries: [`geojson-counties-fips.json`](https://github.com/plotly/datasets) from Plotly.
