## 2026-05-04 - Static Asset Optimization in CI/CD Repositories
**Learning:** In repositories containing only CI/CD workflows and documentation without application source code, performance optimizations should focus on static assets (like compressing PNGs via optipng) to improve documentation load times and reduce payload sizes.
**Action:** Always check the `images/` directory for unoptimized static assets when no source code is available to optimize.
