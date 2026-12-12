# Session 2 Reflection

### Q1. How do Issues and pull requests together support change control?
Issues document why a change is needed, what the expected result is, and the acceptance criteria before any code is written. Pull requests then isolate the actual code changes on a branch, provide a place for review, and link back to the Issue using keywords like `Closes #1`. Together, they create a clear audit trail connecting every merged commit to its original request and approval.

### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because `branch-a` and `branch-b` both started from the same base commit on `main` and modified the exact same line in `session2/conflict-demo.md` with different values (`staging` vs. `production`). Since Git cannot tell which value is intended, it paused the merge for manual resolution. A team can reduce these conflicts by keeping branches short-lived, pulling updates from `main` frequently, and splitting tasks so developers avoid editing the same lines at the same time.

### Q3. What would be lost if people merged straight into main without a pull request?
Merging straight into `main` without a pull request removes the review checkpoint where mistakes, missing requirements, or accidental secrets can be caught before reaching the shared branch. It also breaks traceability because commits would no longer be grouped under a reviewed pull request linked to an Issue. Over time, `main` would become unstable and harder to audit during maintenance.
