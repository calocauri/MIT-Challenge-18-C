---
type: weekly-plan
week: 4
theme: "Exceptions and testing; consolidation of Python foundations; antiderivatives, definite integrals and calculus checkpoint."
courses: "6.100A + 18.01"
status: planned
hours_target: 25
---

# Week 04 — Testing, synthesis, and calculus checkpoint

**Courses:** [[02 - Courses/6.100A - Introduction to Computer Science and Programming]], [[02 - Courses/18.01 - Single Variable Calculus]]

## Weekly outcomes
- Handle exceptional inputs deliberately and write tests that expose defects.
- Explain the difference between syntax, runtime, and logic errors.
- Combine control flow, functions, lists, and tests in a small program.
- Compute antiderivatives and definite integrals using the Fundamental Theorem of Calculus.
- Explain the integral as accumulated change and as the limit of Riemann sums.
- Decide whether the calculus foundation is sufficient to proceed to 18.02.

## 6.100A — topics and resources
**MIT sequence:** Lecture 6 — exceptions and testing.
- Course calendar: https://introcomp.mit.edu/fall24?course=0001
- Reading: Guttag, 3rd ed., Chapters 9 and 8.1.
- Revisit Lectures 1–5 and their finger exercises.

### Programming synthesis
Build a command-line **game telemetry analyzer**:
- Read a small CSV-like text file of player events (or a supplied list of records).
- Validate records and handle malformed input.
- Compute total events, events per player, session duration, and a simple score summary.
- Separate parsing, validation, aggregation, and display into functions.
- Include at least 8 tests, including malformed and empty input.
- Do not use external libraries beyond the Python standard library.

**Deliverable:** a runnable project with source, tests, sample data, README, and a brief design explanation.

## 18.01 — integration refresher
**Topics:** antiderivatives; definite integrals; Riemann sums; Fundamental Theorem of Calculus; substitution as a basic integration technique.
- MIT OCW 18.01SC, Unit 3 Part A and selected worked examples.
- Course: https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/

### Mathematics practice
- Find antiderivatives of polynomial, exponential, and basic trigonometric functions.
- Evaluate definite integrals and interpret signed area.
- Use the Fundamental Theorem of Calculus to connect accumulation and rate of change.
- Approximate a definite integral with left/right Riemann sums and compare with the exact value.
- Complete a mixed calculus checkpoint covering functions, limits, derivatives, applications, and integrals.

**Deliverable:** a timed 90-minute checkpoint plus an error analysis. This is a placement check, not a full 18.01 final exam.

## Six-day study plan
| Day | 6.100A | 18.01 | Hours |
|---|---|---|---:|
| Monday | Lecture 6; exceptions and error types | Antiderivatives and basic integration rules | 4 |
| Tuesday | Unit tests and edge cases | Definite integrals and signed area | 4 |
| Wednesday | Telemetry analyzer architecture and parsing | Riemann sums and approximation | 4 |
| Thursday | Implement aggregation and exception handling | Fundamental Theorem; basic substitution | 4 |
| Friday | Finish project and README | Mixed calculus checkpoint preparation | 4 |
| Saturday | Code review and oral explanation | 90-minute checkpoint; error analysis and weekly review | 5 |
| **Total** | | | **25** |

## Completion criteria
- [ ] Telemetry analyzer runs from a clean environment.
- [ ] At least 8 meaningful tests pass.
- [ ] Can explain the difference between an exception and a logic error.
- [ ] Calculus checkpoint score is at least 80%, or a specific remediation plan is written.
- [ ] Course notes and mistake log updated.

## Transition decision
- **Advance:** 80% or higher on the calculus checkpoint, with no major gap in derivatives or integration.
- **Targeted remediation:** 65–79%; add 1–2 focused review sessions before Week 5.
- **Extend:** below 65%; extend the refresher rather than carrying unresolved prerequisites into 18.02.

## Weekly review
- Which Python concepts are genuinely new compared with C#?
- Can I design, test, and explain a small program independently?
- Which calculus topics are secure and which are fragile?
- Actual hours:
- Assessment score:
- Decision:
