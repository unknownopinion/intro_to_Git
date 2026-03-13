## 2026-03-13 - Static Asset Optimization in Doc Repos
**Learning:** In repositories lacking application source code, static assets (like screenshots in `images/`) represent the primary payload. Unoptimized images significantly degrade README load times.
**Action:** Always run `optipng -o7` on PNG assets in documentation repositories to reduce repository size and improve documentation load performance.
