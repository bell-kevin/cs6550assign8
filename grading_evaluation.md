# Assignment 8 Evaluation (Unofficial)

## Overall estimated grade: **86/100 (B)**

## Reasoning by question

### Question 1 (50 points): **44/50**
- You provided an initial relational algebra expression matching the SQL query.
- You showed a step-by-step optimization process with equivalent-rule usage (selection decomposition, pushdown, join associativity/commutativity, projection pushdown).
- You explained why the final expression is more efficient.
- Minor deduction: rule numbering appears self-defined rather than referencing a course-specific numbered rule set; if your instructor expected their exact numbering, this could cost a few points.

### Question 2 (30 points): **24/30**
- You computed selection cardinalities and join output estimates using standard equal-distribution formulas.
- Your assumed base cardinalities/distinct counts match the loaded big dataset exactly: 
  - `|student|=2000`, `|takes|=30000`, `|course|=200`
  - `V(student.dept_name)=20`, `V(takes.year)=10`, `V(course.credits)=2`, `V(takes.grade)=9`
- Minor deduction: the second join estimate uses an approximate `V(course_id)` in the intermediate without a fuller justification. Some graders may want clearer derivation/assumptions there.

### Question 3 (20 points): **18/20**
- Your formulas for AND and OR under equal-distribution/independence assumptions are correct.
- Estimated answers (`~333` and `6000`) are mathematically consistent with that model.
- Minor deduction: if grader expects explicit statement that these are *estimated* and may differ from real data, they might deduct slightly.

## Validation performed on the provided SQL dataset
- Loaded schema (`DDL.sql`) and big data (`largeRelationsInsertFile.sql`) into PostgreSQL 16.
- Verified that your assumed cardinalities and distinct counts match the data.
- Checked actual query outputs:
  - Q1 query actual rows: **87**
  - Q3 AND query actual rows: **0**
  - Q3 OR query actual rows: **3563**
- The differences from your Q3 estimates are expected because real data is not uniformly independent even though the assignment asks to assume equal distribution.

## Bottom line
This is a strong submission that appears to satisfy all required deliverables and demonstrates correct methodology. I would expect a high B / low A depending on strictness about rule-number conventions and detail level in join-selectivity assumptions.
