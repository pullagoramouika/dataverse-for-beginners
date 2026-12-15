# 10 · Auditing and recovery

[Course map](../README.md) · [Schema](../SCHEMA.md)

A change history helps explain an incident. Recovery requires a separate action and a verified source value.

## Guided lab

1. Use an isolated sandbox where an administrator has approved auditing for the environment, request table and fee column. Otherwise do a paper exercise.
2. Change R002 from 3500 to 3600. Inspect audit history with an authorised account and record the actor and previous value.
3. Restore 3500 through a normal edit and verify the total again.

## Check your work

Expect the total to rise by ₹100 and return to ₹19,500. If history is absent, check scope, permissions and when auditing began.

## Interview practice

Does audit history restore deleted records?

<details><summary>Compare your answer</summary>

It supplies evidence. Use a separately tested recovery procedure for lost records.

</details>

[Previous](09-queries-and-reconciliation.md) · [Next lesson](11-solution-deployment.md)
