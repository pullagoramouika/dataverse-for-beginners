# 6 · Business rules

[Course map](../README.md) · [Schema](../SCHEMA.md)

A business rule expresses a condition and an action. This exercise applies a sample policy to the request form.

## Guided lab

1. Add Justification as multiline text to the request table and main form.
2. Create a business rule scoped to the main form. When Fee INR is at least 5000, set Justification to business required. In the other branch make it optional.
3. Validate, activate and reopen the form. Try 4999, 5000 and 5001 on a draft.

## Check your work

The last two require a reason. Change the fee back to 4999 to check the reverse branch. Record that this form rule leaves other write paths untested.

## Interview practice

How would you enforce policy across integrations?

<details><summary>Compare your answer</summary>

Design server-side validation and test each write path independently. A form-only rule cannot guarantee it.

</details>

[Previous](05-model-driven-apps-and-views.md) · [Next lesson](07-security-roles-and-permissions.md)
