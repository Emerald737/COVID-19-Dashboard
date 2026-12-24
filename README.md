# COVID-19 Dashboard (Excel)

An interactive Excel dashboard showing monthly reported COVID-19 cases and deaths for Nigeria, Ghana, Kenya, South Africa and Egypt. Pick a country from the dropdown and the figures and chart update.

**View the workbook:** https://1drv.ms/x/c/5f7cf19dfa9644a2/IQBASZ5hCKAPSrOUaiZ-mU5FAa8uLZfkEnMcLRDpRw3JWcI?e=OsT0HA
**Summary:** [Covid Dashboard Summary.pdf](Covid%20Dashboard%20Summary.pdf)

## Data
- Source: WHO COVID-19 daily cases and deaths data
- Downloaded: 20 December 2026
- Countries were filtered in Power Query, which gave 12,610 daily rows
- A Month column was added to the daily data, and monthly totals were calculated with SUMIF.

## What the dashboard does
- Country dropdown (data validation)
- Total cases, total deaths, highest monthly cases, month of the peak, and deaths as a percentage of reported cases, all calculated with formulas
- Line chart of monthly cases whose title changes with the selected country
- An All Countries chart comparing the five countries on a log scale

## Workbook sheets
- Summary: overview of the project
- Raw Data: the WHO file as downloaded
- Clean Data: the data after cleaning
- Dashboard: the interactive country view
- All Countries: monthly cases for all five countries
- Cleaning Logs: every cleaning step and the reason for it
- Checks: validation checks on the data
- Notes and Decisions: chart choices and their effect on the results

## Decisions worth knowing
- Charts stop at 2023-06 because all five countries report zero cases from 2023-07 onward. Dashboard totals still include every month.
- Zero means no cases were reported to WHO, which may reflect reporting stopping and not an end to infections.
- The All Countries chart uses a log scale so smaller countries are visible next to South Africa. Months with zero cases can't be plotted on a log axis.

## Excel features used
Formulas, data validation, Power Query, charts, linked chart titles

## Example result
For Egypt, the dashboard shows 516,023 total cases, 24,830 total deaths and a peak of 58,560 cases in 2022-02.

## Screenshots
![Dashboard](Dashboard-Chart.png)
![All Countries](All-Countries-Chart.png)
