# COVID-19 Weekly Death Trends — SQL Mini Project

**Tools:** MySQL · MySQL Workbench  
**Dataset:** Provisional COVID-19 Death Counts by Week Ending Date and State (U.S. reporting areas)

## Objective

Import and clean a provisional public-health dataset, model weekly observations and use SQL to explore reporting coverage, regional differences and time trends.

## Data preparation and model

- Stage the source CSV as text in `covid_raw_full` and retain the original fields.
- Convert dates and numeric fields in `covid_cleaned`, treating blanks as missing and checking reporting-grain consistency.
- Model reporting areas in `states` and weekly observations in `weekly_deaths`; link through a reporting-area identifier.
- Use joins and aggregation for reporting-area summaries, keeping the national aggregate distinct from the individual areas.

## Data-quality results

The saved project report records a verified import of **23,706 rows**, split into:

| Reporting grain | Records | Week-ending date interpretation |
| --- | ---: | --- |
| By Week | 18,900 | Present in the reported check |
| By Month | 4,374 | Not applicable |
| By Year | 378 | Not applicable |
| By Total | 54 | Not applicable |

A sample of the original monthly-grain query output is included in [monthly-grain-check.csv](monthly-grain-check.csv). The raw staging-table column definitions are preserved in [schema-export.csv](schema-export.csv). Neither export contains patient-level records.

## Interpretation

Weekly, monthly, annual and total observations must not be summed together, as that would double count reporting periods. Likewise, the United States national aggregate must not be added to state or other reporting-area totals. The dataset is provisional, and subsequent revisions may change reported values.

## Project status

The import, cleaning and reporting-grain checks are documented. The project report also describes a relational model, join analyses, reusable SQL functions and stored procedures; some of those queries still require execution evidence. The original SQL scripts and full analytical outputs have not yet been added, so this repository is a documented case study, not a fully reproducible SQL pipeline.

[Back to the portfolio](https://github.com/alfiyafidhu)
