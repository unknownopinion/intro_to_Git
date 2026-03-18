## 2026-03-18 - Optimizing Static Assets in Doc-Only Repos
**Learning:** In repositories containing only Markdown and GitHub Actions, static assets like documentation screenshots can still cause performance bottlenecks. Unoptimized PNGs unnecessarily inflate payload sizes and slow down README load times.
**Action:** Always check and optimize static assets (using tools like `optipng`) even in repositories with no application source code.
