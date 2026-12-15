# 9 · Queries and reconciliation

[Course map](../README.md) · [Schema](../SCHEMA.md)

A server-side filter limits the rows returned. Selecting only required columns keeps the response small.

## Guided lab

1. In a manual test flow add Dataverse List rows for Training Requests.
2. Find the actual logical names in the table columns. In Filter rows enter the Fee INR logical name followed by ge 5000. Select only the request code and fee logical names separated by a comma.
3. Compare the returned codes and total with the original sample. Use a clean dataset for this check.

## Check your work

R001 and R003 total ₹16,000. If you get zero rows, inspect the connection user’s read scope before changing the filter.

## Interview practice

How do you verify completeness at scale?

<details><summary>Compare your answer</summary>

Check pagination, compare source keys with returned keys and reconcile totals by period.

</details>

[Previous](08-power-automate-integration.md) · [Next lesson](10-auditing-and-recovery.md)
