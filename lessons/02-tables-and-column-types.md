# 2 · Tables and column types

[Course map](../README.md) · [Schema](../SCHEMA.md)

A table holds one kind of record. The primary name identifies it to people while the row ID identifies it to Dataverse.

## Guided lab

1. Create a Training Course table with primary name Course Name. Add Course Code as required text.
2. Create a user or team owned Training Request table with primary name Request Code. Add Learner Alias as text and Fee INR as a decimal with minimum 0 and two decimal places.
3. Add a choice named Stage with Draft and Submitted. Default to Draft. Use the [schema](../SCHEMA.md) to check the columns.

## Check your work

Try a negative fee on a disposable row. Verify rejection. Avoid using a person's name as the row identifier.

## Interview practice

Why keep the fee on a request?

<details><summary>Compare your answer</summary>

A historical quote can differ from the current catalogue price.

</details>

[Previous](01-environments-and-solutions.md) · [Next lesson](03-relationships-and-lookups.md)
