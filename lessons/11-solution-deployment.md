# 11 · Solution deployment

[Course map](../README.md) · [Schema](../SCHEMA.md)

A solution carries app components. Business records, users and environment-specific connections need separate planning.

## Guided lab

1. Review solution dependencies and include the tables, app, forms, views, rule, roles and flow. Publish and increment the version.
2. Export a managed build for a separate authorised test environment. Prepare target connection references and keep automation inactive until verified.
3. Import if permitted. Load courses before requests and decisions. Assign test roles and rerun the access checks.

## Check your work

Verify the target environment name and sample totals. Without a second environment, submit a deployment plan and mark import untested.

## Interview practice

What belongs in rollback planning?

<details><summary>Compare your answer</summary>

Preserve source versions and data backups. Test a recovery path before release because removing a managed solution can remove data.

</details>

[Previous](10-auditing-and-recovery.md) · [Next lesson](12-capstone-training-desk.md)
