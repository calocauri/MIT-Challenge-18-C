---
type: index
---

# Project Index

```dataview
TABLE status AS "Status", start_week AS "Start week", due_week AS "Due week", skills AS "Skills"
FROM "05 - Projects"
WHERE type = "project"
SORT start_week ASC
```
