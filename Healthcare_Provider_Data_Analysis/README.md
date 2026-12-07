# Healthcare Navigator Dashboard

How do patient activity, charges and insurance coverage vary by department and provider? This Power BI report brings eight CSVs together to explore billing, emergency visits, length of stay and patient satisfaction.

[Power BI template](HealthCare%20Data%20Analysis.pbit) · [Source tables](Dataset%20Used) · [Dashboard requirements](Dashboard%20Requirements.pdf) · [Presentation](Microsoft-Power--BI-Storytelling.pptx)

![Healthcare overview](Dashboars%201.png)

## Patients and visits

The visits file contains **5,000 rows and 4,973 distinct patient IDs**. A patient can appear on multiple rows, so the denominator matters when comparing departments.

| Measure | How to interpret it |
| --- | --- |
| Total Patient | Distinct patient IDs in the current filter context |
| Total Billing Amount | Treatment costs plus medication costs and room charges |
| Average billing amount per visit | The current DAX divides total billing by distinct patients. Interpret the displayed value as billing per patient. For a visit average, use the visit count after confirming one row per visit. |

![Detailed report](dashboard2.png)

## Data model

The visits table connects activity and charges to patient, provider, department, diagnosis, procedure and insurance data. The cities table supports geographic analysis. Use the relationship diagram to trace how a location or department filter reaches the visits table.

![Relationships among the data tables](Relationships%20Among%20Data%20Tables.png)

## Open and validate

1. Download this folder and open the template in Power BI Desktop.
2. In Power Query, point each CSV source to the matching file in `Dataset Used`. Apply changes and refresh.
3. Clear report filters and compare the patient count with a distinct count of `Patient ID` in [visits.csv](Dataset%20Used/visits.csv).
4. Compare emergency activity and billing by department. Check patient volume alongside totals before interpreting differences.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
