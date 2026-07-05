---
tags:
- issues
---

# Open Issues

Every unchecked task under an account's Overview, rolled up.
```dataview
TASK
FROM "Clients"
WHERE !completed
GROUP BY file.folder
```
