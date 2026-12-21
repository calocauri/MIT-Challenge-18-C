---
type: index
---

# Course Index

```dataview
TABLE course_code AS "Code", course_name AS "Course", area AS "Area", weeks AS "Weeks", status AS "Status"
FROM "02 - Courses"
WHERE type = "course"
SORT start_week ASC
```
