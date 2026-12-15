# Training Desk acceptance tests

[Course map](README.md) · [Schema](SCHEMA.md)

Run tests 1–3 on the original three rows before adding new records.

| Test | Expected evidence |
|---|---|
| Reconcile data | Two courses, three requests, ₹19,500 total |
| Attempt another R001 | Duplicate blocked after key activation |
| Compare 4999 and 5000 on the form | Justification required only at the upper value |
| Test the decision URL with both roles | Reviewer can read own decision, requester denied |
| Follow a new decision through the flow | Correct request code in Compose and no private notes in the message |

Award two points for a repeatable pass, one for partial evidence and zero for failed or untested checks. Target 8/10. Require full passes on duplicate prevention and access controls. Include the schema, redacted evidence, deployment checklist and recovery plan. Document one limitation and a proposed fix.
