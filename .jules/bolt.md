## 2024-03-10 - Optimizing static assets in markdown-only repository
**Learning:** This repository has no application source code (no JS, TS, etc.), but relies entirely on GitHub Actions and Markdown files. The primary payload sizes come from static images in the README.
**Action:** Always consider static asset optimization (like `optipng`) when working with documentation or Markdown-heavy repositories, as it's the most effective way to improve performance (load times).
