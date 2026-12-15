# Training Desk data model

[Course map](README.md) · [Example rows](sample.csv)

```mermaid
erDiagram
    COURSE ||--o{ REQUEST : receives
    REQUEST ||--o{ DECISION : records
```

| Table | Primary name | Other columns |
|---|---|---|
| Training Course | Course Name | Course Code (text, alternate key) |
| Training Request | Request Code (text, alternate key) | Learner Alias (text), Course (lookup), Fee INR (decimal), Stage (Draft or Submitted), Justification (multiline) |
| Training Decision | Decision Code | Request (required lookup), Outcome (Approved or Rejected), Private Notes (multiline) |

Enter the CSV by hand as a flat worksheet. Resolve Course Code to an existing course using the lookup. For a sample decision, use D001, R001, Approved and “Budget confirmed”. Additional decisions use new codes.

## Practice roles

Use user or team ownership for requests and decisions. Test in an isolated environment with two ordinary accounts and the basic app access privileges required by your organisation.

| Table | Requester | Reviewer |
|---|---|---|
| Course | Read and Append To across practice catalogue | Read |
| Request | Create, Read and Append at user level | Read and Append To across practice requests |
| Decision | No privileges | Create, Read and Append at user level |

Append allows a row to be associated with another row. Append To applies to the target. Requesters submit at creation in this exercise. Draft editing would need a separate policy. The alias is a demonstration label. Ownership determines whose records the tester can access.

[Microsoft Learn on security roles](https://learn.microsoft.com/en-us/power-platform/admin/database-security)
