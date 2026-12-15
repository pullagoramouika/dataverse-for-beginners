# 3 · Relationships and lookups

[Course map](../README.md) · [Schema](../SCHEMA.md)

One course can have many requests. A lookup on the request stores a reference to the selected course.

## Guided lab

1. Add a required lookup called Course to Training Request targeting Training Course.
2. Create the two course records from the [sample](../sample.csv) once each. Enter the three requests manually and use the lookup to select each course.
3. Rename the first course temporarily. Reopen its two requests and inspect the related name. Restore the original title.

## Check your work

Expect two courses, three requests and ₹19,500 in fees. If you see three courses, check whether you created a new parent for each row.

## Interview practice

Why not copy the course name?

<details><summary>Compare your answer</summary>

A reference keeps identity stable when the title changes and avoids inconsistent duplicate titles.

</details>

[Previous](02-tables-and-column-types.md) · [Next lesson](04-alternate-keys-and-migration.md)
