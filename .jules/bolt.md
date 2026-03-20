## 2026-03-20 - [Optimize Static Assets]
**Learning:** Static PNG assets in documentation directories (like `images/`) can be significantly unoptimized. Standard tools like `optipng -o7` can achieve substantial size reductions without quality loss, directly improving load times for users viewing READMEs or documentation on GitHub.
**Action:** Always check the sizes of static assets and include automated or one-off optimization passes (e.g., using `optipng`) to minimize payload sizes, particularly for repositories relying heavily on documentation images.
