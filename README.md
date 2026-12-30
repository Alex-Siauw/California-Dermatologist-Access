# Income and Dermatologist Access in California

## Question

How does the number of dermatologists per resident vary across California's 58 counties, and is it associated with county income?

## Key findings

- Each $10,000 increase in county median household income was associated with **1.26 more dermatologists per 100,000 residents** (R² = 0.615, p < 0.001, n = 58).
- San Francisco (17.9), San Mateo (16.9), and Marin (16.5) had the most dermatologists per 100,000 residents, about twice as many as the next highest, which was Orange County (8.0).

![Scatterplot of median household income and dermatologists per 100,000 residents, with a fitted line](income_vs_dermatologists.png)
<img width="384" height="298" alt="image" src="https://github.com/user-attachments/assets/57b64b77-20a9-4e11-9fda-74c356fcbd2e" />


*Each point is one California county.*

## Data

| Source | Used for |
|---|---|
| [HRSA Area Health Resources Files](https://data.hrsa.gov/data/download), 2024-2025 release | 2023 dermatologist counts and population by county |
| [U.S. Census ACS 5-year estimates, table B19013](https://data.census.gov/table/ACSDT5Y2023.B19013), 2019-2023 | Median household income by county |

## Method

1. Filtered the national HRSA files to California's 58 counties.
2. Merged dermatologist counts, population, and median household income by county.
3. Calculated dermatologists per 100,000 residents.
4. Measured the relationship with income using Pearson correlation (r = 0.784) and linear regression.

## Limitations

- Population density, nearby medical centers, and other factors could sway the results. This shows an association, not causation.
- Some dermatologists aren't counted. The data covers non-federal MDs, so it leaves out DOs and federally employed physicians.
- Small sample. With just 58 counties, a few unusual ones can change the estimate.


**Built with:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib

## Author

Alex Siauw, Economics, UC Berkeley
