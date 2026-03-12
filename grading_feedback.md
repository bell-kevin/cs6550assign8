# Assignment 8 Grade Estimate (Based on Requirements + Chapter 16)

## Estimated Score: **96/100** (likely range: 92–100)

## Rubric-style breakdown

### Question 1 (50 pts): **48/50**
Strengths:
- Includes a correct initial relational algebra expression with joins and combined selection predicate.
- Shows optimization in multiple explicit steps.
- Uses relevant Chapter 16 equivalence rules: Rule 1 (selection decomposition), Rule 7(b) (selection pushdown), Rules 5/6 (join commutativity/associativity), and Rule 8(b) (projection pushdown).
- Explains why final expression is more efficient (reduced rows, narrower tuples, better join order).

Possible deductions:
- Minor notation issue was corrected: Q2 now consistently references the Rules 5/6 join-order decision used in Q1.
- If a strict grader expects exact rule labels at every transition in the SVG too (not only in the TeX), a small deduction is possible.

### Question 2 (30 pts): **29/30**
Strengths:
- Computes selection cardinalities for each where-clause predicate.
- Computes join-output cardinalities step-by-step.
- Uses equal-distribution assumptions explicitly.
- Includes alternative join-order intermediate size comparison to justify chosen plan.

Possible deduction:
- If the grader wants formal generic formulas first (before FK-based shortcuts), they may take a very small style deduction.

### Question 3 (20 pts): **19/20**
Strengths:
- Correct AND and OR selectivity setup under equal-distribution assumptions.
- Correct use of inclusion-exclusion for OR.
- Final estimated row counts presented clearly.

Possible deduction:
- Depending on grading style, they may expect explicit rounding policy wording for 333.33.

## Validation/testing I ran

- Verified files requested by assignment are present:
  - `assignmen8_1.svg`
  - `assignment8_1.tex`
  - `assignment8_2And3.tex`
- Parsed `ch16.pdf` and confirmed your cited rule numbers match Chapter 16 rule numbering.
- Installed PostgreSQL and loaded `DDL.sql` + `largeRelationsInsertFile.sql` to verify base cardinalities and distinct-value assumptions used in your calculations.
- Confirmed:
  - `|student|=2000`, `|takes|=30000`, `|course|=200`
  - `V(student.dept_name)=20`, `V(takes.year)=10`, `V(course.credits)=2`, `V(takes.grade)=9`
  These exactly match your assumptions.
- Also ran the actual SQLs on the loaded big DB to compare real outcomes vs. estimates (not required for this assignment, but useful sanity check). Real rows differ because real data are not perfectly independent/uniform.

## How to maximize chance of full credit

1. Keep the Q1/Q2 rule references consistent (already corrected to Rules 5/6 for join-order changes).
2. Add one sentence that estimates are under uniform+independence assumptions and may differ from actual data.
3. If you submit screenshots/diagrams, ensure rule numbers are visible there too.

With those tiny edits, this is very likely a **full-credit or near-full-credit submission**.
