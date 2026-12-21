---
type: dashboard
program: MIT-18C-inspired
status: active
start_date: January 4
target_weeks: 48
weekly_hours_target: 42
---

# MIT Challenge 18-C

> A rigorous self-study challenge combining mathematics and computer science. This is an independent learning project, not an MIT credential.

## At a glance
- **Duration:** 12 months / 48 study weeks
- **Target workload:** 42 hours per week
- **Primary language:** English
- **Notes and reflections:** English by default; add bilingual explanations when useful
- **Core method:** lectures/readings → independent problem solving → implementation/proofs → timed assessment → review

## Program progress

### Courses by status
```dataview
TABLE WITHOUT ID
  status AS "Status",
  length(rows) AS "Courses"
FROM "02 - Courses"
WHERE type = "course"
GROUP BY status
SORT status ASC
```

### Course tracker
```dataview
TABLE course_code AS "Code", area AS "Area", weeks AS "Weeks", status AS "Status", final_score AS "Final"
FROM "02 - Courses"
WHERE type = "course"
SORT start_week ASC
```

### Upcoming assessments
```dataview
TABLE course AS "Course", assessment_type AS "Type", due AS "Due", status AS "Status"
FROM "04 - Exams"
WHERE status != "completed"
SORT due ASC
```

### Open tasks
```dataview
TASK
FROM "01 - Roadmap" OR "02 - Courses" OR "03 - Problem Sets" OR "04 - Exams" OR "05 - Projects"
WHERE !completed
SORT due ASC
LIMIT 30
```

### Projects
```dataview
TABLE status AS "Status", start_week AS "Start", due_week AS "Target", deliverables AS "Deliverables"
FROM "05 - Projects"
WHERE type = "project"
SORT start_week ASC
```

## Current week
Open [[01 - Roadmap/Program Settings|Program Settings]] and use [[01 - Roadmap/48-Week Calendar|48-Week Calendar]] to locate the current week. The calendar is a relative plan; update dates after choosing a start date.

## Weekly routine
- [ ] Complete scheduled lectures/readings.
- [ ] Attempt problem sets before looking at solutions.
- [ ] Record mistakes in the relevant course note.
- [ ] Complete at least one retrieval-practice session.
- [ ] Update study hours and weekly review.
- [ ] Decide whether to advance, review, or defer.

## Featured enrichment
- [[02 - Courses/24.141 - Logic I|24.141 Logic I]] — formal logic, proof systems, predicate logic, soundness and completeness. The course note distinguishes the current catalog number from the historical 24.241 OCW package.

## Quick links
- [[01 - Roadmap/Program Specification|Program Specification]]
- [[01 - Roadmap/Curriculum Audit|Curriculum Audit & caveats]]
- [[01 - Roadmap/48-Week Calendar|48-Week Calendar]]
- [[01 - Roadmap/Weekly Study System|Weekly Study System]]
- [[06 - Knowledge Base/Knowledge Base Index|Knowledge Base]]
- [[07 - Resources/Resource Index|Resource Index]]
- [[08 - Reviews/Assessment Policy|Assessment Policy]]
