---
tags:
- dashboard
---

# Dashboard

## Active accounts
```dataview
TABLE status, last_contact, products
FROM "Clients"
WHERE status
SORT last_contact DESC
```

## Open issues (all accounts)
```dataview
TASK
FROM "Clients"
WHERE !completed
```
