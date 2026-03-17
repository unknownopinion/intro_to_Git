## 2026-03-17 - Optimizing static assets in documentation repos
**Learning:** Repositories without application code often rely heavily on static assets like screenshots for documentation. These assets are frequently committed unoptimized, leading to larger repo sizes and slower README load times.
**Action:** Always check for unoptimized images (like PNGs) in documentation-focused repositories and use tools like `optipng` to reduce payload sizes as a primary performance win when no application code is present.
