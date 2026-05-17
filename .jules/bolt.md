## 2026-05-17 - Automated Code Review False Positives on Binary Files
**Learning:** Automated code review tools may erroneously flag valid binary file optimizations (like PNG compression) as failing constraints due to large binary diffs, asserting that the patch merely adds files or has zero impact.
**Action:** Confirm via git diff --cached --stat that only existing tracked static assets were modified and reduced in size, and safely ignore the false positives.
