# Bank loan portfolio analysis

How much has been funded, how much has been received, and which applications are charged off? This Power BI report moves from a portfolio summary to monthly and geographic comparisons and individual loan records.

[Open the report](Bank%20Loan%20Data%20Analysis.pbix) · [Download the template](Bank%20Loan%20Data%20Analysis.pbit) · [Source CSV](Dataset_Used/financial_loan.csv) · [Terminology](TERMINOLOGIES%20USED%20IN%20PROJECT.txt)

![Loan portfolio summary](Summery.png)

## Findings from the full CSV

The file contains **38,576 distinct application IDs** and a total loan amount of **435,757,075**. The status breakdown explains how the report groups loans.

| Recorded status | Applications | Report category |
| --- | ---: | --- |
| Fully Paid | 32,145 | Good Loan |
| Current | 1,098 | Good Loan |
| Charged Off | 5,333 | Bad Loan |

Charged-off loans account for **13.82%** of applications. The remaining **86.18%** includes current loans whose final repayment outcome is still open. Compare charge-off shares by grade or purpose alongside application counts.

## Report views

![Overview by period and borrower characteristics](Overview.png)

![Loan-level detail](Details.png)

[Video demo on Google Drive](https://drive.google.com/file/d/1R0CL5O82sGh3SVlliEkQRdT4tYwMpsih/view?usp=drive_link)

## Reproduce the report

Open the PBIX in Power BI Desktop or start with the template. In Power Query, point `financial_loan` to the bundled CSV and refresh. Check the issue dates against the calendar before comparing month-to-date and prior-month-to-date measures.

With filters cleared, reconcile total funding to the sum of `loan_amount` and receipts to the sum of `total_payment`. Count applications by `loan_status` to reproduce the table.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
