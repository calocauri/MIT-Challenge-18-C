---
type: index
---

# Course Index

```dataview
TABLE course_code AS "Code", course_name AS "Course", file.link AS "Course note", requirement_group AS "18-C requirement", requirement_detail AS "Role", units AS "Units", weeks AS "Weeks", status AS "Status"
FROM "02 - Courses"
WHERE type = "course"
SORT start_week ASC
```
