# AtliQ Motors | India EV Sales and Charging Infrastructure

This Codebasics Resume Project Challenge 12 case study examines where AtliQ Motors could investigate expansion in India's two- and four-wheeler EV markets. The Power BI report compares sales volume, EV penetration, competitive position and public charging infrastructure.

![State Wise dashboard](State%20Wise.png)

![Maker Wise dashboard](Maker%20Wise.png)

![Infrastructure wise dashboard](Infrastructure%20wise.png)

![State wise Comparison dashboard](State%20wise%20Comparison.png)

## Findings from the supplied CSVs

| Fiscal year | EVs sold | Total vehicles sold | EV penetration |
| --- | ---: | ---: | ---: |
| FY2022 | 271,150 | 16,421,824 | 1.65% |
| FY2023 | 775,368 | 19,621,179 | 3.95% |
| FY2024 | 1,019,593 | 21,177,249 | 4.81% |

Penetration divides summed EV units by summed total vehicle units in the state file. Fiscal years follow the supplied date dimension. Across the full period, Maharashtra recorded **396,045 EV sales** and Karnataka recorded **312,995** across both categories. Ola Electric recorded **489,473 units** in the separate maker file.

For an expansion shortlist, compare state-level sales and penetration within each vehicle category. Use charging station counts as a separate infrastructure indicator. Sales per operational public charging station provides a coverage proxy. Measuring charger utilization would require charging-session or throughput data.

## Data and project files

| Artifact | Contents |
| --- | --- |
| [State sales](datasets/electric_vehicle_sales_by_state.csv) | Monthly state and vehicle-category EV units and all-vehicle units |
| [Maker sales](datasets/electric_vehicle_sales_by_makers.csv) | Monthly maker and vehicle-category EV units |
| [Date dimension](datasets/dim_date.csv) | Month, fiscal year and fiscal quarter |
| [Power BI template](AtilQ%20Motors%20Data%20Analysis.pbit) | State, maker, infrastructure and state comparison pages |
| [SQL walkthrough video](AtliQ%20Motors%20SQL%20Data%20Analysis.mp4) | Recorded SQL analysis |
| [Challenge data dictionary](RPC12_Input_For_Participants/meta_data.txt) | Source CSV column definitions from the companion repository |
| [Public charging station source](https://pib.gov.in/PressReleaseIframePage.aspx?PRID=2003003) | Government of India press release referenced by the Power Query web import |

## Reproduce the analysis

1. Download or clone the repository. Open the template in Power BI Desktop.
2. In Power Query, update the three local CSV paths to your copy of the `datasets` folder. If needed, set a locale that interprets the source dates as day-month-year.
3. Refresh the `Charging Stations` query. This table is extracted from the linked government page and depends on the page's HTML structure. The repository bundles the sales inputs. The charging station query retrieves its input from the web.
4. To verify the sales findings independently, join the state sales to the date dimension on date, group by fiscal year and sum the two unit columns before calculating penetration. Sum state and maker sales separately using their respective files and grains.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
