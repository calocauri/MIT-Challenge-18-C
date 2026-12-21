---
type: weekly-plan
week: 2
theme: "Strings, branching, loops, enumeration, floating-point approximation and bisection; derivative fundamentals."
courses: "6.100A + 18.01"
status: planned
hours_target: 25
---

# Week 02 — Control flow and differential calculus

**Courses:** [[02 - Courses/6.100A - Introduction to Computer Science and Programming]], [[02 - Courses/18.01 - Single Variable Calculus]]

## Weekly outcomes
- Use strings, conditionals, loops, and enumeration to solve small computational problems.
- Explain floating-point approximation and why equality tests on floats can fail.
- Implement bisection search and state its preconditions.
- Compute derivatives from rules and from the limit definition.
- Interpret the derivative as an instantaneous rate of change and tangent slope.

## 6.100A — topics and resources
**MIT sequence:**
- Lecture 2 — string operations, conditionals, loops, enumeration.
- Lecture 3 — floats, approximation, bisection search.
- Course calendar: https://introcomp.mit.edu/fall24?course=0001
- Reading: Guttag, 3rd ed., Chapters 2.3, 2.5–2.7, 5.2, 3.1, and 3.2–3.4.

### Programming practice
1. Parse a string and count characters matching a condition.
2. Use loops to compute a sum, product, minimum, and maximum without relying on built-ins.
3. Implement a guessing game with a fixed number of attempts.
4. Implement bisection for a monotone function; stop using a tolerance, not exact float equality.
5. Compare iterative solutions with a simple C# implementation and note differences in syntax and numeric behavior.

**Deliverable:** bisection.py with input validation, a stopping tolerance, and tests for success and invalid intervals.

## 18.01 — derivatives
**Topics:** difference quotients; derivative definition; power, constant, sum, product, quotient, and chain rules; derivatives of exponential, logarithmic, and trigonometric functions.
- MIT OCW 18.01SC, Unit 1: Differentiation, Part A.
- Course: https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/

### Mathematics practice
- Derive the derivatives of x² and x³ from the limit definition.
- Differentiate polynomial, rational, exponential, logarithmic, and trigonometric functions.
- Explain why differentiability implies continuity, but continuity does not imply differentiability.
- Solve rate-of-change problems with units.

**Deliverable:** a derivative reference sheet written from memory, then corrected using course notes.

## Six-day study plan
| Day | 6.100A | 18.01 | Hours |
|---|---|---|---:|
| Monday | Lecture 2; strings and conditionals | Difference quotient and tangent slope | 4 |
| Tuesday | Loops and enumeration drills | Derivative definition and basic rules | 4 |
| Wednesday | Lecture 3; floats and approximation | Power, sum, product and quotient rules | 4 |
| Thursday | Bisection implementation | Chain rule; exp/log/trig derivatives | 4 |
| Friday | [[03 - Problem Sets/6.100A - PS02]] | [[03 - Problem Sets/18.01 - PS02]] | 4 |
| Saturday | Test bisection and finish PS02 | Mixed derivative practice; retrieval and review | 5 |
| **Total** | | | **25** |

## Completion criteria
- [ ] Can trace a loop and predict its output.
- [ ] Bisection implementation terminates by tolerance and reports failure for invalid brackets.
- [ ] Can differentiate standard functions and explain the chain rule.
- [ ] Both PS02 assignments attempted and reviewed.
- [ ] Mistake log updated.

## Weekly review
- What condition guarantees bisection can proceed?
- Which derivative rules do I confuse?
- Can I explain the derivative geometrically and as a limit?
- Actual hours:
- Assessment score:
- Decision:
