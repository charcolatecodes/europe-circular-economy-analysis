# Recycling and Circular Jobs in Europe (2015-2024)

An end-to-end data project comparing recycling rates with employment in circular economy sectors across European countries, using Eurostat open data.

## Question

Europe tracks recycling through dedicated outcome rates. Reuse has no equivalent indicator and only appears inside a combined employment measure. How do countries compare on the two? What can and can't the available data tell us?

## Key findings

- The EU27 are the only countries covered by all three indicators. The other coverage differences come from each indicator's scope, not gaps within the EU.
- Recycling is measured with dedicated rates, while reuse is only visible through the combined circular job share.
- The Netherlands has the largest rank gap, ranking 4th out of 27 for recycling rate but the lowest for circular job share, i.e. 27th (57.9% recycling, 1.1% circular job share). 
- Latvia (2019) and Serbia (2020) recorded the largest reported increases in recycling rate (roughly 15 - 16 percentage points). Bulgaria recorded the largest reported decline (2023, 24.6% to 16.7%).
- Estonia and Luxembourg recorded the largest increases in circular job share, both in 2022, from 4.2% to 7.3% and 1.7% to 3.9% respectively. Malta recorded the largest decrease (2016, 4.8% to 3.2%).
- Recycling rate and circular job share are not meaningfully correlated in 2023 (r = -0.10, n = 27).

## Dashboard

![Dashboard overview](dashboard/dashboard_overview.png)

The dashboard is built from `data/countries_only.csv`, the cleaned dataset exported from the Python notebook.

## Data sources (Eurostat)

| Indicator | Code | Coverage |
|---|---|---|
| Recycling rate of municipal waste (%) | `cei_wm011` | 37 countries |
| Recycling rate of total packaging waste (%), calculated under the 2025 target rules | `cei_wm020` | 30 countries |
| Persons employed in circular economy sectors, as a share of total employment (%), referred to as "circular job share" | `cei_cie011` | 28 countries, up to 2023 |

The circular job share covers three sectors: recycling, repair and reuse, and rental and leasing. It is not a pure reuse measure.

Coverage differs by indicator, but all 27 EU member states have all three, so cross-indicator comparisons cover the EU27.

## Pipeline

1. **Extract:** pulled each dataset from the Eurostat API with Python.
2. **Clean:** reshaped from wide to long format, filtered to 2015-2024, filtered to a single category per indicator (total packaging, percentage of employment), and handled missing values.
3. **Store and query:** loaded into SQLite and wrote SQL (window functions such as `RANK()` and `LAG()`) for rank gaps, year-on-year change and country comparisons. The queries are in the notebook, in the section "SQL analysis".
4. **Explore:** trends, correlation and scatter plots in Python.
5. **Visualise:** exported the cleaned data to `countries_only.csv` and built an interactive Power BI dashboard from it.
6. **Report:** short policy-style brief.

## Example query: year-on-year change in recycling rate

```sql
SELECT
    country_code,
    year,
    recycling_rate,
    recycling_rate - LAG(recycling_rate) OVER (
        PARTITION BY country_code ORDER BY year
    ) AS yoy_change
FROM circular_economy
WHERE recycling_rate IS NOT NULL
ORDER BY country_code, year;
```

## Data quality notes

Lithuania's 2016 increase and Poland's 2023 decrease coincide with breaks in the time series and are excluded from the rankings. Poland's figures up to 2019 were estimates and Bulgaria's 2019 value was imputed, so changes involving those years need caution. 

## Limitations

- The circular job share measures employment and it also includes the recycling sector, so it is not a direct recycling-versus-reuse comparison.
- Employment shares reflect the structure of national economies, not only circular economy activity.
- Year-on-year changes may reflect revisions or reclassification as well as real change.

## Repository structure

```
├── README.md
├── data/          cleaned dataset (countries_only.csv)
├── notebooks/     Python analysis, including the SQL queries
├── dashboard/     Power BI file and screenshot
├── report/        PDF brief
└── requirements.txt
```

## How to run

```
pip install -r requirements.txt
```

Then run the notebook in `notebooks/` from top to bottom. The Power BI file (`.pbix`) needs Power BI Desktop, which is free.

## Tools

- Python (pandas, matplotlib)
- SQL (SQLite)
- Power BI

## Source and license

Data: Eurostat, reused with attribution. Retrieved from the Eurostat API on 30 Nov 2026. The cleaned snapshot used for the research brief and dashboard is saved in `data/`.
