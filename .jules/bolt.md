## 2026-03-16 - Static Asset Optimization in Markdown Repos
**Learning:** In repositories containing no application code (only Markdown and GitHub Actions), standard web performance optimizations don't apply. The primary frontend performance bottleneck is the README load time caused by unoptimized static assets (PNGs).
**Action:** Always check and optimize static assets using tools like `optipng` to reduce payload sizes and improve documentation rendering speed.
