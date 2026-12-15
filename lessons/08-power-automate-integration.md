# 8 · Power Automate integration

[Course map](../README.md) · [Schema](../SCHEMA.md)

An event-driven flow can react to a new decision without repeatedly scanning all pending requests.

## Guided lab

1. Create a solution cloud flow with the Dataverse row trigger. Select Added, Training Decisions and an authorised scope covering test records.
2. Use Get a row by ID for Training Requests with the Request lookup value from the trigger. Compose a message containing Request Code and Outcome only.
3. Test with a fresh decision linked to R001. Check the run history and disable the flow after the exercise.

## Check your work

Confirm that the retrieved code is R001. If retrieval fails, compare the decision ID and the request lookup ID. Use synthetic data only.

## Interview practice

Why choose Added?

<details><summary>Compare your answer</summary>

Updating the decision later should not repeat the initial event. A separate correction policy can handle revisions.

</details>

[Previous](07-security-roles-and-permissions.md) · [Next lesson](09-queries-and-reconciliation.md)
