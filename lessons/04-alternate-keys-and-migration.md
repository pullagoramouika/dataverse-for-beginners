# 4 · Alternate keys and migration

[Course map](../README.md) · [Schema](../SCHEMA.md)

A source system may know a business code but have no Dataverse row ID. An alternate key makes a populated code unique.

## Guided lab

1. Under each table’s Keys create a key on Course Code for courses and Request Code for requests.
2. Wait for both indexes to show Active. Inspect existing duplicates if activation fails.
3. Try inserting R001 again with a different alias. Compare with editing the original R001.

## Check your work

The duplicate must fail while an edit preserves the original ID. Restore the sample values. Reject blank source codes before importing.

## Interview practice

What makes a replay safe?

<details><summary>Compare your answer</summary>

Use an upsert with a stable key and verify the resulting values. A unique key alone does not turn a create operation into an update.

</details>

[Previous](03-relationships-and-lookups.md) · [Next lesson](05-model-driven-apps-and-views.md)
