---
type: weekly-plan
week: 3
theme: "Decomposition, functions, scope, tuples, lists, mutation, aliasing; derivative applications."
courses: "6.100A + 18.01"
status: planned
hours_target: 25
---

# Week 03 — Abstraction, data structures, and applications of derivatives

**Courses:** [[02 - Courses/6.100A - Introduction to Computer Science and Programming]], [[02 - Courses/18.01 - Single Variable Calculus]]

## Weekly outcomes
- Decompose a problem into functions with clear contracts.
- Explain parameters, return values, local scope, and abstraction.
- Use tuples and lists; predict mutation and aliasing behavior.
- Test functions with representative and boundary cases.
- Apply derivatives to curve analysis, approximation, optimization, and related rates.

## 6.100A — topics and resources
**MIT sequence:**
- Lecture 4 — decomposition and abstraction, functions, scope.
- Lecture 5 — tuples, lists, mutation, aliasing.
- Course calendar: https://introcomp.mit.edu/fall24?course=0001
- Reading: Guttag, 3rd ed., Chapters 4.1–4.3, 5.1, 5.3 and 5.5.

### Programming practice
1. Refactor a long script into small functions with one responsibility each.
2. Write functions that return values rather than printing internally.
3. Build a list-processing toolkit: mean, count_if, remove_duplicates (preserve order), and normalize.
4. Demonstrate aliasing with two names referring to the same list; contrast with copying.
5. Write tests for empty lists, one-element lists, negative values, and invalid input.

**C# transfer focus:** distinguish Python list mutation and object identity from C# value/reference expectations. Be precise about whether a function mutates an argument or returns a new object.

**Deliverable:** list_toolkit.py, tests, and a short design note describing each function's contract.

## 18.01 — applications of derivatives
**Topics:** implicit differentiation; higher derivatives; increasing/decreasing behavior; local extrema; concavity; linearization; optimization; related rates.
- MIT OCW 18.01SC, Unit 1 Part B and Unit 2 Parts A–B.
- Course: https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/

### Mathematics practice
- Find critical points and classify local maxima/minima using derivative tests.
- Analyze concavity and inflection points.
- Use linearization for a numerical estimate and discuss its error qualitatively.
- Solve one optimization problem and one related-rates problem, defining variables and units before differentiating.

**Deliverable:** two fully written applied solutions with diagrams, assumptions, units, and a check of whether the result is reasonable.

## Six-day study plan
| Day | 6.100A | 18.01 | Hours |
|---|---|---|---:|
| Monday | Lecture 4; functions and contracts | Implicit differentiation and higher derivatives | 4 |
| Tuesday | Function decomposition and scope drills | Curve analysis and critical points | 4 |
| Wednesday | Lecture 5; tuples and lists | Concavity, inflection and linearization | 4 |
| Thursday | Mutation, aliasing and tests | Optimization and related rates | 4 |
| Friday | [[03 - Problem Sets/6.100A - PS03]] | [[03 - Problem Sets/18.01 - PS03]] | 4 |
| Saturday | Finish toolkit and test suite | Applied problems; retrieval and review | 5 |
| **Total** | | | **25** |

## Completion criteria
- [ ] Functions have clear inputs, outputs, and documented behavior.
- [ ] Can explain aliasing and mutation with a runnable example.
- [ ] Test suite includes boundary cases.
- [ ] Can solve local-extrema, curve-analysis, and one applied derivative problem.
- [ ] Both PS03 assignments attempted and reviewed.

## Weekly review
- Can I predict when a list will be mutated?
- Are my functions easy to test independently?
- Which derivative application needs more practice?
- Actual hours:
- Assessment score:
- Decision:
