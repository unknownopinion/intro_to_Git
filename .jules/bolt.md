## 2026-03-30 - Optimizing Static Assets in Documentation Repositories
**Learning:** Large unoptimized static assets (like PNG screenshots) in documentation-heavy repositories significantly bloat repository size and increase README load times, even when there is no application source code to optimize.
**Action:** Proactively run tools like `optipng` on all static assets before committing documentation changes.
