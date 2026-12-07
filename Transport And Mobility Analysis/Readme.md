# Goodcabs | Ride-Sharing Operations Analysis

This Codebasics Resume Project Challenge 13 case study uses SQL and Power BI to examine trip demand, fare revenue, passenger mix and operating targets for Goodcabs across ten Tier 2 cities. The data covers January through June 2024.

![Goodcabs Power BI dashboard preview](1.png)

![Goodcabs report view 2](2.png)

![Goodcabs report view 3](3.png)

![Goodcabs report view 4](4.png)

![Goodcabs report view 5](5.png)

## What the data shows

- The trip file contains **425,903 trips** with distinct trip IDs. February had the highest recorded monthly fare revenue at **19,859,356**, up **7.6%** from January's **18,454,142**. June recorded **15,357,284**. These are sums of the recorded fare amounts.
- **248,905 trips (58.4%)** are labelled `repeated` in the trip file. This is a trip-level share. The report's passenger-based repeat rate uses repeat passengers divided by total passengers from the monthly passenger summary.

Use the city and month views to investigate where demand fell and whether the change came from fewer trips or lower fares per trip. Compare results with the city-month trip and new-passenger targets before deciding where to test acquisition campaigns or adjust operating capacity.

## Data and files

The input CSVs come from the Codebasics challenge and are bundled in [csv_files](csv_files).

| File | Grain and contents |
| --- | --- |
| [fact_trips.csv](csv_files/fact_trips.csv) | One row per trip with city, date, passenger type, distance, fare and ratings |
| [fact_passenger_summary.csv](csv_files/fact_passenger_summary.csv) | City and month totals for new, repeat and total passengers |
| [dim_repeat_trip_distribution.csv](csv_files/dim_repeat_trip_distribution.csv) | Passenger counts by city, month and repeat-trip frequency band |
| [dim_city.csv](csv_files/dim_city.csv), [dim_date.csv](csv_files/dim_date.csv) | City and daily calendar reference tables |
| [monthly_target_trips.csv](csv_files/monthly_target_trips.csv), [monthly_target_new_passengers.csv](csv_files/monthly_target_new_passengers.csv) | Targets at city-month grain |
| [city_target_passenger_rating.csv](csv_files/city_target_passenger_rating.csv) | Average passenger rating target by city |

## Open the report

1. Download or clone the repository and open [Resume Challenge 13.pbit](Resume%20Challenge%2013.pbit) in Power BI Desktop.
2. In Power Query, change the local source paths to the matching files in your copy of `csv_files`. Apply the changes and refresh.
3. Use the city, repeat-passenger, month and comparison pages to explore the report. The screenshots above provide a browser preview.

## Review the SQL

[Transport And Mobility Data Analysis.sql](Transport%20And%20Mobility%20Data%20Analysis.sql) contains T-SQL-style exploratory queries for demand, fare, ratings and target tracking. [Tables.sql](Tables.sql) contains table previews. Create and populate the tables in SQL Server from the CSV headers before running individual statements. If your loader preserves `distance_travelled(km)`, map it to `distance_travelled_km` or update the query references.

To reproduce the headline figures, count distinct trip IDs, sum fare by calendar month and divide the count of trips labelled `repeated` by the trip count. For target comparisons, aggregate actuals by city and month before joining on both keys. The exploratory target query currently joins on city alone. The highest-repeat-rate query uses `MAX` over a flag, and the template's repeat-rating filters look for `repeat` while the CSV uses `repeated`. Reconcile these measures before using their outputs.

## Interactive report

[Power BI report](https://app.powerbi.com/groups/me/reports/5b6ffb4d-7a9c-42a2-ba7b-f48b698333bb/62898ee0d6c892c925b6?experience=power-bi) · [Quick insights](https://app.powerbi.com/groups/me/insights/8e4f926b-5759-4d7d-a7ff-57dc9ac57ca9?insightsSource=Desktop&experience=power-bi) · Workspace access may be required.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
