---
type: dashboard
program: MIT-18C-inspired
status: active
start_date: 2027-01-04
target_weeks: 114
weekly_hours_target: 25
---

# MIT Challenge 18-C

> An approximately 26-month independent self-study curriculum aligned with the departmental structure of MIT Course 18-C. It does not award MIT credit or reproduce the full SB degree and its General Institute Requirements.

## At a glance

- **Duration:** approximately 26 months / 114 study weeks
- **Target workload:** 25 hours per week
- **Primary language:** English
- **Method:** lectures/readings → independent problem solving → proofs/implementation → assessment → review
- **Scope:** 18-C departmental subjects, two CI-M-style communication experiences, prerequisite preparation, and optional enrichment

## 18-C requirement map

The table below mirrors the categories in the official MIT Course 18-C degree chart. Each row shows which planned subject is assigned to each requirement. The progress column is drawn from each course note's `status` property.

[Official MIT Course 18-C degree chart](https://catalog.mit.edu/degree-charts/mathematics-computer-science-course-18-c/)

```dataview
TABLE WITHOUT ID
  requirement_group AS "Academic requirement",
  course_code AS "Subject",
  course_name AS "Course",
  file.link AS "Course note",
  units AS "Units",
  requirement_detail AS "How it counts",
  ci_m AS "CI-M",
  status AS "Progress"
FROM "02 - Courses"
WHERE type = "course" AND counts_toward_major = true
SORT requirement_order ASC
```

### CI-M communication requirement

The selected combination is **Option B**: one subject from Option A plus one from the Option B list.

```dataview
TABLE WITHOUT ID
  course_code AS "Subject",
  course_name AS "Course",
  file.link AS "Course note",
  units AS "Units",
  ci_m AS "Selected CI-M option",
  weeks AS "Scheduled weeks",
  status AS "Progress"
FROM "02 - Courses"
WHERE type = "course" AND (ci_m = "Option A" OR ci_m = "Option B")
SORT requirement_order ASC
```

### Prerequisite preparation — not counted as separate 18-C requirements

```dataview
TABLE course_code AS "Subject", course_name AS "Course", file.link AS "Course note", units AS "Units", requirement_detail AS "Role", weeks AS "Schedule"
FROM "02 - Courses"
WHERE type = "course" AND requirement_group = "Prerequisite preparation"
SORT requirement_order ASC
```

### Enrichment — not counted toward the 18-C departmental baseline

```dataview
TABLE course_code AS "Subject", course_name AS "Course", requirement_detail AS "Role", weeks AS "Schedule"
FROM "02 - Courses"
WHERE type = "course" AND requirement_group = "Optional enrichment"
SORT requirement_order ASC
```

## Program progress

### Courses by status
```dataview
TABLE WITHOUT ID status AS "Status", length(rows) AS "Courses"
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

## Prerequisite bridges

- Complete 6.100B in Weeks 5–8 before 6.1010; it is prerequisite preparation, not a separate 18-C major requirement.
- Complete [[01 - Roadmap/6.1910 Prerequisite Bridge]] in Weeks 85–90 before 6.1910. Physics II and C/assembly are preparation, not additional 18-C major requirements.

## Current week and calendar

Open [[01 - Roadmap/Program Settings|Program Settings]] to set or change the start date. Use [[01 - Roadmap/114-Week Calendar|114-Week Calendar]] to locate the current phase.

## Weekly routine

- [ ] Complete scheduled lectures/readings.
- [ ] Attempt problem sets before looking at solutions.
- [ ] Record mistakes in the relevant course note.
- [ ] Complete at least one retrieval-practice session.
- [ ] Update study hours and weekly review.
- [ ] Decide whether to advance, review, or defer.

## Quick links

- [[01 - Roadmap/Program Specification|Program Specification]]
- [[01 - Roadmap/Curriculum Audit|Curriculum Audit]]
- [[01 - Roadmap/114-Week Calendar|114-Week Calendar]]
- [[01 - Roadmap/Weekly Study System|Weekly Study System]]
- [[02 - Courses/Course Index|Course Index]]
- [[06 - Knowledge Base/Knowledge Base Index|Knowledge Base]]
- [[07 - Resources/Resource Index|Resource Index]]
- [[08 - Reviews/Assessment Policy|Assessment Policy]]
